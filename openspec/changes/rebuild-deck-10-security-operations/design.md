# Design: Rebuild 10 Security Operations

## Context

BASE-09 contains 35 source slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. The deck was converted from PowerPoint. See proposal.md for the rebuild decision. Source identities and hashes are confirmed in `content-pack/baseline-verification.md`; they establish preservation inputs, with no inherited acceptance verdict.

Incoming R18 handoff from 09: monitor and maintain its network/edge controls, triage their alerts and coordinate incident response. The closing retailer case motivates operating controls and responding to warnings. This is a connection to the existing 10 content, not a new topic or practical.

## Goals / Non-Goals

Goal: Create a fresh content plan and editable deck that preserves conceptual coverage, integrates the approved examples and ships with a full companion. Shared standards govern the whole result.

This authorization is planning only: one writer, no subagents, construction, rendering, judges, labs or servers. Future production follows an assigned run and budget. Additional subject matter needs a dated author decision.

## Decisions

Use rebuild mode under R03 (2026-12-16, course author). Reconstruct the slide sequence and visual explanations from the source concepts in a fresh design. Source slide numbers below are anchors for coverage. A new slide structure may split or combine material while preserving prerequisites and the approved teaching progression.

Retain log management, detection, monitoring, intelligence, incident handling/SOC, backups, availability/RAID and change/configuration management. Integrate short AI-assisted triage and incident-handling examples where a person checks source evidence before deciding. Keep new AI content within those two uses, with no prompt/tool-call logging or AI monitoring additions.

Reconstruct the source p27–p29 RAID visuals with meaningful editable titles. Verify and date the inherited NIST SP 800-61 model and distinguish historical guidance from current practice.

Before construction, inventory each baseline concept, example, caveat, visual relationship and practical outcome. The content-preservation map records source deck/slide/item, disposition (keep, move, correct or approved replacement/removal), reason, supporting evidence, author authority where required, and destination slide/state plus companion heading. Every baseline item remains visible to author review. R03 covers clear source-backed factual corrections; scope changes or uncertain semantic removals enter the question register. Missing required material blocks acceptance. Under R12 (2026-12-20, course author), the plan, slides, speaker notes and companion present material and ask nothing of students (DD-09). The assisted-triage example is presented and explained, not posed for students to judge. The baseline inventory found no student-directed wording in BASE-09; p16's Five Whys question is method content.

Create one canonical content plan with stable new IDs, beat, kind, kicker, assertion, teaching text, visual intent, sources, speaker notes, requirements and takeaway. Write the lecture companion in that same order during the rebuild. Keep historical source IDs in the map. The source count is a preservation inventory, not a target slide count.

Use the pinned DISCS theme `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed title-bar contrast is `#FFFFFF` on `#0077A3`, 5.039:1; every actual pair needs evidence. Resolve source editions under Q11 before dependent production. The profile, routes, budgets and asset rule are answered (Q12–Q14, Q18; R16, 2026-12-20); calibration examples are selected at production preflight. Class-time pacing stays Q15b.

## Risks / Trade-offs

Omitted concepts during recomposition → account for every source item before build and check the complete coverage map during each review. Inherited errors → verify original claims and record paired corrections in slides and notes. Embedded assets → Q18 (R16) reuses no old-deck image or embedded asset: redraw each diagram natively as editable Bento shapes, preserving its meaning, and record other images as not used. Dense sections → split into additional slides at the approved type sizes.

## Migration Plan

Schedule this deck after author review of 01–03, which R16 (2026-12-20) released together in place of the 03-only pilot. Deck 06 follows them; the supervisor sets the remaining order.

The supervisor applies the exact source-to-future path map once where numbering changes. This run will own `slides/10_security_operations.bento.html`, `notes/10_security_operations.md`, its editable plan/assets, fresh screenshots and D10 verification rows. Prior run and selected evaluated candidate: none supplied. The integrated source base is a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e; the future production branch/worktree and evidence directory are assigned before launch under the revision brief. Retain superseded evidence and the source baseline; no teaching-file move occurs in this planning pass.

## Execution and verification

All six shared capabilities and D10 requirements apply. Expand `orchestration/verification-scopes.yaml` from the complete source inventory and planned units to actual slide/state IDs, claims, figures and companion entries. Build and render commands come from the `tools/loop/` harness selected under Q13 and are recorded at production preflight. Planning validation is `openspec validate --all --strict`.

Repair every clear finding within scope, including P2s with P0/P1s. Route semantic/coverage/notes findings to the content writer and layout/runtime findings to the builder, with mixed findings to content first. Correct the plan, slides, speaker notes and companion together and check neighbours for the same claim. Count each underlying defect once across judges and retain all affected IDs. Available missing evidence goes to its assigned verifier before escalation.

Follow `orchestration/termination-policy.yaml` including its single `final_p2_pass` after acceptance. Approved Q14 totals are 48 invocations, five main-loop repair rounds, 90 minutes and a ten-minute action limit, with six invocations/ten minutes reserved for that pass and one invocation/five minutes for goldfish/reporting inside them. Freeze approved values before launch. Retain the accepted candidate unless all final-pass keep conditions pass; record checks, targeted fresh reviews, selected deliverable and unfinished clear fixes with stopping bounds. Goldfish follows the selected deliverable after repairs close and is report-only. Author questions cover only scope/spec changes, versions/tools, licensing, contradictory rules or evidence the run cannot produce.

## Open Questions

Q11 and Q15b remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 affects only the lab index and remains outside this deck’s content work. The author has answered rebuild, notes, cover/title, inherited-correction and overlap scope choices; those are implementation responsibilities rather than new permission requests. Production authorization remains separate from this planning approval.
