# CI/CD

> **TL;DR.** `ci.yml` is the lean pull-request gate, with only the essential checks: frontend lint, typecheck, format and unit tests on ubuntu; Rust fmt, clippy and the full test suite on Windows; clippy and the unit tests on macOS and on Linux (ubuntu-22.04). It builds no bundle and reads no secret. `linux.yml` runs the whole Rust suite on Linux ARM64, with a display and a CUPS queue, after every merge, weekly and by hand. The dependency audits (`cargo audit`, `pnpm audit`) live in `audit.yml`, which runs weekly, on lockfile changes and by hand, and in the release guard; locally, `make check-full` runs everything. `release.yml` builds a signed release into a **draft** on every `v*` tag (after checking the signing secret, the versions and `THIRD-PARTY-NOTICES.md`), and `release-channels.yml` moves the beta channel when a person publishes it: see [releasing.md](./releasing.md), the runbook, and [ADR-0011](../adr/0011-release-channel.md). Nothing is notarized (decision D2); the Windows binaries and installers are Authenticode-signed through the SignPath Foundation in two dedicated release jobs once that is enabled ([ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md)), and pass through unsigned until then. There is no nightly workflow, and the first release, 0.0.1 preview, was published on 2026-10-10. `landing.yml` has Vercel redeploy the landing, which lives in its own repository, with the latest published release's version and downloads on every publish ([below](#the-landing-follows-the-release)). There is no sign-off check: contributions come in under the [CLA](../../CLA.md), which the pull request template asks for.

This document specifies what CI does; [releasing.md](./releasing.md) covers the release workflows.

## Workflows that exist

| Workflow | File | Trigger | Signs? | Publishes? |
|---|---|---|---|---|
| **CI** | `.github/workflows/ci.yml` | `pull_request`, `push` → `main`, `workflow_dispatch` | No | No |
| **Linux** | `.github/workflows/linux.yml` | `push` → `main`, `schedule` (weekly), `workflow_dispatch`; never `pull_request` | No | No |
| **Audit** | `.github/workflows/audit.yml` | `schedule` (Mondays), `push` → `main` touching a lockfile, `package.json` or `audit.toml`; `workflow_dispatch` | No | No |
| **release** | `.github/workflows/release.yml` | `push` of a `v*` tag; `workflow_dispatch` (build only) | Update artifacts (minisign); no OS code signing | A **draft** release, published by a person |
| **release-channels** | `.github/workflows/release-channels.yml` | `release: published` | No | Overwrites `latest.json` on the `channel-beta` prerelease, forward only |
| **Landing** | `.github/workflows/landing.yml` | `release: published`; `workflow_dispatch` | No | Nothing itself: it calls the Vercel Deploy Hook that redeploys the landing from `MAECLY/pluryprint-landing` ([below](#the-landing-follows-the-release)) |

Only `ci.yml` runs on a pull request. `audit.yml` and `linux.yml` are the scheduled workflows.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

If a new commit lands on a PR, the in-flight run for the previous commit is cancelled.

## `ci.yml` job by job

Two jobs, both blocking, and nothing else. `src-tauri/tests/release_pipeline.rs` (`ci_is_the_lean_pull_request_gate`) pins this shape, so a lane added back by accident fails the Rust tests.

### `frontend` — ubuntu-latest

`pnpm install --frozen-lockfile --ignore-scripts`, then:

1. `pnpm lint` (ESLint, including `eslint-plugin-jsx-a11y`)
2. `pnpm typecheck` (`tsc --noEmit`)
3. `pnpm format:check` (Prettier)
4. `pnpm test` (Vitest)

> Note that `e2e/tsconfig.json` is standalone: `pnpm typecheck` does **not** type-check the E2E specs. They are checked when `pnpm test:e2e` compiles them, which CI does not run (see [testing-strategy.md](../08-development/testing-strategy.md)).

### `backend` — matrix `windows-latest` + `macos-latest` + `ubuntu-22.04`

The platforms Pluryprint ships for. The Rust code is heavily `cfg`-gated — WinSpool, SumatraPDF and the Explorer handoff on Windows, the CUPS backend (`platform/cups.rs`, `engine/print/cups.rs`) on macOS and Linux, `/proc` and WebKitGTK on Linux — so each part only compiles, and its tests only run, on its own OS. Linux runs on `ubuntu-22.04`, the image `release.yml` builds the Linux packages on, so the baseline that ships is the one that is linted; it installs the WebKitGTK, GTK, D-Bus and librsvg development packages first. ARM64 Linux is left to `linux.yml`. `fail-fast: false` keeps one platform's failure from hiding the other's. `PLURYPRINT_SKIP_MIGRATION=1` is set for the job, so a test run never moves a MaeclyPrint-era data directory ([ADR-0009](../adr/0009-rename-to-pluryprint.md)).

1. `cargo fmt --check` for `src-tauri` and `shell-ext-win` — Windows only; formatting does not depend on the platform
2. `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings`
3. Windows: `cargo test --manifest-path src-tauri/Cargo.toml` — the full suite, never filtered. macOS and Linux: `cargo test --lib` — the unit tests, which hold their `cfg`-gated code; the integration tests do not depend on the platform, and on Linux they need the display and CUPS queue `linux.yml` sets up
4. Windows only: `cargo clippy` and `cargo test` for `shell-ext-win/`

Step 3 on Windows is also the **bindings drift gate**: `tests/ipc_surface.rs` regenerates `src/ipc/bindings.ts` from the tauri-specta command surface and fails when the committed copy is stale. Its failure message says what to do (`UPDATE_BINDINGS=1 cargo test …` and commit the result). It only runs in a full test run, which is why the step takes no filter.

On Windows, `src-tauri/build.rs` links the Common-Controls v6 manifest into **every** artifact (`/MANIFEST:EMBED /MANIFESTINPUT:windows-app-manifest.xml`), test harnesses included. With Tauri's default (a manifest resource linked into `[[bin]]` targets only) the lib's test binary died with `STATUS_ENTRYPOINT_NOT_FOUND` (0xc0000139) before running a test.

The Explorer context-menu DLL is its own crate: `shell-ext-win/` is deliberately **not** a Cargo workspace member, because its release profile must keep `panic = "unwind"` (so `catch_unwind` at the COM boundary contains a panic instead of taking Explorer down), which `src-tauri`'s `panic = "abort"` would override. `--manifest-path src-tauri/Cargo.toml` never touches it, hence steps 1 and 4. Its COM layer only builds for Windows. No `src-tauri` test needs the built DLL: the installer-hook and bundle tests read the NSIS script and use a placeholder file.

### What CI does not run, and where it went

| Check | Where it lives now |
|---|---|
| Installers, the NFR-006 size budget, both Explorer DLLs in each bundle | `release.yml` `build` (every Windows target) |
| COM exports of the shipped DLLs (`DllGetClassObject`, `DllCanUnloadNow`) | `release.yml` `build`, step *Explorer DLLs export the COM entry points* |
| `THIRD-PARTY-NOTICES.md` is current (`scripts/licenses/generate-notices.sh --check`) | `release.yml` `guard`, so no release is built from stale notices; run it by hand after a dependency change |
| Dependency audits (`cargo audit`, `pnpm audit`) | `audit.yml` (weekly, on lockfile changes, by hand) and `release.yml` `guard`; locally `make audit` ([below](#dependency-audits)) |
| Integration tests on macOS | Windows runs them on every PR; locally `make test-rust` |
| Integration tests on Linux, the real CUPS spooler, the WebKitGTK renderer | `linux.yml` on `ubuntu-22.04-arm` (Xvfb, a cups-pdf queue), after every merge, weekly and by hand |
| The Linux packages (`.deb`, AppImage): architecture, `Depends: cups-client`, `desktop-file-validate`, `--version` | `release.yml` `build`, step *Architecture and package checks (Linux)* |
| Coverage (Vitest V8, `cargo llvm-cov`) | Local only: `pnpm test:coverage`, `cargo llvm-cov` |
| `#[ignore]`d tests (live update manifest, real CUPS queue) | Local only: `cargo test -- --ignored` |
| E2E (WebdriverIO + tauri-driver) and smoke launches | Windows: local only, `pnpm test:e2e` and the VM scripts under `scripts/vm/`. Linux: the `e2e` job of `linux.yml` (WebKitWebDriver under Xvfb, `continue-on-error` while some specs still time out) |
| Windows on ARM | `release.yml` cross-compiles the ARM64 app and DLL on every tag |

The COM export check that an earlier `shell-ext-win` CI lane ran was itself broken: it tested `$exports -notmatch $symbol` with `$exports` being `dumpbin`'s output as an **array** of lines, and on an array PowerShell's `-notmatch` returns the non-matching lines instead of a yes or no, so it threw on every DLL. The DLL was fine: `lib.rs` exports both functions with `#[no_mangle] pub unsafe extern "system"`, and the linker's `LNK4104 ... should be PRIVATE` warning in the same log names them in the export table. The release check joins the output into one string first.

### Dependency audits

`audit.yml` (jobs `rust` and `npm`) and the release `guard` fail on a known vulnerability; a pull request is never failed by an advisory published against a tree it does not change. The only exceptions are written down with a reason, next to the configuration that applies them.

- **Rust (RustSec).** `cargo audit` fails on any vulnerability in `src-tauri/Cargo.lock` or `shell-ext-win/Cargo.lock`. Informational advisories (unmaintained, unsound) are reported but do not fail it. `src-tauri/.cargo/audit.toml` is the ignore list; `cargo audit` reads it from the directory it runs in, so run it from `src-tauri/` locally too. Ignores are by advisory ID, so a new advisory against the same crate still fails. `ci_is_the_lean_pull_request_gate` checks that every ignored ID has a comment above it, and `audits_run_on_a_schedule_and_before_every_release` pins where the audits run.
- **npm.** The audits cover production dependencies at `high` and above. A full audit (`pnpm audit`, dev dependencies included) is clean apart from the advisories in `package.json` → `pnpm.auditConfig.ignoreGhsas`, listed below. Patched releases inside the major the tree already uses are forced with `pnpm.overrides`.

Accepted advisories (2026-10-10):

| Advisory | Package | Why it is accepted | Exit |
|---|---|---|---|
| RUSTSEC-2024-0429 (unsound) | glib 0.18 | Linux only, and shipped in the Linux builds: Tauri's GTK/WebKitGTK stack. The unsound `VariantStrIter` is never called by tao, wry, muda, tauri or `src-tauri/src` (searched, November 2026) | A Tauri release off gtk-rs 0.18 |
| RUSTSEC-2024-0370 (unmaintained) | proc-macro-error 1.0 | Linux only and build time only: proc-macro of glib-macros, never in a binary | Same |
| RUSTSEC-2024-0436 (unmaintained) | paste 1.0 | Build time only: proc-macro of specta, pinned by tauri-specta | specta without it |
| RUSTSEC-2026-0192 (unmaintained) | ttf-parser 0.25 | Through usvg/fontdb for SVG text; reads the system's fonts, not the printed file. svg2pdf 0.13 is the latest | svg2pdf on a newer usvg |
| RUSTSEC-2026-0206 (unmaintained) | rustybuzz 0.20 | Text shaping in usvg, same path as ttf-parser | Same |
| GHSA-5c6j-r48x-rmvq, GHSA-qj8w-gfj5-8c6v (high, moderate) | serialize-javascript 6.0.2 | Dev only: mocha 10, required by `@wdio/mocha-framework` 9, uses it only in its parallel mode (worker pool), to pass our own test results between processes. The fix is 7.x, a new major | A mocha on serialize-javascript 7 |
| GHSA-jmr9-qjv8-65gv, GHSA-7pqw-9j4j-h8q3 (high) | extract-zip 2.0.1 | Dev only: `@puppeteer/browsers` 2 in `@wdio/utils` 9 unpacks downloaded browsers and drivers, which the E2E suite never asks for (it drives the built app through tauri-driver). No patched release exists | WebdriverIO 10, whose `@puppeteer/browsers` 3 drops extract-zip |
| GHSA-c475-qrg2-pj4r (high) | basic-ftp 5.3.1 | Dev only: `get-uri` in the proxy support of the same `@puppeteer/browsers` 2, reached only when it downloads a browser through an `ftp:` PAC URL. Fixed in 6.2.1, a new major that `get-uri` (latest included) does not accept | WebdriverIO 10 (`@puppeteer/browsers` 3 has no proxy-agent) |
| GHSA-vfj7-8cjw-p6xm (high) | braces 3.0.3 | Dev only: micromatch/chokidar in Tailwind 3, lint-staged and mocha, matching our own glob patterns. No patched release exists | A patched braces |
| GHSA-rj75-hqrm-r3gf (moderate) | postcss-selector-parser 6.1.4 | Dev only: Tailwind 3 parses our own stylesheets with it. The fix is 7.1.6, a major Tailwind 3 does not accept (Tailwind stays on 3.x, see `.github/dependabot.yml`) | Tailwind on postcss-selector-parser 7 |

Fixed rather than accepted in October 2026: RUSTSEC-2026-0187 (lopdf 0.39, stack overflow on deeply nested PDF objects, which a user's PDF could trigger: lopdf 0.44 and printpdf 0.12, with a regression test in `engine/convert`), RUSTSEC-2026-0285 (rustls 0.23.45), RUSTSEC-2026-0194/0195 (quick-xml 0.42 through plist 1.10), RUSTSEC-2026-0190 (anyhow 1.0.104), RUSTSEC-2026-0221 (event-listener 5.4.2), and 73 npm advisories through WebdriverIO 9.32 and the overrides.

## The landing follows the release

The landing page, https://pluryprint.maecly.com, is not in this repository. It lives in `MAECLY/pluryprint-landing`, a private repository connected to the Vercel project `pluryprint-landing-page` through Vercel's Git integration: a push to its `main` is a production deployment, and a pull request there gets a preview deployment. Its source names no version, release date, download link or file size; Vercel's build fills them in from `GET /repos/MAECLY/pluryprint/releases/latest`, the latest published release of this repository. How it does that, and what it refuses to link, is documented and tested in that repository; a failed Vercel build leaves the previous deployment online.

`landing.yml` is what makes publishing a release here redeploy the landing. It runs on `release: published` and does one thing: it POSTs to a Vercel Deploy Hook for the landing repository's `main` branch, whose URL is this repository's `LANDING_DEPLOY_HOOK` Actions secret. The job holds no token (`permissions: {}`), checks nothing out, passes the hook's URL to `curl` through the environment without ever printing it, and fails, with an error that names the secret, when the secret is empty or Vercel refuses the call. Drafts and pre-releases are never "latest", so the redeploy a beta starts leaves the landing on the stable release. GitHub does not start workflows from events caused by `GITHUB_TOKEN`, so a release published by a workflow would not trigger it; ours are published by a person.

To redeploy the landing by hand, use **Run workflow** on **Landing** in this repository, or push to `main` of `MAECLY/pluryprint-landing`. If the hook is regenerated in Vercel (the project's Git settings, under Deploy Hooks), replace the `LANDING_DEPLOY_HOOK` secret with the new URL. Anyone holding that URL can start a deployment, so it is kept only in the secret.

`src-tauri/tests/release_pipeline.rs` (`landing_redeploys_on_every_published_release`) pins the triggers, the empty permissions, the secret reaching the shell only through the environment, and the failing `curl`. `install_dialog_paid_notice_matches_what_the_landing_quotes`, in the same file, keeps the install dialog's Microsoft Store cost notice equal to the wording the landing's `llms.txt` quotes, which the landing repository checks from its side.

## Caching

The `backend` job uses `actions/cache@v6` directly (not `Swatinem/rust-cache`) over `~/.cargo/{registry/index,registry/cache,git/db}` plus `src-tauri/target/` and `shell-ext-win/target/`, keyed on `${{ runner.os }}-${{ runner.arch }}-cargo-` and both lockfiles (the architecture keeps the x64 and ARM64 Linux caches apart). pnpm modules are cached by `actions/setup-node@v7` with `cache: pnpm`. The release jobs use no cache: their `setup-node` steps set `package-manager-cache: false`.

## What does **not** exist yet

Everything in this section is **unimplemented**. It is recorded as design intent. Do not cite it as a description of the repository.

| Missing | Status |
|---|---|
| `.github/workflows/nightly.yml` | Not written. There are no nightly builds: the app's **nightly** channel setting follows the beta manifest (FR-085). |
| macOS code signing | No Apple Developer ID, no notarization, no stapling (decision D2). macOS bundles are signed ad hoc. Update artifacts **are** signed, by `release.yml`. Windows Authenticode signing exists in `release.yml` (ADR-0018) and is waiting for the SignPath Foundation's approval; see below. |
| Artifact publication outside GitHub (Cloudflare R2, own domain) | Not planned for now: releases and manifests live on GitHub Releases ([ADR-0011](../adr/0011-release-channel.md)). |
| `installers/windows/build.ps1`, `installers/macos/*.sh` | The `installers/` tree contains only `.gitkeep` files. |
| `scripts/sign-*.ps1`, `scripts/upload-to-r2.sh`, `scripts/update-manifest.sh`, `scripts/build-mac-universal.sh`, `scripts/setup-apple-certs.sh`, `scripts/verify-windows-signatures.ps1` | None exist (Windows signing is done by SignPath's GitHub action and checked inline in `release.yml`). What `scripts/` does hold for releases: `fetch-sumatrapdf.{ps1,sh}`, `build-shell-ext.ps1`, `bump-version.sh`, `licenses/generate-notices.sh` and `release/release_tools.py` (the manifest and signature helper `release.yml` runs). |
| Universal macOS binary | Not built: `release.yml` builds Apple silicon and Intel as separate downloads (Versorium's layout). |
| `gitleaks` secret scanning (NFR-027) | Not configured. |
| Reproducible-build verification (NFR-064) | Not automated. |

### Updater signing

Releases are signed so the installed app can verify an update before installing it (FR-082, [ADR-0008](../adr/0008-installer-nsis-per-user.md)). The key pair is minisign, generated once with `pnpm tauri signer generate`:

- **Public key** — committed, in `src-tauri/tauri.conf.json` → `plugins.updater.pubkey`. Every build embeds it and accepts only artifacts signed by the matching private key.
- **Private key** — **never committed**. A release build reads it from the `TAURI_SIGNING_PRIVATE_KEY` secret (the key file's contents), plus `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` if the key has a password. `release.yml` keeps it away from the builds: they sign with a throwaway key, and the `sign` job runs `tauri signer sign` with the real one on the NSIS setup (Windows), `Pluryprint.app.tar.gz` (macOS) and the `.AppImage` and `.deb` (Linux), writing the `.sig` files the release carries ([releasing.md](./releasing.md) §5). Keep an offline backup. If the key is lost, installed copies cannot be updated in place. If it leaks, rotate it and ship the new public key through a release signed with the old one.
- **The private key must have a password.** Tauri asks for the password whenever `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` is not set, and a passwordless key can only be used by setting that variable to an empty string. Windows PowerShell cannot do that: `$env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = ""` *deletes* the variable (verified with `Test-Path env:...` on 5.1), so `pnpm tauri build` finishes both bundles and then waits forever at the password prompt, with no `.sig` written. In a non-interactive job (a scheduled task, CI) that is a hang, not an error. Generate release keys with a non-empty password (`pnpm tauri signer generate -w <file>` asks for one), and run signing builds with `CI=true` and a job timeout so a missing password fails instead of hanging. If an existing key has no password, sign the artifact explicitly instead, from `cmd.exe`: `pnpm tauri signer sign -f <key file> -p "" --app-version <version> <artifact>`. Windows PowerShell 5.1 drops empty arguments to native programs, so the same line typed there loses the `""`; `cmd.exe` passes it through.
- **Signed version** — every update signature is bound to its release: `tauri signer sign --app-version <version>` writes `version:<version>` into the signature's trusted comment, which the signature covers. The app's updater has `requireSignedVersion` on, so an artifact signed by hand without `--app-version`, or for another version than the manifest announces, is refused. `release.yml` signs with the tag's version and `release_tools.py check-manifest --signed-version` checks every platform before the draft is finished.
- **Manifest** — the release uploads `latest.json` as a release asset: `version`, `notes`, `pub_date`, and a `platforms` map (`windows-x86_64`, `windows-aarch64`, `darwin-aarch64`, `darwin-x86_64`, `linux-x86_64` and `linux-aarch64` for the AppImages, and `linux-x86_64-deb` and `linux-aarch64-deb` for the `.deb` packages, which a `.deb` install looks up first; the others are reached by the updater's fallback from `{os}-{arch}-{installer}`) of `{ url, signature }`, where `signature` is the contents of the matching `.sig`. The stable channel reads it from `https://github.com/MAECLY/pluryprint/releases/latest/download/latest.json`, the beta channel from the `channel-beta` release (see [releasing.md](./releasing.md) §3).

PR and `main` builds have no key and must not get one; `ci.yml` builds no bundle at all. With `createUpdaterArtifacts` on, Tauri refuses to bundle without a private key, so an unsigned local build uses `--config src-tauri/tauri.ci.conf.json`, which turns updater artifacts off for that build only.

To test an update end to end without publishing, serve a `latest.json` and a signed artifact locally, then point a **debug** build at it with `PLURYPRINT_UPDATE_ENDPOINT=http://127.0.0.1:<port>/latest.json`. Release builds only accept `https`. The variable also redirects `update check`, the About screen's check and the launch-time check, which read that manifest's `version` and `notes` exactly as they read the channel's published manifest (`update::fetch_configured_latest`), so the whole flow can be exercised against one test server. A copy of the artifact with one byte changed must fail with "failed its signature check and was NOT installed" (exit code 11 from `update install`).

`BUILD_DATE` (About, issue reports) is the build script's run date, re-stamped on every source change. A reproducible release pins it with `SOURCE_DATE_EPOCH`.

### Windows Authenticode signing

[ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md), detailed in [code-signing.md](./code-signing.md#the-pipeline). Authenticode signing happens **only** in two dedicated jobs of `release.yml`, `sign-windows-binaries` and `sign-windows-installers`, never in a build job and never in `ci.yml` or on a pull request:

- They build nothing: they take workflow artifacts, submit them to SignPath with the official action `signpath/github-action-submit-signing-request` (pinned to a full commit SHA), wait for a person to approve the request in SignPath, and check each signed file with `Get-AuthenticodeSignature` (Valid, signer SignPath Foundation, timestamped).
- They run on GitHub-hosted `windows-latest`: SignPath verifies through GitHub that the request comes from this repository's workflow on a hosted runner, from a `v*` tag.
- `SIGNPATH_API_TOKEN` is read only by the SignPath step of those two jobs. The jobs that compile (`build`) and pack (`bundle-windows`) get no secret.
- Signing is enabled only on a tag push with the `SIGNPATH_ORGANIZATION_ID` variable set; otherwise both jobs pass the files through unchanged and warn, so `workflow_dispatch` and a repository without the SignPath settings produce today's unsigned release.

### Required secrets

**None** for `ci.yml`, which reads no `secrets.*` value. `release.yml` needs `TAURI_SIGNING_PRIVATE_KEY` and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` (release keys must have a password; see above), and its `guard` job fails a tag build when the key is not set. Only one step of its `sign` job reads them. For Windows Authenticode it also uses `SIGNPATH_API_TOKEN`, read only by the SignPath step of the two Windows signing jobs. The builds get no secret and a read-only token. The full list of secrets, variables and repository settings is in [releasing.md](./releasing.md) §2.

### Constraints the release pipeline keeps

- **Tag-triggered** on `v*`, with the channel derived from the tag (any `-` suffix → prerelease, beta channel; otherwise stable).
- **Manual approval gate.** The workflow only ever builds a **draft**; a person publishes it after the checks in [releasing.md](./releasing.md) §6. On the free plan with a private repository, Environments with required reviewers are not available; the draft is the gate.
- **No signing in CI.** PR and `main` builds must never have access to signing material; forks and contributors cannot accidentally sign. In `release.yml`, signing (minisign in `sign`, Authenticode in `sign-windows-binaries` and `sign-windows-installers`) happens only in jobs that build nothing, after the builds.
- **`scripts/fetch-sumatrapdf.ps1` runs before any Windows packaging step** (in `release.yml`, in `bundle-windows`). `SumatraPDF.exe` is not committed (see `src-tauri/resources/sumatrapdf/README.md`), so a packaging job that skips this produces an installer whose every print job fails with `DependencyMissing`.
- **Least privilege and pinned actions.** Every workflow states its permissions (`ci.yml` reads only; in `release.yml` only `publish` has `contents: write`), every action is pinned to a full commit SHA with its version in a comment, and every checkout sets `persist-credentials: false`. `pnpm install` runs with `--ignore-scripts` everywhere. The release jobs use no cache. `src-tauri/tests/release_pipeline.rs` fails when any of this regresses; `actionlint` and `zizmor` report nothing on the workflows (2026-10-10).
- **No self-hosted runners.** GitHub-hosted runners are sufficient at our scale, and a self-hosted runner with access to signing secrets is a supply-chain liability. SignPath's open-source signing also requires every job leading to a signing request to run on GitHub-hosted runners. If cost becomes a concern, narrow the PR matrix rather than moving off hosted runners.
- **Notices before a release.** The `guard` job regenerates `THIRD-PARTY-NOTICES.md` with cargo-about 0.9.2 and fails the tag build when the committed copy differs.

## Artifacts

`ci.yml` uploads none. The release builds' artifacts are described in [releasing.md](./releasing.md).

## Status checks required for merge

Branch protection is a GitHub repository setting, not something this file can assert. Both jobs are designed to gate: `frontend`, and `backend` on every matrix entry (`Backend (windows-latest)`, `Backend (macos-latest)`, `Backend (ubuntu-22.04)`).

## See also

- [installer-windows.md](./installer-windows.md)
- [installer-macos.md](./installer-macos.md)
- [installer-linux.md](./installer-linux.md)
- [code-signing.md](./code-signing.md)
- [auto-update-flow.md](./auto-update-flow.md)
- [../06-roadmap/release-strategy.md](../06-roadmap/release-strategy.md)
- [../08-development/release-checklist.md](../08-development/release-checklist.md)
- [../08-development/testing-strategy.md](../08-development/testing-strategy.md)
