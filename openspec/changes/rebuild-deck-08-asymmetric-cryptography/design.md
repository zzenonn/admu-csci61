# Design: Rebuild 08 Asymmetric Cryptography and Cryptographic Implementation

## Context

R17 (2026-12-20, course author; Q30) replaces the planned revision of the hands-on deck with a rebuild. 08 draws on BASE-06 (66 slides, `a747b8a`), BASE-07 (65 slides at `16f73e2`) and NOTEBOOK-07 (66 cells at `16f73e2`). The author's `b4159d3` removed the seatwork slide and cells (R11). `16f73e2` removed the image exercise and student-directed notes; it is on `main` and not merged here. Production reads the `16f73e2` identities in `content-pack/baseline-verification.md`. Prior evaluated candidate and production run: none.

R18 handoff into 09: its channel section applies 08’s key exchange, certificates and validation to a concept-level TLS 1.3 explanation and compares protection endpoints. This handoff adds no demonstration or new 08 topic.

## Goals / Non-Goals

Goal: a fresh deck that teaches public-key cryptography, key exchange, PKI, key management, implementation and post-quantum cryptography with code and breaks in the flow; a brief model-signing application; a complete companion; a recorded demonstration notebook.

Non-goals: classical and symmetric material (07); seatwork, exercises or prompts (R17, DD-09); pass-the-hash, Kerberos and ransomware (R17); model downloads or training (A08); any prediction of when a large quantum computer will exist.

This authorization is planning only: one writer, no subagents, construction, rendering, judges, notebooks or servers.

## Decisions

**Content plan.** `content-pack/decks/08-asymmetric-cryptography.md` defines units D08-U01–U58 and hidden slides D08-H1–H7, each with sources, claim IDs and its demonstration invariant. Production turns units into stable slide IDs and keeps the mapping.

**Coverage.** The shared `07-08-coverage-map.md` assigns every source item to 07 or 08 or records its disposition; D08-02 checks the 08 half.

**Topic pattern.** As in 07 (D08-05). Shell demonstrations are recorded cells with command, version, exit status, output and capture time.

**Attack demonstrations.** Each break has an invariant asserted in the notebook: textbook RSA is deterministic and `c · 2^e` decrypts to 2m; OAEP randomizes and rejects the modified ciphertext; PSS rejects a changed document and a flipped signature bit; the man in the middle shares a different key with each party, and signing the shares stops it; expired, wrong-name and untrusted-issuer certificates fail validation with their reasons; an early-exit comparison reveals the matching prefix length, which `compare_digest` does not; a changed artifact byte or an untrusted key fails model-signature verification.

**Corrections.** Old p16/p18 (key-pair rule per scheme), p21/p30/p31/`sign-v` (signing is not encrypting a hash in general; Q16), p37 (non-repudiation limits), p42 (DES under generation), p45 (cryptoperiod reasons), p34 (rewritten as a statement under R12) and the `upgrade` rows, each with its claim in the coverage map.

**PQC.** The visible slides answer the author's learning goals: what post-quantum cryptography is, why it matters and what makes it difficult, technically and for a business. The mechanics are on hidden slides (`"hidden": true`) reached by element links and linked back to their originating slides. Because PDF export drops hidden slides, the linking slides' notes and companion entries carry the same explanation (`08-pqc-background.md` §7). Timeline facts come from the final NIST IR 8547 (October 2026), not its 2024 draft. Resource estimates are dated and attributed. The size comparison is measured with real tooling at build: OpenSSL 3.5 or later or another verified implementation, with commands verified at preflight; the planning host's OpenSSL 3.0.13 cannot run it. The N = 15 Fourier distribution is a labelled classical simulation.

**Certificates.** The ateneo.edu chain is re-captured at build, and its dates and issuers come from that capture. Failing-certificate cases use a trust store built in the notebook, so no external CA misbehaviour is needed.

**Model signing.** A brief application after PQC: a signature over a small generated artifact file verifies; a changed byte and an untrusted key both fail. The limit is stated: verification shows which key signed these bytes, not that the model behaves safely. Forward link to 11.

**Notebook and labs.** One demonstration notebook, `notebooks/08_asymmetric_cryptography.ipynb`, in slide order (Q31 default), with an instructor-facing header. Lab 04 is named with its path and coverage.

**Budget.** 64 visible slides (60–68) plus 7 hidden: about two 50–60 minute sessions or one 90-minute block, with the hidden slides optional depth. Pacing stays Q15b.

**Theme.** Pinned DISCS theme `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39`. Hidden slides and links are native Bento features; `check.py` reports broken links and RT-03 covers link navigation.

## Execution evidence contract

Follow `.agents/skills/spec-driven-decks/references/labs-and-notes.md`. Bind an exclusive environment and record OS/release, architecture, CPU, RAM, Python/Jupyter, pyca/cryptography and OpenSSL versions, network use, input hashes and working directory. Run NB08 from a clean kernel in slide order, assert every invariant, retain cell outputs, stdout/stderr, exit states and timestamps, and bind each result to its slide and companion entry. Label random values as varying and compare displayed excerpts with the retained run. Repair mismatches together with slides, notes and companion, then rerun the affected cells and the whole notebook. Missing execution is UNKNOWN and blocks acceptance. No execution evidence exists from this planning pass.

## Risks / Trade-offs

Tool availability for PQC → require OpenSSL 3.5 or later or another verified implementation, and stop with an author question if none is available (Q29). Live-site drift → capture at build with its date. Fast-moving PQC sources → recheck IR 8547, the HQC and FN-DSA status and the drafts at freeze. Hidden content lost in PDF → notes and companion carry it, and judges check both. Oversized deck → keep hidden slides optional and visible units within 60–68.

## Migration Plan

Schedule after the author reviews 01–03 (R16); 06 follows. The series renumbering moves old crypto files to interim paths; rebuilt 08 takes its new slug, and retiring the old files is Q32 (`content-pack/restructure-map.md`). The run owns its deck, notes, notebook, assets, screenshots and D08 rows. The production branch, worktree, evidence directory and budget are bound before launch; only source hashes are reusable now.

## Review and completion

All six shared capabilities and D08-01–D08-12 apply. Expand `orchestration/verification-scopes.yaml` to actual visible and hidden slide IDs, link pairs, claims, notebook cells and companion entries. Run all deterministic checks and fresh visual/academic review of the exact candidate, companion, coverage map and execution record. Repair every clear finding within scope, including P2s with P0/P1s; deduplicate underlying defects and keep every affected ID.

Follow `orchestration/termination-policy.yaml` and its one `final_p2_pass` after acceptance: the approved 48 invocations and 90 minutes include six invocations/ten minutes for that pass and one invocation/five minutes for goldfish/reporting (Q14). Execution preparation may need a separately authorized allowance. Only author decisions enter `content-pack/questions.md`.

## Open Questions

Q26 (End wording), Q29 (environment, including OpenSSL 3.5+), Q31 (notebook split, default planned), Q32 (retiring old files), Q33 (p62 DNN bullet), Q11 and Q15b remain open where applicable. Planning validation: `openspec validate --all --strict`.
