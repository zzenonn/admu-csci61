# Design: Rebuild 03 Risk and Threat Modeling

## Context

BASE-03 contains 47 source slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. The deck was converted from PowerPoint. See proposal.md for the rebuild decision. Source identities and hashes are confirmed in `content-pack/baseline-verification.md`; they establish preservation inputs, with no inherited acceptance verdict.

## Goals / Non-Goals

Goal: Create a fresh content plan and editable deck that preserves conceptual coverage, integrates the approved examples and ships with a full companion. Shared standards govern the whole result.

This authorization is planning only: one writer, no subagents, construction, rendering, judges, labs or servers. Future production follows an assigned run and budget. Additional subject matter needs a dated author decision.

## Decisions

Use rebuild mode under R03 (2026-12-16, course author). Reconstruct the slide sequence and visual explanations from the source concepts in a fresh design. Source slide numbers below are anchors for coverage. A new slide structure may split or combine material while preserving prerequisites and the approved teaching progression.

Retain risk/assets, threat modeling, agents, aggregation, impact, attack surfaces, assessment/registers, responses, controls and residual risk. Integrate ATLAS with methodologies; prompts, documents, tools and model files with attack surfaces; phishing, voice/video deepfakes and impersonation with the existing agent/vector content.

Resolve the duplicate cover heading; preserve accidental, structural and environmental threat agents and the existing RASQ social-engineering vector.

R06 (2026-12-20, authority course author) adds the Apple Pay Express Transit/Visa case after risk responses and inherent/residual/acceptable risk, before the recap. Follow the case sequence in `content-pack/decks/03-risk-threat-modeling.md`: documented outcome, attributed positions, then the risk/control comparison. Use EMV-RP as the primary source for every technical/disclosure claim, citing Sections I, IV-B–E, IV-G and IX. VISA-BBC-2021 supplies only explicitly labelled secondary public statements from 30 September 2021.

Separate the paper's observations, reported company positions and the lecture's interpretation of a risk-acceptance decision. The paper reports a High severity issue and unflagged repeated tests; neither fact establishes real-world incidence. Visa's public assessment of scale supports the lecture's explanation of low assessed likelihood; no internal risk calculation or motive is asserted. Section IV-E is reported speech, not a verbatim company transcript. Quote short source excerpts with that attribution. BBC's zero-liability quotation is Apple's description of Visa's policy. Date the absence of a deployed fix to the paper's writing; later status remains unverified.

Map likelihood × impact, accept/mitigate/transfer/avoid, inherent/residual/acceptable risk and compensating controls. Fraud checks are an asserted control with contrary test observations. Dispute handling and remote lock are analytical control candidates whose exact operation/effectiveness remains unverified by the permitted case evidence. Financial transfer through zero-liability and chargebacks changes who bears a loss; it does not remove the vulnerability or the cardholder's time, stress and disputed-charge burden. Do not assert a universal reimbursement guarantee, specific chargeback allocation or actual fraud payout. Compare the paper's Mastercard/Samsung results as evidence that mitigation was feasible for this issue.

The lecture explains how likelihood changes as attacks become cheaper or more widely known, how stakeholder costs differ, and how ownership split across parties can leave a risk unresolved. No numeric likelihood or predetermined corporate motive is supplied.

R11 (2026-12-20, authority course author) removes the earlier two-perspective risk-register activity. The case is lecture material only: no student activity, risk-register exercise, discussion prompt or seatwork. D03-08 is retired without reusing its ID; labs and activities are planned separately. R12 (same date and authority) extends this to the whole deck under DD-09: the lecture explains the decision and its analysis and never asks students to evaluate it. The baseline inventory found no student-directed wording in BASE-03; the DREAD questions on p18 are assessment criteria and stay as content.

The content plan uses an editable stakeholder/control comparison. Technical detail stays at abstract/introduction level: no protocol fields, message contents, attack steps or practical demonstration. Every eventual slide and companion entry maps to D03-06/D03-07 and the claim records; the case is an applied part of the existing risk sequence.

Before construction, inventory each baseline concept, example, caveat, visual relationship and practical outcome. The content-preservation map records source deck/slide/item, disposition (keep, move, correct or approved replacement/removal), reason, supporting evidence, author authority where required, and destination slide/state plus companion heading. Every baseline item remains visible to author review. R03 covers clear source-backed factual corrections; scope changes or uncertain semantic removals enter the question register. Missing required material blocks acceptance.

Create one canonical content plan with stable new IDs, beat, kind, kicker, assertion, teaching text, visual intent, sources, speaker notes, requirements and takeaway. Write the lecture companion in that same order during the rebuild. Keep historical source IDs in the map. The source count is a preservation inventory, not a target slide count.

Use the pinned DISCS theme `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed title-bar contrast is `#FFFFFF` on `#0077A3`, 5.039:1; every actual pair needs evidence. Resolve source editions under Q11 before dependent production. The profile, routes, budgets and asset rule are answered (Q12–Q14, Q18; R16, 2026-12-20); calibration examples are selected at production preflight. Class-time pacing stays Q15b.

## Risks / Trade-offs

Omitted concepts during recomposition → account for every source item before build and check the complete coverage map during each review. Inherited errors → verify original claims and record paired corrections in slides and notes. Embedded assets → Q18 (R16) reuses no old-deck image or embedded asset: redraw each diagram natively as editable Bento shapes, preserving its meaning, and record other images as not used. Dense sections → split into additional slides at the approved type sizes.

## Migration Plan

This is the first production pilot. Deliver the complete rebuild, companion, preservation map and review evidence for author review before the remaining deck schedule is set. Deck 06 follows.

The supervisor applies the exact source-to-future path map once where numbering changes. This run will own `slides/03_risk_and_threat_modeling.bento.html`, `notes/03_risk_and_threat_modeling.md`, its editable plan/assets, fresh screenshots and D03 verification rows. Prior run and selected evaluated candidate: none supplied. The integrated source base is a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e; the future production branch/worktree and evidence directory are assigned before launch under the revision brief. Retain superseded evidence and the source baseline; no teaching-file move occurs in this planning pass.

## Execution and verification

All six shared capabilities and D03 requirements apply. Expand `orchestration/verification-scopes.yaml` from the complete source inventory and planned units to actual slide/state IDs, claims, figures and companion entries. Build and render commands come from the `tools/loop/` harness selected under Q13 and are recorded at production preflight. Planning validation is `openspec validate --all --strict`.

Repair every clear finding within scope, including P2s with P0/P1s. Route semantic/coverage/notes findings to the content writer and layout/runtime findings to the builder, with mixed findings to content first. Correct the plan, slides, speaker notes and companion together and check neighbours for the same claim. Count each underlying defect once across judges and retain all affected IDs. Available missing evidence goes to its assigned verifier before escalation.

Follow `orchestration/termination-policy.yaml` including its single `final_p2_pass` after acceptance. Approved Q14 totals are 48 invocations, five main-loop repair rounds, 90 minutes and a ten-minute action limit, with six invocations/ten minutes reserved for that pass and one invocation/five minutes for goldfish/reporting inside them. Freeze approved values before launch. Retain the accepted candidate unless all final-pass keep conditions pass; record checks, targeted fresh reviews, selected deliverable and unfinished clear fixes with stopping bounds. Goldfish follows the selected deliverable after repairs close and is report-only. Author questions cover only scope/spec changes, versions/tools, licensing, contradictory rules or evidence the run cannot produce.

## Open Questions

Q11 and Q15b remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 affects only the lab index and remains outside this deck’s content work. The author has answered rebuild, notes, cover/title, inherited-correction and overlap scope choices; those are implementation responsibilities rather than new permission requests. Production authorization remains separate from this planning approval.
