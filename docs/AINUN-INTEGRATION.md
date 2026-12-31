# AINUN CORE Integration Boundary

## Decision

RENAISSANCE is an independent product and engineering repository. It must build, run, and produce approved outputs without AINUN CORE.

AINUN CORE may later act as an external project orchestrator. It does not become RENAISSANCE's runtime dependency or product owner.

## Future integration responsibilities

With explicit authorization and stable APIs, AINUN CORE may:
- Read project status and checkpoint summaries.
- Propose or schedule build/test tasks.
- Dispatch approved jobs to registered GPU workers.
- Collect worker receipts and QC reports.
- Prepare progress summaries and handover packages.
- Request CEO approval for privileged actions.

## RENAISSANCE responsibilities

RENAISSANCE owns:
- Project and asset domain data.
- Production plans and render profiles.
- Engine adapter contracts.
- Worker job validation and artifact acceptance.
- Product-level QC and export rules.
- Its own build and release process.

## Security boundary

- Use a dedicated service identity and short-lived scoped credentials when integration is implemented.
- Expose only the minimum API scopes needed for each action.
- Read-only project status is separate from job dispatch.
- Job dispatch is separate from approval to transfer source assets to an external worker.
- Paid provider activation, production deployment, public publishing, and destructive actions require a trusted CEO approval record.
- AINUN cannot manufacture or submit its own approval.
- All actions must produce an audit event with actor, scope, resource, request ID, and outcome.

## Integration sequence

1. Stabilize RENAISSANCE's own project/run/worker contracts.
2. Publish a read-only status API.
3. Connect AINUN to read status and report checkpoints.
4. Add scoped build/test dispatch.
5. Add worker-job orchestration after security and data-transfer review.
6. Add production release/publishing only after separate explicit approval.

No live AINUN provider, tool adapter, or autonomous execution is claimed by this document.
