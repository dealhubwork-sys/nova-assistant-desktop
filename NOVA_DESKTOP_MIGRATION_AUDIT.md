# Nova Assistant Desktop — Migration Audit

Date: 2026-12-24
Target branch: `nova-desktop`
Source project: `dealhubwork-sys/Nova-Assistant-` (branch `main`)
Desktop foundation: this repository, forked from Opensky

## Safety boundary

- The original Nova Assistant repository is the source of truth and must remain unchanged by desktop migration work.
- All Nova Desktop work belongs on the `nova-desktop` branch.
- Preserve the upstream Opensky MIT licence and required notices. Keep a clear record of upstream-derived files and Nova-authored changes.
- Do not copy secrets, private credentials, API keys, service-account material, or personal account identifiers into the desktop client or this repository.
- Treat all computer-control actions as privileged. Require clear user consent, visible activity, a stop control, and confirmation for consequential actions.

## What the source Nova repository contains

The source tree is a React + TypeScript + Vite application with an Express/TypeScript server, Firebase client integration, and a large shared Nova context.

| Area | Evidence in source tree | Desktop migration |
|---|---|---|
| Workspace shell and navigation | `src/App.tsx`, `src/components/Sidebar.tsx` | Rebuild the navigation as a desktop workspace; keep a focused home and full-screen chat. |
| Assistant and chat | `src/views/AssistantView.tsx` | Port chat UX, chat history, attachments, agent selection, streaming, voice and citations; connect through a secure desktop-to-service boundary. |
| Five AI characters | `src/types/nova.ts`, `src/data/defaults.ts`, `src/components/NovaStage3D.tsx`, `src/three/characterFactory.ts` | Preserve Nova, Atlas, Pixel, Echo and Pulse; adapt the 3D presentation with a performance setting. |
| Memory and user data | `src/context/NovaContext.tsx`, Firebase config and Firestore rules | Rework authentication, persistence and memory for Electron. Do not assume browser localStorage or browser popup flows are safe/appropriate in the desktop shell. |
| App Builder | `src/views/BuilderView.tsx`, `src/utils/builderChecks.ts` | Port the builder workflow and file outputs; keep generated code as files/artifacts, not giant chat messages. |
| Projects and mind maps | `src/views/ProjectsView.tsx`, `src/views/MindMapView.tsx` | Port as workspace modules, preserving project history and map data. |
| Connect Apps and plugins | `src/views/ConnectAppsView.tsx`, `src/views/ToolsView.tsx` | Preserve truthful connection states, permissions, safety locks and a Manage drawer. Integrations must not appear connected until verified. |
| Library and schedule | `src/views/LibraryView.tsx`, `src/views/ScheduleView.tsx` | Port with desktop file handling and explicit access permissions. |
| News and research | `src/views/NewsView.tsx`, server news routes | Port with source attribution and clear freshness indicators. |
| Emergency assistance | `src/views/EmergencyView.tsx` | Keep opt-in and confirmation gates. Never silently call, message or share location. |
| Vision Glasses | `src/views/VisionGlassesView.tsx`, `src/components/VisionGlasses3D.tsx` | Preserve as a research/prototype workspace; desktop camera/microphone use needs explicit permission. |
| Founder and Test Lab | `src/views/FounderView.tsx`, `src/views/TestLabView.tsx` | Keep private and server-authorized. Never rely on a client-side founder flag as the security boundary. |
| Visual identity and atmosphere | `src/index.css`, `src/components/CinematicIntro.tsx`, `AtmosphereCanvas.tsx`, `VelvetFeatherCanvas.tsx` | Adapt the luxury dark/ivory look, restrained LED atmosphere, intro and reduced-motion/low-performance settings. |

## What the Opensky foundation contributes

The desktop repository is a native Electron application, not a React website wrapper. Its current package metadata still identifies the product as Opensky. The application includes native desktop windows, microphone/voice paths, AI provider adapters, local model support, browser and computer-control modules, permission handling, and automated tests.

The strongest fit is to retain its native desktop shell and carefully reviewed computer-control engine while bringing Nova's workspace, agents, memory, builder and personal-assistant features into a distinct Nova interface.

## Required architecture work

1. **Desktop UI layer:** build Nova's navigation, home, full-screen chat, recent chats, library and workspace modules using the desktop app's existing window lifecycle.
2. **Nova service layer:** move Nova server capabilities behind authenticated service endpoints. Keep Gemini and other provider credentials server-side; never embed a private API key in packaged JavaScript.
3. **Identity and memory:** design a desktop-safe Firebase sign-in/session exchange and Firestore access model. Re-check the current Firestore rules and owner/founder authorization before enabling any private workspace feature.
4. **Local data:** define what stays on-device, what syncs to Firestore, retention/deletion behavior, and how attachments are stored.
5. **Native permissions:** map microphone, camera, screen capture, browser access and computer control to explicit user consent, least privilege and revocable permissions.
6. **Integrations:** migrate each connector only when its OAuth/webhook/backend flow is real and testable. A configured placeholder is not a live connection.
7. **Performance:** add low-performance mode, reduced motion and optional disabling of heavy 3D/ambient effects for older computers.
8. **Release identity:** only after the app identity and build configuration are reviewed, change package name, app ID, installer names, icons, update source and release workflow from Opensky to Nova Desktop.

## Security review flags before feature migration

- The source Nova defaults include founder identity values in client-side code. Treat these as display/routing hints only; privileged access must be checked by the authenticated server using verified identity and environment-managed allowlists.
- The current Firestore rules also contain a fixed list of verified founder email addresses. Before a private owner-only desktop release, reconcile that list with the intended owner account, remove obsolete entries, and test access with both the owner and a non-owner account. Do not expose or repeat those addresses in documentation or logs.
- The source server has authenticated API routes and server-side Gemini configuration. Preserve the server-side key boundary and audit every route before exposing it to a desktop client.
- The source server also contains hard-coded personal/companion prompt material. Treat that as private user-specific configuration, not product-wide behavior; exclude it from Nova Desktop's shared defaults and migrate only preferences explicitly approved for the desktop owner.
- Review Firebase rules and authentication behavior specifically for Electron. The current website's browser session and persistence fallback must not be copied blindly.
- Never place Gemini, NASA, Meta/WhatsApp, Firebase Admin, OAuth client secrets, or other private credentials in the packaged desktop app, source control, logs, crash reports or exported diagnostics.
- Computer control can click, type, capture screens and interact with apps. Reuse the upstream safety guardrails; do not bypass confirmation, focus checks, approval UI or the stop mechanism.

## Migration sequence

- [ ] Complete source and desktop architecture audit, including all views, provider routes, Firestore rules, native permission boundaries and tests.
- [ ] Establish Nova Desktop visual shell and branding on this branch without changing the original Nova repository.
- [ ] Port shared types, agent definitions and core conversation model.
- [ ] Connect authenticated chat, streaming, memory and voice.
- [ ] Port Builder, Projects, Mind Maps, Library, Schedule, Research and Connect Apps.
- [ ] Add emergency and Vision Glasses workspaces behind explicit permission/consent gates.
- [ ] Integrate native computer actions through Opensky's reviewed approval and stop controls.
- [ ] Run lint, unit, integration, desktop smoke and packaging checks; document anything not tested.
- [ ] Rebrand installer/update metadata and prepare a separate testing release.

## Current status

This document records the initial repository-level audit only. It is not a claim that Nova Desktop has been implemented, built, packaged or tested. Feature status must be updated only after code changes and verification.
