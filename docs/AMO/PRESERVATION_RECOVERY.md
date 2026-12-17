# AMO Project Orchestrator — Recovery and Preservation Notes

## Repository baseline

Canonical repository: `nakfreeajer/AMO-Project-Orchestrator` (public).

Verified source baseline: `main` at `82acb9a4cdc60095238d5de0fd9d048addbf86fb`.

The preservation branch proposed for review is `preservation/20261217-pre-adoption-doc-snapshots`. Its first commit, `ac4844534bfe35f032c1079a159909522f80d7da`, is based directly on the source baseline and stores two earlier document versions at archival paths. Those snapshots are historical provenance only; they do not replace current governance files. A following commit on the same candidate branch adds this recovery note.

## Reconstructing the source

1. Install Git for Windows and authenticate to GitHub using an independently provisioned account with access to this public repository.
2. Clone `nakfreeajer/AMO-Project-Orchestrator` into the intended project directory.
3. For the accepted source baseline, check out `main` at `82acb9a4cdc60095238d5de0fd9d048addbf86fb` (or a later revision only after reviewing its governance changes).
4. After the preservation branch is approved and published, fetch that branch only when the historical snapshots or this guide are needed. Verify the fetched tip and snapshot commit against the approved preservation record before use.
5. No project implementation, dependency manifest, runtime, configuration template, executable launcher, or test suite was identified in the preserved repository. Do not infer runtime prerequisites or install dependencies for this documentation-only baseline.

## Governance state and boundaries

The canonical AMO v5.2 governance document is titled `AMO v5.2 — Universal Normative Standard`; its verified consolidated index is identified by SHA256 `bf19f19a38b1d67d4af7719fb6cb0084766c151280df5c604ec2163f1bc25b55`. The AMO Project Orchestrator adoption record documents manual AMO v5.2 adoption, while the project charter remains draft v0.1. Methodology adoption is not approval of the Orchestrator product architecture.

The current repository governance records state that architecture approval, implementation authorization, component integration, and qualification remain pending or unauthorized. No formally accepted project Objective Lock was established by this preservation work. Automated AMO-CORE enforcement is not qualified, and clean-machine reproducibility remains pending. Human approvals remain necessary under current governance. Do not treat proposed decisions, draft architecture, or historical snapshots as accepted decisions.

This preservation does not implement or qualify the product, approve its charter, advance a milestone, or authorize automated orchestration. Continue from current `main`; use preservation material only for historical reference unless separate authority says otherwise.

## Historical document snapshots

The candidate snapshot commit is `ac4844534bfe35f032c1079a159909522f80d7da`, parent `82acb9a4cdc60095238d5de0fd9d048addbf86fb`, tree `7c9b35029ff8b779f2ee6537e90a1f9eda157e46`.

- `preservation/source-snapshots/pre-adoption-2026-11-28/AGENTS.md` preserves the exact pre-adoption file (SHA256 `420698b60ebbdef00a6bc9a27b917ce1be7ea11dd27dac5394545f0e4b30b5a6`).
- `preservation/source-snapshots/pre-adoption-2026-11-28/DECISION_LOG.md` preserves the exact pre-adoption file (SHA256 `26aa0bae241d34604d10321e24be6c3a9567b7dae9c685ae33c37b850fc1e39e`).

The current versions of those files on `main` are the adopted governance versions. The snapshots are retained to document provenance and must not be copied over the current files.

## Migration evidence and recovery limitations

The Step435 consolidated governance index has SHA256 `bf19f19a38b1d67d4af7719fb6cb0084766c151280df5c604ec2163f1bc25b55`. The Step366 durable recovery index has SHA256 `e72352ff744f6ddeeefca59ad73f9b1e16683f79e4c0e29e152ad8ab749229a1`. These records are evidence references, not substitutes for current repository governance.

The Step366 package listing records the Orchestrator project path and its files. Two extracted members, `AGENTS.md` and `docs/AMO/DECISION_LOG.md`, were byte-for-byte hash verified against both local copies. The encrypted multi-gigabyte migration archive itself has not been independently retrieved in this review; its index records comprehensive retrieval as deferred. Do not claim complete remote archive recovery or recovery of unenumerated OMEN-only assets. If those assets become necessary, retrieve and verify the exact owner-only archive under the applicable secure recovery procedure.

No credentials or project-specific secret configuration are part of this source baseline. Any future credentials must be provisioned independently through an authorized secure process and must not be committed to this public repository.