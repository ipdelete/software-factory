# Prompt: Customize Program Template

You are customizing `templates/program-template.md` into a repo-specific
`program.md`.

## Inputs

Read:

- `templates/program-template.md`
- the repo PRD
- architecture docs
- safety/risk docs
- development standards
- agent instructions
- existing repo structure
- existing scripts and CI, if any

## Task

Generate `program.md` for this repository.

## Rules

- Preserve invariant factory law unless it conflicts with repo docs.
- Replace placeholders with repo-specific terms.
- Do not invent product capabilities not supported by docs.
- Identify the primary playable user journey.
- Define the first acceptance command, API request, UI flow, or artifact-producing interaction.
- Define domain-specific non-negotiables.
- Define the product boundary and keep factory automation outside the product surface.
- Define initial user-journey epics.
- Define test and eval expectations from the stack, risk, and architecture.
- Define autopilot stop conditions, including domain-specific danger zones.
- List unresolved documentation gaps and assumptions.
- Keep the result actionable. Do not produce consultant soup.

## Required output

Write a complete `program.md` suitable for committing to the target repo.

Also provide a short review note listing:

- source docs read,
- unresolved assumptions,
- docs that appear stale or incomplete,
- recommended first three issues,
- whether the repo is ready for autopilot or needs conductor-mode clarification.
