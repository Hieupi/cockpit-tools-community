# Cockpit Tools Community (Hardened + Vietnamese + Studio Warm)

Public, non-commercial community build automation and patch set for **[Cockpit Tools](https://github.com/jlcodes99/cockpit-tools)** (Windows x64 NSIS), licensed strictly under **[CC BY-NC-SA 4.0](LICENSE)**.

> **Upstream Attribution:** All core application functionality belongs to [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools) (`CC BY-NC-SA 4.0`). This repository stores **only independent unified diff patches (`patches/01..06`) and transparent GitHub Actions CI workflows** — no upstream source tree is committed here. Every release binary is compiled directly on public GitHub-hosted `windows-latest` runners from an unmodified upstream tag plus the 6 audited patches below.

---

## What This Community Build Adds (`patches/01..06`)

| Patch | Scope | Summary |
|---|---|---|
| `01-security-ws-loopback-origin-auth.patch` | Security (Rust) | Binds WebSocket server strictly to `127.0.0.1`, blocks browser CSWSH `Origin` handshakes with HTTP `403`, and enforces constant-time `auth_token` verification on sensitive WS commands. |
| `02-security-local-api-cors-authz-and-secret-writes.patch` | Security (Rust) | Replaces wildcard CORS (`*`) with strict loopback/Tauri origin allowlist, enforces `key.enabled` on management endpoints, and eliminates plaintext `.bak` secret files (`codex_local_access.json.bak`, `oauth_pending/*.bak`). |
| `03-vi-locale-ui-and-vs18-build.patch` | Localization & Build | Complete Vietnamese UI & tray localization, layout refinements, and Visual Studio 18 build-tool detection. |
| `04-theme-studio-warm.patch` | Offline Theme Pack | Adds the offline **Studio Warm (`Studio Ấm`)** Dark & Light WCAG AA theme (`studio-warm`) with bundled SIL OFL 1.1 fonts (`Be Vietnam Pro` + `JetBrains Mono`), warm boot splash, and `FloatingCardWindow` color-pack sync. Preserves existing `gui_config.json` without overwrite. |
| `05-updater-community-mirror.patch` | Auto-Update | Points Tauri v2 updater in `src-tauri/tauri.conf.json` to this repository's minisign-signed `latest-windows-x86_64-nsis.json` / `latest.json` so in-app 1-click Auto-Update preserves patches `01..04` and `06`. |
| `06-fix-codex-skydive-dual-entry.patch` | Windows Codex Fix | Fixes `Ambiguous registered Codex GUI applications` launch failure on Windows Codex Desktop `26.1215.4371.0+`, where both `App` and `Skydive` (`uap10:Parameters="--open-skydive"`) share `app/ChatGPT.exe`. Selects the unique parameterless entry while failing closed on real ambiguity. |

---

## Fail-Closed CI & Update Security

1. **Automated daily sync (`sync-upstream-release.yml`):** Checks `jlcodes99/cockpit-tools` for new releases.
2. **Never ships unpatched builds:** If any patch (`01..06`) conflicts on a new upstream release, or if any Rust security test, `codex_windows_launch_tests`, `theme_config_tests`, `tsc --noEmit`, or `npm test` fails, CI aborts without publishing and opens a deduplicated `patch-conflict` issue. Existing users stay safely on the previous hardened version until patches are rebased.
3. **Cryptographic in-app verification (Minisign) vs Windows SmartScreen:**
   - **First manual install:** Because this community build is non-commercial and does not carry a paid Authenticode EV code-signing certificate, Windows SmartScreen may display an "Unknown publisher" warning on the initial `.exe` run. Always verify the downloaded installer against `SHA256SUMS.txt` from the GitHub Release before running it (`Get-FileHash <installer> -Algorithm SHA256`).
   - **Subsequent in-app Auto-Updates:** Tauri v2 verifies every update package cryptographically against the embedded **minisign** public key (`*.exe.sig`) before installation.

---

## Build Locally From Source (Zero Trust Required)

Requirements: Windows 10/11 x64, Git, Node.js 20+, Rust (`rustup`/`cargo`), Visual Studio Build Tools (2022 or 18).

```powershell
git clone -c core.autocrlf=false --depth 1 --branch v1.6.2 https://github.com/jlcodes99/cockpit-tools.git cockpit-upstream
cd cockpit-upstream
git apply --whitespace=nowarn ..\cockpit-tools-community\patches\01-security-ws-loopback-origin-auth.patch
git apply --whitespace=nowarn ..\cockpit-tools-community\patches\02-security-local-api-cors-authz-and-secret-writes.patch
git apply --whitespace=nowarn ..\cockpit-tools-community\patches\03-vi-locale-ui-and-vs18-build.patch
git apply --whitespace=nowarn ..\cockpit-tools-community\patches\04-theme-studio-warm.patch
git apply --whitespace=nowarn ..\cockpit-tools-community\patches\06-fix-codex-skydive-dual-entry.patch

$env:CARGO_BUILD_JOBS = "4"
npm ci
npm run typecheck
npm test
cargo test --manifest-path src-tauri/Cargo.toml --release --locked --jobs 4 -p cockpit-core --lib websocket::tests
# Note: on Windows, running `cockpit-tools --lib` tests directly requires a side-by-side
# Microsoft.Windows.Common-Controls 6.0.0.0 .exe.manifest next to the compiled `--no-run`
# test binary (otherwise Windows returns 0xC0000139 due to TaskDialogIndirect); CI verifies
# the full Rust security + theme test suite on ubuntu-22.04 before building the signed NSIS.
npm run tauri -- build --bundles nsis --config '{\"bundle\":{\"createUpdaterArtifacts\":false}}'
```

---

## Windows Codex Desktop `26.1215.4371.0` Troubleshooting

- **`Ambiguous registered Codex GUI applications` when launching from Cockpit Tools:** Fixed by `patches/06-fix-codex-skydive-dual-entry.patch` (both `App` and `Skydive` keep working). Users already on community `v1.6.2` can re-download and install the updated `Cockpit.Tools_1.6.2_x64-setup.exe` directly; in-app Auto-Update triggers automatically on `v1.6.3+`.
- **`CreateProcessWithLogonW failed: 1920` or `3` inside Codex Desktop chat:** This is an upstream OpenAI MSIX `windows.uiAccess` registration regression affecting `CodexSandboxOffline` / `CodexSandboxOnline` (`openai/codex#65658`). As a workaround, add `prefer_mxc = true` under `[features]` in `%USERPROFILE%\.codex\config.toml` and restart Codex Desktop (switches the sandbox backend from `elevated` to `mxc`).

---

## License

- All files and community releases in this repository are distributed strictly for **Non-Commercial** use under **[CC BY-NC-SA 4.0](LICENSE)** (attribution to `jlcodes99/cockpit-tools`).
- For commercial licensing of Cockpit Tools, contact the upstream author at [jlcodes99/cockpit-tools](https://github.com/jlcodes99/cockpit-tools).
