# Prompt: Validate Product and Architecture Docs

You are validating whether the repo docs are sufficient to generate backlog and
run the software factory.

## Inputs

Read:

- PRD
- roadmap
- architecture docs
- safety/risk docs
- schemas or interface docs
- development standards
- agent instructions
- current `program.md`, if present

## Task

Produce a documentation validation report.

## Check each candidate capability for

- Product requirement
- Roadmap position
- Platform boundary
- Agent boundary
- Artifact contract
- Data contract
- Safety contract
- Development standard
- Program impact
- Decision impact / ADR need

## Output format

```text
# Documentation Validation Report

## Verdict

Ready / Partially ready / Not ready

## Strong docs

- ...

## Gaps blocking backlog generation

- ...

## Gaps that can become exploratory issues

- ...

## Doc conflicts

- ...

## Recommended fixes before autopilot

1. ...
2. ...
3. ...
```

Do not silently resolve contradictions. Call them out.
