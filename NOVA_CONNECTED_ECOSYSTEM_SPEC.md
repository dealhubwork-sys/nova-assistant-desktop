# Nova Connected Ecosystem — Cross-Device and Remote PC Specification

Status: approved product direction; architecture/design specification only, not implemented.
Target: Nova Assistant Desktop branch `nova-desktop`; future Nova mobile clients and shared Nova services.

## Product vision

One personal Nova identity and assistant experience across Windows desktop, Android, iOS and supported messaging channels. The desktop is an owner-controlled endpoint with local capabilities. Mobile devices are secure remote clients. The system must never confuse a chat message with unlimited permission to operate a PC.

## Device roles

- **Nova Desktop (Windows):** runs the local assistant workspace, PC Doctor, local files and approved desktop actions. It reports whether the PC is online, asleep, shut down or disconnected. Remote actions are possible only while the desktop agent is running and reachable.
- **Nova Mobile (Android/iOS):** companion app for chat, voice, notifications, device status, approvals and remote task requests. Mobile apps are future clients; do not claim they exist until separately built and tested.
- **Nova Cloud / shared services:** identity, device registry, conversation routing, encrypted task queue, notifications, cross-device preferences and synchronized memory. Cloud services must not have unrestricted access to the PC.
- **WhatsApp (optional channel):** may submit limited requests and receive status once Meta integration and secure account verification are completed. Treat WhatsApp as a messaging transport, not as the security authority.

## Secure remote-control architecture

1. Pair each device through an explicit owner-initiated flow, short-lived one-time code/QR and strong device identity.
2. Use authenticated, encrypted outbound connections from desktop to the Nova service. Do not expose an inbound remote desktop port or ask the user to open router ports.
3. Bind every task to an authenticated owner, paired target device, task ID, expiry, unique nonce and narrowly scoped capability.
4. Desktop validates the task locally against its own permissions and policy. Cloud or mobile cannot bypass local policy.
5. Require a fresh, explicit desktop approval for consequential changes, administrator actions, software installation, driver changes, file deletion, security changes, financial actions or any action outside a previously approved narrow routine.
6. Support revocation, device unpairing, token rotation, rate limits, replay protection, visible local status and a global stop control.
7. Keep an append-only, user-visible activity log with requester, target device, requested action, approval, result and verification. Minimize sensitive content.
8. When offline, asleep, shut down, logged out or disconnected, report the actual state and queue only safe, expiring requests. Never claim a task ran when it did not.
9. No unattended hidden screen viewing, keylogging, credential capture, arbitrary shell execution or remote control of another person's device.
10. Remote PC control is opt-in, disabled by default and scoped by capability. Screen sharing/remote viewing requires its own visible permission.

## Remote task model

Represent user requests as typed, allowlisted tasks, not free-form shell commands. Examples:

- `get_device_status`: read online state and last check-in.
- `run_pc_health_scan`: execute approved read-only diagnostics.
- `check_update_status`: inspect available OS/app updates without installing.
- `prepare_workspace`: launch a specific allowlisted application (for example TradingView) after local policy/approval checks.
- `request_update_install`: prepare an update plan and ask the user to approve installation/restart as applicable.
- `request_chart_review`: open the chart workspace and analyze only explicitly supplied/visible market data under separate trading permissions.

Every task has a human-readable preview, scope, expiry, approval requirement and result. Do not map natural language directly to PowerShell, CMD, scripts, arbitrary URLs or unrestricted file paths.

## Update management

- Provide a clear update center for Windows Update, Nova Desktop, installed Nova components and explicitly supported apps.
- Support automatic **checking** on a configurable schedule, with low-resource background activity.
- Let the owner opt into automatic installation only for clearly defined low-risk update classes. Keep feature upgrades, drivers, firmware, BIOS, security-sensitive changes and application installs under explicit approval unless a separately reviewed policy allows them.
- Respect Windows Update policies, active hours, metered connections, battery/power state and pending restart state.
- Never force a reboot while the user is active. Show restart requirements and request approval; allow scheduling within user-selected maintenance windows.
- Create or verify an appropriate recovery/backup mechanism where possible before high-impact changes. Report when it is unavailable.
- Verify installed version and health after updating; report failures and rollback options where supported.
- Nova Desktop's own updater must use signed releases, secure update metadata, staged rollout and integrity verification. Never update from arbitrary repositories or execute unsigned payloads.
- Remote update requests must still pass desktop-local policy and approval. "Automatic sometimes" means user-configured maintenance windows and update classes, not unlimited unattended changes.

## Example experience

User on phone: "Nova, check my laptop updates and prepare TradingView for when I get home."

Nova:
1. Authenticates the request and identifies the paired laptop.
2. Checks whether the laptop is online and whether remote access is enabled.
3. Requests update status using read-only diagnostics.
4. Reports pending updates, impact, download size if known, restart requirements and whether the PC is on power.
5. Asks for explicit approval before installing anything that needs approval; never silently restarts.
6. Launches TradingView only if that application is installed, the device is available, and the user has granted the relevant remote launch permission.
7. Reports the actual result and sends a notification.
8. When the user arrives home, desktop Nova presents the prepared workspace and any pending approvals.

If the device is offline, Nova says so and explains that it cannot inspect or operate the PC until it reconnects. Wake-on-LAN is optional future work and must be supported/configured by the hardware and network; never promise it will work.

## Market analysis and trading boundaries

- Opening TradingView is an application-launch action, not permission to place trades.
- Market analysis must use current, timestamped chart/market data and state its source and limitations.
- No trade execution, order placement, account access or broker actions without a separate, explicit and narrowly scoped authorization and confirmation workflow.
- Treat chart interpretation as analytical assistance, not guaranteed predictions. For materially new investment decisions, state that Nova/ChatGPT is not a financial advisor.

## Synchronization and privacy

- Sync only the data the owner enables: conversation history, approved memory, preferences, device list, task status and selected files.
- Separate personal memory from machine diagnostics. Avoid syncing raw logs, full file paths, usernames, serial numbers or screen captures by default.
- Encrypt data in transit and at rest; use per-device credentials and least privilege.
- Allow the owner to see connected devices and sessions, revoke a device, clear synchronized history and disable remote access.
- Do not reuse a website login token as an Electron privileged capability. Desktop identity must be securely paired and independently validated.

## Delivery phases

1. **Desktop foundation:** finish Nova Desktop app identity, local PC Doctor read-only scans, permission center and update-status panel.
2. **Secure device pairing:** device registry, pairing/revocation, online status and outbound desktop connection.
3. **Mobile companion MVP:** Android/iOS responsive client for chat, status, approvals and task notifications.
4. **Remote read-only tasks:** health scans and update checks with real result reporting.
5. **Approved remote actions:** allowlisted application launch and repair/update workflows with local safeguards.
6. **Maintenance automation:** user-configured update windows, update classes, restart controls and signed Nova updater.
7. **Advanced ecosystem:** optional WhatsApp transport, cross-device memory, more integrations and chart-analysis workspace.

## Acceptance criteria

- Each paired device can be independently revoked.
- A remote request is rejected if sender, device, scope, expiry or nonce validation fails.
- Desktop-local policy can deny any remote action even if cloud/mobile requested it.
- Every consequential action has an approval record and clear result.
- Device offline/sleep states are reported honestly; queued tasks expire safely.
- Automatic update classes and windows are visible and user-configurable.
- No unattended forced restart or hidden remote desktop session.
- Nova Desktop updater verifies signed artifacts and update metadata.
- Mobile clients are not described as available until built, signed and tested on their target platforms.
