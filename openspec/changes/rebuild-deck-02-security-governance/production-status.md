# Deck 02 production record — 2026-12-21

The Deck 02 production briefs superseded the earlier planning-only authorization for this run. The frozen planning checklist and acceptance criteria remain unchanged; this file records execution evidence.

Selected deliverable: **candidate-3**, artifact commit **67302cd**, from `/home/hermes/work/csci61/d02/run-1/`. Terminal decision: **BUDGET_EXHAUSTED**, at the main-loop invocation allowance after reserves. This is a reviewed draft, not author acceptance.

- 48 slides and a complete companion with 48 ordered anchors.
- All 35 source slides accounted for in the 61-row preservation map.
- Four candidates evaluated through three repair rounds; one earlier content-review batch is recorded separately.
- Candidate-3 browser check: PASS, 48 rendered slides, zero runtime findings; forward/back navigation checked.
- Candidate-3 independent review: six valid reports covering 404 assigned evaluation keys. No P0/P1 findings.
- Candidate requirement verdicts: 26 PASS, 2 NOT_APPLICABLE and 4 UNKNOWN for required human/external evidence.

## Remaining work

| Finding | Scope | Owner | Concrete fix |
|---|---|---|---|
| P2 `RA-01-framework-value-automatic-acceptance` | `framework-value` speaker notes and companion | Content writer, then builder | Change the assertion that recognized authorship ensures acceptance to “can support acceptance.” |
| P3 `RV-01-guideline-procedure-title-wrap` | `guideline-procedure` | Builder | Keep “step-by-step” together in the assertion title at the approved font size. |

These are clear fixes, not unresolved scope decisions. They remain unfinished because the 41-call main-loop allowance was exhausted. The six-call final-P2 reserve applies only after ACCEPTED; the run did not reach that state. Goldfish uses its separate reserved call and cannot reopen repairs.

The two late findings also occur in earlier candidates' unchanged content. Exact slide, companion-entry and title-pixel bindings are retained in the run's selection evidence. Candidate-3 fixes the earlier audit-body conflation and has the fewest known remaining issues.

## Review and handoff

- [Deck](../../../slides/02_security_governance_principles.bento.html)
- [Companion](../../../notes/02_security_governance_principles.md)
- [Canonical plan](../../../content-pack/decks/02-security-governance.plan.json)
- [Preservation map](../../../content-pack/decks/02-security-governance-coverage.csv)
- [Claim/source record](../../../content-pack/decks/02-security-governance-sources.md)
- [Run report](/home/hermes/work/csci61/d02/run-1/FINAL.md)
- [Author sheets and full-resolution image index](/home/hermes/work/csci61/d02/run-1/candidate-3/author-review-index.md)
- [Author decisions](/home/hermes/work/csci61/d02/QUESTIONS.md)

Editable build sources: `/home/hermes/projects/ateneo/csci61-deck-builds/02_security_governance_principles/`. The selected candidate includes a hashed source snapshot.

CP-01 supervisor preservation confirmation, DD-06 author footer review, HE-01 profile/calibration approval and HE-02 classroom readability/scope review remain UNKNOWN. Supervisor handoff review and final author acceptance are also pending. The final run report records the goldfish comparison, usage, stop-policy workarounds and run-close evidence.

Goldfish completed all 48 teach-backs. The title sequence was coherent and no diagram required a prior answer. Comparison with intended takeaways found 43 aligned readings and five partial readings (slides 6, 27, 42, 43 and 45), with no contradictory teach-back. Its 18 early-term flags and six sequence observations remain report-only and are mapped in the run report. Total harness use was 42/48 calls, including the reserved goldfish call.
