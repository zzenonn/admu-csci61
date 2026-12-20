# Design: Revise 08 Cryptography Hands-On

## Context

BASE-07 had 66 slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. The author removed the encrypt-and-sign seatwork slide and its notebook cells on `main` in `b4159d3` (R11, 2026-12-20), leaving 65 slides. The author's `16f73e2` on `main` (same date) then removed the notebook's “Exercise: encrypt an image with ECB and CBC” cells (zero-based 21–22; 68 → 66 cells), the `ecb-image` note pointing to that exercise and the `openssl` note's “Try -showcerts” instruction. `content-pack/baseline-verification.md` records the post-removal identities; the revision starts from `16f73e2`. The deck becomes 08 through the exact restructure map. R04 (2026-12-16, course author) selects revision of the retained deck with execution testing. Prior evaluated candidate and production run: none supplied; existing files are preservation sources.

## Goals / Non-Goals

Keep the deck’s teaching structure and practical outcomes, add the approved AI examples and complete the companion. Acceptance requires observed practical evidence. This pass is planning only: no notebook, demonstration, lab, renderer, judge or server is run.

## Decisions

Keep the existing signature code and briefly connect it to model-file integrity/provenance beside sign-v/sign. Label the model analogy conceptual and distinguish trusted origin/integrity from safe behavior. Preserve all classical ciphers, XOR/OTP, block modes, hashes/HMAC/passwords, public-key/hybrid examples, key exchange, PKI and key management. The removed `seatwork` identity has a dated author disposition (R11) and is neither restored nor replaced. The `ecb-image` slide keeps its pre-rendered ECB/CBC images as a demonstration; the removed notebook exercise is not restored.

R12 (2026-12-20, course author) applies DD-09. Slides and notes present code with captured output and name the notebook path; they do not ask students to run code. Rewrite the remaining baseline wording: `agenda` notes “code students run in the notebook” describe the notebook code; `speed-code` notes “Run it in the notebook; your numbers will differ” state that timings vary by machine; the `end` “Questions?” wording waits for Q26.

Keep notebook, code and practical learning outcomes; execution may require source-backed corrections, which remain visible in the preservation diff. No model download, training, model-specific code exercise or other student deliverable is added.

Apply the whole-deck shared standards through scoped revisions to the retained deck. Keep source slide IDs where possible and map all changed content. The full companion is completed during this revision under answered Q8. Use the pinned DISCS theme and course numeric contrast profile; proposed title-bar contrast is 5.039:1. Inherited claims receive the same source checks as new claims.

## Execution evidence contract

Follow `.agents/skills/spec-driven-decks/references/labs-and-notes.md`. Bind an exclusive environment and record OS/release, architecture/CPU features, vCPU/RAM/disk, exact software versions, privileges, working directories, network needs, input hashes and inherited state. Check official stack compatibility and download availability/integrity. Run documented learner steps in order as the documented user; draft observed notes from retained transcripts. Record failures and only the fixes actually verified. A remote guest does not establish a local installer or hypervisor test.

Run `notebooks/08_cryptography_hands_on.ipynb` (source identity NOTEBOOK-07) from a clean kernel in cell order, including its imports/setup and all teaching cells, then execute every demo presented on the slides or in notes that the notebook does not cover. Record Python/Jupyter, cryptographic library and command-line tool versions and the exact dependencies used. Bind each cell/demo to its slide IDs and claim.

Retain code/input hashes, all commands and cell outputs, stdout/stderr, exit status and timestamps. Check expected nonempty outputs and cryptographic invariants: round trips, mode/tamper effects, hash/HMAC comparisons and signature changed-byte rejection. Record random values and generated keys/IVs as variable; specific displayed excerpts must come from retained observations, and the claimed relationship must match the slides. Timings remain observations of the recorded environment. Repair stale or incorrect outputs with their code, slide and companion explanations, then rerun affected steps and the full notebook from a clean kernel before acceptance.

Compare actual observations with the slide/lab/companion claims. Route factual, semantic and output-interpretation mismatches to the content writer; runtime/setup/tool failures to the builder; mixed findings to content first. Update slides, speaker notes, companion and practical instructions together, check neighbouring claims and rerun affected execution. Missing required execution is UNKNOWN; demonstrated mismatches are findings. Both prevent acceptance until resolved under the frozen policy. No execution evidence exists from this planning pass.

## Risks / Trade-offs

Stale outputs or assumed environments → execute the entire required procedure and map every result. Nondeterministic values → label variable fields and verify claimed invariants against retained observations. Unsupported tools or unavailable evidence → the assigned verifier investigates within budget and escalates version/tool or unavailable-evidence decisions under Q13. Required evidence remains mandatory at every severity.

## Migration Plan

Schedule after author review of 01–03, which R16 (2026-12-20) released together in place of the 03-only pilot; 06 follows them. The supervisor applies the exact old/new path map once before this revision. The deck run owns `slides/08_cryptography_hands_on.bento.html`, `notes/08_cryptography_hands_on.md`, its plan/assets/screenshots, practical repairs and D08 rows. The notebook becomes notebooks/08_cryptography_hands_on.ipynb. Bind a fresh production branch/worktree, evidence directory and budget before launch; retain prior source and execution records. Only source hashes are reusable now; any later transcript reuse needs identical commands, inputs, versions, environment and claims.

## Review and completion

Freeze expanded scopes, editions, environment, rubric and policy. Run all deterministic checks and fresh visual/academic review of the exact candidate and complete companion, including execution transcripts. Repair every clear finding within scope, including P2s with P0/P1s; deduplicate underlying defects across judges while keeping every affected ID and source reference.

Follow `orchestration/termination-policy.yaml` and its one `final_p2_pass` after acceptance. The approved Q14 48-invocation/90-minute budget includes six invocations/ten minutes for that pass and one invocation/five minutes for goldfish/reporting. Freeze Q14-approved values; execution preparation may require a separately authorized bounded allowance. Keep the accepted candidate unless all final-pass checks, targeted fresh reviews and preservation conditions pass. Record the selected deliverable, unfinished clear fixes and stopping bounds. Goldfish follows repairs and remains report-only. Only author decisions enter `content-pack/questions.md`.

## Open Questions

Q11 source editions, Q15b pacing, Q28 demonstration images and Q29 execution environments remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 remains a separate lab-index decision. Revision mode, completed notes and mandatory execution are already decided; production authority is still separate. Planning validation: `openspec validate --all --strict`.
