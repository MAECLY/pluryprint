# Releasing Pluryprint

Pluryprint updates itself from this repository's GitHub Releases. Every update
artifact is signed with the project's own minisign key, and the app refuses an
update it cannot verify, so a release built without that key is worse than no
release: it installs, and then no copy of it can ever update.

The pipeline follows Versorium's (`versorium-app/.github/workflows/release.yml`
and `docs/project/RELEASING.md`), with the decisions of round 3 (ADR-0011):
draft release on tag, no Apple Developer ID and no Windows code-signing
certificate, separate Apple silicon and Intel downloads, Windows x64 and ARM64
installers, a beta channel. Linux x64 and ARM64 (an AppImage and a `.deb`
each) joined in 0.0.5, as a preview ([installer-linux.md](./installer-linux.md)).
Since ADR-0018 (2026-12-07) the Windows binaries and installers are
Authenticode-signed through the SignPath Foundation once the project is
accepted and section 2.1 is done; until then the same pipeline publishes them
unsigned and says so in a warning.

Where things stand on 2026-10-10:

- **0.0.1 preview is published** (2026-10-10), and the repository is
  **public**: it went public with this first preview rather than waiting for
  the first stable release (decision D1, revised). Release files and the
  `latest.json` manifests download anonymously.
- **The pipeline has run**: `.github/workflows/release.yml` (build, sign,
  draft with checksums) built the 0.0.1 draft, and
  `.github/workflows/release-channels.yml` moves the beta channel when a draft
  is published.
- **Verified by hand**: the ARM64 installer built natively on Windows 11 ARM
  (13.48 MiB), installed silently, carried SumatraPDF 3.6.1 ARM64 with its
  licence and source offer, printed to a paused queue, and uninstalled clean;
  the Intel macOS build ran under Rosetta (CLI, GUI start, a print to the CUPS
  hold queue). See section 9.

## 1. The signing key

Tauri signs update artifacts with minisign (Ed25519). The public key, key id
`46C121ACF2A79915`, is compiled into the app from `src-tauri/tauri.conf.json`
(`plugins.updater.pubkey`). The private half is `~/.maecly/updater.key` on the
maintainer's machine. **Do not generate a new pair**: every installed copy
trusts only the public key it was built with, so rotating it after a release
strands every install. Before the first release, rotating costs nothing; after
it, treat the pair as permanent.

**The private key must never be committed, pasted into an issue or read by a
tool.** Anyone holding it can sign an update that every installed copy accepts
and runs. Keep the file, and a backup of it offline: a GitHub secret cannot be
read back.

### Prove the pair before setting the secret

The workflow can check that a key is set, not that it is the right one. If the
private key is not the partner of the public key in `tauri.conf.json`, every
release it produces is refused by every installed copy. Prove the pair first,
on your own machine:

```bash
echo probe > /tmp/probe.txt
pnpm exec tauri signer sign -f ~/.maecly/updater.key /tmp/probe.txt   # asks for its password

# The public key exactly as the app carries it:
python3 -c "import json,base64,sys;sys.stdout.buffer.write(base64.b64decode(json.load(open('src-tauri/tauri.conf.json'))['plugins']['updater']['pubkey']))" > /tmp/updater.pub
python3 -c "import base64,sys;sys.stdout.buffer.write(base64.b64decode(open('/tmp/probe.txt.sig').read()))" > /tmp/probe.txt.minisig
minisign -V -p /tmp/updater.pub -m /tmp/probe.txt -x /tmp/probe.txt.minisig   # brew install minisign
```

It must print `Signature and comment signature verified`. Then append a byte to
`/tmp/probe.txt` and run the last command again: it must fail. (The release
workflow repeats both checks on every artifact, against the same public key.)

## 2. Secrets and settings to add

Settings → Secrets and variables → Actions → **Repository secrets**:

| Secret | Value | Needed |
|---|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | the **contents** of `~/.maecly/updater.key`, not its path | for every tag build. The `guard` job stops one without it. Only one step of the `sign` job reads it (section 5) |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | the key's password | yes. ADR-0008: release keys have a password, because a passwordless key can leave a Windows build waiting at Tauri's password prompt (Windows has no empty environment variables). Versorium's empty password did build on `windows-latest` through tauri-action, but this project's rule stands |

| `SIGNPATH_API_TOKEN` | the API token of the SignPath user that submits signing requests (section 2.1) | only for Windows Authenticode signing, and only read when `SIGNPATH_ORGANIZATION_ID` (below) is set. Only the SignPath step of `sign-windows-binaries` and `sign-windows-installers` reads it |

`GITHUB_TOKEN` is provided by Actions; do not create it. There is no Apple
certificate (decision D2). The Windows signing key is not a secret of this
repository: it stays in SignPath's HSM (ADR-0018). Neither replaces the
minisign key.

Settings → Secrets and variables → Actions → **Repository variables** (not
secrets: they are not sensitive, and the workflow's `if:` conditions read
them):

| Variable | Value | Effect |
|---|---|---|
| `SIGNPATH_ORGANIZATION_ID` | the SignPath organization ID | **the switch**: empty or unset, the signing jobs pass the Windows files through unsigned and warn |
| `SIGNPATH_PROJECT_SLUG` | `pluryprint` | optional; the workflow defaults to it |
| `SIGNPATH_SIGNING_POLICY_SLUG` | `release-signing` | optional; the workflow defaults to it |

Repository settings:

| Setting | Value | Why |
|---|---|---|
| Actions → General → Workflow permissions | **read** (the default for new repositories) | every workflow states its own permissions. In `release.yml` only the `publish` job asks for `contents: write`, to create the draft and upload its files |
| Visibility | **public, at the first stable release** (D1) | until then anonymous downloads of `latest.json` and the installers answer 404, so no installed copy can update and the landing page cannot link the files |
| Rules → Rulesets → tag rule for `v*` (restrict creation and deletion to maintainers) | recommended | a pushed tag starts a release build. On the free plan, rulesets on a private repository are not available; they are once it is public |
| Environments | none needed | the draft is the human gate: nothing is published until a person publishes it. A `release` environment that holds the two signing secrets and is required by the `sign` job would also keep them from any other workflow; it is optional |

### 2.1 One-time setup of Windows code signing (SignPath)

[ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md). Until
these steps are done the pipeline runs in passthrough (section 5) and releases
keep working, unsigned.

1. **Apply** at <https://signpath.org/apply> with the repository URL, the
   licence (AGPL-3.0), the releases page and a description of what is signed
   (the Windows `.exe` and `.dll` files and the NSIS installers). The
   Foundation checks the project's reputation; expect weeks. Before applying,
   make sure the project meets its terms (<https://signpath.org/terms>): no
   proprietary component, no commercial dual licensing, the
   [code signing policy](../../CODE_SIGNING_POLICY.md) linked from the README
   and from the landing's home and download section.
2. **MFA** on GitHub and on SignPath for every team member: committers,
   reviewers and approvers ([`CODE_SIGNING_POLICY.md`](../../CODE_SIGNING_POLICY.md)
   lists the roles).
3. After acceptance, in the SignPath organization: add the predefined
   **trusted build system "GitHub.com"** and link it to the `pluryprint`
   project. Origin verification then accepts only requests made by this
   repository's workflows on GitHub-hosted runners.
4. **Signing policy** `release-signing` (the Foundation certificate): require
   origin verification, restrict it to tags `refs/tags/v*`, manual approval by
   an approver (the Foundation requires it for every release), and the
   submitter is the CI user whose token goes into `SIGNPATH_API_TOKEN`.
5. **Artifact configurations**: create `windows-binaries` and
   `windows-installers` in the project, pasting the XML of
   `.signpath/artifact-configurations/windows-binaries.xml` and
   `windows-installers.xml`. The repository copy is the reviewed one; when it
   changes, paste it again.
6. **Repository settings**: the `SIGNPATH_API_TOKEN` secret and the
   `SIGNPATH_*` variables of section 2. Setting `SIGNPATH_ORGANIZATION_ID` is
   what turns signing on.
7. Cut a beta tag (section 4) and approve both requests; check the result
   with section 6. Only after a signed release is verified is the SmartScreen
   notice in `.github/release-notes.md` rewritten (section 7).

## 3. The channels

| Channel | Manifest the app reads | What it gets |
|---|---|---|
| stable (default) | `https://github.com/MAECLY/pluryprint/releases/latest/download/latest.json` | the newest published release that is not a prerelease. GitHub resolves `latest` |
| beta | `https://github.com/MAECLY/pluryprint/releases/download/channel-beta/latest.json` | every published release, prerelease or stable, moving forward only |
| nightly | the beta manifest | no nightly builds are published |

The endpoints are compiled into the app (`update::install::default_endpoint`),
and the notice in About, the launch-time check and `pluryprint update install`
all read the same manifest. Nothing calls the GitHub REST API.

`channel-beta` is a fixed prerelease whose only asset is `latest.json`.
`release-channels.yml` creates it the first time and overwrites its manifest
whenever a release is published, if that release is newer (SemVer precedence)
than what beta has. So a beta user on `0.2.0-beta.3` is offered `0.2.0` when
it is published, and a stable hotfix `0.1.5` published later does not move beta
back. The updater itself only installs a strictly newer version, so switching
from beta back to stable never downgrades.

A tag with a suffix (`v0.2.0-beta.1`, `v0.2.0-rc.1`) is published as a GitHub
prerelease: beta only. A tag without one is stable.

**Repository rename (2026-10-10).** The repository was renamed from
`MAECLY/maecly-print` to `MAECLY/pluryprint`. Builds from 0.0.2 on compile the
URLs above. Installed 0.0.1 builds still read
`https://github.com/MAECLY/maecly-print/releases/latest/download/latest.json`;
GitHub redirects it, and the asset URLs in the manifest, to the new repository,
so they keep updating. Never create a repository named `maecly-print` in the
`MAECLY` organisation: it would take over the old URL and cut every 0.0.1
install off from updates (ADR-0011).

## 4. Cutting a release

`src-tauri/Cargo.toml` is the only version the app reads: `tauri.conf.json` has
no `version`, so the bundles, the updater and `CARGO_PKG_VERSION` cannot
disagree. `package.json` is kept equal. The workflow's `guard` job refuses a
tag that differs from either.

```bash
scripts/bump-version.sh 0.2.0            # or 0.2.0-beta.1 for the beta channel
# add a "## [0.2.0]" section to CHANGELOG.md
git commit -s -am "chore(release): v0.2.0"
git tag -a v0.2.0 -m "Pluryprint 0.2.0"
git push origin main v0.2.0
```

`bump-version.sh` writes `src-tauri/Cargo.toml`, the `pluryprint` entry of
`src-tauri/Cargo.lock` and `package.json`, and the Explorer extension's
version: `shell-ext-win/Cargo.toml`, its `Cargo.lock` entry and the
VERSIONINFO in `shell-ext-win/res/shellext.rc` (`X.Y.Z.0` as the file
version Windows shows for `shell_ext_win.dll`, the pre-release suffix dropped
there; the `ProductVersion` string is `X.Y.Z`, like the executables', because
SignPath requires the same product version on every file it signs). It
refuses a version that is not SemVer, and the `guard` job refuses a tag whose
extension version differs. NSIS accepts any pre-release suffix (no MSI is built), so `-beta.1`
works. A `.deb` does too, but dpkg reads `0.2.0-beta.1` as upstream `0.2.0`
with Debian revision `beta.1`, which sorts **above** `0.2.0`: installing the
stable `0.2.0` over that beta is, for dpkg, a downgrade. `dpkg -i` (what the
in-app update runs) installs it anyway with a warning; `apt install ./…`
asks. The app's own update check compares SemVer, so it still offers it.

If a dependency changed since the last release, regenerate the notices first
(section 8): CI fails while `THIRD-PARTY-NOTICES.md` is stale.

## 5. What the workflow does

`release.yml`, on a pushed `v*` tag. Every action is pinned to a full commit
SHA (the version is in a comment beside it), every checkout keeps no git
credentials (`persist-credentials: false`), no job uses a cache, and every
`pnpm install` runs with `--ignore-scripts`. The workflow grants nothing by
default (`permissions: {}`); each job asks for what it needs:

| Job | Runner | Token | Secrets | What it runs |
|---|---|---|---|---|
| `guard` | ubuntu | `contents: read` | tests that the key is set | shell checks |
| `build` ×6 | macOS / Windows / Ubuntu 22.04 | `contents: read` | **none** | the whole build: every crate's build script and proc macro, the npm packages, the bundler (on Windows, the binaries only: `tauri build --no-bundle`) |
| `sign-windows-binaries` | windows | `contents: read`, `actions: read` | `SIGNPATH_API_TOKEN`, in the SignPath step only | Authenticode pass 1 through SignPath, then `Get-AuthenticodeSignature` checks; builds nothing |
| `bundle-windows` ×2 | windows | `contents: read` | **none** | `tauri bundle --bundles nsis --no-binary-patching` from the signed binaries, and the installer checks |
| `sign-windows-installers` | windows | `contents: read`, `actions: read` | `SIGNPATH_API_TOKEN`, in the SignPath step only | Authenticode pass 2 (the two setup files), then the checks; builds nothing |
| `sign` | ubuntu | `contents: read` | the signing key, in **one step** | `tauri signer sign` on the finished files, nothing else |
| `publish` | ubuntu | `contents: write` | `GITHUB_TOKEN` | `gh`, `python3 -I scripts/release/release_tools.py`, `minisign`; no third-party build code |

1. **guard**: stops when `TAURI_SIGNING_PRIVATE_KEY` is empty, or when the
   tag, `Cargo.toml` and `package.json` disagree, or `tauri.conf.json` pins a
   version.
2. **build**, six jobs, `fail-fast: false`:

   | Job | Runner | Target | Bundles | Label |
   |---|---|---|---|---|
   | macOS (Apple silicon) | `macos-latest` | `aarch64-apple-darwin` | `app`, `dmg` | `apple_silicon` |
   | macOS (Intel) | `macos-latest` | `x86_64-apple-darwin` | `app`, `dmg` | `apple_intel` |
   | Windows (x64) | `windows-latest` | `x86_64-pc-windows-msvc` | `nsis` | `windows_x64` |
   | Windows (ARM64) | `windows-latest`, cross-compiled | `aarch64-pc-windows-msvc` | `nsis` | `windows_arm64` |
   | Linux (x64) | `ubuntu-22.04` | `x86_64-unknown-linux-gnu` | `appimage`, `deb` | `linux_x64` |
   | Linux (ARM64) | `ubuntu-22.04-arm` | `aarch64-unknown-linux-gnu` | `appimage`, `deb` | `linux_arm64` |

   The Windows jobs build the Explorer DLL for **both** architectures
   (`scripts/build-shell-ext.ps1 -Arch all`), because Explorer on Windows on
   ARM is ARM64 and cannot load the x64 DLL even when the x64 installer ran
   there, check its exports and version, and compile the three executables
   with `tauri build --no-bundle`; they make **no installer**. Each uploads
   `windows-binaries-<label>` (`pluryprint.exe`, `pluryprint-cli.exe`,
   `pluryprint-bridge.exe`); the x64 job also uploads both DLLs, so each DLL
   is signed once. The installer is made in step 4, from the signed files.

   The Linux jobs build natively on Ubuntu 22.04 (x64 and ARM64 runners; the
   repository is public, so the ARM64 one is free), which sets the floor every
   Linux user gets: glibc 2.35 and WebKitGTK 2.42. They install the
   development packages first (`libwebkit2gtk-4.1-dev`, `libgtk-3-dev`,
   `libdbus-1-dev`, `librsvg2-dev`, `patchelf`, `file`,
   `desktop-file-utils`) and run linuxdeploy unpacked
   (`APPIMAGE_EXTRACT_AND_RUN=1`: the runners have no FUSE).

   With `createUpdaterArtifacts` on, `tauri build` signs the update artifacts
   and will not bundle without a key (`--no-sign` would also drop the macOS
   ad hoc signature). So each job that bundles generates a **throwaway key**
   with a random password, builds with it and deletes it. Those signatures never
   leave the job: `release_tools.py stage-bundle` copies the `.dmg`, the
   `.app.tar.gz`, the NSIS installer, or the `.AppImage` and the `.deb` to
   `release-staging/` under its release name
   (`Pluryprint_<version>_<label><ext>`) without them, and `release-staging/`
   is uploaded as the workflow artifact `unsigned-<label>`. A Linux build also
   stages `Pluryprint_<version>_<label>_appimage-sources.txt`
   (`scripts/release/appimage-sources.sh`, section 8).

   Then the checks: on macOS, that every binary is the architecture its name says, that
   no `SumatraPDF.exe` slipped in, and that the Intel build starts under
   Rosetta; on Linux, with both packages unpacked (`dpkg-deb -x`,
   `--appimage-extract`), that both binaries are the architecture the label
   says (`readelf -h`), that the `.deb` depends on `cups-client`, that the
   licence files are in `usr/lib/Pluryprint/`, that no Windows program slipped
   in, that the application entries pass `desktop-file-validate` and carry a
   `MimeType`, that the Dolphin and Nemo files are installed, and that
   `pluryprint --version` runs from both (no display needed: `--version` is
   answered before GTK starts). The package sizes go to the job summary; no
   budget applies to Linux (the AppImage carries WebKitGTK, about 85 MiB).
3. **sign-windows-binaries** (Authenticode pass 1, ADR-0018): merges the two
   `windows-binaries-*` artifacts into one, `windows-binaries-to-sign`, and
   submits it to SignPath with the artifact configuration
   `windows-binaries` and the tag's version as the `version` parameter. The
   job then **waits for an approver** to approve the request in SignPath (up
   to the action's timeout). It checks each of the eight files it gets back
   (`Get-AuthenticodeSignature`: Valid, signer SignPath Foundation,
   timestamped) and uploads them as `windows-binaries-signed`.
4. **bundle-windows**, x64 and ARM64: fetches SumatraPDF for its architecture
   (`scripts/fetch-sumatrapdf.ps1`, pinned 3.6.1 with its licence and
   `SOURCE-OFFER.txt`, shipped with its author's signature), puts the signed
   executables in `src-tauri/target/<triple>/release/` and the signed DLLs in
   `src-tauri/resources/shellext/<arch>/`, and runs
   `tauri bundle --bundles nsis --no-binary-patching`, which packs them
   without touching their signatures (no `signCommand` is configured). The
   NSIS hooks refuse a CI build that lacks either DLL. Then the checks: the
   installer against NFR-006's 20 MB (an error), that it carries SumatraPDF,
   its licence, the offer, both DLLs, the CLI and the bridge, and, when
   signing is enabled, that the binaries inside the unpacked installer
   (7-Zip) are still validly signed by the SignPath Foundation and
   `SumatraPDF.exe` by its author. It stages the installer and uploads it as
   `windows-installer-<label>`.
5. **sign-windows-installers** (Authenticode pass 2): submits both setup
   files with the artifact configuration `windows-installers`, waits for the
   **second approval**, checks both signatures and uploads each installer as
   `unsigned-windows_x64` / `unsigned-windows_arm64`, the names `sign` and
   `publish` read ("unsigned" there means no updater signature yet).

   Steps 3 and 5 sign only on a tag push with the repository variable
   `SIGNPATH_ORGANIZATION_ID` set. Otherwise (`workflow_dispatch`, or before
   section 2.1 is done) they re-upload what they received, unchanged, and the
   run shows a warning that the Windows binaries are not Authenticode-signed.
6. **sign**, only when all builds and the Windows signing passed: downloads the six
   `unsigned-*` artifacts and runs `tauri signer sign --app-version <version>`
   (the CLI version the lockfile pins) on the eight update artifacts (two
   `.app.tar.gz`, two `.exe`, two `.AppImage`, two `.deb`), with the
   key and its password in the environment of that step only. The version
   goes into each signature's trusted comment; the app's updater
   (`requireSignedVersion`) refuses a signature without it. It fails unless it signed exactly
   eight, and uploads the `.sig` files as `update-signatures`.
7. **publish**, only when signing passed:
   - creates the draft (`gh release create --draft --verify-tag`, a
     prerelease when the tag has a suffix) with the notes from
     `.github/release-notes.md`, the version filled in. A re-run reuses the
     draft; a tag whose release is already published is refused;
   - uploads the installers, the update artifacts and their `.sig` files;
   - writes `latest.json` (`release_tools.py make-manifest`): for each of
     `darwin-aarch64`, `darwin-x86_64`, `windows-x86_64`, `windows-aarch64`,
     `linux-x86_64`, `linux-x86_64-deb`, `linux-aarch64` and
     `linux-aarch64-deb`, the `.sig` contents and the API asset URL
     (`https://api.github.com/repos/<repo>/releases/assets/<id>`) of the file
     just uploaded. A platform without its file, its signature or its upload
     fails the job, and so does a signature not bound to the tag's version
     (`check-manifest --signed-version`). The release body becomes `notes`
     (the update dialog shows it);
   - verifies each platform's signature with `minisign` against the public
     key in `tauri.conf.json`, and that a one-byte change fails. This also
     catches a throwaway signature that slipped through;
   - attaches the Corresponding Source: `pluryprint-X.Y.Z-source.tar.gz`
     (`git archive` of the tag) and `SumatraPDF-3.6.1-source.tar.gz` (the
     commit the fetch script pins);
   - writes `SHA256SUMS` over every file and uploads it with `latest.json`.

`workflow_dispatch` (Actions → release → Run workflow) runs only the builds,
with the Windows signing jobs in passthrough, and leaves their `unsigned-*`
artifacts (kept 7 days). It needs no secret: the builds never have one, and
the SignPath token is read only on a tag push.

The `latest.json` keys, the label of the build that serves each and the
extension of its update artifact are one table, `PLATFORMS` in
`scripts/release/release_tools.py`. A Linux label serves two keys (section 6).
`src-tauri/tests/release_pipeline.rs` checks that the matrix uses them, that
no two builds can produce the same file name, and the permission, pinning and
secret rules above: among them, that `SIGNPATH_API_TOKEN` reaches only the
SignPath step of the two signing jobs, that no signing or bundling job builds
Rust, that no `tauri*.conf.json` configures a `signCommand` or
`certificateThumbprint`, and that the artifact configurations in
`.signpath/artifact-configurations/` pin product name and version and never
name SumatraPDF.

Checked on a Mac on 2026-10-10, with stand-in keys: the throwaway-key build of
the Apple silicon app, `stage-bundle`, `tauri signer sign`, `make-manifest`,
`extract-signatures` and `minisign -V` against the stand-in public key, in
that order. The bundle kept its ad hoc signature. The workflow itself has not
run.

## 6. Verify the draft before you publish

1. **The files are there, under these names** (version `X.Y.Z`):

   | Build | Files |
   |---|---|
   | macOS (Apple silicon) | `Pluryprint_X.Y.Z_apple_silicon.dmg`, `.app.tar.gz`, `.app.tar.gz.sig` |
   | macOS (Intel) | `Pluryprint_X.Y.Z_apple_intel.dmg`, `.app.tar.gz`, `.app.tar.gz.sig` |
   | Windows (x64) | `Pluryprint_X.Y.Z_windows_x64.exe`, `.exe.sig` |
   | Windows (ARM64) | `Pluryprint_X.Y.Z_windows_arm64.exe`, `.exe.sig` |
   | Linux (x64) | `Pluryprint_X.Y.Z_linux_x64.AppImage`, `.AppImage.sig`, `.deb`, `.deb.sig`, `Pluryprint_X.Y.Z_linux_x64_appimage-sources.txt` |
   | Linux (ARM64) | `Pluryprint_X.Y.Z_linux_arm64.AppImage`, `.AppImage.sig`, `.deb`, `.deb.sig`, `Pluryprint_X.Y.Z_linux_arm64_appimage-sources.txt` |
   | publish | `latest.json`, `SHA256SUMS`, `pluryprint-X.Y.Z-source.tar.gz`, `SumatraPDF-3.6.1-source.tar.gz` |

   A name missing is a build that failed. A name in tauri's own form
   (`_aarch64.dmg`, `_x64-setup.exe`, `_amd64.deb`) means staging was skipped.

2. **`latest.json`** has `version` X.Y.Z and these keys, each with a `url` on
   `api.github.com` and a `signature`:

   | Key | File |
   |---|---|
   | `darwin-aarch64` | `Pluryprint_X.Y.Z_apple_silicon.app.tar.gz` |
   | `darwin-x86_64` | `Pluryprint_X.Y.Z_apple_intel.app.tar.gz` |
   | `windows-x86_64` | `Pluryprint_X.Y.Z_windows_x64.exe` |
   | `windows-aarch64` | `Pluryprint_X.Y.Z_windows_arm64.exe` |
   | `linux-x86_64` | `Pluryprint_X.Y.Z_linux_x64.AppImage` |
   | `linux-x86_64-deb` | `Pluryprint_X.Y.Z_linux_x64.deb` |
   | `linux-aarch64` | `Pluryprint_X.Y.Z_linux_arm64.AppImage` |
   | `linux-aarch64-deb` | `Pluryprint_X.Y.Z_linux_arm64.deb` |

   The updater looks up `{os}-{arch}-{installer}` first and then
   `{os}-{arch}`, with the installer type tauri patched into each binary when
   it bundled it. The plain keys serve the macOS, Windows and AppImage builds.
   A `.deb` install looks up the `-deb` key: without it, it would fall back to
   the AppImage URL and refuse it (`InvalidUpdaterFormat`), so `publish` and
   the beta pointer require both. The `.deb` update runs `pkexec dpkg -i`,
   which asks for the administrator password; the AppImage replaces its own
   file. No Linux build older than 0.0.5 exists, so the first Linux update
   path to exercise is 0.0.5 → the next release.

   The updater resolves its target at build time, so an x64 build running
   emulated on Windows on ARM keeps updating to x64: the download page must
   send ARM users to the ARM64 installer.

3. **Checksums**:

   ```bash
   gh release download vX.Y.Z --repo MAECLY/pluryprint --dir /tmp/rel --clobber
   (cd /tmp/rel && shasum -a 256 -c SHA256SUMS)
   ```

4. **Windows signatures** (once signing is enabled, ADR-0018). The run must
   show no "not Authenticode-signed" warning, and both installers must be
   signed by the SignPath Foundation, timestamped:

   ```powershell
   gh release download vX.Y.Z --repo MAECLY/pluryprint --pattern '*windows*.exe' --dir rel
   Get-AuthenticodeSignature .\rel\*.exe | Format-List Path, Status, SignerCertificate, TimeStamperCertificate
   ```

   `Status` must be `Valid` and the signer's subject must name SignPath
   Foundation. After installing, the same check on
   `%LOCALAPPDATA%\Pluryprint\pluryprint.exe`, `pluryprint-cli.exe`,
   `pluryprint-bridge.exe` and `shell_ext_win.dll` must pass too;
   `resources\sumatrapdf\SumatraPDF.exe` is signed by its author, and
   `uninstall.exe` is unsigned (both expected). While signing is not enabled,
   the installers are unsigned and the run says so.

5. **Install it yourself** on at least one platform, following the notices in
   section 7, and print a page to a paused or held queue.

6. **Edit the notes** if you want to say what changed (the body starts with
   the install notices). If you edit them after `publish` ran, the update
   dialog still shows the old text: re-run the `publish` job, which reuses
   the draft.

Then publish, in the web UI or:

```bash
gh release edit vX.Y.Z --repo MAECLY/pluryprint --draft=false
```

Publishing runs `release-channels.yml`, which points the beta channel at the
release (section 3) after checking that its `latest.json` has all eight keys, and `landing.yml`, which calls the Vercel Deploy Hook
that redeploys https://pluryprint.maecly.com from
`MAECLY/pluryprint-landing` (a private repository)
with the new version, date, download links, file sizes, `SHA256SUMS` and
release-notes links in both languages, `llms.txt` and `agents.txt`.
**Nothing on the landing is edited by hand for a release**: Vercel's build
fills it in from the latest published release
([ci-cd.md](./ci-cd.md#the-landing-follows-the-release)). If the **Landing**
run fails, the hook was not called: check the `LANDING_DEPLOY_HOOK` secret.
If the Vercel deployment fails (for instance because the release lacks one
of the installers it links or `SHA256SUMS`), its build log in the Vercel project
says why, and the landing keeps serving the previous deployment; fix the
release and use **Run workflow** on Landing. A pre-release (beta) leaves the
landing on the stable release.

## 7. The install notices

`.github/release-notes.md` is the body of every release (`publish` fills in
the version). It writes these into every release, in English and
Spanish, with a table of which file is for which computer. They are repeated
here so the wording stays the same wherever it is quoted (the landing page,
support answers).

> **macOS will say the app is damaged. It is not.**
> The app carries no Apple Developer ID signature, so macOS quarantines it and
> Gatekeeper reports the most misleading message it has. After dragging
> Pluryprint to Applications, clear the quarantine flag once, in Terminal:
>
> ```
> xattr -dr com.apple.quarantine /Applications/Pluryprint.app
> ```
>
> Do it only with a copy you downloaded from this release page: that flag is
> the check that protects you from a tampered download.

> **SmartScreen will interrupt the installer.**
> The installer is not signed with a Microsoft code-signing certificate, so
> Windows shows the blue "Windows protected your PC" screen. Choose **More
> info**, then **Run anyway**. It installs for your user only and asks for no
> administrator rights.

That notice stays as long as releases may be unsigned: it is true of every
release before ADR-0018's signing is enabled. Once a signed release has been
verified (section 6, step 4), `.github/release-notes.md` is rewritten to say
the installer is signed by the SignPath Foundation, which is the publisher
Windows shows, and that SmartScreen may still warn while a new release builds
reputation; `src-tauri/tests/release_pipeline.rs`
(`d2_release_notes_explain_gatekeeper_and_smartscreen_in_en_and_es`) changes
with it.

> **Installing on Linux.**
> Use the `.deb` on Debian, Ubuntu and their derivatives:
> `sudo apt install ./Pluryprint_X.Y.Z_linux_x64.deb` (keep the `./`). On any
> other distribution, use the AppImage: `chmod +x` it and run it. It needs
> FUSE's `fusermount3` (package `fuse3`, already there on most desktops), not
> `libfuse2`. Check either against
> `SHA256SUMS` first: `sha256sum -c SHA256SUMS --ignore-missing`.

The older advice, right-click the app and choose **Open**, is wrong on current
macOS: a quarantined bundle without a Developer ID signature is reported as
damaged, and right-click → Open does not get past it.

The macOS bundles are signed ad hoc (`signingIdentity: "-"`), which Apple
silicon requires to run them at all. Ad hoc signatures cannot be notarized,
and each update changes the code identity, so macOS may ask again for
permissions it granted the previous version.

## 8. Licences and Corresponding Source

- **Third-party notices.** `THIRD-PARTY-NOTICES.md` ships in every bundle and
  reproduces every copyright and licence notice of the crates (for all six
  targets, the GTK and WebKitGTK bindings included), frontend packages,
  SumatraPDF, the WebView2 loader and the NSIS installer stub, and says what
  the Linux AppImage bundles. The crate and package part is generated:

  ```bash
  cargo install cargo-about --locked --features cli --version 0.9.2   # once
  scripts/licenses/generate-notices.sh          # after any dependency change
  scripts/licenses/generate-notices.sh --check  # what release.yml's guard runs
  ```

- **Source.** Pluryprint is AGPL-3.0 and SumatraPDF is GPL-3.0: whoever
  conveys the binaries must make the Corresponding Source available. Every
  release attaches both source archives, and the Windows installers carry
  `resources/sumatrapdf/SOURCE-OFFER.txt`, the written offer that names the
  SumatraPDF commit and points to the release's archive. Once the repository
  is public, the tag itself is the Pluryprint source too.

- **AppImage libraries (LGPL).** The AppImages carry WebKitGTK, GTK, GLib,
  libsoup and the rest of their tree, copied unmodified from the Ubuntu 22.04
  runner; most are LGPL-2.1-or-later. Each Linux build records the packages
  they came from, with the exact Ubuntu source package and version
  (`scripts/release/appimage-sources.sh` on the extracted AppImage), and the
  release attaches the list as
  `Pluryprint_X.Y.Z_linux_<arch>_appimage-sources.txt`, which also names the
  type2-runtime commit the AppImage starts with (the runtime links libfuse,
  LGPL-2.1, statically). The notices point there, to Ubuntu's source archive
  and the runtime's repository, and carry a written offer of the source of
  every GPL- or LGPL-licensed component for three years. Ubuntu's archive
  drops a version once a security update supersedes it, so the written offer
  is what keeps that promise afterwards: keep a copy of each release's
  source packages (`apt-get source` on a matching 22.04 machine, while the
  version is current). The `.deb` carries none of these libraries: it depends on
  the distribution's packages.

- **SumatraPDF pin.** 3.6.1, x64 and ARM64. The archive hashes in
  `scripts/fetch-sumatrapdf.{ps1,sh}` were computed on macOS and on the
  Windows 11 ARM VM on 2026-10-10 and match the hashes the Scoop `extras`
  bucket publishes for the same archives. To move to a new version, update
  the version, both archive hashes, the source commit of the `<version>rel`
  tag and the licence hashes in both scripts together
  (`src-tauri/tests/fetch_scripts.rs` compares them), then regenerate the
  notices.

## 9. Installer size (NFR-006)

NFR-006 caps the Windows installer at 20 MB (15 MB until 2026-10-10; the first full release build measured x64 17.08 MiB and ARM64 15.49 MiB, about 8 MiB of each being SumatraPDF, so the budget was raised rather than dropping a feature). Measured:

| Installer | Size | How |
|---|---|---|
| `Pluryprint_0.0.1_arm64-setup.exe` | 15.49 MiB | release workflow dry run, 2026-10-10 |
| `Pluryprint_0.0.1_x64-setup.exe` | 17.08 MiB | release workflow dry run, 2026-10-10 |

About 8 MiB of it is SumatraPDF (18 MB uncompressed for ARM64). `release.yml`
fails a Windows build over the budget; `ci.yml` builds no installer.

## 10. Troubleshooting

**The tag build stops at "Signing key must be configured".**
`TAURI_SIGNING_PRIVATE_KEY` is not set. Set it (section 2), delete the remote
tag (`git push origin :refs/tags/vX.Y.Z`) and push it again.

**The tag build stops at "Tag must match the app version".** Run
`scripts/bump-version.sh` with the tag's version, commit, and re-tag.

**`publish` says "latest.json has no windows-aarch64 entry".** That build did
not stage its update artifact, or the file was not uploaded. Re-run the
failed jobs; `publish` reuses the draft.

**`sign` says "signed 7 update artifacts, expected 8".** One build uploaded no
`.app.tar.gz`, `.exe`, `.AppImage` or `.deb`. Look at that build's "Stage the
release files" step.

**A Linux job fails while bundling the AppImage.** The bundler downloads
linuxdeploy, its GTK plug-in and the AppImage runtime from GitHub at build
time, unpinned (the one download in the build that is not pinned); a failed or
changed download shows there. Re-run the job. A failure in
`linuxdeploy-plugin-gtk` about a missing library means the apt step lacks a
package.

**The Linux checks fail at `desktop-file-validate`.** The desktop template
(`src-tauri/linux/pluryprint.desktop.hbs`) produced an invalid entry; the
message names the key.

**`publish` fails at "Verify the update signatures".** A signature does not
verify against the key in `tauri.conf.json`: the secret is not the partner of
that public key (section 1), or a throwaway signature reached the draft. Do
not publish; fix the secret and re-run from `sign`.

**`sign-windows-binaries` or `sign-windows-installers` times out.** Nobody
approved the signing request in SignPath before the action's timeout. Approve
the next request promptly and re-run the failed job: it uploads the files
again and submits a new request. A request that an approver **denied** fails
the job the same way.

**SignPath refuses the request (artifact configuration mismatch).** A file is
missing from the artifact, or its version resource does not say
`ProductName` `Pluryprint` and `ProductVersion` equal to the tag's version.
For `shell_ext_win.dll`, check `shell-ext-win/res/shellext.rc`
(`scripts/bump-version.sh` writes it). If the XML in
`.signpath/artifact-configurations/` changed, paste it into SignPath again.

**A signature check fails after signing ("not Valid", "not SignPath
Foundation" or no timestamp).** Do not publish. If it fails in
`bundle-windows` on the files inside the installer, something rewrote a
signed binary: `--no-binary-patching` is missing or a `signCommand` was
configured.

**The run warns "Windows binaries are not Authenticode-signed" on a tag
build.** `SIGNPATH_ORGANIZATION_ID` is not set (section 2.1). The release is
valid but unsigned, as before ADR-0018.

**A Windows job fails at "Installer size budget".** The installer passed
20 MB. Look at what grew (`cargo bloat`, the SumatraPDF version) before raising
the budget, which is a requirement change (NFR-006).

**Clients never see the update.** In order of likelihood: the repository is
still private; the release is still a draft; it is a prerelease and the
client is on stable; the version was not bumped; a platform key is missing
from `latest.json`.

**A client downloads but refuses to install.** The signature did not verify:
the build was signed with a key that is not the partner of the `pubkey` in
`tauri.conf.json`. Section 1's check exists to prevent this.

**The macOS release build fails locally with "mis-aligned LINKEDIT string pool"
for a proc-macro dylib.** Seen on a macOS 27 host when cross-building
`--target x86_64-apple-darwin`: the release profile strips the host
proc-macro dylibs. Build with `CARGO_PROFILE_RELEASE_BUILD_OVERRIDE_STRIP=false`.
