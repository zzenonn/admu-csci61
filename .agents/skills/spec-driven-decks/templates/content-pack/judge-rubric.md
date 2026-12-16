# Judge rubric — {{review.rubric_version}}

Audience: {{series.audience}}. Prerequisites: {{series.prerequisites}}.

Calibration record: {{review.calibration_record}}.

The following anchors are proposed local conventions. Before the pilot, have the author resolve an acceptable example, an unusual acceptable example, a borderline case and a clear failure. Freeze those examples and the rubric. Judge the stated outcome, allowing alternative compositions that meet it.

## Rating and verdict

Use 1 for unusable/false, 2 for a material gap needing repair, 3 for acceptable and 4 for unusually effective. Three satisfies that dimension; any clear findings still enter the repair loop. A mandatory dimension below 3 produces `FAIL` with a blocking finding; missing evidence produces `UNKNOWN`. `NOT_APPLICABLE` needs the frozen rule and a scope-specific reason. Requirement verdicts do not need a numeric score.

P0 is a critical falsehood or unusable artifact. P1 means a learner would learn a wrong concept or the slide is visibly broken through overlap, unreadable text or missing content. P2 covers accepted introductory simplifications, rare edge cases and missing hedges. P3 is an optional enhancement. Apply these anchors to the approved audience and scope. Record mandatory failures separately: they block acceptance regardless of severity.

Count one underlying defect once even when several judges report it or cite different criteria. Retain every report reference, affected requirement/scenario and slide ID. A defect affecting several slides counts once for the deck and once on each affected slide. The loop repairs every clear fix within scope, including factual corrections, wording hedges, slide/notes mismatches and layout or wrapping defects; use the termination policy for remaining P2s after acceptance.

## Visual judge

| Dimension | Scope | Acceptable anchor (3) | Concrete failure |
|---|---|---|---|
| Readability | Every required slide/state, including code/tables/credits | Required information is legible at approved sizes and clear of clipping | A code line or label is obscured or below its floor |
| Hierarchy | Each slide in its narrative role | Main message and support are distinguishable | Several unrelated messages compete for attention |
| Composition | Every slide and relevant neighbours | Grouping, spacing and alignment clarify relationships | Arrangement hides a relationship or impedes reading |
| Figure communication | Included/required figures and reveals | Data, labels and encodings explain the intended comparison | Missing labels, misleading scale or unexplained reveal |
| Theme/accessibility | Each slide and deck comparison | Resolved theme values, contrast and redundant encodings hold | A required distinction depends on colour alone |
| Teaching sequence | Teaching sequences and whole deck | Pacing, transitions and visual explanations support the purpose | A reveal or cumulative density prevents comprehension |

Inspect full-resolution images, sequence frames and interaction evidence; use contact sheets additionally for coherence. A cover or divider needs no arbitrary diagram or worked example.

## Academic judge

| Dimension | Scope | Acceptable anchor (3) | Concrete failure |
|---|---|---|---|
| Correctness | Claims, examples, diagrams, practicals and notes | Terms, mechanisms and caveats are accurate | A central explanation is false or misleading |
| Depth | Each required topic against the outline | Enough explanation and examples support the audience task | A topic is named but its required mechanism is absent |
| Evidence integrity | Dated/historical/empirical claims and assets | Exact claims trace to dated sources or actual runs | Invented output, unverified identification or unsupported absolute |
| Sequence | Concepts, prerequisites, handoffs and notes | Prerequisites precede dependent ideas and examples support objectives | An unexplained term prevents following the reasoning |
| Preservation | Every baseline item and repair diff | Required meanings, selected assets and ordering are accounted for | A repair removes a required caveat or silently substitutes an asset |
| Practical and companion | Every deck's notes; labs where required | Notes follow the slides; literal steps match observed evidence | Notes disagree with a slide or claim an unrun command succeeded |

Both judges receive rendered slides. The academic packet additionally includes outline, content plan, speaker/lecture notes, sources, source mapping and lab transcripts.

## Report contract

Each report identifies run, candidate, role/session, fresh read-only status, artifact hash, spec/coverage hash, policy/routes/rubric hash and evidence-manifest hash. Each assigned scenario and dimension receives its scope IDs, verdict, rating where applicable, evidence references and rationale.

A finding names the requirement/scenario, slide/state/element, defect, severity, blocking status, observed evidence and repair intent. `UNKNOWN` requests specific missing evidence. An empty findings list is not proof of complete evaluation. The orchestrator validates exact assignment coverage and identities before using the report.

The two initial passes do not see one another's reports. A bounded adjudicator may receive conflicting reports and the same frozen evidence; retain both originals. Report unresolved disagreement instead of repeatedly rerunning a judge. Judges evaluate candidate scopes; the orchestrator records run-close evidence after the terminal decision.
