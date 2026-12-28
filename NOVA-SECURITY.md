# Nova Desktop security overlay

Nova Desktop is built on an Electron desktop-control application. Its security model differs from the Firebase-backed mobile app.

## Existing upstream protections to preserve
- Electron preload exposes a restricted IPC surface rather than the raw `ipcRenderer`.
- Provider credentials use Electron `safeStorage` where supported; keep keys out of renderer storage and logs.
- Desktop actions have approval and stop/cancellation controls. Never bypass these controls for convenience.
- Existing CI runs dependency checks, npm advisory/signature audits, tests, packaging checks and Electron smoke tests.

## Nova-specific security requirements
1. Store provider keys only in the main process using `safeStorage`; never return plaintext keys through IPC or renderer state.
2. Keep the preload allowlist narrow. Validate every IPC channel and argument type/length in the main process; renderer validation alone is not authorization.
3. Preserve sandboxing, context isolation, navigation restrictions and external-link allowlists on every BrowserWindow.
4. Require explicit user approval for privileged PC repairs, software installation, OS updates, file deletion, terminal commands and remote desktop actions.
5. Do not add a cloud database or RLS layer unless a real cloud data store is introduced. Local records must be scoped to the current OS user and protected by filesystem permissions.
6. Use HTTPS for remote model gateways. Reject redirects and avoid credentials in URLs.
7. Never write prompts, screenshots, audio, tokens or provider keys to diagnostic logs.
8. Run the existing `npm run audit:deps` and `npm run check` before release.

## Operations not performed by a code-only PR
- No Git history rewrite or credential rotation has been performed.
- No claim is made that every provider key is encrypted on every operating system. Verify `safeStorage.isEncryptionAvailable()` and define a safe fallback before claiming encrypted storage.
- OS disk encryption, OS account permissions, code signing, update-signature verification and endpoint protection remain deployment/device responsibilities.
- No application-level password hashing is needed unless Nova itself becomes a password authority; use the OS or identity provider instead.
