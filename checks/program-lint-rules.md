# Program Lint Rules

These are human-readable lint rules for reviewing a generated `program.md`.
Automate them later when the pattern stabilizes.

## Required sections

- [ ] Program success condition
- [ ] Source material
- [ ] Product boundary
- [ ] Non-negotiables
- [ ] Documentation validation pass
- [ ] Traceability matrix
- [ ] Program loop
- [ ] Pull request rules
- [ ] External review protocol
- [ ] Merge gates
- [ ] Autopilot run budget
- [ ] Autopilot stop conditions
- [ ] ADR policy
- [ ] Backlog model
- [ ] User journey backlog
- [ ] Definition of ready
- [ ] Definition of done
- [ ] Playability checkpoint
- [ ] Test pyramid
- [ ] Agent evals, if agents are involved
- [ ] Context engineering
- [ ] Harness observability and guardrails
- [ ] Retro and refinement
- [ ] Program law

## Required repo-specific substitutions

- [ ] No `[PLACEHOLDER]` values remain.
- [ ] Product name is specific.
- [ ] Source docs are concrete paths.
- [ ] Product command/API/UI surface is named.
- [ ] First playable workflow is concrete.
- [ ] Acceptance command or interaction is concrete.
- [ ] Non-negotiables include domain-specific risks.
- [ ] User journeys are product-specific.
- [ ] Test examples match the repo stack.
- [ ] External review role is configured or explicitly delegated to harness config.

## Smell checks

- [ ] The file does not describe product implementation details better suited for architecture docs.
- [ ] The file does not contain issue bodies better suited for GitHub issues.
- [ ] The file does not expose factory commands through the product CLI/API/UI.
- [ ] The file does not ask agents to create broad implementation without issues.
- [ ] The file does not rely on chat memory as source of truth.
- [ ] The file does not allow live/destructive/financial/external actions without explicit gates.
- [ ] The file does not overfit a benchmark as the product path.

## Readiness verdict

- Ready: all required sections exist, repo-specific content is concrete, and no blockers remain.
- Needs edits: minor placeholders, weak wording, or missing process detail.
- Not ready: product journey unclear, source docs conflicting, safety gates missing, or factory/product boundaries confused.
