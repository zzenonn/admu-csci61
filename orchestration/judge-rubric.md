# Judge rubric — csci61-deck-rubric-v3

Audience: Undergraduate computer security students. Prerequisites: No formal prerequisites were supplied; recommend basic Python, HTTP, operating systems and networking. Deck 06 uses concepts from 03, 04 and 05.

Calibration record: Textual anchors in orchestration/judge-rubric.md; Q12 (2026-12-20) selects the rendered calibration examples at production preflight, before production review.

The following anchors are proposed local conventions. At production preflight (Q12), have the author resolve an acceptable example, an unusual acceptable example, a borderline case and a clear failure. Freeze those examples and the rubric. Judge the stated outcome, allowing alternative compositions that meet it.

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
| Depth | Each required topic against the outline | Enough explanation and examples support the outline's learning purpose | A topic is named but its required mechanism is absent |
| Evidence integrity | Dated/historical/empirical claims and assets | Exact claims trace to dated sources or actual runs | Invented output, unverified identification or unsupported absolute |
| Sequence | Concepts, prerequisites, handoffs and notes | Prerequisites precede dependent ideas and examples support objectives | An unexplained term prevents following the reasoning |
| Preservation | Every baseline item and repair diff | Required meanings, selected assets and ordering are accounted for | A repair removes a required caveat or silently substitutes an asset |
| Practical and companion | Every deck's notes; labs where required | Notes follow the slides; literal steps match observed evidence | Notes disagree with a slide or claim an unrun command succeeded |
| Presented material (DD-09) | Every slide/state, speaker note and companion entry | Material is explained, demonstrated or discussed by the instructor; labs and the notebook are named with their paths and coverage | A slide or note asks students to answer, predict, compare, decide, discuss, reflect, run or submit anything, or restates a lab task list |

Both judges receive rendered slides. The academic packet additionally includes outline, content plan, speaker/lecture notes, sources, source mapping and lab transcripts.

## Report contract

Each report identifies run, candidate, role/session, fresh read-only status, artifact hash, spec/coverage hash, policy/routes/rubric hash and evidence-manifest hash. Each assigned scenario and dimension receives its scope IDs, verdict, rating where applicable, evidence references and rationale.

A finding names the requirement/scenario, slide/state/element, defect, severity, blocking status, observed evidence and repair intent. `UNKNOWN` requests specific missing evidence. An empty findings list is not proof of complete evaluation. The orchestrator validates exact assignment coverage and identities before using the report.

The two initial passes do not see one another's reports. A bounded adjudicator may receive conflicting reports and the same frozen evidence; retain both originals. Report unresolved disagreement instead of repeatedly rerunning a judge. Judges evaluate candidate scopes; the orchestrator records run-close evidence after the terminal decision.

## CSCI 61 proposed calibration anchors

These textual examples are proposals for Q12. No rendered anchor or judge run is claimed.

| Anchor | Concrete example | Expected interpretation |
|---|---|---|
| Acceptable | A labelled application diagram separates untrusted retrieval, model output, application authorization and a limited tool. Its actual text pairs meet 4.5:1 and meaningful strokes 3:1. | Readability and boundary explanation meet 3 when the full render and sources support the diagram. |
| Unusual acceptable | The same direct/indirect comparison uses two sequential full-screen diagrams with matching labels instead of side-by-side panels. | Accept if the prior state introduces the comparison and the sequence preserves all relationships. Layout preference alone is not a defect. |
| Borderline | All ten OWASP names are visible but their required meanings/examples are missing. | D06-04 and academic depth fail; coverage of names alone is insufficient. |
| Clear failure | A slide says a valid C2PA signature proves that a depicted event happened, or a signature-demo result is declared verified without recorded execution. | Correctness/evidence integrity fail; a mandatory failure cannot become an allowed P2. |

Preservation accounts for every baseline concept, example, caveat, visual meaning and practical outcome through the candidate or an explicit author-visible disposition. Rebuilds may change slide structure; missing required meaning remains a failure. Every rebuild produces a complete companion and every revision completes it. An unreadable asset, missing companion or missing required slide is not optional. Required missing content remains in the expected assignment. New 09 must contain no AI teaching; new 10 must contain no new prompt/tool-call logging; 03 must retain its existing threat-agent/vector structure.

The academic judge must check edition consistency between 05/06, ISO/EU evidence under Q11, the bounded signature/C2PA claims, and actual recorded execution of the complete 07 and 08 demonstration notebooks with every slide demo and its invariant (R17), and of the 11 demos/Lab 08 with The Sleuth Kit and Autopsy on the identified evidence image. For 07/08 the judge also checks the shared coverage map (`content-pack/decks/07-08-coverage-map.md`), the attack-demo invariants, and, for 08, the hidden PQC slides against `content-pack/decks/08-pqc-background.md` and the notes that carry their content for PDF readers. No source’s extra recommendations expand the approved curriculum.

The 2026-12-20 academic additions apply to 03, 04 and 06:

| Scope | Acceptable evidence | Concrete failure |
|---|---|---|
| D03 payment risk case | EMV-RP section citations support every technical/disclosure fact; exact speaker/source attribution distinguishes reported speech and secondary public statements; paper-time status and later uncertainty are explicit | A company transcript is invented, BBC's Apple quotation is presented as a direct Visa quotation, a technical claim relies on news, or present fix status is asserted without primary evidence |
| D03 risk analysis | Case follows responses and residual/acceptable risk; the lecture explains likelihood/impact, controls, residual risk and response options from both stakeholders' positions; financial transfer and remaining user costs are distinguished | Severity is treated as probability, control effectiveness or universal reimbursement is assumed, an actual internal register/motive is invented, protocol fields/message contents/attack steps replace the risk discussion, or a student activity, risk-register exercise or discussion prompt is added |
| D04 Secure Access and operational IAM | All named models/MFA survive; title/duplicate dispositions are mapped; lifecycle and reviews precede conceptual federation with accurate roles, SSO/PAM and a 05 JWT link | A model disappears, MFA retains the wrong title, mover/leaver access persists without explanation, OAuth is taught as end-user authentication, or every token is assumed to be a JWT |
| D04/D06 placement | 04 teaches general principles with no AI content; B04/B06 apply all four moved outcomes, including independent authorization and absent/denied approval paths, with a backward reference | AI teaching remains in 04, a moved outcome is omitted, or model-generated approval grants access |

R12 (2026-12-20, course author) applies DD-09 to all eleven decks: both judges treat any task, question or prompt addressed to students in slides, speaker notes or the companion as a blocking finding. The visual judge reads rendered text; the academic judge also reads notes and the companion and checks each inventoried baseline ask's R12 disposition. Subject-matter questions explained in place are content.

No new acceptance run is implied by this rubric revision. The 09 change and its assignments remain for the separate redesign; the 04 source map records the SSO/PAM handoff.

01–03 are the first production batch (R16), followed by lecture-only 06. Check each complete source-item map and companion before author review; the remaining schedule follows that review. Execution mismatches in 08/11 route to content writer or builder, with paired artifact/notes repairs and full affected-path reruns.

Planning has no candidate, report hash, rating or acceptance verdict. This rubric describes future evaluation only.
