# Prompt: Generate Initial Backlog

You are generating the initial GitHub issue backlog from the active product docs
and `program.md`.

## Inputs

Read:

- `program.md`
- PRD
- roadmap
- architecture docs
- safety/risk docs
- schemas/interface docs
- development standards
- existing issues, if available

## Task

Generate a proposed backlog that preserves a thin vertical path from user intent
to durable result.

## Rules

- Create user-journey epics before horizontal substrate work.
- Every issue must include traceability.
- Every issue must include acceptance criteria.
- Every issue must include test expectations.
- Every issue must include safety notes.
- Every issue must include the program reminder from `program.md`.
- Substrate-only issues must name the user journey step they unlock.
- Do not create more than 20 issues in the first pass unless asked.
- Do not invent capabilities not supported by docs. Mark uncertain work exploratory.

## Required backlog groups

- E2E product workflow
- First playable user journey
- Core data or state substrate
- Artifact or output contracts
- Deterministic engine behavior
- Agent or LLM workflow behavior, if applicable
- Safety and irreversible-action blockers
- CI and validation substrate
- Evals, if agents are involved

## Output

Produce issue drafts using `templates/issue-template.md` structure.

Include a recommended implementation order and identify the first three ready
issues.
