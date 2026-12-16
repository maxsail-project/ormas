# AI development and research guidelines

These are ORMAS's stable principles. [AGENTS.md](../AGENTS.md) governs authority and Git actions; [the current index](current/index.md) routes to accepted contracts and protocols. [The playbook](playbook.md) explains collaboration.

## Research first

Begin with a falsifiable question and the least complex experiment that can answer it. Separate analytical calculations, simulation, controlled laboratory tests, controlled real world tests, and real regatta validation. A synthetic result cannot establish real world recognition. Record dataset provenance, conditions, negative cases, uncertainty, limitations, and reproducibility. Rejected hypotheses can be successful experiments. Do not present candidate targets, manufacturer claims, or working code as validated ORMAS performance.

Prioritize incorrect identity and false confidence as well as misses. Evaluate occlusion, viewing angle, motion, heel, reflections, weather, focus, compression, synchronization, dataset bias, and leakage between training and evaluation. Use blinded or independent review of ambiguous cases where practical. Preserve raw evidence references and abstain when evidence is insufficient. A missing detection is not proof of a clear start.

## Engineering after evidence

Use small, readable, testable changes and replaceable components. Select a technology or architecture only after a demonstrated need and approved decision. Keep source acquisition, observations, identity inference, evidence, and official decisions conceptually distinct. Do not import TackBar's product model, stack, infrastructure, or release machinery. Prefer open and affordable tools, but check license, offline use, and operational terms before relying on them. Validate algorithms on held out real data before claiming operational capability.

## Documentation and validation

`README.md` introduces the project; `ROADMAP.md` states direction; Issues hold pending and approved work; `docs/current/` holds accepted current contracts or protocols; decision records preserve rationale; experiment records preserve methods and outcomes; a future changelog records published releases. Do not duplicate an Issue backlog in documents. When an approved increment changes a current contract, update the affected code, relevant checks, and authoritative document together. Preserve historical decisions and experiments. Do not update release notes or versions merely because work was implemented.

Run checks in proportion to impact and distinguish completed work from verified experimental evidence. Do not commit large datasets, proprietary media, or recordings without a storage, licensing, and privacy decision. See [the experiment workflow](workflows/experiment.md).
