# Adoption Guide

Use this when bringing the software factory into a new repo.

## Step 1: Prepare product docs

At minimum, create or identify:

- PRD
- architecture overview
- development standards
- safety/risk notes
- artifact, schema, API, or interface docs when applicable
- agent instructions when agents are part of the workflow

Weak docs produce weak programs. Shocking, but apparently still worth saying.

## Step 2: Generate program.md

Use `prompts/customize-program.md` with `templates/program-template.md`.

The generated `program.md` should define:

- product success condition,
- first playable workflow,
- source docs,
- product boundary,
- non-negotiables,
- user-journey backlog shape,
- tests and evals,
- ADR rules,
- merge gates,
- autopilot budget and stop conditions.

## Step 3: Review program.md before issue generation

Use `prompts/review-program.md` and `checks/program-lint-rules.md`.

Do not let an agent generate a large backlog from an unreviewed program. That is
how you manufacture busywork at industrial scale.

## Step 4: Generate initial backlog

Use `prompts/generate-backlog.md`.

Bias toward thin vertical slices. Horizontal substrate work is allowed only when
it clearly unlocks a named user journey step.

## Step 5: Install process templates

Copy or adapt:

- `templates/issue-template.md`
- `templates/pr-template.md`
- `templates/adr-template.md`
- `templates/review-checklist.md`

## Step 6: Run the factory loop

Work one issue at a time:

```text
issue -> branch -> implementation -> tests -> PR -> review -> fixes -> merge -> cleanup -> retro
```

## Step 7: Automate recurring review comments

When a review rule repeats, turn it into a check:

- formatting,
- lint,
- tests,
- schema validation,
- secret scanning,
- ADR presence checks,
- docs-updated checks,
- live action blockers.

Prose is a starting point. Automation is the floor bolt.
