# Design: Curriculum restructure and deck modes

## Context

The selected integrated source baseline is `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e` after PRs #4, #5 and #7. All ten decks and 43 inventory records are confirmed unchanged from the earlier inventory; see `content-pack/baseline-verification.md`. The course author’s R01–R05 decisions, dated 2026-12-16, refine the original AI scope. See proposal.md.

## Goals / Non-Goals

Keep identities, prerequisites, preserved concepts and evidence ownership consistent across eleven decks. This task revises planning only. All existing teaching paths remain read-only; no production process is launched.

## Decisions

Use the exact table in `content-pack/restructure-map.md` as the single canonical old/new path, title, capability and requirement-prefix map. Preserve BASE-01–BASE-10 and historical source slide IDs. Candidate IDs in rebuilt decks map to source concepts and dispositions. Current references change once; archived evidence keeps its original identity.

The supervisor owns the later rename transaction and shared indexes. Rename old 10→11 down through 06→07 before new 06 occupies its path; the crypto notebook shifts 07→08. Under R17 those two crypto renames are interim: rebuilt 07 and 08 take new slugs and notebooks, and the interim files' retirement is Q32. Labs 01–08 and the Lab 08 evidence bundle keep their paths. No global numeric replacement is used.

Nine converted decks are rebuilt from scratch: 01, 02, 03, 04, 05, 07, 08, 09 and 10. Each integrates its approved additions and completes a companion; every baseline concept is retained or explicitly disposed under CP-01. Standards, cover/title and inherited-claim repairs are part of each rebuild. Network remains free of AI content and Security Operations adds assisted triage/handling only.

R17 (2026-12-20, course author; Q30) replaces the theory/hands-on pair: 07 Classical and Symmetric Cryptography and 08 Asymmetric Cryptography and Cryptographic Implementation each integrate theory and code, drawing on both old crypto decks and the notebook through one coverage map (`content-pack/decks/07-08-coverage-map.md`). Each executes its own demonstration notebook before acceptance (Q31 default). Pass-the-hash, Kerberos and ransomware are removed. Model signing moves to 08.

Keep 11 for revision, with a full companion and recorded execution of all demos and Lab 08 on a recorded evidence image. The package’s labs-and-notes contract governs actual outputs and environments. Deck 06 is lecture-only.

R16 (2026-12-20, course author) releases 01–03 for production together, superseding the 03-first pilot of R05. Runs execute one deck at a time on the Hermes host. Their content flow, complete companions and preservation/review evidence support author review. Deck 06 follows; the supervisor schedules the rest after that review. Q15b retains class-time pacing.

R06–R10 (2026-12-20, authority course author) add the 03 payment risk case and 04 operational IAM, and relocate all former A06 applications to 06 B04/B06. 04 retains general design/access foundations and contains no AI teaching. The exact outcome/source-item moves are in `content-pack/restructure-map.md`; D04-01/D04-02 retire in favour of D06-06/D06-08. The 04 design recorded BASE-08 SSO/PAM’s later removal from 09; the 07–11 changes and their verification assignments were untouched in that pass. R18 now completes the 09 handoff, supersedes its all-content plan and maps all 65 source slides to the 40-slide security story or explicit cuts.

R12 (2026-12-20, authority course author) applies DD-09 to every deck: slides, speaker notes and companions present material and ask nothing of students. The final deck's closing names Lab 08 and a further resource rather than an audience action. Existing labs, their numbers and links, and the crypto notebook's demonstrations (split into the 07 and 08 notebooks under R17) are kept.

## Risks / Trade-offs

Reference drift → apply the exact map once and inspect internal text, metadata, notes and notebook links. Lost concepts during rebuilding → map every baseline item with a dated disposition and review the complete map. Old screenshots or outputs mistaken for fresh evidence → retain their historical identity and require new render or execution evidence. Unresolved source/tool/rights decisions → keep their dependent work pending and attempt available evidence within budget.

## Migration Plan

After production authority, assign the 01–03 runs, then the exact rename transaction and 06 follow-up. Integrate each later deck with its content/companion/verification fragment after the author reviews 01–03. Keep previous artifacts and evidence; retain the selected baseline if migration fails and report the specific incomplete transaction. Planning does not rename teaching files or authorize deletion of remnants.

## Verification and completion

CS-01–CS-08 and the shared standards map to `orchestration/verification-map.csv`. Check eleven unique deck numbers, eight lab identities, exact destinations, preserved source coverage (including the shared 07/08 coverage map), all handoffs and assigned companions/execution evidence. Planning validation is `openspec validate --all --strict`.

Future runs repair every clear finding within scope, including P2s with P0/P1s. Pair slide/speaker/lecture corrections and check neighbouring claims. Count each underlying defect once across judges, keep all affected IDs and route missing observations to the assigned verifier. Record only author decisions in questions; unfinished clear repairs retain owners and stopping bounds.

Freeze the profile’s final P2 allowance inside the totals: six invocations/ten minutes plus one invocation/five minutes for goldfish/reporting within the approved 48 invocations/90 minutes (Q14). Follow `final_p2_pass` after acceptance, retain the accepted candidate unless all keep conditions pass, and record the selected deliverable before report-only goldfish. Missing required evidence and mandatory failures block acceptance at every severity.

## Open Questions

Q10, Q11, Q15b, Q26, Q28, Q29 and Q31–Q33 remain open in the question register; R13–R16 (2026-12-20) answered Q12–Q14, Q18 and Q20 and superseded Q15; R17 (Q30) restructured 07/08. Rebuild/revise modes, source baseline, companion ownership, pilot order and the R06/R08–R10 content decisions are already decided. The author’s planning approval does not launch production.
