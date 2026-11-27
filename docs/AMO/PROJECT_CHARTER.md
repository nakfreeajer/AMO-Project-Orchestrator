# Project charter

**Status: DRAFT v0.1 — for Human review and the architecture deep dive. No implementation batch is authorized by this draft.**

## Project name

Orchestrator Watcher V2

## Objective

Build a local-first Orchestrator that can carry out a finite, Human-approved batch of bounded project tasks with minimal between-task intervention. It coordinates the Architect-Curator in one continuing ChatGPT Desktop session through CDB, a bounded Executor, and Google Drive artifacts signaled by ARM. It maintains durable task and result identity, checks each task against the approved scope, returns evidence for Architect review, and uses curated project documents to preserve the objective and accepted decisions.

The runtime is not to create or replace Human or Architect authority. It may continue through tasks only inside the exact approved batch. It stops at the batch boundary or when a conflict, missing authority, or unrecoverable ambiguity requires Human input.

## Intended operating model

- The Human is project owner and final authority.
- The Architect-Curator owns project meaning, architecture, milestone intent, prompt content, result review, and relevant documentation updates.
- The Orchestrator owns deterministic workflow state, task sequencing, authorization checks, dispatch, result tracking, and recovery.
- ARM is a Google Drive monitor and notification relay. It signals the Orchestrator about relevant Drive artifacts; it does not interpret or authorize them.
- CDB is the ChatGPT Desktop interaction adapter. It provides the agreed conversation and composer operations; it does not decide project scope or workflow outcomes.
- The Executor performs only the exact bounded task authorized by the Orchestrator.
- Google Drive stores the project artifacts and curated documents selected by the approved architecture.

## Scope

- Define and build the Orchestrator Watcher runtime for Human-approved finite batches.
- Integrate with ARM for Drive artifact detection and doorbell notification.
- Integrate with CDB for interaction with the continuing Architect Desktop session.
- Coordinate one bounded Executor task at a time and return its result for Architect review.
- Preserve task identity, artifact identity, durable workflow state, safe restart/replay handling, and stop conditions.
- Support discussion, proposals, decisions, documentation curation, and explicit Human pause/stop without silently changing active authorization.
- Qualify the complete workflow with synthetic evidence before any bounded live pilot.

## Explicit non-goals

- Replacing the Human as final authority or the Architect as owner of project meaning.
- Treating every discussion, idea, or enhancement as an approved task.
- Allowing the Orchestrator, ARM, CDB, or Executor to change project objectives or authorization.
- Reintroducing ChatGPT browser automation or Architect memory-based session rollover.
- Rebuilding or expanding CDB beyond the interaction contract this project needs.
- Turning ARM into a workflow or policy engine.
- Adding unrelated AFFOTECH product features or copying AFFOTECH-specific identities, paths, and business rules.
- Starting implementation before the architecture and interface deep dive is reviewed.

## Scope and authority boundary

The Human approves the objective, architecture baseline, and each finite implementation batch. Within an approved batch, the Orchestrator may advance sequentially without asking between tasks, provided every task remains within the approved scope and all required outcome checks pass.

Ordinary discussion and ideas are non-binding. A clearly stated Human decision updates the project record within its scope. A change to objective, architecture, scope, or authorization is recorded as a proposal until the Human accepts it. An explicit pause or stop is operational authority and holds further dispatch at a safe boundary.

The Architect-Curator determines whether accepted evidence requires a documentation update, specifies the exact update, and verifies closure. The Orchestrator tracks that closure; it does not author the decision or infer its meaning.

## Success evidence

The project is successful when a qualified workflow can demonstrate that:

1. A Human-approved finite batch runs one bounded task at a time and stops at its authorized boundary.
2. The Orchestrator accepts only artifacts whose identity and authorization match the active workflow.
3. Duplicate Drive notifications, restart, or ambiguous delivery do not create duplicate task effects or silently discard evidence.
4. CDB interacts with the intended continuing Architect session; no automatic session rollover is required.
5. Executor results return to the Architect with their task identity and evidence intact.
6. Ideas and discussion remain separate from authorization; accepted decisions update the relevant curated documents.
7. Conflicts, invalid artifacts, and unrecoverable ambiguity stop safely and state what Human decision is needed.

## Constraints and open architecture decisions

- Reuse the same Architect session; do not design memory-threshold rollover.
- Project documents must keep the Architect grounded in the approved objective, accepted decisions, current milestone, and open issues.
- ARM and CDB remain adapters with narrow responsibilities.
- Detailed artifact schema, Drive event mechanism, authorization representation, state storage, Executor launch contract, recovery behavior, and component ownership remain OPEN for the architecture deep dive.
- Whether ARM is packaged within this repository or maintained separately remains OPEN.

## Change handling

Record candidate ideas and unresolved questions in the discovery or architecture discussion documents. Record accepted decisions in the decision log and update the charter or milestone plan when they affect approved scope. Do not change active authorization silently. If a change conflicts with running work, hold new dispatch at the next safe boundary until the Human resolves it.
