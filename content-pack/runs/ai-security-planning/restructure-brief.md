# Series restructure — ai-security-planning

## Decision and baseline

A01 and R01–R05, dated 2026-12-16 with authority course author, define eleven decks: eight rebuilds, two retained-deck revisions with execution testing, and new lecture-only 06. Pilot 03 first, then 06; schedule the remaining decks after author review of the pilot. Q15b retains class-time pacing. R17 (2026-12-20, course author) later restructures 07/08 into two integrated rebuilds from both old crypto decks (nine rebuilds, one revision); see `content-pack/decks/07-08-coverage-map.md`.

R06–R10, dated 2026-12-20 with authority course author, refine only 01–06 and affected shared planning: 03 gains the payment risk case; 04 gains operational IAM and contains no AI content; its four AI applications move to 06. Record source-item moves through the canonical map. The 07–11 changes remained outside that pass. R12 (same date and authority) applies the presentation-only rule DD-09 to all eleven decks.

Integrated source baseline: `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. Worktree/branch: `/home/hermes/projects/admu-csci61-ai-spec` / `spec/ai-security-curriculum`. PRs #4/#5/#7 are merged; source hashes were verified.

## Old-to-new map

`content-pack/restructure-map.md` is the canonical exact map for titles, paths, capabilities, prefixes and dispositions. Old 06–10 become 07–11; the notebook follows 07→08. Labs 01–08 retain their existing identities and paths. No teaching-file rename happens during planning.

## Ownership

One writer owns affected content-pack, 03/04/06 and shared restructure planning, and orchestration in this pass. The intact package refresh is complete and read-only. Existing teaching files and reference checkouts remain read-only. The future supervisor applies exact renames/shared indexes once; deck owners supply their content/companion and evidence fragments. 08 owns notebook/demo execution; 11 owns demo/Lab 08 execution. Merge verification rows by requirement/scenario/scope.

## Teaching connections

03 threat models → 04 trust boundaries → 05 input/output → 06 application lecture → 07 crypto concepts → 08 code demonstrations → 09 networks → 10 operations → 11 evidence. Preserve 09’s network-only scope and 10’s assisted-triage/handling-only AI additions. The 07 design records per-topic keep/move decisions and every rebuild supplies its slide-order companion.

Apply upward renumbering from old 10 down to 06 before new 06. Review metadata, visible and speaker text, notes, notebook markdown, indexes and handoffs through exact references. Keep historical source/evidence identities and account for every source concept or approved disposition.

## Verification and report

Check eleven unique deck identities, eight lab identities, all source dispositions, correct production modes, source hashes, handoffs and evidence owners. Run `openspec validate --all --strict` and record actual results in `content-pack/PLANNING-SUMMARY.md`. Planning checks do not certify future decks or practicals.

Future runs repair every clear finding within scope, including P2s with P0/P1s, synchronize slides/notes and check neighbours. Reserve the profile’s six invocations/ten minutes for final_p2_pass plus one invocation/five minutes for handoff inside the approved 48/90 totals (Q14). Follow the policy’s final-pass checks and deliverable selection before report-only goldfish. Register only author decisions; retain unfinished fixes with owner and stopping bound.
