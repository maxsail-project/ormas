# ORMAS agent instructions

ORMAS is experimental research. This file is the mandatory entry point for AI agents. This repository's initial documentation foundation is an explicitly authorized bootstrap exception; future work follows the normal approval route below.

## Reading and authority

1. `AGENTS.md`: operating rules, authority, and safeguards.
2. [`docs/ai-development-guidelines.md`](docs/ai-development-guidelines.md): stable engineering and research principles.
3. Relevant accepted current contracts or research protocols selected through [`docs/current/index.md`](docs/current/index.md).
4. The explicit, approved Issue, experiment, or task delta.
5. Implementation, tests, and experimental artifacts: evidence of what occurred.

Historical decisions, completed experiments, source articles, and earlier conversations provide provenance, not current requirements. Read only sources relevant to the task. Reconcile the approved delta with the baseline before editing. Stop and report a material conflict, missing authorization, or unresolved decision before the affected modification.

## Authority and scope

The project owner decides scope, research priorities, material decisions, implementation authorization, acceptance, Git integration, release identity, and publication. An open Issue or `Ready for implementation` status alone grants no authority. Technical access never grants permission. Use [the Issue start workflow](docs/workflows/change-issue.md) for analysis and [the handoff template](docs/workflows/implementation-handoff.md) for approved implementation. This bootstrap increment has no Issue number; do not invent one.

Prefer bounded experiments over product features. Do not select a production architecture or implement computer vision before a relevant hypothesis and experiment are approved. Preserve original evidence and uncertainty. Never treat missing observations as confirmed boat identity, a clear start, or an infringement. Race officials retain sporting authority. Do not claim World Sailing recognition.

## Issue conventions

Before an authorized Issue creation or update, read the applicable [Issue form](.github/ISSUE_TEMPLATE/research.yml) or [Epic form](.github/ISSUE_TEMPLATE/epic.yml) and the [Issue conventions in the playbook](docs/playbook.md#issue-intake-and-tracking). Use the same Markdown headings for connector/API creation. Verify the assigned number, final title, labels, applicable links and saved content after mutation. Disclose unsupported metadata operations instead of claiming native relationships or inventing labels. This does not grant authorization for Issue or Git mutations.

## Review and records

Use proportionate validation. An implementation agent must not be its sole reviewer or approver. When supported, give a separate reviewer the actual diff and evidence. Record the execution mechanism, model, and effort actually used, or state that they could not be verified. Report performed checks separately from reported or independently verified evidence. Keep durable decisions and results in the appropriate repository record or authorized Issue, not in private chat alone. Follow [the research methodology](docs/research/research-methodology.md) for experimental claims and media rights.

## Git and publication safety

Ordinary delivery is human controlled. Unless separately authorized, do not stage, commit, push, merge, create branches, change refs, tag, publish, mutate Issues, or change repository settings. Never stage broadly; when authorized, use exact paths. Suggest English Conventional Commit subjects in the form `type(scope): description`; add `Ref: #N` only for an actual approved Issue. TackBar's continuous delivery and release automation are not active here. Do not edit TackBar.
