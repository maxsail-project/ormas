# Implementation handoff and report

Use these blocks for an approved implementation or experiment increment. Fill every field, using `None` when appropriate. Link source documents rather than copying them. [AGENTS.md](../../AGENTS.md) controls authority; this template grants none. Present the handoff before delegating, and give the implementation agent the same text.

## Handoff

```markdown
- Issue / increment:
- Verified baseline SHA:
- Readiness (status, approval, open decisions):
- Delta and acceptance criteria:
- Constraints and non-goals:
- Authorized documentation:
- Delivery mode:
- Branch and reason:
- Git responsibilities:
- Impact:
- Execution mechanism:
- Model, effort, and reason:
- Test and experimental validation strategy:
- Regression scope:
- Stop conditions:
- Suggested commit: `type(scope): description` (add `Ref: #N` only for an actual approved Issue)
```

## Report

```markdown
- Changed files (`git status --short`):
- Branch used and reason:
- Completed work:
- Reported evidence (implementer):
- Independently verified evidence (reviewer, actual diff, findings):
- Checks on final state; checks not run:
- Model, effort, and mechanism actually used (or not verifiable):
- Dependencies or research materials added:
- Assumptions and unresolved findings:
- Suggested commit:
- Exact-path Git commands for human review (not run):
```

The project owner accepts the result. Passing software checks does not prove a research hypothesis. Do not present an unavailable independent review as completed.
