# Author question register

Recorded 2026-12-16. The content decisions A01–A11 are approved. The questions below concern delivery choices or existing issues. Each is open; recommendations are proposals. Continue independent planning. Do not treat a blank answer as approval. Each answer needs its date and authority.

## Q1 — Lab number and scheduling

Decision: Which number should the prompt-injection lab use, and should existing lab numbers change?

Why it matters: A02 makes it the first lab tied to 05/06. Filename order need not be teaching order. JWT labs already relate to 05.

Options: Keep Labs 01–08 and add Lab 09, scheduled first in the 05/06 block; insert it as Lab 03 and shift old Labs 03–08 to 04–09; choose a different explicit sequence.

Recommendation: Keep existing numbers, add Lab 09, and state the teaching sequence separately. This preserves existing references. The name `LAB-AI` remains the planning identity until answered.

Affected requirements: CS-02, CS-03, D06-03, D06-10, D05-04, D11-03.

[Answer]:
Answer date / authority:

## Q2 — Lab model, environment and cost

Decision: Which local model, hosted API or deterministic mock should the lab use, on what hardware, and at what per-student and class cost cap?

Why it matters: Model behavior, latency, access, offline use and reproducibility differ. A mock demonstrates application boundaries but cannot establish LLM behavior.

Options: Pin a small local model and runtime after a hardware trial; use a hosted API with a specified model, access plan and enforced spending cap; use a labelled deterministic mock with explicitly limited claims.

Recommendation: Try a small local model on the actual student hardware first. Use a mock only as a clearly labelled fallback after approval. No API fee is claimed for a local model, but compute, storage and setup costs still need estimates.

Affected requirements: D06-03, D06-10, CA-02, RT-01, DR-03.

[Answer]:
Answer date / authority:

## Q3 — Timing relative to PRs #4 and #5

Decision: Should physical renumbering wait until both stacked PRs merge?

Why it matters: This worktree already includes the forensics baseline from PR #5 on PR #4. Renames on different baselines can duplicate shifts or break links.

Options: Wait for both merges and select the integrated commit; authorize implementation on the current stack with explicit integration ownership.

Recommendation: Plan now and wait for the integrated baseline before renaming. Reconcile any intervening deck edits once.

Affected requirements: CS-01, CS-03, CS-05, CP-03.

[Answer]:
Answer date / authority:

## Q4 — Duplicate cover titles in 01–03

Decision: Should the shared cover heading “Security and Risk Management: Concepts and Principles” be replaced with each deck's title in these changes or in a separate correction?

Why it matters: All three covers share this heading, although their subtitles differ. This is observed in their Bento JSON.

Options: Include explicit cover corrections in the respective revisions; preserve them and open a separate correction.

Recommendation: Make a separate small correction so AI additions stay easy to review.

Affected requirements: D01-02, D02-03, D03-04, DD-02, CP-01.

[Answer]:
Answer date / authority:

## Q5 — Deck 05 cover title

Decision: Should its “Secure System Design” heading change to “Secure Software Implementation” here or separately?

Why it matters: The subtitle already names Secure Software Implementation; the heading duplicates the previous deck's topic.

Options: Include a named correction in the 05 revision; make a separate correction.

Recommendation: Correct separately with Q4.

Affected requirements: D05-04, DD-02, CP-01.

[Answer]:
Answer date / authority:

## Q6 — Old 06 slide 54 title and question marks

Decision: Should the reported placeholder title be investigated and corrected in this change or separately?

Why it matters: The outline labels slide 54 “?”. Its actual `p54` JSON contains “Linear and Differential Analysis” and several “?” diagram labels. The outline may have selected a diagram label as the title; no rendered finding is claimed.

Options: Inspect the existing render and fix only the outline extraction if the title is sound; authorize a diagram/title repair if needed; handle both separately.

Recommendation: Inspect it in a separate correction, preserving the cryptanalysis explanation meanwhile.

Affected requirements: D07-02, CP-01, DD-02, CA-03.

[Answer]:
Answer date / authority:

## Q7 — Old 09 slides 27–29

Decision: Should the footer-only extracted titles be investigated and repaired here or separately?

Why it matters: `p27`–`p29` have no non-footer text elements in the JSON extraction. Their images remain baseline content; the extraction alone cannot establish that the rendered slides are empty.

Options: Add proper editable titles after image review within the 10 revision; handle the slides separately.

Recommendation: Inspect and correct separately. Do not discard their RAID visuals.

Affected requirements: D10-02, CP-01, DD-02, VE-01.

[Answer]:
Answer date / authority:

## Q8 — Empty and incomplete lecture notes

Decision: Should full companions be completed in these revisions or in a separate notes change?

Why it matters: Eight notes files contain only headings. Old 07 has links and old 10 has an outline; neither is a complete companion. CA-03 requires explanations in slide order for every deck.

Options: Complete each revised deck's notes during its run and assign network notes separately; complete all companions in a dedicated coordinated change before accepting decks.

Recommendation: Complete companions alongside affected deck runs, with a separate owner for network notes. Keep acceptance pending where the companion is incomplete.

Affected requirements: CA-03, DR-03, CS-05 and all per-deck preservation requirements.

[Answer]:
Answer date / authority:

## Q9 — Theory and hands-on crypto overlap

Decision: Should repeated crypto topics be streamlined now or separately?

Why it matters: Old 06 and 07 both cover XOR, algorithms, hashes, signatures and key management. Removing or moving content exceeds the approved brief signing addition.

Options: Preserve repetition as concept-then-practice; authorize a separate overlap review and teaching redistribution.

Recommendation: Preserve both now. Review overlap separately with explicit keep/move/remove decisions.

Affected requirements: D07-02, D08-02, CP-01, CS-04.

[Answer]:
Answer date / authority:

## Q10 — Broken Lab 01 index link

Decision: Should `labs/README.md` be corrected here or separately?

Why it matters: It links `lab01_python_jupyter_assignment.md`, but the existing assignment is `lab01_python_ssh_assignment.md`.

Options: Include the link-only correction with future index renumbering; use a separate fix.

Recommendation: Include the exact link correction in the future index update if authorized. Preserve the SSH assignment.

Affected requirements: CS-03, CS-05.

[Answer]:
Answer date / authority:

## Q11 — Source editions and unavailable source evidence

Decision: Approve the proposed teaching editions and supply or obtain the missing ISO/EU evidence, or select different editions?

Why it matters: OWASP's verified list is labelled 2025; its navigation also advertises 2026. C2PA 2.2 is dated May 2025 and newer editions are listed. ISO returned 403 and EUR-Lex returned empty 202 responses. The approved names stay in scope, but unverified dates and legal obligations cannot become teaching claims.

Options: Pin the verified OWASP 2025, AI RMF 1.0, NIST AI 100-2 E2025 and C2PA 2.2 editions, then verify ISO/IEC 42001:2023 and Regulation (EU) 2024/1689 before production; review newer editions before freeze.

Recommendation: Use explicit pinned editions for continuity. Recheck official release status, current legal applicability and missing evidence before freeze; never call these “latest” without evidence.

Affected requirements: CA-01, D02-01, D03-01, D05-03, D06-04, D11-01.

[Answer]:
Answer date / authority:

## Q12 — Theme adaptations and review calibration

Decision: Approve the proposed numeric contrast/type/footer choices and select calibration examples for future review?

Why it matters: Default title bars and table headers measure 2.480:1, below the 3:1 large-text threshold. The proposed replacement is 5.039:1. Footer identity uses explicit 12px/16px exceptions; teaching text stays at least 16pt equivalent.

Options: Approve the profile and textual rubric anchors, then select rendered calibration examples at production preflight; revise the proposed values before freeze.

Recommendation: Keep the theme with the documented adaptations. Select an acceptable example, unusual acceptable example, borderline case and clear failure before judging.

Affected requirements: DD-04–DD-08, RT-02, DR-02, DR-03.

[Answer]:
Answer date / authority:

## Q13 — Role routes and execution tools

Decision: Who or which model fills each route, and which environment and check adapter will run production?

Why it matters: No route, browser version, evidence directory or harness is selected. The copied package is instructions only.

Options: Use named people with a supervised evidence process; select model/tool routes with separate fresh read-only judges.

Recommendation: Choose routes after a small authorized preflight. Maintain independent visual and academic contexts whichever actors are selected.

Affected requirements: RT-01–RT-03, DR-01–DR-04, CS-05.

[Answer]:
Answer date / authority:

## Q14 — Production budgets

Decision: Approve or replace the proposed limits and any spending caps?

Why it matters: The proposed 32 invocations, three main-loop repairs and 60 minutes include a final P2 reserve of six invocations/ten minutes and a goldfish/reporting reserve of one invocation/five minutes. These are local defaults; the remaining main-loop capacity is 25 invocations and 45 minutes. Invocation counts do not establish a dollar cap.

Options: Trial these defaults for the pilot after a separately bounded preflight; set different limits with enough time for lab evidence, both judges and handoff.

Recommendation: Use preflight measurements to select a realistic budget. Lab setup may need its own bounded preparation allowance.

Affected requirements: DR-03, DR-04, D06-03.

[Answer]:
Answer date / authority:

## Q15 — Pilot and course pacing

Decision: Use deck 06 and its lab as the first production pilot, and how much class time should the addition receive?

Why it matters: The course grows from ten to eleven decks while preserving existing teaching content. No syllabus hours or assessment weights were supplied.

Options: Pilot 06 with an explicitly allocated lecture/lab block; pilot one short revision first and then 06. Select time allocations without silently cutting existing content.

Recommendation: Pilot 06 because it exercises diagrams, sources and a practical; allocate other additions as short examples. Any removals need a new decision.

Affected requirements: CS-04, D06-01–D06-10, CP-01.

[Answer]:
Answer date / authority:

## Q16 — Existing claim checks beyond AI additions

Decision: Correct inherited factual issues in these revisions or separately?

Why it matters: Old crypto `p31` describes signing as encrypting a hash, which is not a general description of signatures. Old secops `p09`–`p10` show a four-phase NIST SP 800-61 model without an edition. CA-01 requires inherited claims to be checked too.

Options: Approve specific source-backed corrections with preservation dispositions; make a separate factual maintenance change.

Recommendation: Use separate corrections, coordinated before final acceptance. Do not claim that preserving an inherited statement verifies it.

Affected requirements: CA-01, CA-03, D07-02, D10-02, CP-01.

[Answer]:
Answer date / authority:

## Q17 — Shared standards and legacy deck remediation

Decision: Schedule whole-deck remediation needed by the shared standards within these runs or in separate changes?

Why it matters: Many legacy slides use topic titles and lack the prescribed recap–End pair. The AI revisions preserve teaching content and do not authorize a full redesign. Missing mandatory evidence cannot be marked inapplicable.

Options: Authorize named layout/title/closing and notes work with the revisions; schedule a separate standards adoption change before whole-deck acceptance.

Recommendation: Schedule separate adoption work, retaining all baseline concepts. These planning specs set the target; existing decks are not represented as compliant.

Affected requirements: DD-01–DD-08, CA-03, DR-03, CP-01.

[Answer]:
Answer date / authority:

## Q18 — Existing assets and institutional branding

Decision: Confirm permissions and subjects for embedded third-party assets and the repeated DISCS footer, or select approved replacements?

Why it matters: Preserving the source does not establish asset ownership. No new photographs or cultural artwork are required by the AI additions.

Options: Supply item-level permissions for reused assets and institutional branding; approve equivalent editable redraws or licensed replacements where needed.

Recommendation: Inventory each reused occurrence before production and keep uncertain assets pending. Preserve meaning and credit; do not silently replace required visuals.

Affected requirements: CP-01, CP-02, VE-01–VE-03, DD-06.

[Answer]:
Answer date / authority:
