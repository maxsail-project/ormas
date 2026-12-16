# Start or resume an ORMAS Issue

This workflow begins with read only analysis. It does not authorize implementation, Issue mutation, or Git actions; [AGENTS.md](../../AGENTS.md) governs authority.

1. Read the Issue and relevant comments, then verify the branch, HEAD, working tree, existing experiment records, relevant accepted documents through [the current index](../current/index.md), and any implementation or tests. Distinguish delivered, reported, verified, accepted, and published states. Record access limits.
2. State the actual problem and evidence, proposed objective, baseline, scope, explicit exclusions, material open decisions, impact (Low, Medium, High), and one next coherent increment. Mark source claims and assumptions. Do not turn adjacent research ideas into scope.
3. For a new or revised Issue, use the [increment form](../../.github/ISSUE_TEMPLATE/research.yml) or [Epic form](../../.github/ISSUE_TEMPLATE/epic.yml) and the [Issue conventions](../playbook.md#issue-intake-and-tracking). Use the same headings for connector/API creation. Record preparation status, baseline, closed and open decisions, acceptance and experiment or test strategy, documentation impact, branch strategy, Git responsibilities, and source rights. Search for existing work before creating new Issues. `Ready for implementation` means the preparation fields and decisions are complete; the owner still authorizes implementation.
4. After an authorized mutation, verify the saved `[#ID]` title, primary and applicable transverse labels, sections, status, and references. For an Epic, verify the checklist and reciprocal links; do not claim native sub-issues if the available integration cannot create them. Report any mismatch or access limit.
5. When the owner approves a defined increment, present a filled [handoff](implementation-handoff.md) before implementation. Otherwise report the missing decision or evidence and stop before the affected modification.

GitHub Issues are the sole operational backlog. The [roadmap](../../ROADMAP.md) remains directional.
