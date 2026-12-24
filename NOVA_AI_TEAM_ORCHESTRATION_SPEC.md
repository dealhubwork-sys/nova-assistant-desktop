# Nova AI Team and Business Orchestration Specification

Status: approved product direction; architecture specification only, not yet implemented.
Target: Nova Assistant ecosystem; desktop branch `nova-desktop`; future web and mobile clients.

## 1. Product vision

Nova is not five unrelated chatbots or five decorative avatars. Nova is the lead assistant and the single point of contact for a coordinated AI team. A business owner, employee or customer communicates with Nova. Nova understands the request, delegates well-defined work to the appropriate specialist assistants, coordinates their results, resolves conflicts, tracks the workflow and returns a coherent response.

The five existing assistant identities from the original Nova project must be preserved: Nova, Atlas, Pixel, Echo and Pulse. Their exact personalities, descriptions and capabilities should be read from the source project and migrated faithfully; this document does not redefine them.

## 2. Team model

- **Nova — Team Lead / Orchestrator:** receives requests, identifies intent, plans work, delegates tasks, maintains the shared task view, collects specialist results, detects blockers, asks for human decisions and presents the final response.
- **Atlas, Pixel, Echo and Pulse — Specialist agents:** retain their current Nova identities and receive tasks according to their existing capability definitions. Each specialist produces structured outputs: objective, findings, evidence, confidence, work completed, blockers, dependencies and recommended next step.
- **AI model providers — Engines, not team members:** Gemini, OpenAI/ChatGPT and other configured providers can power one or more agents. Provider selection is separate from agent identity. A model change must not silently change an agent's role, memory scope or permissions.
- **Human owner / business operator:** sets workspace policy, assigns human responsibilities, approves consequential actions and remains accountable for business decisions.

The routing engine should use the actual capabilities in the source Nova agent configuration. Do not hardcode speculative roles for Atlas, Pixel, Echo or Pulse before reading their current definitions.

## 3. Business-facing experience

- External customers and business users speak to Nova through approved channels: Nova web/desktop/mobile, and optional WhatsApp once its integration is configured and verified.
- The customer should receive one consistent Nova conversation, not be forced to coordinate separate agent chats.
- Nova may explain that the team is working on a request, but must not expose private internal notes, other customers' data, credentials or confidential company deliberations.
- Business staff may be given a separate internal workspace where they can see assigned work, specialist reports, activity history and tasks requiring their approval.
- Each business gets an isolated workspace, tenant, membership model, data store boundaries and permissions. No agent may retrieve or summarize another business's information without explicit authorization.

## 4. Team collaboration workflow

1. **Receive:** Nova receives a customer request, business instruction, event or scheduled task.
2. **Understand:** Nova identifies the requesting person, business workspace, intent, urgency, data scope and desired outcome.
3. **Plan:** Nova creates a task plan with clear work items, dependencies, owner, due date when supplied, required capabilities and approval gates.
4. **Delegate:** Nova assigns appropriate work to one or more specialist agents. Parallel work is allowed only where dependencies and data access permit it.
5. **Collaborate:** specialists return structured findings and can request additional information through Nova's orchestrator. Shared context is scoped to the business and task.
6. **Validate:** Nova checks completeness, contradictions, source quality, confidence and policy compliance. Conflicting reports must be surfaced and resolved, not silently merged.
7. **Approve:** actions affecting customers, money, external communications, business systems, files, accounts or production workflows require the appropriate human approval unless a specifically defined low-risk policy authorizes them.
8. **Deliver:** Nova presents a coherent answer or completed work, distinguishing verified facts, recommendations, actions taken and work still pending.
9. **Track:** Nova updates the project/workflow record and sends notifications through channels enabled by that business.
10. **Learn:** approved outcomes and business preferences may update scoped memory. Do not use one business's private information to answer another business.

## 5. Shared business workspace

Build a persistent, searchable business activity layer, not just a chat transcript.

Required concepts:
- Business workspace and tenant.
- Users, teams, roles and invitations.
- Customers and contacts with appropriate consent and retention.
- Projects, objectives and deliverables.
- Tasks, subtasks, owners, assigned AI specialist, priority and due dates.
- Workflow states: new, planned, assigned, in progress, waiting for information, awaiting approval, blocked, completed, failed or cancelled.
- Dependencies, milestones and recurring schedules.
- Decisions, approvals and change history.
- Documents, source links, attachments and generated deliverables.
- Agent activity summaries and model/provider usage metadata.
- Notifications, escalation rules and handoff to a human operator.

Every record must carry a tenant/workspace scope and authorization rules. The interface should offer an overview dashboard with progress, overdue work, blockers, approvals needed and recent team activity.

## 6. Example business conversation

Customer: "Nova, please prepare the monthly sales update and let me know what needs attention."

Nova:
1. Confirms the authorized business workspace and available sales data.
2. Creates a task and plan.
3. Assigns data collection/analysis work to specialists based on their configured capabilities.
4. Requests missing information when necessary.
5. Compares and validates the reports.
6. Drafts a concise business update with sources, assumptions and uncertainties.
7. Requests human review before sending the report externally or changing business records.
8. Delivers the approved report and updates the task status.
9. Notifies relevant authorized team members.

Example progress:
- Sales data review — completed.
- Trend analysis — in progress.
- Risk and exception check — awaiting result.
- Executive summary — waiting for analysis.
- Final delivery — awaiting owner approval.

These status labels must reflect real task events, not simulated agent activity. Nova must not claim that a specialist worked, a message was sent, a file was changed or a task completed unless a corresponding tool/action result verifies it.

## 7. Agent execution contracts

Each agent task must include:
- Unique task ID and parent workflow ID.
- Business workspace/tenant ID.
- Requester identity and authorization context.
- Objective, input references and allowed data scope.
- Expected output schema and quality criteria.
- Allowed tools/capabilities and explicit deny list.
- Model/provider policy, data residency/retention requirements where known.
- Deadline/expiry, retry policy and cancellation signal.
- Required human approval before consequential actions.

Agent responses must identify which sources were used, distinguish evidence from inference and report failure or uncertainty. Agent-to-agent messages should be structured and logged. Do not permit uncontrolled autonomous agent loops; apply step limits, token/cost budgets, timeouts, duplicate-task protection and escalation.

## 8. Security, privacy and governance

- Enforce tenant and role authorization on the server for every read, write, search, tool invocation and notification.
- Do not trust client-side role flags or a model's claim that an action is authorized.
- Each agent receives least-privilege scoped access; Nova's orchestration role does not imply unrestricted access to all tools or records.
- Maintain an auditable log of requests, delegations, tool calls, approvals, external sends, changes and outcomes.
- Require explicit consent for sensitive data collection and external sharing.
- Require approval for customer communications, purchases, account/permission changes, financial transactions, employment decisions, deletion and production changes.
- Provide a visible pause/stop control for workflows and a way to revoke agent tools and connected accounts.
- Prevent prompt injection from emails, documents, websites or customer messages from changing system policy or expanding permissions.
- Keep secrets in a secure server-side secret manager; never store private provider/API credentials in desktop or mobile client bundles.
- Support retention, export and deletion rules per business and jurisdiction.

## 9. Model-provider orchestration

- Maintain provider adapters (for example Gemini, OpenAI and other configured providers) behind a server-side model router.
- Agent role, system policy, memory scope, tool grants and output contract remain controlled by Nova, not by the model provider.
- Choose providers based on task capability, availability, cost limits, privacy settings and owner configuration.
- Fail over only to providers the workspace has explicitly enabled; disclose provider changes when material.
- Normalize streaming, tool results, citations, errors and token/cost reporting across providers.
- Do not claim that ChatGPT or Gemini is connected or available unless its connector/credential is configured and a test succeeds.

## 10. Cross-device integration

- Desktop, web, Android, iOS and optional WhatsApp are clients of the same authenticated orchestration and business-workflow service.
- Task history, workflow status and approved memory synchronize according to workspace policy.
- Device pairing, role scopes and remote action rules from `NOVA_CONNECTED_ECOSYSTEM_SPEC.md` still apply.
- A phone request may create a workflow or request approval, but it cannot bypass desktop-local permissions or business approval policy.

## 11. Implementation stages

1. Audit and preserve current five-agent definitions and capabilities from the original Nova source repository.
2. Define shared agent/task/result schemas and a server-side orchestrator.
3. Add a simulated/test orchestration harness with deterministic mock agents and workflow-state tests.
4. Connect existing provider adapters and current Nova context/memory without leaking tenant data.
5. Build the internal team dashboard and business workspace isolation/authorization.
6. Connect customer-facing channels one at a time; verify WhatsApp and other integrations before marking connected.
7. Add approvals, audit trail, notifications, budgets, stop/revoke and human handoff.
8. Connect desktop and mobile clients to the same orchestration service.
9. Run security, multi-tenant isolation, prompt-injection, provider-failure, retry, duplicate-execution and end-to-end tests.

## 12. Acceptance criteria

- The customer can communicate with Nova as the single front door.
- Nova delegates only to configured agents and allowed tools.
- The four specialist agents return traceable structured results.
- The business owner can see actual progress, blockers, approvals and deliverables.
- Multi-agent work can run in parallel or sequence with explicit dependencies.
- Nova does not report unverified activity or fabricated task completion.
- Business tenant isolation is enforced and tested on the server.
- Every consequential external action has the required human approval and audit record.
- Model providers can be changed without changing agent identity or permissions.
- A workflow can be paused, cancelled, resumed safely where supported and inspected afterwards.
- The five existing agent personalities and configurations are retained from source unless the owner explicitly approves changes.

## Current status

This document records the product requirements and proposed architecture. It does not claim that the agent orchestration engine, business workspace, mobile clients or integrations are implemented. Implementation status must be updated only after code changes and tests.
