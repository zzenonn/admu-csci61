# Design: Revise 11 Digital Forensics

## Context

BASE-10 has 39 slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e` and becomes 11 through the exact restructure map. R04 (2026-12-16, course author) selects revision of the retained deck with execution testing. Prior evaluated candidate and production run: none supplied; existing files are preservation sources.

## Goals / Non-Goals

Keep the deck’s teaching structure and practical outcomes, add the approved AI examples and complete the companion. Acceptance requires observed practical evidence. This pass is planning only: no notebook, demonstration, lab, renderer, judge or server is run.

## Decisions

Keep the current acquisition, evidence/custody, disks, carving, artifacts/timelines, limits and reporting sequence. Add deepfakes and C2PA to authenticity/limits and agent logs as documentary evidence beside the existing artifact material. Explain provenance validation separately from event truth, absent credentials separately from proof of fabrication, and recorded actions separately from human attribution.

Keep the Sleuth Kit/Autopsy lab outcomes and exact dataset/checksum bytes. Repair verified procedural/output mismatches within scope with attributable evidence; keep deepfake/C2PA/agent examples conceptual unless separately evidenced.

R12 (2026-12-20, course author) applies DD-09. Lab 08 and its instructions are unchanged, but slides and notes name the lab and what it covers rather than assigning its steps. Rewrite the baseline `lab` slide's “What you will do” list as a description of what Lab 08 covers, with its path. Its notes' “Students need their Kali VM…” become the lab's platform requirements, and the `custody` notes' “Lab 08 has you write one” state that Lab 08 includes a custody record. The `end` “Questions?” wording waits for Q26. As the final deck, 11 closes by naming Lab 08 and NIST SP 800-86/the pinned C2PA specification as resources, without an audience action (DD-07). Investigator guidance written in the second person, such as `conduct` and `hash-verify`, is professional-practice content.

Apply the whole-deck shared standards through scoped revisions to the retained deck. Keep source slide IDs where possible and map all changed content. The full companion is completed during this revision under answered Q8. Use the pinned DISCS theme and course numeric contrast profile; proposed title-bar contrast is 5.039:1. Inherited claims receive the same source checks as new claims.

## Execution evidence contract

Follow `.agents/skills/spec-driven-decks/references/labs-and-notes.md`. Bind an exclusive environment and record OS/release, architecture/CPU features, vCPU/RAM/disk, exact software versions, privileges, working directories, network needs, input hashes and inherited state. Check official stack compatibility and download availability/integrity. Run documented learner steps in order as the documented user; draft observed notes from retained transcripts. Record failures and only the fixes actually verified. A remote guest does not establish a local installer or hypervisor test.

Use the preserved Lab 08 evidence bundle `labs/lab08/rvaldez_usb.dd.gz` and `labs/lab08/rvaldez_usb.dd.sha256`, or a separately authorized image with its own identity. Record compressed and extracted image hashes, size, format, acquisition/custody record and the actual checksum comparison before analysis; verify the image again afterward. Preserve the original bundle bytes and work from an identified copy. Record OS/architecture, The Sleuth Kit, Autopsy, helper tools, install path, ingest settings and time zone.

Walk the documented selected-platform setup and Parts 1–4 literally, including image verification, partition/file-system inspection, file/deleted-entry listing, recovery, file-type/hash checks, shell-history examination, timeline production, Autopsy case/ingest/results, findings memo and closing integrity/custody record. Execute every slide demonstration, including any steps outside the lab, on the recorded image and map outputs to the affected slides and lab steps. Check recovered files are nonempty and match their documented type, hashes and interpretation; inspect timestamps with the stated time-zone assumptions.

Retain commands, stdout/stderr, exit status, timestamps, image/input hashes and Autopsy action/result captures. Compare observed outputs with every slide/lab excerpt and claimed finding. Record failed attempts, readiness problems and verified fixes. Platform alternatives that are unrun remain explicitly unverified and cannot support a cross-platform claim. The selected complete path and all required demos must succeed before acceptance.

Compare actual observations with the slide/lab/companion claims. Route factual, semantic and output-interpretation mismatches to the content writer; runtime/setup/tool failures to the builder; mixed findings to content first. Update slides, speaker notes, companion and practical instructions together, check neighbouring claims and rerun affected execution. Missing required execution is UNKNOWN; demonstrated mismatches are findings. Both prevent acceptance until resolved under the frozen policy. No execution evidence exists from this planning pass.

## Risks / Trade-offs

Stale outputs or assumed environments → execute the entire required procedure and map every result. Nondeterministic values → label variable fields and verify claimed invariants against retained observations. Unsupported tools or unavailable evidence → the assigned verifier investigates within budget and escalates version/tool or unavailable-evidence decisions under Q13. Required evidence remains mandatory at every severity.

## Migration Plan

Schedule after author review of 01–03, which R16 (2026-12-20) released together in place of the 03-only pilot; 06 follows them. The supervisor applies the exact old/new path map once before this revision. The deck run owns `slides/11_digital_forensics.bento.html`, `notes/11_digital_forensics.md`, its plan/assets/screenshots, practical repairs and D11 rows. Lab 08 and its evidence bundle retain their number and paths. Bind a fresh production branch/worktree, evidence directory and budget before launch; retain prior source and execution records. Only source hashes are reusable now; any later transcript reuse needs identical commands, inputs, versions, environment and claims.

## Review and completion

Freeze expanded scopes, editions, environment, rubric and policy. Run all deterministic checks and fresh visual/academic review of the exact candidate and complete companion, including execution transcripts. Repair every clear finding within scope, including P2s with P0/P1s; deduplicate underlying defects across judges while keeping every affected ID and source reference.

Follow `orchestration/termination-policy.yaml` and its one `final_p2_pass` after acceptance. The approved Q14 48-invocation/90-minute budget includes six invocations/ten minutes for that pass and one invocation/five minutes for goldfish/reporting. Freeze Q14-approved values; execution preparation may require a separately authorized bounded allowance. Keep the accepted candidate unless all final-pass checks, targeted fresh reviews and preservation conditions pass. Record the selected deliverable, unfinished clear fixes and stopping bounds. Goldfish follows repairs and remains report-only. Only author decisions enter `content-pack/questions.md`.

## Open Questions

Q11 source editions, Q15b pacing and Q29 execution environments remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 remains a separate lab-index decision. Revision mode, completed notes and mandatory execution are already decided; production authority is still separate. Planning validation: `openspec validate --all --strict`.
