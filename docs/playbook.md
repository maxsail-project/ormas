# ORMAS collaboration playbook

This is the shared method for a bounded research or engineering increment. It grants no permissions. [AGENTS.md](../AGENTS.md) owns agent safeguards; [guidelines](ai-development-guidelines.md) own stable principles; [the current index](current/index.md) routes accepted contracts and protocols.

## Responsibilities

The project owner decides priorities, scope, material questions, authorization, acceptance, Git integration, and publication. The analysis and research assistant reconstructs evidence and proposes a testable next step. The implementation agent executes an approved delta and reports actual checks. A separate reviewer inspects the resulting diff, evidence, and scope when the environment supports one. Release preparation and publication are future specialist responsibilities; neither follows automatically from implementation.

## From question to accepted result

1. Start with [a read only Issue diagnosis](workflows/change-issue.md). Confirm branch, HEAD, working tree, relevant sources, existing experiments, and delivered work. Separate verified facts, source claims, assumptions, and proposals.
2. Record a bounded Issue or experiment proposal. Before implementation, establish the problem and objective, verified baseline, approved scope and non-goals, closed material decisions, acceptance criteria, validation and documentation impact, impact class, branch strategy, and Git responsibilities. `Ready for implementation` describes preparation; the owner's request authorizes action.
3. Present the filled [implementation handoff](workflows/implementation-handoff.md) when implementation is approved. Choose the simplest mechanism and proportionate model and effort; record the choice. Use independent implementation and review contexts when supported, with specific tasks and evidence. Do not duplicate work merely to use an agent.
4. Implement only the approved delta. For research, prerecord the method where practical and follow [the experiment workflow](workflows/experiment.md). Keep unfavorable results and limitations. Update accepted documentation with any approved contract change.
5. Inspect the actual diff and run relevant checks. Report what the implementer claims separately from what a reviewer verifies. The owner accepts or requests a bounded correction. Acceptance, Issue closure, release publication, and real world validation are distinct events.

## Issue intake and tracking

Use the [research or engineering increment form](../.github/ISSUE_TEMPLATE/research.yml) for ordinary Issues and the [Epic form](../.github/ISSUE_TEMPLATE/epic.yml) for a bounded milestone that tracks several work packages. When creating through a connector or API, use the same section headings in Markdown. Keep English titles and content. Do not duplicate the operational backlog in documents.

- After GitHub assigns the Issue number, set the title to `[#ID] Short English title`. Use the real assigned ID, not a predicted number. Epics follow the same convention. Do not duplicate the product name in every child title when its label and parent already identify it.
- Apply one primary thematic label from the repository's existing taxonomy: `Optical Identification`, `Optical Infrastructure`, `Communications`, `Computing Infrastructure`, `Operational Infrastructure`, `Research & Validation`, or `ORMAS Race`. Use `ORMAS Race` for the application work packages, including the manual countdown design; use the other categories for the relevant independent research/infrastructure work. Add `Epic` for milestone tracking and `bug` when applicable. Preserve relevant transverse labels. Do not use labels to duplicate readiness, priority, or release assignment. Any taxonomy changes require owner approval; verify actual label availability.
- Record preparation status separately from authority: `Pending / proposed exploration`, `Pending product decision`, or `Ready for implementation`. State unverified baselines and unresolved decisions honestly. Readiness requires the applicable baseline, bounded scope, resolved material decisions and verifiable acceptance criteria; neither readiness nor an open Issue authorizes work.
- An Epic records a shared objective, scope, exclusions, linked packages, dependency map and overall acceptance. Link child Issues back to the Epic and relevant decision registers. Prefer native GitHub sub-issues when available; otherwise use a checklist of Issue references and reciprocal links, explicitly identifying the limitation. Reuse an existing Issue where appropriate; do not duplicate scope or implementation. An Epic does not supersede each child Issue's acceptance or authorization.
- After any authorized create/update, re-read the saved Issue and verify title, primary/transverse labels, required headings, status, scope and links. Verify Epic checklist and child references. If the connector cannot set required metadata or native relationships, report what is missing and how it can be resolved. Do not claim a metadata operation succeeded without evidence.

Keep durable decisions in repository records or authorized Issues. Reconstruct the baseline anew in later sessions; previous private conversations are not an authority source. Ordinary Git actions remain human controlled.
