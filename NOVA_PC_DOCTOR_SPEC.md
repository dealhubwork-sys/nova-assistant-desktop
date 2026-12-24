# Nova PC Doctor — Product and Safety Specification

Status: approved product direction; implementation not yet started
Target: Nova Assistant Desktop, branch `nova-desktop`
Selected control level: Full PC assistant with diagnostics, approved repairs, monitoring and desktop control, with safety permissions.

## Product promise

Nova PC Doctor helps the owner understand, investigate and safely resolve Windows PC problems. It combines local, read-only diagnostics with online technical research. It must distinguish confirmed facts, likely causes, hypotheses and unavailable measurements. It must never promise that every hardware or software fault can be repaired.

## Core workflow

1. **Scan:** collect a minimal, relevant snapshot using read-only, allowlisted Windows APIs and scripts.
2. **Explain:** summarize findings in plain language, show evidence, severity, confidence and what could not be measured.
3. **Research:** when online access is available, consult reputable sources (prefer Microsoft and hardware-vendor documentation); cite links and dates. Keep local diagnostics usable when offline.
4. **Plan:** propose one or more specific actions, with purpose, exact changes, risks, reversibility, required privilege and expected outcome.
5. **Approve:** require the owner to approve each consequential repair before execution. Never treat general desktop-control permission as blanket consent to a repair.
6. **Execute:** call only reviewed, named remediation handlers with validated arguments. No arbitrary LLM-generated shell or PowerShell execution.
7. **Verify:** repeat the relevant diagnostic and report whether the issue was resolved, partially improved, unchanged or could not be verified.
8. **Log:** record the scan, evidence, proposed plan, approval, action result and verification. Provide a visible stop/pause control and a way to revoke permissions.

## Diagnostic areas

- Device and Windows inventory: Windows edition/build, device model, processor, memory and installed storage.
- Performance: CPU, memory, disk and process utilization; startup impact where available.
- Storage: free space, volume health and SMART/health signals where the device exposes them. Never assume every drive exposes reliable SMART data.
- Reliability: relevant Windows event and reliability records, with sensitive content minimized.
- Security: Windows Defender and firewall status; report status without silently changing protections.
- Network: adapters, link state, IP/DNS configuration and connectivity tests.
- Drivers: installed driver inventory, versions and signature/status where available. Do not silently download or install drivers.
- Thermal and battery: show only measurements exposed by supported hardware/APIs; clearly mark unavailable sensors.
- Windows health: approved read-only checks and documented repair options.

## Repair and desktop-control rules

- Read-only scans may run after the user starts or schedules them and sees what is being checked.
- Ask before changing settings, services, startup entries, registry values, firewall rules, files, applications, drivers or Windows components.
- Explain the exact target and expected side effects before approval.
- Use Windows UAC for actions requiring administrator privileges; never bypass or simulate consent.
- Prefer reversible actions and create a restore point or backup when appropriate and available. If protection/backup is unavailable, say so and do not imply one exists.
- Never disable antivirus, firewall or security protections as a generic optimization.
- Never delete personal documents, photos, downloads or project files automatically. Cleanup must show an itemized preview and require explicit approval.
- Never run unknown scripts, unsigned drivers, pirated tools, registry-cleaner bundles or commands supplied by untrusted web pages.
- No unattended remote access, hidden screen capture, credential collection or background control. Desktop control must be visible, scoped, revocable and logged.
- Provide a global stop control; stopping prevents new actions and safely cancels supported running tasks.

## Monitoring

- Monitoring is opt-in, off by default, configurable and visible in the tray/status area.
- Offer lightweight checks and user-defined thresholds; avoid continuous heavy polling.
- Explain what is collected, where it is processed and whether any data leaves the device.
- Do not upload raw logs, file contents, usernames, serial numbers, network identifiers or other sensitive diagnostics by default. Redact/minimize data before any cloud analysis and show the user what will be sent.
- Allow pause, disable and clear local diagnostic history.

## UI requirements

- Dedicated PC Doctor workspace with Quick Check, Deep Scan, Storage Review, Startup Review, Network Check, Security Check and Windows Health.
- Findings grouped by severity with evidence and confidence; never use alarmist language for uncertain findings.
- Repair cards show: problem, evidence, proposed change, risk, reversibility, privilege needed and approval control.
- Visible scan progress, action status, verification result, activity history and emergency stop.
- Low-performance mode: minimal background usage, no always-on 3D effects, reduced motion and user-controlled scan intensity.

## Architecture and implementation constraints

- Keep the Electron renderer sandboxed and context-isolated. Expose narrow, typed preload/IPC methods only.
- Put privileged Windows operations in a small audited main-process/native service layer. Use named allowlisted handlers and strict schemas.
- Never let the model compose arbitrary commands. The model may interpret diagnostic output and request a known action; policy code validates the request and approval before execution.
- Keep provider credentials server-side. Use authenticated service endpoints for Gemini/deep research; never package API keys in the installer.
- Keep local read-only diagnostics available offline. Cloud research and model interpretation require connectivity.
- Store only necessary local history, protect sensitive local data, and document retention/deletion.
- Preserve upstream Opensky permission, approval, focus-check and stop mechanisms; do not weaken them.

## Acceptance criteria

- A user can run a read-only scan without granting repair/admin permission.
- Every consequential action has a specific preview and explicit approval.
- The app rejects unknown action names and malformed arguments.
- The model cannot invoke arbitrary shell commands.
- Admin-required actions rely on normal Windows UAC.
- Each repair has a recorded result and a relevant post-repair verification.
- The user can stop an operation and revoke desktop-control/monitoring permissions.
- Unavailable sensors, unsupported checks, offline research and inconclusive findings are clearly disclosed.
- Automated tests cover policy denials, approval requirements, IPC validation, stop/revoke behavior and verification reporting.
- Build and runtime claims are made only after actual Windows packaging and testing.

## Initial implementation order

1. Inspect the existing Opensky native permission, computer-control, IPC and stop-control implementation.
2. Identify safe read-only diagnostic capabilities and design typed result schemas.
3. Build the PC Doctor UI with mocked fixtures and policy tests before connecting live system operations.
4. Add read-only diagnostics and verify on a Windows test environment.
5. Add named repair handlers one at a time, each with approval and verification tests.
6. Add opt-in lightweight monitoring and deep-research integration.
7. Package and test on supported Windows versions; document hardware-specific limitations.

