# Series restructure — ai-security-planning

Decision A01 dated 2026-12-16 inserts 06 AI Security after 05. A02 adds LAB-AI. A03–A11 bound the existing-deck additions. The baseline is `d96678ff68f68f2f0f8da30b7c260df6c5407fd3` on `spec/ai-security-curriculum`.

The complete old/new identity, file, lab and internal-reference map is `content-pack/restructure-map.md`. It is the canonical map, included by reference here to prevent drift. It covers old/new numbers, titles, capabilities, prefixes, screenshots, companions, notebook and lab alternatives. No existing teaching item is removed.

One planning writer owns AGENTS, the copied package, content-pack, OpenSpec and orchestration. Existing course paths and the reference/theme checkouts remain read-only. All initial verification rows are owned here; future deck runs receive their own requirement rows and the supervisor owns shared integration rows.

The supervisor later selects the integrated baseline under Q3 and applies exact upward renames from old 10 down to old 06 once. The relevant deck owner makes content/companion corrections. Index and cross-reference follow-ups are listed in the map. If a future active run has already frozen stale numbering, record its supersession and start a new authorized revision rather than altering frozen criteria.

Teaching handoffs are 03 threat modeling → 04 trust boundaries → 05 validation/output → 06 LLM applications/lab → 07/08 signatures. New 09 retains its network curriculum with no AI content. New 10 adds only assisted decisions; new 11 adds provenance and evidence. Existing labs and assessments remain intact; Q1 governs lab display numbers and Q15 pacing.

Verify eleven unique deck IDs, nine lab identities, preserved source coverage, exact references and unique scenario ownership. Run `openspec validate --all --strict`. Record the result in `content-pack/PLANNING-SUMMARY.md`. This plan does not claim that physical renames or built-deck corrections have occurred.

## Repair and completion contract

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.
