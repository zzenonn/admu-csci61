# Design: Shared standards

## Context

The ten source decks have no accepted OpenSpec standards. The template helpers and embedded document use the pinned DISCS layouts, with the gaps recorded in content-pack/theme-contract.md.

Baseline: `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`. No prior evaluated candidate or production run was supplied. Source identities are preservation evidence only. Planning follows the approved 2026-12-16 brief.

## Goals / Non-Goals

Goal: Define the course quality target and verification responsibilities without rewriting existing teaching files.

Non-goals: no existing teaching-file edits in this task, no implementation, renders, labs, judges or servers. Additional teaching topics and unrelated corrections require a recorded decision.

## Decisions

Use all six package capabilities with their stable IDs and scenario names. Resolve profile tokens from deck-series.yaml. Keep every mandatory rule; long resolved bindings live with their scenario to meet the installed CLI description limit without weakening the requirement. A copy of the CSCI 273 example is background only, not a course configuration.

A full redesign now would exceed the approved additions. Q17 selects a separate legacy remediation path; absent acceptance evidence remains UNKNOWN. Q12 selects the proposed typography, footer exception and calibration.

Keep the baseline meaning, order and all practical outcomes. The remove list is empty. Each future added slide/state gets a stable ID and source/requirement mapping; inherited slides keep lineage even if split. Sources and permissions follow the inventory, not assumptions about an embedded asset.

Use DISCS at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed `#FFFFFF` on `#0077A3` measures 5.039:1; actual pairs need candidate evidence. No role route or execution environment is selected.

## Risks / Trade-offs

Theme defaults fail some contrast pairs → require deck-side overrides and actual-pair evidence. Raw checker exit is not a verdict → require the Q13 adapter and supplemental checks. Legacy notes/titles/closings may fail → Q8/Q17 allocate remediation before whole-deck acceptance.

Incomplete notes or demonstrated legacy defects → record FAIL; missing evaluation or permission evidence → record UNKNOWN. Resolve Q8/Q17/Q18 before acceptance. Preserving source content does not establish correctness. A changed source/model/environment invalidates dependent evidence; all deterministic checks and affected reviews must recur.

## Migration Plan

First select Q12–Q14/Q17/Q18 and an execution baseline. Instantiate scenario assignments, source permissions and fixed policy before future runs. Keep openspec/specs empty until authorized archival after implementation. No build or runtime adapter is installed by this change.

## Execution and verification

Requirements: CA-01, CA-02, CA-03, CA-04, CP-01, CP-02, CP-03, DD-01, DD-02, DD-03, DD-04, DD-05, DD-06, DD-07, DD-08, DR-01, DR-02, DR-03, DR-04, RT-01, RT-02, RT-03, VE-01, VE-02, VE-03. Scenario assignments are in `orchestration/verification-map.csv`; scope sets are in `orchestration/verification-scopes.yaml`.

Planning validation: `openspec validate --all --strict`. Future build/render commands remain unbound until Q13 and production authorization. Future evaluation requires all required rendered slides/states, source and preservation checks, full companion coverage, structured runtime outcomes and separate fresh visual/academic reports under the frozen policy. The raw checker’s zero exit cannot establish a pass. Goldfish is report-only after the main loop and any final P2 pass close.

The supervisor owns integration and shared renames; each deck run owns only its content/companion/lab and assigned rows. Keep prior artifacts and evidence; if a migration fails, retain the baseline and stop integration for an explicit correction rather than discarding work. This plan authorizes no rollback command.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q8, Q12, Q13, Q14, Q17, Q18 in `content-pack/questions.md`. These are explicit production gates or existing-issue choices requested by the approved planning brief. They remain unanswered; this plan does not select a lab number, provider, budget or expanded correction scope. The future run cannot freeze dependent work until the needed decisions are recorded.
