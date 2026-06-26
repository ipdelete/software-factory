# PR Compliance Checklist

Use this before merge. Eventually automate the boring parts.

## Issue and scope

- [ ] PR links a GitHub issue.
- [ ] Issue has acceptance criteria.
- [ ] PR scope matches the issue.
- [ ] Discovered work became follow-up issues, not silent scope expansion.

## Traceability

- [ ] PR explains why the change exists.
- [ ] PR links relevant product, architecture, safety, schema, defect, review, or retro docs.
- [ ] PR includes or links traceability matrix.

## Validation

- [ ] Validation commands are listed.
- [ ] Unit tests pass where applicable.
- [ ] Integration tests pass where applicable.
- [ ] Live E2E is skipped unless explicitly enabled and documented.
- [ ] Agent evals are added or updated when agent behavior changed.
- [ ] CI passes, or substitute local validation is listed if CI does not exist yet.

## Safety and security

- [ ] No secrets committed.
- [ ] No unapproved live/destructive/financial/external side effects.
- [ ] Safety findings fixed or explicitly handled according to `program.md`.
- [ ] Data leakage and time-travel risks considered where relevant.

## Docs and ADRs

- [ ] Docs updated where behavior changed.
- [ ] ADR added or updated for durable decisions.
- [ ] ADR links included in issue and PR.

## Review

- [ ] External review completed in separate context.
- [ ] High findings fixed.
- [ ] Safety findings fixed.
- [ ] Medium findings fixed or tracked as follow-up.
- [ ] Re-review completed after high, safety, or medium fixes.

## Merge and reset

- [ ] Squash merge planned.
- [ ] Branch cleanup planned.
- [ ] Main pull/reset planned.
- [ ] Retro/refinement notes captured.
