# Review Checklist

Use this before merge. Review for real risk, not style theater.

## Product and scope

- [ ] The PR satisfies the linked issue and acceptance criteria.
- [ ] The PR does not quietly expand scope.
- [ ] The change advances or directly supports a named user journey.
- [ ] Substrate work names the user journey step it unlocks.

## Traceability

- [ ] The PR links to product, roadmap, architecture, safety, schema, defect,
      review, or retro source material.
- [ ] The issue and PR explain why the work exists.
- [ ] Any doc/code mismatch is resolved explicitly.

## Correctness

- [ ] Deterministic code owns calculations and decisions that should not depend
      on model vibes.
- [ ] Edge cases are handled deliberately.
- [ ] Errors are surfaced, not hidden behind broad fallbacks.
- [ ] Time, ordering, concurrency, and retry behavior are sane for the domain.

## Data and artifacts

- [ ] Artifact outputs are durable, inspectable, and schema-validated when needed.
- [ ] Data rules preserve consistency, privacy, and point-in-time correctness.
- [ ] Schema changes are versioned or migration-aware where needed.

## Safety and security

- [ ] No new live, destructive, financial, irreversible, or externally visible
      action is introduced without explicit approval.
- [ ] Secrets are not committed, logged, or exposed.
- [ ] External API assumptions are documented and tested or gated.
- [ ] Safety-tagged findings are fixed before merge unless a human explicitly
      accepts deferral.

## Tests and validation

- [ ] Unit tests cover deterministic behavior.
- [ ] Integration tests cover meaningful workflow boundaries.
- [ ] Live E2E is gated and opt-in.
- [ ] Agent behavior changes include evals or follow-up eval work.
- [ ] Validation commands and results are listed in the PR.

## ADRs and docs

- [ ] Durable decisions are captured in ADRs.
- [ ] Behavior-changing PRs update docs.
- [ ] ADR links are included in the PR and issue.

## Merge readiness

- [ ] Required checks pass, or local substitute validation is listed while CI is absent.
- [ ] External review completed in a separate context.
- [ ] High findings fixed.
- [ ] Medium findings fixed or tracked as explicit follow-up work.
- [ ] Branch is ready for squash merge.
