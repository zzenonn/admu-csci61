# Author question register

Recorded 2026-12-16; updated 2026-12-20. Original decisions apply with R01–R19 in `deck-series.yaml`. Q19 and Q21–Q25 record the approved 2026-12-20 refinements. R13–R16 (same date, course author) answer Q12–Q14, Q18 and Q20, supersede Q15 and close the 07 case reference (Q27). R17 (same date, course author) restructures 07/08 into two integrated decks and is recorded as Q30. Q26 (End-slide wording), Q29 (routes and practical environments the Q13 answer leaves unnamed), Q31 (demonstration notebooks), Q32 (retiring the superseded crypto files) are open. R19 answers Q28 and Q33 and supersedes Q19's abstract-depth limit on the 03 case. R18/Q34 records the approved 09 security-story rewrite; Q35 holds its evidence gaps and Q36 its itemised cut sign-off. Recommendations and original options are historical where an answer supersedes them. Continue independent planning. Do not treat a blank answer as approval. Each answer needs its date and authority.

## Q1 — Lab number and scheduling

Decision: Which number should the prompt-injection lab use, and should existing lab numbers change?

Why it matters: A02 makes it the first lab tied to 05/06. Filename order need not be teaching order. JWT labs already relate to 05.

Options: Keep Labs 01–08 and add Lab 09, scheduled first in the 05/06 block; insert it as Lab 03 and shift old Labs 03–08 to 04–09; choose a different explicit sequence.

Recommendation: Keep existing numbers, add Lab 09, and state the teaching sequence separately. This preserves existing references. The name `LAB-AI` remains the planning identity until answered.

Affected requirements: CS-02, CS-03, D06-03, D06-10, D05-04, D11-03.

[Answer]: No prompt-injection lab for now. It is deferred, not rejected; deck 06 stays a lecture deck. Preserve the existing Lab 01–08 numbers and paths. See content-pack/deferrals.md.
Answer date / authority: 2026-12-16 / course author

## Q2 — Lab model, environment and cost

Decision: Which local model, hosted API or deterministic mock should the lab use, on what hardware, and at what per-student and class cost cap?

Why it matters: Model behavior, latency, access, offline use and reproducibility differ. A mock demonstrates application boundaries but cannot establish LLM behavior.

Options: Pin a small local model and runtime after a hardware trial; use a hosted API with a specified model, access plan and enforced spending cap; use a labelled deterministic mock with explicitly limited claims.

Recommendation: Try a small local model on the actual student hardware first. Use a mock only as a clearly labelled fallback after approval. No API fee is claimed for a local model, but compute, storage and setup costs still need estimates.

Affected requirements: D06-03, D06-10, CA-02, RT-01, DR-03.

[Answer]: not applicable while the lab is deferred.
Answer date / authority: 2026-12-16 / course author

## Q3 — Integrated renumbering baseline

Decision: Should physical renumbering wait until both stacked PRs merge?

Why it matters: This worktree already includes the forensics baseline from PR #5 on PR #4. Renames on different baselines can duplicate shifts or break links.

Options: Wait for both merges and select the integrated commit; authorize implementation on the current stack with explicit integration ownership.

Recommendation: Plan now and wait for the integrated baseline before renaming. Reconcile any intervening deck edits once.

Affected requirements: CS-01, CS-03, CS-05, CP-03.

[Answer]: PRs #4, #5 and #7 are merged into main at a747b8a. Renumbering uses that integrated baseline. The deck files are unchanged from d96678f; all ten deck byte comparisons and all 43 baseline inventory hashes were confirmed in this pass.
Answer date / authority: 2026-12-16 / course author

## Q4 — Duplicate cover titles in 01–03

Decision: Should the shared cover heading “Security and Risk Management: Concepts and Principles” be replaced with each deck's title in these changes or in a separate correction?

Why it matters: All three covers share this heading, although their subtitles differ. This is observed in their Bento JSON.

Options: Include explicit cover corrections in the respective revisions; preserve them and open a separate correction.

Recommendation: Make a separate small correction so AI additions stay easy to review.

Affected requirements: D01-02, D02-03, D03-04, DD-02, CP-01.

[Answer]: Rebuild decks 01, 02 and 03 from scratch to the shared standards, using each existing deck as source material under content-preservation. Resolve their cover titles inside each rebuild; every baseline concept is kept or has an explicit, author-visible disposition.
Answer date / authority: 2026-12-16 / course author

## Q5 — Deck 05 cover title

Decision: Should its “Secure System Design” heading change to “Secure Software Implementation” here or separately?

Why it matters: The subtitle already names Secure Software Implementation; the heading duplicates the previous deck's topic.

Options: Include a named correction in the 05 revision; make a separate correction.

Recommendation: Correct separately with Q4.

Affected requirements: D05-04, DD-02, CP-01.

[Answer]: Rebuild deck 05 from scratch to the shared standards and resolve its cover title as Secure Software Implementation inside that rebuild, preserving baseline concepts or recording explicit, author-visible dispositions.
Answer date / authority: 2026-12-16 / course author

## Q6 — Old 06 slide 54 title and question marks

Decision: Should the reported placeholder title be investigated and corrected in this change or separately?

Why it matters: The outline labels slide 54 “?”. Its actual `p54` JSON contains “Linear and Differential Analysis” and several “?” diagram labels. The outline may have selected a diagram label as the title; no rendered finding is claimed.

Options: Inspect the existing render and fix only the outline extraction if the title is sound; authorize a diagram/title repair if needed; handle both separately.

Recommendation: Inspect it in a separate correction, preserving the cryptanalysis explanation meanwhile.

Affected requirements: D07-02, CP-01, DD-02, CA-03.

[Answer]: Resolve the old 06 placeholder-title and diagram-label issue inside the rebuild of 07 Cryptography. Preserve the cryptanalysis concepts and check the inherited claim and visual meaning against sources.
Answer date / authority: 2026-12-16 / course author

Under R17 (2026-12-20, course author) the cryptanalysis concepts are taught in 07's attack-model part. `p54` keeps its title “Linear and Differential Analysis”; its “?” labels mark unknown quantities in the diagram. The rebuild teaches linear cryptanalysis as a known-plaintext attack and differential cryptanalysis as primarily a chosen-plaintext attack (HAC-7, Note 7.91), which resolves the placeholder question.

## Q7 — Old 09 slides 27–29

Decision: Should the footer-only extracted titles be investigated and repaired here or separately?

Why it matters: `p27`–`p29` have no non-footer text elements in the JSON extraction. Their images remain baseline content; the extraction alone cannot establish that the rendered slides are empty.

Options: Add proper editable titles after image review within the 10 revision; handle the slides separately.

Recommendation: Inspect and correct separately. Do not discard their RAID visuals.

Affected requirements: D10-02, CP-01, DD-02, VE-01.

[Answer]: Resolve old 09 slides 27–29 and their inherited title/visual issues inside the rebuild of 10 Security Operations. Preserve the RAID concepts and visual relationships with an explicit source-to-content disposition.
Answer date / authority: 2026-12-16 / course author

## Q8 — Empty and incomplete lecture notes

Decision: Should full companions be completed in these revisions or in a separate notes change?

Why it matters: Eight notes files contain only headings. Old 07 has links and old 10 has an outline; neither is a complete companion. CA-03 requires explanations in slide order for every deck.

Options: Complete each revised deck's notes during its run and assign network notes separately; complete all companions in a dedicated coordinated change before accepting decks.

Recommendation: Complete companions alongside affected deck runs, with a separate owner for network notes. Keep acceptance pending where the companion is incomplete.

Affected requirements: CA-03, DR-03, CS-05 and all per-deck preservation requirements.

[Answer]: Notes for rebuilt decks are produced in the rebuild; notes for revise-only decks are completed in their revision.
Answer date / authority: 2026-12-16 / course author

## Q9 — Theory and hands-on crypto overlap

Decision: Should repeated crypto topics be streamlined now or separately?

Why it matters: Old 06 and 07 both cover XOR, algorithms, hashes, signatures and key management. Removing or moving content exceeds the approved brief signing addition.

Options: Preserve repetition as concept-then-practice; authorize a separate overlap review and teaching redistribution.

Recommendation: Preserve both now. Review overlap separately with explicit keep/move/remove decisions.

Affected requirements: D07-02, D08-02, CP-01, CS-04.

[Answer]: Rebuilt 07 Cryptography keeps the concepts and points to 08 Hands-On for practice. Record keep/move decisions per topic in the 07 design for author review; every baseline concept is kept or has an explicit, author-visible disposition.
Answer date / authority: 2026-12-16 / course author

Superseded 2026-12-20 / course author (R17, Q30): the theory/hands-on split ends. 07 and 08 each integrate theory and code, duplicate topics are merged into one treatment, and `content-pack/decks/07-08-coverage-map.md` gives every source slide and notebook cell a disposition. The per-topic keep/move table and D07-04 are retired.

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

[Answer]: Approve the documented theme adaptations: white titles on #0077A3 at 5.039:1 and the other recorded numeric contrast, type and footer choices in `deck-series.yaml`. Calibration examples are selected at production preflight. Actual composited pairs still need render evidence.
Answer date / authority: 2026-12-20 / course author (R16)

## Q13 — Role routes and execution tools

Decision: Who or which model fills each route, and which environments and check adapter will run production and the required 08/11 practicals?

Why it matters: No route, browser version, evidence directory or harness is selected. The 08 notebook/demos need exact Python/Jupyter/package/CLI versions; 11 needs The Sleuth Kit, Autopsy and demo utilities on a recorded evidence image. The copied package is instructions only.

Options: Use named people with a supervised evidence process; select model/tool routes with separate fresh read-only judges.

Recommendation: Choose routes after a small authorized preflight. Maintain independent visual and academic contexts whichever actors are selected.

Affected requirements: RT-01–RT-03, DR-01–DR-04, CS-05, D08-03, D11-04.

[Answer]: Content writer: Opus 5.5 (`claude -p --model us.anthropic.claude-opus-5-5`). Builder: Sonnet 5.5 (`claude -p --model us.anthropic.claude-sonnet-5-5`). Orchestrator, visual judge, academic judge and goldfish: separate fresh read-only Astra contexts (`codex exec -p astra-plan`). Runs execute on the Hermes host, one deck at a time, with no worker instance. The loop harness lives at `tools/loop/` inside the checkout, untracked (excluded locally, not committed).
Answer date / authority: 2026-12-20 / course author (R16). Supervisor and adjudicator routes and the 08/11 practical environments are not named in this answer; see Q29.

## Q14 — Production budgets

Decision: Approve or replace the proposed limits and any spending caps?

Why it matters: The proposed 32 invocations, three main-loop repairs and 60 minutes include a final P2 reserve of six invocations/ten minutes and a goldfish/reporting reserve of one invocation/five minutes. These are local defaults; the remaining main-loop capacity is 25 invocations and 45 minutes. Invocation counts do not establish a dollar cap.

Options: Trial these defaults for the pilot after a separately bounded preflight; set different limits with enough time for the 08/11 execution evidence, both judges and handoff.

Recommendation: Use preflight measurements to select a realistic budget. Lab setup may need its own bounded preparation allowance.

Affected requirements: DR-03, DR-04, D08-03, D11-04.

[Answer]: Per deck: 48 invocations, 5 repair rounds, 90 minutes wall time and a 10-minute action limit. The single final P2 pass and the goldfish reserve sit inside those totals. The existing reserves are retained: six invocations/ten minutes for the final P2 pass and one invocation/five minutes for goldfish/reporting, leaving 41 invocations and 75 minutes for the main loop. No provider spend cap was set.
Answer date / authority: 2026-12-20 / course author (R16)

## Q15 — Pilot order

Decision: Which deck is produced first, and when is the rest scheduled?

Why it matters: The pilot establishes the rebuild approach before the remaining decks are scheduled.

Options: Rebuild 03 first; produce 06 first.

Recommendation: Follow the course author’s selected 03 pilot and 06 follow-up.

Affected requirements: CS-04, CS-08, D03-04, D03-05, CP-01.

[Answer]: Rebuild 03 Risk and Threat Modeling first as the pilot. Deck 06 AI Security follows. Schedule the remaining decks after the author reviews the pilot. Class-time pacing remains open separately as Q15b.
Answer date / authority: 2026-12-16 / course author

Superseded 2026-12-20 / course author (R16): the author released 01–03 for production together. Runs still execute one deck at a time (Q13); 06 follows, and the remaining schedule follows author review of 01–03. Each run still needs its own go.

### Q15b — Class-time pacing

Decision: How much class time should the eleven-deck course and its integrated AI additions receive?

Why it matters: The rebuilds preserve existing concepts. No contact-hour total or assessment weights have been supplied.

Options: Allocate time after reviewing the 03 pilot; specify per-deck time now and reconcile it against the preserved scope.

Recommendation: Use the pilot to estimate pacing, then allocate time without silently removing baseline concepts.

Affected requirements: CS-04, CS-07, CP-01.

[Answer]:
Answer date / authority:

## Q16 — Existing claim checks beyond AI additions

Decision: Correct inherited factual issues in these revisions or separately?

Why it matters: Old crypto `p31` describes signing as encrypting a hash, which is not a general description of signatures. Old secops `p09`–`p10` show a four-phase NIST SP 800-61 model without an edition. CA-01 requires inherited claims to be checked too.

Options: Approve specific source-backed corrections with preservation dispositions; make a separate factual maintenance change.

Recommendation: Use separate corrections, coordinated before final acceptance. Do not claim that preserving an inherited statement verifies it.

Affected requirements: CA-01, CA-03, D07-02, D10-02, CP-01.

[Answer]: Resolve inherited-claim issues inside each rebuild, including the digital-signature explanation in 07 and the dated incident-response model in 10. Verify inherited and new claims; preserve the teaching concept or record an explicit, author-visible disposition.
Answer date / authority: 2026-12-16 / course author

Under R17 the digital-signature correction (`p31`, with `p18`/`p21`) belongs to rebuilt 08 (D08-06). 07 corrects `p26` (parity and CRC are error-detection codes, not MACs) and `p12` (dated algorithm list); 08 also corrects `p42` (DES listed under key generation).

## Q17 — Shared standards and legacy deck remediation

Decision: Schedule whole-deck remediation needed by the shared standards within these runs or in separate changes?

Why it matters: Many legacy slides use topic titles and lack the prescribed recap–End pair. The AI revisions preserve teaching content and do not authorize a full redesign. Missing mandatory evidence cannot be marked inapplicable.

Options: Authorize named layout/title/closing and notes work with the revisions; schedule a separate standards adoption change before whole-deck acceptance.

Recommendation: Schedule separate adoption work, retaining all baseline concepts. These planning specs set the target; existing decks are not represented as compliant.

Affected requirements: DD-01–DD-08, CA-03, DR-03, CP-01.

[Answer]: Rebuild 01, 02, 03, 04, 05, 07, 09 and 10 from scratch to the shared standards. Integrate each approved AI addition into its content flow; 09 gains no AI content and 10 gains assisted triage and handling only. Each rebuild includes its lecture companion. Keep 08 and 11 for revision with completed companions and execution testing before acceptance.
Answer date / authority: 2026-12-16 / course author

## Q18 — Existing assets and institutional branding

Decision: Confirm permissions and subjects for embedded third-party assets and the repeated DISCS footer, or select approved replacements?

Why it matters: Preserving the source does not establish asset ownership. No new photographs or cultural artwork are required by the AI additions.

Options: Supply item-level permissions for reused assets and institutional branding; approve equivalent editable redraws or licensed replacements where needed.

Recommendation: Inventory each reused occurrence before production and keep uncertain assets pending. Preserve meaning and credit; do not silently replace required visuals.

Affected requirements: CP-01, CP-02, VE-01–VE-03, DD-06.

[Answer]: Keep the DISCS footer logo. Reuse no images or embedded assets from the old decks; reconstruct every diagram natively as editable Bento shapes, flow diagrams especially. `reuse_policy` and the source-asset inventory record old images as “redraw natively” or “not used”.
Answer date / authority: 2026-12-20 / course author (R16). The 08 ECB/CBC demonstration images are not diagrams; their replacement is Q28.

## Q19 — Apple Pay Express Transit and Visa risk case

Decision: Add the case to the 03 pilot after risk responses and residual/acceptable risk?

Why it matters: It gives students a documented decision to evaluate using likelihood × impact, response choices, compensating controls, risk transfer and stakeholder costs.

Options: Add the applied case to 03; defer it to a later curriculum pass.

Recommendation: Use the paper for technical and disclosure facts, clearly attributed 2021 public statements, and a two-perspective risk-register discussion.

Affected requirements: D03-06–D03-08, CA-01–CA-04, CP-01.

[Answer]: Add the case under R06. Keep technical depth at the paper's abstract/introduction level, with no protocol fields, message contents or attack steps. Distinguish company positions, researchers' observations and classroom risk analysis. Include mitigation feasibility, uncertain likelihood, financial transfer and remaining cardholder costs. Students complete a risk-register row from Visa's view and another from a cardholder's view and justify a response. Post-paper status stays unverified without primary evidence. Preserve exact attribution: Section IV-E reports positions, not a verbatim transcript; BBC attributes its zero-liability quotation to Apple describing Visa's policy.
Answer date / authority: 2026-12-20 / course author (R06; source-attribution qualifications documented in source-verification.md)

Superseded in part: Q24/R11 removes the risk-register activity and retires D03-08. Q25/R12 makes the whole case presented material: the lecture explains the decision and its analysis; students are not asked to evaluate it.


R19 (2026-12-20, course author) supersedes this answer's depth limit: the case now teaches the attack mechanics (D03-10, `decks/03-visa-mechanics.md`); the magic-bytes value stays withheld.

## Q20 — Home for third-party and vendor risk management

Decision: Place vendor assessment, contracts and ongoing monitoring in 03 Risk and Threat Modeling or 02 Security Governance?

Why it matters: This material is moving out of Network Security; its destination determines prerequisites, ownership and pacing.

Options: 03 beside the Visa case; 02 beside governance responsibilities.

Recommendation: 03, where the case gives a concrete example of shared responsibility and risk ownership.

Affected requirements: CS-04, CP-01; future 02/03 content requirements and the separately redesigned 09 scope.

[Answer]: “This vendor risks supply chain attacks. I think it can go into number 3.” Third-party, vendor and supply-chain risk belong in 03 Risk and Threat Modeling. 03 adds vendors, suppliers, service providers and software dependencies as threat sources and attack surface, software supply-chain attacks in general terms, and vendor risk treatment, with general unnamed illustrations; the author shares specific incidents in class. Material only: no student activity, exercise or discussion prompt.
Answer date / authority: 2026-12-20 / course author (R13). Implemented as D03-09 in the 03 change; the 09 change is not edited in this pass.

Record date / authority: 2026-12-20 / course author (R07); destination answered by R13.

## Q21 — AI applications of design principles

Decision: Move the four A06 applications from 04 into 06?

Why it matters: 04 teaches general design principles; 06 applies them to its retrieval and tool boundaries.

Options: Integrate all four applications into 06; retain their earlier placement in 04.

Recommendation: Integrate them into D06-B04/B06 with a backward reference to 04.

Affected requirements: former planned D04-01/D04-02; D06-06, D06-08, D06-09, CS-06.

[Answer]: 04 has no AI content. Move least privilege for agent tools, zero trust for model output, human approval before risky actions and untrusted context as a trust zone into 06 retrieval/tool-boundary and layered-defence explanations. Retire the two unimplemented D04 requirements without reusing their IDs; retain their meaning in D06-06/D06-08 and their lineage in planning records.
Answer date / authority: 2026-12-20 / course author (R08)

## Q22 — SSO and privileged access management

Decision: Move SSO and PAM from old Network Security slides 49–50 into 04 IAM?

Why it matters: Identity operations belong beside access models; source lineage prevents duplication or lost networking content during the later 09 redesign.

Options: Move the two topics to 04; retain their earlier Network Security placement.

Recommendation: Include them in the short operational IAM part.

Affected requirements: D04-07, D04-03, CP-01, CS-04.

[Answer]: Move SSO and PAM into 04. The 04 design records BASE-08/p49 SSO and BASE-08/p50 PAM and the later removal from 09. Preserve the other source-slide topics for their network owner. Do not edit the 09 change in this pass.
Answer date / authority: 2026-12-20 / course author (R09)

R18/Q34 now completes this planning handoff. The SSO/PAM move stands; the instruction to retain every other remote-access topic is superseded by the itemised 09 coverage map and Q36 cut register.

## Q23 — Operational IAM and Secure Access corrections

Decision: Extend the preserved Secure Access sequence with identity operations and conceptual federation?

Why it matters: Students need to connect access models to maintaining identities and to the JWT material in 05.

Options: Add a short part after the access-control models; keep the earlier model-only scope.

Recommendation: Explain lifecycle events, access recertification and federation through a small organisational example.

Affected requirements: D04-05–D04-07, D04-03, CA-01, CP-01.

[Answer]: Preserve the reference monitor, Bell-LaPadula, Biba, Brewer-Nash, HRU, Graham-Denning, access matrix, MAC/DAC/NDAC/RBAC/rule/attribute models and MFA. Follow them with joiner/mover/leaver provisioning and deprovisioning, periodic access reviews and recertification, and SAML/OAuth 2.0/OpenID Connect roles and assertions at conceptual depth. Link forward to 05 JWT. Correct old p49's wrong MFA title and consolidate p50's duplicate of p39 while mapping both source identities to the preserved meaning.
Answer date / authority: 2026-12-20 / course author (R10)

## Q24 — Student deliverables beyond the author's request

Decision: Keep the student activities, exercises and seatwork that planning passes added or preserved, or limit the specs to the deliverables the author requested?

Why it matters: Labs and activities will be planned separately. Unrequested deliverables add scope, verification rows and production work.

Options: Remove added student deliverables from every spec file; keep them pending a separate activities plan.

Recommendation: Remove them, keeping lecture companions, existing labs and links, existing worked examples and code demonstrations, and the review/report artifacts the workflow uses.

Affected requirements: D03-07, D03-08 (retired), D08-02, CP-01.

[Answer]: Add no student deliverables beyond what the author asked for. Remove any added student activity, exercise, seatwork, quiz, discussion prompt, assessment item, risk-register exercise, capstone or check-for-understanding requirement with its verification rows and tasks, including the 03 Apple Pay/Visa risk-register activity. The Crypto Hands-On seatwork slide and its notebook cells were removed from `main` in b4159d3: the 08 specs and notes plans no longer require or preserve seatwork, and the deck has 65 source slides instead of 66. Keep lecture companions (Q8/Q17), existing labs and their links, existing worked examples and code demonstrations, and the review/report artifacts. In the 03 addendum, “existing risk-analysis exercises” reads “existing risk-analysis examples”.
Answer date / authority: 2026-12-20 / course author (R11)

## Q25 — Student asks in slides and notes

Decision: May slides, speaker notes and lecture companions address any task, question or prompt to students?

Why it matters: R11 removed added deliverables, but planning still contained scenarios and plan lines framed as student tasks, a closing rule requiring an audience action, and baseline slides and notes that set tasks or questions.

Options: Present material only until the author specifies deliverables; keep prompts and checks for understanding in slides and notes.

Recommendation: Present material only, applying one shared requirement to every deck.

Affected requirements: DD-03, DD-07, DD-09 (new), CS-04, CP-01, D01-01, D02-02, D03-07, D04-06, D04-07, D05-03, D06-01, D06-07, D07-01, D07-04, D08-01, D08-02, D10-01, D11-01, D11-02, D11-03.

[Answer]: “Do not put any deliverables in the slides. I will determine what they are later on. … Both the slides and the notes, at least for now, must just be examples and discussion. They should not ask anything from the student, no deliverable, no discussion, or anything.”
Answer date / authority: 2026-12-20 / course author (R12)

R15 (2026-12-20, course author) restates this as the current scope: labs and student activities will be planned later by the author, slides and notes focus on content for now, and existing labs and their links stay.

Meaning recorded in DD-09: slides, speaker notes and lecture companions present material — explanations, worked examples, demonstrations with captured output, case studies and the instructor's own discussion of them. They never address a task, question or prompt to students. Existing labs and the links to them, the 08 notebook and other code demonstrations, worked examples, lecture companions as instructor-facing material, and review artifacts remain. A slide may name an existing lab and what it covers; the lab's own instructions stay in the lab file. Baseline wording that sets students a task or question is rewritten as presented material, or removed with an R12 disposition under CP-01. `main` commits b4159d3 and 16f73e2 already removed the 08 seatwork slide (66 → 65 slides), the notebook seatwork cells and the notebook's ECB/CBC image exercise (zero-based cells 21–22), and the notes wording pointing students to that exercise and to `-showcerts`.

## Q26 — End-slide “Questions?” sign-off

Decision: Does the baseline End sign-off “Thank You / Questions?” (old 07 `end`, old 10 `end`) count as a student ask under R12?

Why it matters: DD-07 allows End only a short sign-off. “Questions?” invites students to speak. The author's 16f73e2 edit removed other student-directed wording from old 07 and kept this sign-off.

Options: Keep “Thank You / Questions?” as the theme sign-off; use a sign-off without a question, such as “Thank You”.

Recommendation: Use “Thank You” alone in every deck. R12 excludes “discussion, or anything”, and a sign-off without a prompt satisfies DD-07 either way.

Affected requirements: DD-07, DD-09, D08-02, D11-03, CP-01.

[Answer]:
Answer date / authority:

Until answered, End-slide wording is pending: the coverage maps record the two baseline “Questions?” items against Q26 and no deck adds a new prompt.

## Q27 — 07 reference to the Apple Pay/Visa case

Decision: Should 07 Cryptography refer back to the 03 Apple Pay/Visa case?

Why it matters: A separate 07/08 planning brief raised the question; no 07 change or record contains such a reference.

Options: 07 stands alone; 07 refers back to the case.

Recommendation: Not applicable; answered directly.

Affected requirements: D07-01–D07-04, CS-04.

[Answer]: 07 Cryptography stands on its own and does not refer back to the Apple Pay/Visa case.
Answer date / authority: 2026-12-20 / course author (R14). Closed: no 07 reference is planned.

## Q28 — 08 ECB/CBC demonstration images under the Q18 reuse rule

Decision: How should revise-only 08 replace its three embedded demonstration images (`img-plain`, `img-ecb`, `img-cbc` on the `ecb-image` slide), now that Q18 reuses no old-deck images?

Why it matters: D08-02 keeps `ecb-image` and its pre-rendered ECB/CBC images as a demonstration. These images show encryption output and are not diagrams, so “reconstruct natively as Bento shapes” does not fit them. The two author rules conflict for this one slide.

Options: Regenerate the three images from the recorded D08-03 notebook execution and treat them as new captured output; redraw the pattern-leak idea natively as an editable illustration; drop the images and explain the result in text.

Recommendation: Regenerate them from the recorded notebook execution, which D08-03 already requires. Record the regenerated files as new evidence, not as reuse.

Affected requirements: D08-02, D08-03, CP-01, CP-02, VE-01.

[Answer]: Regenerate the three images from the recorded build-time notebook run (“That is fine for Q28. I think it is meant to be encryption output anyway”). They are new captured output, not reuse.
Answer date / authority: 2026-12-20 / course author (R19).

Until answered, the inventory marks these images as not reused and pending Q28.

R17 (2026-12-20) moves `ecb-image` into rebuilt 07 (D07-08). The R17 brief calls these “existing pre-rendered images”; Q18 forbids reusing old-deck images. The 07 plan regenerates the three images from the recorded build-time run of the 07 notebook (the recommended option) and treats them as new captured output. Q28 stays open until the author confirms; affected requirements now include D07-08 and D07-10.

## Q29 — Routes and environments not named in the Q13 answer

Decision: Who fills the supervisor and adjudicator roles, and which pinned environments run the 08 notebook/demos and the 11 Sleuth Kit/Autopsy material?

Why it matters: The Q13 answer binds the writer, builder, orchestrator, both judges and goldfish. The termination policy allows one adjudication pass, and D08-03/D11-04 require recorded execution environments before acceptance.

Options: Name an adjudicator route (for example, another separate fresh read-only Astra context) and a supervisor; pin the 08/11 environments at their production preflight.

Recommendation: Use a separate fresh read-only Astra context for adjudication and the course author's supervising session as supervisor. Pin the 08/11 environments when those decks are scheduled; 01–03 need no practical environment.

R17 (2026-12-20) adds a recorded execution requirement for 07 (D07-10) and extends 08's (D08-03). The 07 environment needs Python 3, Jupyter, pyca/cryptography and Pillow. The 08 environment also needs an OpenSSL 3.5 or later CLI (or another verified ML-KEM/ML-DSA/SLH-DSA implementation) and network access for the certificate-chain capture. The planning host's OpenSSL 3.0.13 lacks these algorithms; the exact commands must be verified at preflight.

Affected requirements: DR-01–DR-03, D07-10, D08-03, D08-11, D11-04.

[Answer]:
Answer date / authority:

## Q30 — Restructure 07/08 into two integrated cryptography decks

Decision: Keep the theory deck (07) and the hands-on deck (08) as separate decks, or integrate theory and code in both?

Why it matters: The old split taught each topic twice, once in theory and again in code. Q9 kept the split and directed code to 08.

Options: Keep the theory/hands-on split (Q9); integrate theory and hands-on in two decks divided by subject.

Recommendation: Not applicable; answered directly by the author.

Affected requirements: D07-02, D07-03, D07-05–D07-10 (D07-01 and D07-04 retired), D08-01–D08-12, CS-01, CS-02, CS-04, CS-07, CP-01, DD-09.

[Answer]: “Instead of talking about it theoretically and then hands-on, we integrate the theory and hands-on together.” 07 Classical and Symmetric Cryptography; 08 Asymmetric Cryptography and Cryptographic Implementation. Eleven decks; 09–11 keep their numbers; both decks are rebuilt from scratch, so 08 is no longer a revision. Each topic follows concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway. Pass-the-hash, Kerberos attacks and ransomware (old 06 `p57`, `p64`, `p65`) are removed, not moved. 07 stands alone and does not refer to the Apple Pay/Visa case. Content only: no seatwork, exercises, quizzes, checks, discussion prompts or other student asks in slides or notes; the author plans labs and activities later. Existing labs and their links stay (Lab 02 hashes/passwords, Lab 04 JWT ECDSA, Lab 05 RC4). PQC learning goals: students understand what post-quantum cryptography is, why it is important and what makes it difficult, from both a technical and a business perspective. Mechanics go on hidden slides linked from and back to the visible slides; because PDF export drops hidden slides, the notes carry the same explanation. Model signing and provenance stays a brief application (A08), now in 08. Examples are general illustrations; no instructor war stories on slides.
Answer date / authority: 2026-12-20 / course author (R17). Supersedes Q9 and the 07/08 parts of R03/R04; A08's placement moves from 07 to 08. Implemented in `rebuild-deck-07-cryptography`, `rebuild-deck-08-asymmetric-cryptography` (renamed from `revise-deck-08-model-signing`) and `content-pack/decks/07-08-coverage-map.md`.

## Q31 — One demonstration notebook per deck

Decision: Should each rebuilt crypto deck have its own demonstration notebook in slide order, replacing the single old notebook?

Why it matters: R17 integrates code into both decks. The old notebook (`notebooks/07_cryptography_hands_on.ipynb`, NOTEBOOK-07) is written for learners: its first cell says “Run the cells in order” and lists `pip install` steps. Under DD-09 the notebooks are instructor demonstration material whose outputs are captured at build. Some 08 demonstrations are not Python: the OpenSSL post-quantum size comparison and the live certificate-chain capture run as shell commands and need OpenSSL 3.5 or later and network access.

Options: (a) Two notebooks, `notebooks/07_classical_symmetric_cryptography.ipynb` and `notebooks/08_asymmetric_cryptography.ipynb`, in slide order, with the shell demonstrations as recorded cells that call the CLI; (b) one combined notebook in two parts; (c) two notebooks for Python plus separate recorded shell transcripts for the CLI demonstrations.

Recommendation: (a), the planned default. Each slide's code maps to one notebook cell, and a clean-kernel run per deck yields the captured outputs. Publishing a notebook to students as reference does not ask them to do anything; the author decides whether to publish it when planning activities.

Affected requirements: D07-10, D08-03, CS-02, CS-03, DD-09.

[Answer]:
Answer date / authority:

Until answered, the plans use (a). The old notebook stays a preserved source (NOTEBOOK-07); its cells are mapped in the coverage map.

## Q32 — Retiring the superseded crypto files

Decision: What happens to the old crypto decks, notes, screenshots and notebook once rebuilt 07 and 08 are integrated?

Why it matters: R17 retires the old one-to-one mapping (old 06 → 07, old 07 → 08). Both old decks now feed both new decks, and the new files take new slugs. The series renumbering (old 10→11 down to 06→07) still runs before new 06 occupies its number, so until rebuilt 07/08 arrive the old decks remain the teachable crypto material at interim paths. Leaving them in place afterwards would give the current tree two sets of 07/08 files.

Options: (a) The renumbering moves the old files to interim paths `slides/07_cryptography.bento.html`, `slides/08_cryptography_hands_on.bento.html`, matching notes/screenshots and `notebooks/08_cryptography_hands_on.ipynb`; the supervisor removes them from the current tree in the same integration that adds rebuilt 07/08, with history and the baseline manifest as the record; (b) move them to an `archive/` folder instead of removing them; (c) leave them in place and only update the indexes.

Recommendation: (a). Git history, `baseline-inventory.csv` and the coverage map keep the source identities; indexes then list exactly eleven current decks.

Affected requirements: CS-01, CS-03, CS-05, CP-01.

[Answer]:
Answer date / authority:

Until answered, the restructure map records the interim paths and marks their retirement pending Q32. Planning deletes nothing.

## Q33 — Fault injection against neural networks (old 06 `p62`)

Decision: Keep or drop the first bullet of old `p62`, “Attacks against Deep Neural Networks (DNN)”?

Why it matters: R17 asks for fault injection at concept level in 08's implementation part. The slide's other bullets (inserting faults with physical access, laser or voltage; recovering secret keys; compromising PINs) are cryptographic. The neural-network bullet is not, it has no source in the baseline, and R17 does not list it among the removals.

Options: Drop the bullet with a dated disposition; keep one sourced sentence noting that fault techniques also target machine-learning hardware; move the idea to 06 AI Security (a separate change).

Recommendation: Drop it. 08 teaches fault injection against cryptographic implementations (Boneh, DeMillo and Lipton), and 06 already covers model attacks from its own sources.

Affected requirements: D08-02, D08-10, CP-01.

[Answer]: Drop the bullet (“I don't think it belongs there”).
Answer date / authority: 2026-12-20 / course author (R19).

Until answered, the coverage map marks this bullet “pending Q33”; it is neither silently removed nor planned onto a slide.


## Q34 — Approved 09 security-story rebuild

Decision: Replace the previous all-content Network Security plan with the approved outline after the previous-semester networking course.

Why it matters: The old plan retained all 65 slides' networking history and remote-access subject matter. The author now chooses a brief recap and an eight-part security story.

Options: Approved security-story rebuild; retain the old broad networking survey.

Recommendation: Apply the approved outline with a complete source disposition map, conceptual protocol explanations and editable diagrams.

Affected requirements: D09-01–13, CP-01, CS-04/CS-06, DD-09; 04 SSO/PAM handoff; 08→09→10 progression.

[Answer]: Rebuild in this order: brief layer controls; rogue AP, rogue DHCP, ARP spoofing, DNS cache poisoning (DNSSEC versus DoH/DoT), SSL stripping/HSTS, one slide each, then endpoint trust; TLS 1.3/IPsec/WireGuard/WPA2-WPA3 linked to 08; endpoint/insider limits and 04 defence in depth (old 04 p14–p21); firewalls/NGFW, DMZ, segmentation/microsegmentation, NAC/802.1X and VLAN hopping; zero trust/ZTNA citing NIST SP 800-207; edge threats before rate limiting, provider filtering/scrubbing, anycast, CDNs and WAFs; existing retailer case then recap. Cut BGP/RPKI, networking history, separate remote access, SSO/PAM (moved to 04), SPF/DKIM/DMARC, other incident stories and software demos. No AI or student asks. General illustrations only; cloud only as examples. Labs 01/07 and their links remain references. Supersede the earlier all-65-slide teaching plan, account for every source slide and list cuts for sign-off. Planning only, one writer, local commits; no subagents or production.
Answer date / authority: 2026-12-20 / course author, approved `brief-network-09.md` (R18)

The resulting planning budget is 40 visible slides including cover, recap and End; class-time allocation remains Q15b. This budget is a planning estimate, not an additional author answer on contact hours.

## Q35 — 09 source gaps before production

Decision: Obtain the remaining authoritative VLAN-hopping evidence and resolve the brief's claim that botnet floods represent “most DDoS”.

Why it matters: NET-18 is required VLAN content but detailed switch behaviours/mitigations are not yet verified. CISA's March 2024 guide supports botnets occurring “often”; it supplies no majority prevalence estimate with a defined population. Neither approval of scope nor an HTTP success establishes those facts.

Options: Obtain authoritative switching guidance and a dated/population-defined prevalence study; retain sourced conceptual VLAN coverage once verified and omit the unsupported majority wording; request a changed scope if required evidence cannot be obtained.

Recommendation: Resolve VLAN evidence before content freeze and use the qualitative botnet explanation without “most” unless suitable statistics are verified. Keep both source limitations explicit in the evidence ledger; do not silently drop required VLAN content.

Affected requirements: D09-07/S01, D09-09/S01, D09-13/S01, CA-01; NET-18 and NET-22.

[Answer]:
Answer date / authority:

The writer attempted official switching references (404/generic pages) and NSA guidance (403); these are not cited as supporting evidence. The retailer's exact BMS/default-password path is also unverified, but no author choice is needed to correct that inherited assertion: the plan uses qualified reported credentials and an illustrative topology under R18.

## Q36 — Itemised 09 cut-slide sign-off

Decision: Review the per-slide dispositions implementing the already-approved outline, especially incidental topics omitted from its secure-channel set.

Why it matters: R18 authorizes the restructure and specifically requests each old cut slide for sign-off. The map distinguishes whole-slide cuts, partial cuts, retained corrections and topics moved to other decks.

Options: Sign off the map as written; identify particular source meanings to restore within the approved story and revise the budget; amend the outline explicitly.

Recommendation: Sign off `content-pack/decks/09-coverage-map.md`: 65 rows; 23 whole-slide cuts **p05, p06, p07, p08, p09, p10, p13, p15, p18, p24, p29, p35, p36, p37, p38, p39, p40, p41, p44, p45, p46, p47, p52**. PGP/S/MIME (p07), VoIP/SRTP (p46) and secure voice (p52) are individually visible off-outline cuts. Review the partial-topic list too, including p49/p50 SSO/PAM moves to 04 and the retained but corrected retailer case.

Affected requirements: D09-01/S01, CP-01, D04-03/D04-07.

[Answer]:
Answer date / authority:

Outline authority is answered Q34/R18; this blank field records the requested later itemised sign-off, not a reason to stop authorized planning. No teaching source is removed by this pass.
