# Design: Shared standards

## Context

The ten source decks have no accepted OpenSpec standards. The template helpers and embedded document use the pinned DISCS layouts, with the gaps recorded in content-pack/theme-contract.md.

Baseline: `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. No prior evaluated candidate or production run was supplied. Source identities are preservation evidence only. Planning follows the approved 2026-12-16 brief.

## Goals / Non-Goals

Goal: Define the course quality target and verification responsibilities without rewriting existing teaching files.

Non-goals: no existing teaching-file edits in this task, no implementation, renders, labs, judges or servers. Additional teaching topics and unrelated corrections require a recorded decision.

## Decisions

Use all six package capabilities with their stable IDs and scenario names. Resolve profile tokens from deck-series.yaml. Keep every mandatory rule; long resolved bindings live with their scenario to meet the installed CLI description limit without weakening the requirement. A copy of the CSCI 273 example is background only, not a course configuration.

R03 selects eight full rebuilds using the baseline as source material; R04 retains 08/11 for revisions with mandatory execution. Standards adoption and complete companions are included in those deck changes; absent acceptance evidence remains UNKNOWN. Q12 selects the proposed typography, footer exception and calibration.

Keep every baseline concept and practical outcome or record an explicit author-visible disposition under CP-01. Removals and replacements require recorded author approval; rebuilds may use a fresh slide structure with preserved prerequisites. Each future added slide/state gets a stable ID and source/requirement mapping; inherited slides keep lineage even if split. Sources and permissions follow the inventory, not assumptions about an embedded asset.

R12/Q25 (2026-12-20, course author) adds DD-09: slides, speaker notes and lecture companions present material only and ask nothing of students until the author specifies deliverables. Labs, the 07 and 08 demonstration notebooks (R17), code demonstrations, worked examples, companions and review artifacts remain. DD-03 states what a figure shows rather than posing a question, and DD-07 names the material that follows a final talk instead of an audience action. Baseline wording that set students a task or question receives a rewrite or a dated R12 disposition under CP-01; the End-slide “Questions?” wording waits for Q26.

Use DISCS at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed `#FFFFFF` on `#0077A3` measures 5.039:1; actual pairs need candidate evidence. No role route or execution environment is selected.

## Risks / Trade-offs

Theme defaults fail some contrast pairs → require deck-side overrides and actual-pair evidence. Raw checker exit is not a verdict → require the Q13 adapter and supplemental checks. Legacy notes/titles/closings may fail → rebuild/revision owners complete the already assigned standards and companion work before acceptance.

Incomplete notes or demonstrated legacy defects → record FAIL; missing evaluation or permission evidence → record UNKNOWN. Resolve relevant Q18 rights before acceptance; Q8/Q17 already assign notes and standards work. Preserving source content does not establish correctness. A changed source/model/environment invalidates dependent evidence; all deterministic checks and affected reviews must recur.

## Migration Plan

Use integrated source baseline a747b8a and resolve Q11–Q14/Q18 where applicable. Produce 01–03 first, one deck at a time (R16, superseding the 03-only pilot), then 06, with the rest scheduled after author review. Instantiate scenario assignments, source permissions and fixed policy before future runs. Keep openspec/specs empty until authorized archival after implementation. No build or runtime adapter is installed by this change.

## Execution and verification

Requirements: CA-01, CA-02, CA-03, CA-04, CP-01, CP-02, CP-03, DD-01, DD-02, DD-03, DD-04, DD-05, DD-06, DD-07, DD-08, DD-09, DR-01, DR-02, DR-03, DR-04, RT-01, RT-02, RT-03, VE-01, VE-02, VE-03. Scenario assignments are in `orchestration/verification-map.csv`; scope sets are in `orchestration/verification-scopes.yaml`.

Planning validation: `openspec validate --all --strict`. Future build/render commands remain unbound until Q13 and production authorization. Future evaluation requires all required rendered slides/states, source and preservation checks, full companion coverage, structured runtime outcomes and separate fresh visual/academic reports under the frozen policy. The raw checker’s zero exit cannot establish a pass. Goldfish is report-only after the main loop and any final P2 pass close.

The supervisor owns integration and shared renames; each deck run owns only its content/companion/lab and assigned rows. Keep prior artifacts and evidence; if a migration fails, retain the baseline and stop integration for an explicit correction rather than discarding work. This plan authorizes no rollback command.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the approved Q14 totals of 48 invocations and 90 minutes. This leaves at most 41 invocations and 75 minutes for the main loop. Freeze these values with the run. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q11, Q15b, Q26, Q28 and Q29 remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 remains a separate lab-index decision. Rebuild/revision modes and companion ownership are already answered; the future production run needs its own authority and resolved dependent inputs.
