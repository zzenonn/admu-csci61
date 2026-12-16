# Design: 03 AI threat modeling

## Context

BASE-03 has 47 slides. Slide 12 lists methodologies; 13–16 are threat agents; 20 includes social engineering in RASQ.

Baseline: `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`. No prior evaluated candidate or production run was supplied. Source identities are preservation evidence only. Planning follows the approved 2026-12-16 brief.

## Goals / Non-Goals

Goal: Use the existing actor/vector and attack-surface structure to place AI examples.

Non-goals: no existing teaching-file edits in this task, no implementation, renders, labs, judges or servers. Additional teaching topics and unrelated corrections require a recorded decision.

## Decisions

Add ATLAS beside 12 as supporting threat knowledge. Place phishing/voice/video/impersonation examples within 13–16 and link them to social engineering on 20. Add prompts, retrieved documents, tools and model files beside 19–22. Distinguish malicious uses from accidental/structural/environmental categories.

A standalone social engineering divider is explicitly excluded by A05. Do not imply every agent category uses AI or replace the risk assessment process with ATLAS.

Keep the baseline meaning, order and all practical outcomes. The remove list is empty. Each future added slide/state gets a stable ID and source/requirement mapping; inherited slides keep lineage even if split. Sources and permissions follow the inventory, not assumptions about an embedded asset.

Use DISCS at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed `#FFFFFF` on `#0077A3` measures 5.039:1; actual pairs need candidate evidence. No role route or execution environment is selected.

## Risks / Trade-offs

Scope creep → preserve the original section boundaries. Unpinned ATLAS techniques → record content release/snapshot and exact IDs before freeze. Deepfake overclaims → cite FBI-SOCIAL without detection guarantees.

Incomplete notes or demonstrated legacy defects → record FAIL; missing evaluation or permission evidence → record UNKNOWN. Resolve Q8/Q17/Q18 before acceptance. Preserving source content does not establish correctness. A changed source/model/environment invalidates dependent evidence; all deterministic checks and affected reviews must recur.

## Migration Plan

No path rename. Preserve original slide IDs and all risk-assessment content; new examples receive stable IDs linked to their insertion anchors.

## Execution and verification

Requirements: D03-01, D03-02, D03-03, D03-04. Scenario assignments are in `orchestration/verification-map.csv`; scope sets are in `orchestration/verification-scopes.yaml`.

Planning validation: `openspec validate --all --strict`. Future build/render commands remain unbound until Q13 and production authorization. Future evaluation requires all required rendered slides/states, source and preservation checks, full companion coverage, structured runtime outcomes and separate fresh visual/academic reports under the frozen policy. The raw checker’s zero exit cannot establish a pass. Goldfish is report-only after the main loop and any final P2 pass close.

The supervisor owns integration and shared renames; each deck run owns only its content/companion/lab and assigned rows. Keep prior artifacts and evidence; if a migration fails, retain the baseline and stop integration for an explicit correction rather than discarding work. This plan authorizes no rollback command.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q4, Q8, Q11–Q15, Q17, Q18 in `content-pack/questions.md`. These are explicit production gates or existing-issue choices requested by the approved planning brief. They remain unanswered; this plan does not select a lab number, provider, budget or expanded correction scope. The future run cannot freeze dependent work until the needed decisions are recorded.
