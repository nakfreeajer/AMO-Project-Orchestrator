# Milestone plan

**Status: PROPOSED v0.1 — milestone outcomes are planning boundaries, not implementation authorization.**

Implementation begins only after the Human reviews the architecture deep dive and authorizes a finite batch with exact scope and stop conditions. Tasks inside that batch may run sequentially without between-task approval when they remain within the approved contract. Stop at the batch boundary.

## M1 — Architecture and interface deep dive

- **Outcome:** An agreed architecture and workflow contract for the Orchestrator, ARM, CDB, Drive artifacts, Executor, Human input, and curated project documents.
- **Outcome test:** The Human can review one end-to-end flow, component responsibility map, authorization model, data/artifact identity rules, failure/recovery cases, and explicit non-goals; unresolved choices are listed rather than guessed.
- **Authorized work:** Discussion, inspection of relevant reference material, and draft architecture/decision documents.
- **Exclusions:** Product implementation, dependency selection, code changes, and live automation.
- **Dependencies:** DRAFT charter and milestone plan.
- **Stop conditions:** Stop if a design choice changes the objective, authority boundaries, or project scope.
- **Required Human approval:** Human review of the resulting architecture baseline before implementation planning is treated as approved.

## M2 — Deterministic workflow core

- **Outcome:** The Orchestrator can track a finite approved batch, task identities, one-at-a-time dispatch, result review, documentation closure, and safe stop conditions independently of live ARM/CDB integrations.
- **Outcome test:** Synthetic batch completes in order; invalid or out-of-scope work is rejected; duplicate events and restart do not duplicate task effects; work stops at the approved batch boundary.
- **Authorized work:** Only after a separate Human-approved batch defines the core contract and exclusions.
- **Exclusions:** Live Drive or ChatGPT Desktop interaction.
- **Dependencies:** Accepted M1 architecture.
- **Stop conditions:** Any missing authority, identity mismatch, ambiguous effect, or failure to recover safely.
- **Required Human approval:** Explicit authorization of the implementation batch.

## M3 — ARM and Drive artifact relay

- **Outcome:** ARM detects the agreed Drive artifact event and notifies the Orchestrator, which independently verifies the exact artifact before acting.
- **Outcome test:** Synthetic and controlled Drive cases prove valid delivery, duplicate notification handling, wrong-project rejection, and safe behavior when artifact identity or authorization is incomplete.
- **Authorized work:** Only the approved ARM/Drive interface and scope.
- **Exclusions:** ARM policy decisions, unrestricted Drive monitoring, or treating notification as authorization.
- **Dependencies:** Accepted M1 contract and qualified M2 core.
- **Stop conditions:** Overbroad Drive access, wrong artifact, duplicate effects, or inability to prove identity.
- **Required Human approval:** Explicit authorization of the integration batch.

## M4 — CDB, Architect session, and Executor interaction

- **Outcome:** The Orchestrator exchanges the approved task and result through CDB with the intended continuing Architect session and the bounded Executor.
- **Outcome test:** Controlled qualification confirms conversation identity, prompt submission evidence, result correlation, one task at a time, and safe handling of ambiguous delivery or Desktop unavailability.
- **Authorized work:** Only the agreed CDB operations and Executor launch/result contract.
- **Exclusions:** Browser automation, automatic Architect-session rollover, unrelated CDB feature work, or an Executor choosing its own next task.
- **Dependencies:** Accepted M1 contract and qualified M2 core.
- **Stop conditions:** Conversation identity mismatch, ambiguous send without safe reconciliation, duplicate execution, or Desktop state that cannot be verified.
- **Required Human approval:** Explicit authorization of the integration batch.

## M5 — End-to-end synthetic qualification

- **Outcome:** The complete Drive/ARM → Orchestrator → CDB/Architect → Executor → result review → documentation-closure loop passes without business-data mutation.
- **Outcome test:** A finite synthetic batch survives duplicate doorbells and restart, processes Human discussion and an idea without changing authorization, honors explicit pause/stop, verifies documentation updates when required, and stops exactly at the batch boundary.
- **Authorized work:** Qualification using synthetic identities, artifacts, and tasks.
- **Exclusions:** Unbounded operation and real project mutation.
- **Dependencies:** M2, M3, and M4 accepted.
- **Stop conditions:** Any duplicate effect, state loss, unauthorized dispatch, wrong-session action, or failure to stop at the boundary.
- **Required Human approval:** Review of qualification evidence before any live pilot.

## M6 — Bounded live pilot

- **Outcome:** One explicitly selected project completes a small Human-approved finite batch through the qualified workflow.
- **Outcome test:** Every task is traceable to the approved batch; results are reviewed; documentation is current; the Orchestrator stops at the authorized boundary.
- **Authorized work:** Only the exact project, tasks, data, and actions named in the Human-approved pilot batch.
- **Exclusions:** Automatic authorization of later batches or unrelated work.
- **Dependencies:** M5 accepted and pilot-specific scope reviewed.
- **Stop conditions:** Scope conflict, incorrect identity, duplicate effect, unexplained state, or any required authority missing.
- **Required Human approval:** Explicit pilot authorization and separate authorization for any later batch.
