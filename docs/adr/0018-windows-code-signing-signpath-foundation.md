# ADR-0018: Windows releases are Authenticode-signed through the SignPath Foundation

## Status

Accepted. Signing is **pending**: it starts once the SignPath Foundation accepts the project and the repository settings of [releasing.md §2.1](../07-build-and-release/releasing.md#21-one-time-setup-of-windows-code-signing-signpath) exist. Until then every release is built exactly as before, unsigned, and the release workflow says so in a warning.

This ADR partially supersedes [ADR-0011](./0011-release-channel.md): its "no OS code signing" decision no longer holds for Windows. macOS and Linux are unchanged.

## Date

2026-12-07

## Context

[ADR-0011](./0011-release-channel.md) (decision D2) shipped Pluryprint without Apple or Microsoft certificates. On Windows that cost a SmartScreen warning on first install, which the release notes explain. NFR-021 stayed unmet by decision.

What changed:

- **Antivirus hardened modes block the app, not only the installer.** On 2026-12-07, on a Windows machine with AVG's hardened mode on ("Modo reforzado"), every new `pluryprint.exe` process started from the Explorer command was held by the antivirus before it ran. The Explorer command starts a fresh `pluryprint.exe` for each selection, so the context menu, the product's main entry point, became unusable there. Hardened and reputation-based modes trust signed binaries from a known publisher far more than unsigned ones; a SmartScreen click-through on the installer does not help with them.
- **A certificate in our own name is not available on reasonable terms.** Azure Artifact Signing (formerly Trusted Signing) does not accept individuals in the owner's country. OV and EV certificates cost money every year, need identity vetting of a legal entity, and since 2024 EV no longer skips SmartScreen's reputation building either.
- **The SignPath Foundation signs open-source projects for free.** Its terms (<https://signpath.org/terms>) require an OSI licence with no proprietary components, a verifiable build from public source on GitHub-hosted runners, MFA for every team member, product metadata on every signed file, manual approval of every release, and a published code signing policy. Pluryprint is AGPL-3.0, public, and already built in GitHub Actions.
- **How SignPath signs** shapes the pipeline. A signing request comes from the official action `signpath/github-action-submit-signing-request` and refers to a workflow artifact uploaded with `actions/upload-artifact` in the same run. SignPath verifies the origin through GitHub, so it cannot be asked from a developer machine or a self-hosted runner. It has no hook that signs one file at a time during a build (Tauri's `signCommand`), and it cannot sign the files inside an NSIS installer: the inner binaries have to be signed before `tauri bundle` packs them, and the installer after.

## Decision

We will sign the Windows release binaries with the **SignPath Foundation's** certificate, through SignPath.io, in dedicated jobs of `.github/workflows/release.yml`.

- **What is signed, per release.** Pass 1: `pluryprint.exe`, `pluryprint-cli.exe` and `pluryprint-bridge.exe` for x64 and for ARM64, and `shell_ext_win.dll` for x64 and for ARM64 (built once, by the x64 job; both installers carry both): eight files. Pass 2: the two NSIS installers, `Pluryprint_X.Y.Z_windows_x64.exe` and `..._windows_arm64.exe`.
- **What is not signed.** `SumatraPDF.exe` ships exactly as its author publishes it, already Authenticode-signed by him; the Foundation's rule is to sign only binaries built from the project's own source. The NSIS uninstaller (`uninstall.exe`) and NSIS's plug-in DLLs are generated inside `makensis`, and Tauri signs them only through a `signCommand`, which SignPath does not offer; they stay unsigned.
- **Pipeline.** `build` (Windows: `tauri build --no-bundle`, then the Explorer DLLs; no secrets) → `sign-windows-binaries` (pass 1) → `bundle-windows` (x64 and ARM64: `tauri bundle --bundles nsis --no-binary-patching` from the signed files; no secrets) → `sign-windows-installers` (pass 2) → `sign` (minisign, unchanged) → `publish` (unchanged). The minisign signatures and `SHA256SUMS` therefore cover the Authenticode-signed bytes. Each signing job checks every file it gets back with `Get-AuthenticodeSignature`: status Valid, signer "SignPath Foundation", timestamped. `bundle-windows` unpacks each installer and checks that the signed binaries inside are still Valid and that `SumatraPDF.exe` still carries its author's signature.
- **Configuration.** Secret `SIGNPATH_API_TOKEN`; variables `SIGNPATH_ORGANIZATION_ID`, `SIGNPATH_PROJECT_SLUG` (default `pluryprint`) and `SIGNPATH_SIGNING_POLICY_SLUG` (default `release-signing`). The SignPath artifact configurations `windows-binaries` and `windows-installers` are kept in the repository, `.signpath/artifact-configurations/*.xml`: explicit paths for the binaries, one version-only `*` per installer that must match exactly one file, and every file restricted to product name `Pluryprint` and product version `${version}`, the tag's version. The DLL's `ProductVersion` string is therefore `X.Y.Z`, like the executables'.
- **Gate.** Signing runs only on a tag push with `SIGNPATH_ORGANIZATION_ID` set. Otherwise (`workflow_dispatch`, or before the Foundation accepts the project) the signing jobs pass the files through unchanged under the same artifact names and emit a warning, so a release built today carries the same files as before this ADR, unsigned, except that the Windows executables are packed unpatched (see Negative consequences).
- **Approval.** The release-signing policy accepts only requests from GitHub.com origin, from tags `refs/tags/v*`, and each needs a manual approval in SignPath: two per release. The jobs wait for it (up to two hours).
- **Policy page.** `CODE_SIGNING_POLICY.md` at the repository root, linked from the README and from the landing page's home and download section under the heading "Code signing policy", carries the Foundation's attribution, the team roles and the privacy statement.

The design is [code-signing.md](../07-build-and-release/code-signing.md); the one-time setup and the per-release steps are in [releasing.md](../07-build-and-release/releasing.md).

## Alternatives Considered

| Option | Why not |
|---|---|
| Stay unsigned (ADR-0011) | Hardened antivirus modes hold every launch of the app, not just the first install. |
| Azure Artifact Signing | Not available to individuals in the owner's country. |
| OV or EV certificate from a CA (SSL.com, Sectigo, DigiCert) in a cloud HSM | Yearly cost and legal-entity vetting; EV no longer skips SmartScreen reputation. Would show "MAECLY" as publisher; worth revisiting if the project gets a legal entity and a budget. |
| Self-signed certificate | Trusted by no machine; Windows treats it like no signature, and asking users to install our root would teach them to trust any root. |
| Tauri `signCommand` calling SignPath for each file | SignPath's per-file (hash) signing is for its paid Code Signing Gateway, and every call would need its own artifact upload and its own manual approval. |
| One signing request for everything | SignPath cannot sign inside an NSIS installer, and the installer must contain the already-signed binaries. Two passes are the minimum. |
| Re-sign `SumatraPDF.exe` with our certificate | Against the Foundation's terms (sign only your own binaries), and it already has its author's signature. |

## Consequences

### Positive

- `pluryprint.exe`, the CLI, the browser bridge, the Explorer DLL and the installers carry a valid, timestamped Authenticode signature. Antivirus products and Windows policies that trust signed code (Smart App Control included) treat them as signed software instead of an unknown binary.
- No cost, and no private key held by the project: the key lives in SignPath's HSM and is used only for requests that GitHub proves came from this repository's tag build.
- The minisign updater trust and `SHA256SUMS` are unchanged and now cover the signed files.
- NFR-021 can be met for Windows without a budget.

### Negative

- The publisher Windows shows is **"SignPath Foundation"**, not MAECLY or Pluryprint.
- Every release needs **two manual approvals** in SignPath, and the release waits for them. An approver who is away holds the release; a request not approved within the timeout fails the job, which is then re-run.
- `uninstall.exe` and the NSIS plug-in DLLs stay unsigned. They are not on the download path, so SmartScreen does not see them, but a strict antivirus may still question the uninstaller.
- `tauri bundle --no-binary-patching` drops Tauri's per-bundle-type marker in the executable, in passthrough too. Windows ships only NSIS and the updater falls back to its `windows-<arch>` key, so updates are not affected; the app's diagnostics report `bundle_type` `None` on Windows instead of `"nsis"` (documented on `AppInfo::bundle_type`).
- The Windows release takes two more jobs and one more build hand-off (the signed binaries travel between jobs as artifacts).
- SmartScreen still builds reputation over downloads: a signed new release can still show a warning for a while, though less often than an unsigned one. Whether the Foundation certificate's reputation is shared across its projects is not documented.
- macOS stays ad hoc signed and Linux unsigned; [ADR-0011](./0011-release-channel.md)'s Gatekeeper notes stand.

### Risks / Open Questions

- **Acceptance.** The Foundation reviews the project's reputation; the timeline is weeks and acceptance is not guaranteed. The pipeline works in passthrough until then.
- **Eligibility details.** The terms exclude commercial dual licensing; the README's offer of a commercial licence and the CLA have to be checked against that before applying.
- **Terms may tighten.** The Foundation reserves the right to require that signed packages contain only signed binaries. SumatraPDF is upstream-signed; the unsigned uninstaller would then need Tauri's custom NSIS template (sign it externally, then embed it).
- **The Windows 11 top-level menu.** A sparse package signed with a trusted certificate ([ADR-0008](./0008-installer-nsis-per-user.md), [ADR-0013](./0013-explorer-command-per-user-verb.md)) becomes possible in principle; it is a separate decision.
- **Release notes.** `.github/release-notes.md` keeps the SmartScreen text until the first signed release is verified; then the Windows notice is rewritten.
