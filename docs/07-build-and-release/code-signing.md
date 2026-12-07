# Code Signing

> **TL;DR.** Updates are signed with Pluryprint's own **minisign** key on every platform. **Windows** binaries and installers are Authenticode-signed with the **SignPath Foundation**'s certificate through SignPath.io ([ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md)), in two dedicated jobs of `release.yml`, each release approved by hand in SignPath. Until the Foundation accepts the project and the repository settings exist, those jobs pass the files through unsigned and warn. `SumatraPDF.exe` keeps its author's signature and the NSIS uninstaller stays unsigned. **macOS** is signed ad hoc and not notarized; **Linux** carries no signature ([ADR-0011](../adr/0011-release-channel.md)).

## Status

| What | How it is done |
|---|---|
| Windows binaries and installers | **Authenticode-signed by the SignPath Foundation, once enabled** ([ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md)). Enabled means: a tag build and the repository variable `SIGNPATH_ORGANIZATION_ID` set. Until then (the application to the Foundation is pending) `release.yml` publishes them unsigned, exactly as before, with a `::warning::` in the run; SmartScreen shows "Windows protected your PC" and the release notes say to choose **More info → Run anyway**. The installer is per user and asks for no administrator rights. |
| macOS bundles | **Signed ad hoc** (`bundle.macOS.signingIdentity: "-"` in `tauri.conf.json`), which Apple silicon needs to run the app at all. Not notarized: ad hoc signatures cannot be. The release notes give the `xattr -dr com.apple.quarantine` step that Gatekeeper requires. |
| Linux packages | **No signature of any kind** beyond the two rows below ([ADR-0015](../adr/0015-linux-support.md)): the AppImage carries no embedded signature and the `.deb` no `debsig` or GPG signature. Linux has no Gatekeeper or SmartScreen equivalent, so nothing warns; a GPG signature would only matter with an apt repository, which the project does not run. |
| Updates | Every updater artifact is signed with Pluryprint's own **minisign** key (`TAURI_SIGNING_PRIVATE_KEY`, a GitHub secret); the app verifies it against the public key compiled in (`plugins.updater.pubkey`) and refuses anything else. `release.yml` verifies every signature, and that a tampered copy fails, before the draft is finished. On Windows the minisign signature is made over the Authenticode-signed installer. |
| Integrity of downloads | `SHA256SUMS` is attached to every release, computed after all signing. |

The one-time setup and the per-release approvals are in the runbook, [releasing.md](./releasing.md) §2.1 and §5. The public policy the Foundation requires is [`CODE_SIGNING_POLICY.md`](../../CODE_SIGNING_POLICY.md). The macOS section below is still a plan for the day an Apple Developer ID is bought; treat its statements as a plan, not a description.

This document covers code signing on Windows and macOS (Linux has no certificate scheme to plan for). It complements [installer-windows.md](./installer-windows.md), [installer-macos.md](./installer-macos.md) and [installer-linux.md](./installer-linux.md).

## Why we sign

| Without signing | With signing |
|---|---|
| Windows SmartScreen warns on every new download until the file builds reputation. | Reputation builds per publisher certificate as well as per file; warnings get rarer. With an OV-level certificate (what the Foundation provides) a brand-new release can still warn for a while. |
| Antivirus hardened or reputation modes hold unknown unsigned programs, at every launch. On 2026-12-07 AVG's hardened mode held every `pluryprint.exe` the Explorer command started ([ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md)). | A valid signature from a known publisher is one of the strongest signals those modes use. |
| Smart App Control blocks unsigned programs it has no cloud verdict for, with no way to continue. | Programs signed with a trusted certificate are allowed. |
| macOS Gatekeeper refuses to launch downloaded binaries from an unidentified developer. | Signed + notarized: the standard "downloaded from the internet" prompt only. |

## Windows code signing (SignPath Foundation)

### Who signs, and what the user sees

The [SignPath Foundation](https://signpath.org) signs open-source projects for free with its own certificate, on [SignPath.io](https://signpath.io). The certificate is issued to the Foundation, so **the publisher Windows shows is "SignPath Foundation"**, not MAECLY. The private key never leaves SignPath's HSM; the project holds only an API token that can *ask* for a signature, and SignPath accepts a request only when GitHub proves it came from this repository's workflow on a GitHub-hosted runner, and only after a person approves it.

The Foundation's conditions (<https://signpath.org/terms>) that shape this project:

- OSI licence, no proprietary component, built from the public source in a verifiable way (GitHub Actions).
- **Sign only our own binaries.** Third-party programs are shipped as their authors publish them.
- Every signed file carries product metadata: product name equal to the project's name (`Pluryprint`) and the same product version in all files of a build.
- Every release is approved by hand. MFA on GitHub and SignPath for every team member.
- A code signing policy is published on the project's home page and download pages: [`CODE_SIGNING_POLICY.md`](../../CODE_SIGNING_POLICY.md), and the landing's "Code signing policy" page.

### What is signed and what is not

Per release (version `X.Y.Z`):

| File | Signed by | Where it is in the installed app |
|---|---|---|
| `pluryprint.exe` (x64, ARM64) | SignPath Foundation, pass 1 | `%LOCALAPPDATA%\Pluryprint\pluryprint.exe` |
| `pluryprint-cli.exe` (x64, ARM64) | SignPath Foundation, pass 1 | `%LOCALAPPDATA%\Pluryprint\pluryprint-cli.exe` |
| `pluryprint-bridge.exe` (x64, ARM64) | SignPath Foundation, pass 1 | `%LOCALAPPDATA%\Pluryprint\pluryprint-bridge.exe` (Chrome/Edge Native Messaging host, [ADR-0016](../adr/0016-pluryfact-browser-bridge.md)) |
| `shell_ext_win.dll` (x64 build and ARM64 build, once each) | SignPath Foundation, pass 1 | `resources\shellext\{x64,arm64}\` and the active copy `%LOCALAPPDATA%\Pluryprint\shell_ext_win.dll` |
| `Pluryprint_X.Y.Z_windows_x64.exe`, `..._windows_arm64.exe` (NSIS setup) | SignPath Foundation, pass 2 | the release asset, also what the updater runs |
| `resources\sumatrapdf\SumatraPDF.exe` | **its author** (Krzysztof Kowalczyk), unmodified upstream 3.6.1 | not signed by us: the Foundation's terms forbid signing third-party binaries, and it already has its author's signature |
| `uninstall.exe`, NSIS plug-in DLLs | **unsigned** | `makensis` generates the uninstaller while it compiles the setup; Tauri signs it only through `signCommand`, which SignPath does not offer |

Signing the installer does not sign the files inside it: Authenticode covers the setup.exe as one file. That is why the inner binaries are signed first, in their own pass, and the installer is built from the signed copies.

### The pipeline

`.github/workflows/release.yml`, Windows path; macOS and Linux are unchanged:

| Job | Runner | Token / secrets | What it does |
|---|---|---|---|
| `build` (Windows x64, ARM64) | `windows-latest` | `contents: read`, **no secrets** | `tauri build --no-bundle`, the Explorer DLLs for both architectures, the export and version checks; uploads `windows-binaries-<label>` (`<label>/pluryprint.exe`, `pluryprint-cli.exe`, `pluryprint-bridge.exe`; the x64 job also `shellext/x64/shell_ext_win.dll` and `shellext/arm64/shell_ext_win.dll`) |
| `sign-windows-binaries` | `windows-latest` | `contents: read`, `actions: read`; `SIGNPATH_API_TOKEN` in the SignPath step only | merges the binaries into one artifact `windows-binaries-to-sign`, submits it with artifact configuration `windows-binaries`, waits for approval, verifies the 8 signed files, uploads `windows-binaries-signed` |
| `bundle-windows` (x64, ARM64) | `windows-latest` | `contents: read`, **no secrets** | fetches SumatraPDF (pinned), puts the signed binaries in `src-tauri/target/<triple>/release/` and the DLLs in `src-tauri/resources/shellext/`, runs `tauri bundle --bundles nsis --no-binary-patching`, the size budget (NFR-006) and contents checks, stages and uploads `windows-installer-<label>` |
| `sign-windows-installers` | `windows-latest` | as `sign-windows-binaries` | submits both setup files with artifact configuration `windows-installers`, verifies them, uploads `unsigned-windows_x64` / `unsigned-windows_arm64` |
| `sign` | ubuntu | the minisign key, one step | unchanged: `tauri signer sign` over the eight update artifacts |
| `publish` | ubuntu | `contents: write` | unchanged: draft, `latest.json`, `SHA256SUMS` |

The artifact names `unsigned-windows_*` are kept because `sign` and `publish` consume them: there "unsigned" means "no updater signature yet". The installers in them are Authenticode-signed when signing is enabled.

Two details that keep the signatures intact:

- **`--no-binary-patching`.** By default `tauri bundle` rewrites a marker inside the executable (the bundle type the updater reads), which breaks an existing signature. With patching off the signed bytes are packed as they are. Windows ships only NSIS, so the marker is not needed.
- **No `signCommand` or `certificateThumbprint`** in any `tauri*.conf.json`. With either set, Tauri would re-sign the main executable during bundling.

`bundle-windows` proves both: when signing is enabled it unpacks each setup with 7-Zip and checks that `pluryprint.exe`, `pluryprint-cli.exe`, `pluryprint-bridge.exe` and both `shell_ext_win.dll` are still Valid and signed by the SignPath Foundation, and that `SumatraPDF.exe` is still Valid with its author's signature.

### Enabled or passthrough

Signing runs only when both hold:

- the run is a tag push (`github.event_name == 'push'`), and
- the repository variable `SIGNPATH_ORGANIZATION_ID` is set.

Otherwise the two signing jobs skip the SignPath action, re-upload what they received under the same artifact names, and emit a `::warning::` that the Windows binaries are not Authenticode-signed. The release then carries the same files as before ADR-0018, without Authenticode signatures, with one difference: the Windows executables are packed unpatched (`--no-binary-patching`), so they lack Tauri's bundle-type marker and `app_info.bundle_type` is `None` on Windows instead of `"nsis"` (the updater falls back to its `windows-<arch>` key and is unaffected). `workflow_dispatch` builds always run in passthrough and never see the token.

### Configuration

| Name | Kind | Value |
|---|---|---|
| `SIGNPATH_API_TOKEN` | repository secret | API token of a SignPath user with the Submitter role on the project. Read only by the SignPath action step of the two signing jobs. |
| `SIGNPATH_ORGANIZATION_ID` | repository variable | the SignPath organization ID. Empty or unset: signing disabled. |
| `SIGNPATH_PROJECT_SLUG` | repository variable | default `pluryprint` |
| `SIGNPATH_SIGNING_POLICY_SLUG` | repository variable | default `release-signing` |

The SignPath **artifact configurations** `windows-binaries` and `windows-installers` are written in SignPath's XML and kept in the repository, `.signpath/artifact-configurations/windows-binaries.xml` and `windows-installers.xml`; whoever changes one pastes it into SignPath too. Both declare a required `version` parameter, which the workflow fills from the tag, and every `<pe-file>` requires `product-name="Pluryprint"` and `product-version="${version}"`. `windows-binaries.xml` lists every file by its explicit path; `windows-installers.xml` matches each installer with one `*` that stands only for the version (`Pluryprint_*_windows_x64.exe`), and SignPath's default `min-matches`/`max-matches` of 1 still require each pattern to match exactly one file. A file whose version resource says otherwise is refused, so a stale or foreign binary cannot be signed by mistake. Nothing outside the listed paths and patterns is signed, and `SumatraPDF.exe` is never named.

The metadata requirement is why the Explorer DLL's `VERSIONINFO` (`shell-ext-win/res/shellext.rc`) carries the string `ProductVersion` `X.Y.Z`, the same as the executables, while its `FileVersion` stays `X.Y.Z.0`; `scripts/bump-version.sh` writes both.

### Verification

Each signing job checks every file it gets back from SignPath, and fails if any check fails:

```powershell
$sig = Get-AuthenticodeSignature $file
$sig.Status -eq 'Valid'                                   # chain and hash valid
$sig.SignerCertificate.Subject -match 'SignPath Foundation'
$null -ne $sig.TimeStamperCertificate                     # RFC 3161 timestamp present
```

The timestamp keeps the signature valid after the certificate expires. To check a downloaded release by hand, on Windows:

```powershell
Get-AuthenticodeSignature .\Pluryprint_X.Y.Z_windows_x64.exe | Format-List Status, SignerCertificate, TimeStamperCertificate
signtool verify /pa /v .\Pluryprint_X.Y.Z_windows_x64.exe   # Windows SDK
```

### SmartScreen reputation

Signing does not switch SmartScreen off. Since 2024 SmartScreen builds reputation for OV and EV certificates alike; a new file signed with a certificate that has reputation is warned about less, and the warnings fade as downloads accumulate. Releasing every version with the same identity is what lets that reputation build. Whether the Foundation certificate's reputation is shared across the projects it signs is not documented. If a signed release still warns persistently, it can be submitted for review at the [Microsoft Defender file submission portal](https://www.microsoft.com/wdsi/filesubmission).

### Not chosen

Azure Artifact Signing (not offered to individuals in the owner's country), OV/EV certificates in a CA's cloud HSM (yearly cost, legal-entity vetting), a self-signed certificate (trusted by nobody), and Tauri's per-file `signCommand` against SignPath (per-hash signing is not part of the Foundation's offer, and each call would need its own approval). The reasons are in [ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md).

## macOS code signing (plan, not in use)

macOS releases are signed ad hoc and not notarized ([ADR-0011](../adr/0011-release-channel.md)). This section is the design for when an Apple Developer ID exists.

### Apple Developer ID Application cert

| Cert type | Cost / year | Required for | Use case |
|---|---|---|---|
| **Developer ID Application** | $99 (Apple Developer Program membership covers all certs) | Distributing outside Mac App Store | All our macOS builds |
| **Developer ID Installer** | Same membership | Signing `.pkg` installers | Our `.pkg` files |
| **Apple Distribution** | Same membership | Mac App Store distribution | Not used (we don't ship to MAS) |

Apple Developer Program membership is a flat $99/year and grants all needed cert types.

### Cert acquisition

1. Enroll in Apple Developer Program (one-time application, ~24h approval).
2. In Apple Developer portal, create a new certificate of type "Developer ID Application" and "Developer ID Installer".
3. Download the cert files; install into the macOS Keychain on the signing machine.
4. Export the certs (with private keys) as `.p12` files for CI usage.

Cert files in CI:

- `developer-id-application.p12` — for `codesign` of `.app` bundles.
- `developer-id-installer.p12` — for `pkgbuild` / `productbuild` of `.pkg`.

Both `.p12` files are stored as GitHub Secrets (`APPLE_DEVELOPER_ID_APPLICATION_P12_BASE64`, `APPLE_DEVELOPER_ID_INSTALLER_P12_BASE64`) and decoded into a temporary keychain at the start of the CI run.

### Importing certs in CI (macOS runner)

```bash
#!/usr/bin/env bash
set -euo pipefail

# Decode .p12 files from base64-encoded secrets
echo "$APPLE_DEVELOPER_ID_APPLICATION_P12_BASE64" | base64 --decode > /tmp/app.p12
echo "$APPLE_DEVELOPER_ID_INSTALLER_P12_BASE64" | base64 --decode > /tmp/inst.p12

# Create a temporary keychain
KEYCHAIN_PATH="$RUNNER_TEMP/build.keychain"
KEYCHAIN_PASSWORD=$(openssl rand -base64 32)
security create-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"
security set-keychain-settings -lut 21600 "$KEYCHAIN_PATH"
security unlock-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"
security list-keychains -d user -s "$KEYCHAIN_PATH" $(security list-keychains -d user | tr -d '"')

# Import certs
security import /tmp/app.p12 -k "$KEYCHAIN_PATH" -P "$APPLE_P12_PASSWORD" -T /usr/bin/codesign
security import /tmp/inst.p12 -k "$KEYCHAIN_PATH" -P "$APPLE_P12_PASSWORD" -T /usr/bin/productsign -T /usr/bin/pkgbuild
security set-key-partition-list -S apple-tool:,apple: -s -k "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"

# Cleanup .p12 files
rm /tmp/app.p12 /tmp/inst.p12
```

The keychain is destroyed at the end of the CI run. Certs never persist on the runner.

### `codesign` command

Standard signing of an `.app`:

```bash
codesign --force --options runtime --timestamp \
  --entitlements installers/macos/resources/entitlements.plist \
  --sign "Developer ID Application: Pluryprint Project (TEAMID)" \
  Pluryprint.app
```

| Flag | Purpose |
|---|---|
| `--force` | Replace existing signature if any. |
| `--options runtime` | Enable Hardened Runtime — required for notarization. |
| `--timestamp` | Use Apple's timestamp authority. Same rationale as Windows: timestamp keeps signature valid after cert expiry. |
| `--entitlements <plist>` | Apply entitlements (capabilities the binary requests). |
| `--sign <identity>` | Cert subject. Quote because of spaces. |

**Sign inside-out:** sign all embedded frameworks and `.appex` bundles before signing the outer `.app`. `codesign --deep` exists but is deprecated and unreliable for complex bundles.

### Notarization with `notarytool`

Apple's notarization service scans the binary for malware and known security issues. As of macOS 10.15+, it is **mandatory** for Gatekeeper to allow apps from outside the Mac App Store.

```bash
xcrun notarytool submit Pluryprint-1.1.0.pkg \
  --apple-id "$APPLE_ID" \
  --team-id "$APPLE_TEAM_ID" \
  --password "$APPLE_APP_PASSWORD" \
  --wait
```

| Flag | Purpose |
|---|---|
| `--apple-id` | Your Apple Developer account email. |
| `--team-id` | The 10-character team ID from your Developer profile. |
| `--password` | An **App-Specific Password** (not your real Apple ID password) generated at appleid.apple.com. |
| `--wait` | Block until Apple finishes (5–30 min typically; up to several hours in queue spikes). |

After notarization succeeds, **staple** the ticket to the artifact:

```bash
xcrun stapler staple Pluryprint-1.1.0.pkg
xcrun stapler validate Pluryprint-1.1.0.pkg
```

Stapling embeds the notarization ticket in the artifact so Gatekeeper can verify offline. Without stapling, Gatekeeper has to phone home on first launch, which fails on offline machines.

Both `.pkg` and `.dmg` must be notarized and stapled separately. The `.app` inside does not need its own notarization if the wrapping installer is notarized.

### Verification

```bash
# Verify signature
codesign --verify --deep --strict --verbose=2 Pluryprint.app

# Verify Gatekeeper acceptance
spctl --assess --type execute --verbose Pluryprint.app
spctl --assess --type install --verbose Pluryprint-1.1.0.pkg

# Verify notarization stapled
stapler validate Pluryprint-1.1.0.pkg
```

All four commands must succeed before shipping.

## Keys and secrets

| What | Where | Access control |
|---|---|---|
| Windows signing key (SignPath Foundation certificate) | SignPath's HSM. The project never holds it. | A signing request needs the `SIGNPATH_API_TOKEN` secret, GitHub-verified origin from this repository's tag build on a GitHub-hosted runner, and a manual approval in SignPath by an approver ([`CODE_SIGNING_POLICY.md`](../../CODE_SIGNING_POLICY.md)). MFA on GitHub and SignPath for every team member. |
| `SIGNPATH_API_TOKEN` | GitHub repository secret | Read only by the SignPath action step of `sign-windows-binaries` and `sign-windows-installers`; `src-tauri/tests/release_pipeline.rs` fails if it appears anywhere else. A leaked token alone cannot sign: the request still needs a verified origin and an approval. Revoke it in SignPath if it leaks. |
| Minisign updater key | `TAURI_SIGNING_PRIVATE_KEY` + password, GitHub secrets; offline backup | Read by one step of the `sign` job ([releasing.md](./releasing.md) §1). |
| macOS Developer ID certificates (plan) | decoded `.p12` into an ephemeral keychain on the runner, from GitHub secrets | Not in use. |

## CI integration (macOS, plan)

The Windows integration is described above and is what `release.yml` does. For macOS, a notarizing job would look like this; nothing of it exists:

```yaml
  build-and-sign-macos:
    runs-on: macos-14
    steps:
      - uses: actions/checkout@v7
      - name: Setup Apple certs
        env:
          APPLE_DEVELOPER_ID_APPLICATION_P12_BASE64: ${{ secrets.APPLE_DEVELOPER_ID_APPLICATION_P12_BASE64 }}
          APPLE_DEVELOPER_ID_INSTALLER_P12_BASE64: ${{ secrets.APPLE_DEVELOPER_ID_INSTALLER_P12_BASE64 }}
          APPLE_P12_PASSWORD: ${{ secrets.APPLE_P12_PASSWORD }}
        run: ./scripts/setup-apple-certs.sh
      - name: Sign and notarize
        env:
          APPLE_ID: ${{ secrets.APPLE_ID }}
          APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
          APPLE_APP_PASSWORD: ${{ secrets.APPLE_APP_PASSWORD }}
        run: |
          ./installers/macos/codesign.sh
          ./installers/macos/notarize.sh dist/Pluryprint-1.1.0.dmg
```

## Common pitfalls

### Windows

- **Binary patching.** `tauri bundle` without `--no-binary-patching` rewrites `pluryprint.exe` and silently invalidates its signature; the check in `bundle-windows` catches it.
- **A signing config left in `tauri.conf.json`.** `signCommand` or `certificateThumbprint` makes Tauri re-sign the main executable during bundling (and fail on a runner without a certificate).
- **Version metadata.** SignPath refuses a file whose `ProductName` is not `Pluryprint` or whose `ProductVersion` is not the tag's version. A DLL built from a stale `shellext.rc`, or an executable from another tag, fails the request rather than getting signed.
- **Approval timeout.** If nobody approves before the action's timeout, the job fails. Approve, or re-run the failed job, which submits a new request.
- **Changing an artifact configuration in only one place.** The XML in `.signpath/artifact-configurations/` and the one stored in SignPath must match; the repository copy is the reviewed one.
- **Signing SumatraPDF.** Never add it to an artifact configuration, and never ship a re-signed copy: it would break the Foundation's terms.

### macOS

- **Forgetting `--options runtime`:** notarization fails. Hardened Runtime is required.
- **Forgetting to staple:** Gatekeeper works online but fails on offline machines. Always staple.
- **Using your real Apple ID password instead of an App-Specific Password:** authentication fails. Always use App-Specific Password.
- **Notarization rejection due to entitlement issues:** common ones include forgetting the network entitlement or having an entitlement that doesn't match the actual binary capabilities. Read the notarization log carefully (`xcrun notarytool log <submission-id>`).
- **Architecture mismatch:** signing an x86_64 binary with a key configured for arm64 (or vice versa) — codesign accepts but verification later fails. Always sign Universal binaries with `codesign` directly on the Universal artifact, not on individual slices.

## Cost

| Item | Annual cost | Notes |
|---|---|---|
| Windows signing (SignPath Foundation) | $0 | Open-source program, subject to acceptance and its terms. |
| Apple Developer Program | $99 | Not bought; needed only for Developer ID and notarization. |

## See also

- [ADR-0018](../adr/0018-windows-code-signing-signpath-foundation.md), [ADR-0011](../adr/0011-release-channel.md)
- [`CODE_SIGNING_POLICY.md`](../../CODE_SIGNING_POLICY.md)
- [releasing.md](./releasing.md)
- [installer-windows.md](./installer-windows.md)
- [installer-macos.md](./installer-macos.md)
- [auto-update-flow.md](./auto-update-flow.md)
- [ci-cd.md](./ci-cd.md)
