# Research methodology

This is the current ORMAS experiment protocol. Each experiment has a unique `EXP-NNN` identifier and a linked Issue when one exists. Record the plan before collecting results where practical. An approved experiment is bounded by its stated scope; a theme in the roadmap is not authorization.

## Experiment record

Record: research question; falsifiable hypothesis; experimental scope and exclusions; equipment, configuration, and software versions; dataset provenance and collection permissions; method and reproducibility instructions; independent variables and controls; metrics and acceptance criteria; raw evidence references; results; limitations and threats to validity; conclusion; and recommended next step. Record deviations from the plan. Preserve negative and ambiguous cases. Do not commit large or restricted media by default.

Classify the evidence level explicitly: **analytical calculation**, **simulation**, **controlled laboratory test**, **controlled real world test**, or **real regatta validation**. State the population and conditions. Synthetic and training data results do not stand in for held out real data. Separate training, tuning, and evaluation sets by recording or event where leakage might occur. Record the annotation process and disagreement or uncertainty where identity ground truth is contested.

## Measures and safeguards

Define the unit of analysis and ground truth before reporting percentages. For optical identification, consider correct identities, misses, wrong identities, abstentions, detection distance, viewing angle, occlusion, lighting, motion, image quality, and time to usable evidence. Report denominators and uncertainty; stratify by conditions where sample size permits. Record synchronization uncertainty when relating footage to a start signal or another camera. Compare against conventional committee identification under matched conditions where feasible. A false confident identity is a distinct and serious error; insufficient evidence requires an indeterminate result. Detection of a marker does not itself establish hull position or an infringement.

Before photographing or publishing people, boats, registration records, or video, establish organizer permission, participant notices where applicable, privacy handling, retention, and publication rights. Keep raw media access controlled. Check third party licenses before distributing datasets or incorporating a detector. Record enough metadata and immutable evidence references for another reviewer to reproduce the analysis without putting restricted material in Git.

Conclude with exactly one result classification: **Validated**, **Partially validated**, **Rejected**, or **Inconclusive**, limited to the preregistered hypothesis and evidence level. Completing an experiment whose hypothesis is rejected is a useful result. Never upgrade a claim because the implementation passes tests. Use [the experiment workflow](../workflows/experiment.md) for execution and review.
