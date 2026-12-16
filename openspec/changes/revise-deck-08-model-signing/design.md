# Design: 08 model signing practice

## Context

Old BASE-07 has 66 slides and becomes 08. Signature slides are sign-v and sign at 49–50; its notebook is present.

Baseline: `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`. No prior evaluated candidate or production run was supplied. Source identities are preservation evidence only. Planning follows the approved 2026-12-16 brief.

## Goals / Non-Goals

Goal: Keep the executable crypto example intact and label the model analogy accurately.

Non-goals: no existing teaching-file edits in this task, no implementation, renders, labs, judges or servers. Additional teaching topics and unrelated corrections require a recorded decision.

## Decisions

Add a short interpretation adjacent to sign-v/sign: changing a signed artifact invalidates verification; trusted origin is not safe behavior. Preserve code cells, outputs, seatwork and practical sequence.

Running model downloads or adapting every crypto snippet to AI would exceed scope. The model-specific illustration stays conceptual unless separately authorized and executed.

Keep the baseline meaning, order and all practical outcomes. The remove list is empty. Each future added slide/state gets a stable ID and source/requirement mapping; inherited slides keep lineage even if split. Sources and permissions follow the inventory, not assumptions about an embedded asset.

Use DISCS at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed `#FFFFFF` on `#0077A3` measures 5.039:1; actual pairs need candidate evidence. No role route or execution environment is selected.

## Risks / Trade-offs

Conceptual analogy mistaken for execution → label it and keep CA-02 evidence distinctions. Notebook links drift → apply the exact 07→08 path map once.

Incomplete notes or demonstrated legacy defects → record FAIL; missing evaluation or permission evidence → record UNKNOWN. Resolve Q8/Q17/Q18 before acceptance. Preserving source content does not establish correctness. A changed source/model/environment invalidates dependent evidence; all deterministic checks and affected reviews must recur.

## Migration Plan

Supervisor renames deck/notes/screenshots and notebooks/07_cryptography_hands_on.ipynb to 08. Notebook markdown identities may change; code/data/results remain. Deck owner adds the brief interpretation afterward.

## Execution and verification

Requirements: D08-01, D08-02. Scenario assignments are in `orchestration/verification-map.csv`; scope sets are in `orchestration/verification-scopes.yaml`.

Planning validation: `openspec validate --all --strict`. Future build/render commands remain unbound until Q13 and production authorization. Future evaluation requires all required rendered slides/states, source and preservation checks, full companion coverage, structured runtime outcomes and separate fresh visual/academic reports under the frozen policy. The raw checker’s zero exit cannot establish a pass. Goldfish is report-only after the main loop and any final P2 pass close.

The supervisor owns integration and shared renames; each deck run owns only its content/companion/lab and assigned rows. Keep prior artifacts and evidence; if a migration fails, retain the baseline and stop integration for an explicit correction rather than discarding work. This plan authorizes no rollback command.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q3, Q8, Q9, Q11–Q18 in `content-pack/questions.md`. These are explicit production gates or existing-issue choices requested by the approved planning brief. They remain unanswered; this plan does not select a lab number, provider, budget or expanded correction scope. The future run cannot freeze dependent work until the needed decisions are recorded.
