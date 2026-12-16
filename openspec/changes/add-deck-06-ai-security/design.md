# Design: 06 AI Security

## Context

03 provides threat models, 04 least privilege and 05 injection/input/output handling. No AI deck or prompt-injection lab exists at the baseline.

Baseline: `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`. No prior evaluated candidate or production run was supplied. Source identities are preservation evidence only. Planning follows the approved 2026-12-16 brief.

## Goals / Non-Goals

Goal: Use one small application and consistent boundary diagrams so learners can connect risks to concrete controls.

Non-goals: no existing teaching-file edits in this task, no implementation, renders, labs, judges or servers. Additional teaching topics and unrelated corrections require a recorded decision.

## Decisions

Use D06-B01–B08 in content-pack/decks/06-ai-security.md as the ordered content beats. Native diagrams keep trust boundaries editable. Propose a minimal Python wrapper with synthetic records, one retrieval document and harmless simulated tools; Q2 selects the model/runtime. Retain all attempts, compare actual protected effects and rerun benign controls after hardening.

A hosted API has access/cost and variability trade-offs; a local model has hardware/setup costs; a mock can demonstrate policy boundaries but cannot prove real-model behavior. Leave the provider decision open under the approved question-register workflow. No selected route or benchmark is implied.

Keep the baseline meaning, order and all practical outcomes. The remove list is empty. Each future added slide/state gets a stable ID and source/requirement mapping; inherited slides keep lineage even if split. Sources and permissions follow the inventory, not assumptions about an embedded asset.

Use DISCS at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed `#FFFFFF` on `#0077A3` measures 5.039:1; actual pairs need candidate evidence. No role route or execution environment is selected.

## Risks / Trade-offs

Non-reproducible vulnerable fixture → preflight it under the chosen model and record failures before teaching. Hardened model text may still be manipulated → measure application-enforced data/tool effects separately. Missing source version → Q11 resolves before freeze. Unfunded calls → Q2 sets per-student/class caps and stopping limits.

Incomplete notes or demonstrated legacy defects → record FAIL; missing evaluation or permission evidence → record UNKNOWN. Resolve Q8/Q17/Q18 before acceptance. Preserving source content does not establish correctness. A changed source/model/environment invalidates dependent evidence; all deterministic checks and affected reviews must recur.

## Migration Plan

After Q1/Q2/Q11–Q15 and production authority, select an integrated baseline, create the new 06 paths after the rename transaction, write the content plan and complete companion, execute literal lab steps, then build and review. Preserve the original lab evidence; a changed model/fixture needs a new evidence binding.

## Execution and verification

Requirements: D06-01, D06-02, D06-03, D06-04, D06-05, D06-06, D06-07, D06-08, D06-09, D06-10. Scenario assignments are in `orchestration/verification-map.csv`; scope sets are in `orchestration/verification-scopes.yaml`.

Planning validation: `openspec validate --all --strict`. Future build/render commands remain unbound until Q13 and production authorization. Future evaluation requires all required rendered slides/states, source and preservation checks, full companion coverage, structured runtime outcomes and separate fresh visual/academic reports under the frozen policy. The raw checker’s zero exit cannot establish a pass. Goldfish is report-only after the main loop and any final P2 pass close.

The supervisor owns integration and shared renames; each deck run owns only its content/companion/lab and assigned rows. Keep prior artifacts and evidence; if a migration fails, retain the baseline and stop integration for an explicit correction rather than discarding work. This plan authorizes no rollback command.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q1, Q2, Q3, Q11–Q15, Q17, Q18 in `content-pack/questions.md`. These are explicit production gates or existing-issue choices requested by the approved planning brief. They remain unanswered; this plan does not select a lab number, provider, budget or expanded correction scope. The future run cannot freeze dependent work until the needed decisions are recorded.
