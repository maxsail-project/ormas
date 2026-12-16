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

Keep durable decisions in repository records or authorized Issues. Reconstruct the baseline anew in later sessions; previous private conversations are not an authority source. Ordinary Git actions remain human controlled.
