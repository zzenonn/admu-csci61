# Design: Rebuild 07 Cryptography

## Context

BASE-06 contains 66 source slides at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. The deck was converted from PowerPoint. See proposal.md for the rebuild decision. Source identities and hashes are confirmed in `content-pack/baseline-verification.md`; they establish preservation inputs, with no inherited acceptance verdict.

## Goals / Non-Goals

Goal: Create a fresh content plan and editable deck that preserves conceptual coverage, integrates the approved examples and ships with a full companion. Shared standards govern the whole result.

This authorization is planning only: one writer, no subagents, construction, rendering, judges, labs or servers. Future production follows an assigned run and budget. Additional subject matter needs a dated author decision.

## Decisions

Use rebuild mode under R03 (2026-12-16, course author). Reconstruct the slide sequence and visual explanations from the source concepts in a fresh design. Source slide numbers below are anchors for coverage. A new slide structure may split or combine material while preserving prerequisites and the approved teaching progression.

Retain terminology, XOR/IV, symmetric/asymmetric/hybrid systems, integrity, hashes/MAC/HMAC, signatures, PKI, key management, cryptanalysis and attacks. Integrate the brief model signing/provenance example with signatures, explaining trusted-key origin/integrity and their limits.

Resolve the p54 title/diagram-label issue and source-backed signature corrections, including the inherited encrypt-the-hash generalization. Preserve cryptanalysis meaning.

R14 (2026-12-20, course author): 07 stands on its own. It does not refer back to the 03 Apple Pay/Visa case (Q27, closed).

Before construction, inventory each baseline concept, example, caveat, visual relationship and practical outcome. The content-preservation map records source deck/slide/item, disposition (keep, move, correct or approved replacement/removal), reason, supporting evidence, author authority where required, and destination slide/state plus companion heading. Every baseline item remains visible to author review. R03 covers clear source-backed factual corrections; scope changes or uncertain semantic removals enter the question register. Missing required material blocks acceptance. Under R12 (2026-12-20, course author), the plan, slides, speaker notes and companion present material and ask nothing of students (DD-09). Baseline p34's challenge question about Alice's public key becomes a stated problem, and p53's “Does this show up in the ciphertext?” becomes a statement of how letter frequencies carry over into monoalphabetic ciphertext.

Create one canonical content plan with stable new IDs, beat, kind, kicker, assertion, teaching text, visual intent, sources, speaker notes, requirements and takeaway. Write the lecture companion in that same order during the rebuild. Keep historical source IDs in the map. The source count is a preservation inventory, not a target slide count.

Use the pinned DISCS theme `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed title-bar contrast is `#FFFFFF` on `#0077A3`, 5.039:1; every actual pair needs evidence. Resolve source editions under Q11 before dependent production. The profile, routes, budgets and asset rule are answered (Q12–Q14, Q18; R16, 2026-12-20); calibration examples are selected at production preflight. Class-time pacing stays Q15b.

## Per-topic keep/move decisions for author review

Authority: R03/Q9, 2026-12-16, course author. Keep the conceptual explanations in 07. Move the emphasis on executing algorithms and interpreting command output to the existing 08 code demonstrations listed below. These destinations already exist in BASE-07; the decision creates no extra demonstration or student exercise in 08. Each individual source example still receives a destination or an approved disposition in the production coverage map.

| Source topic in old 06 | Keep in rebuilt 07 | Demonstration destination in revised 08 / move decision |
|---|---|---|
| p01–p04 orientation and terminology | Vocabulary, encryption/decryption relationships and the concept map | `agenda`, `setup`, `sec-classical`; setup and executed code stay in 08 |
| p05–p08 IVs and XOR | XOR relationships and algorithm-specific IV/nonce purpose; correct inherited generalizations with sources | `xor-enc`, `xor-dec`, `xor-code`, `otp`, `otp-code`, `cbc`, `ctr`, `gcm`; move executable demonstrations to these 08 slides |
| p09–p14 symmetric algorithms and risks | Same-key concept, algorithm families, historical context and key-protection risks | `aes`, `aes-code`, `ecb` through `modes`; keep theory in 07 and use 08 for code, images and mode/tamper observations |
| p15–p23 asymmetric and hybrid systems | Key-pair roles, confidentiality, origin and hybrid relationships; distinguish encryption from signatures | `rsa-toy-v`, `rsa-toy`, `rsa-oaep`, `hybrid-v`, `hybrid`, `dh-v`, `dh-toy`, `x25519`; direct calculations and code execution to 08 |
| p24–p29 integrity, hashes, MAC and HMAC | Hash/MAC distinctions, keyed authentication and limits; verify inherited checksum/parity terminology | `hash` through `speed-code`, including `file-hash` and `hmac-code`; retain conceptual examples in 07 and move measured/command interpretation to 08 |
| p30–p32 digital signatures | Signing/verification meaning, trusted-key integrity/origin, caveats and brief model-provenance application; correct the encrypt-a-hash generalization | `sign-v`, `sign`; 08 executes the existing signature and changed-byte cases; its model analogy remains conceptual |
| p33–p38 implementations, PKI, CA and non-repudiation | Certificate/key binding, trust, authority and attribution limits | `pki-v`, `openssl`, `ca`, `cert-read`; certificate inspection and commands belong in 08 |
| p39–p48 key management | Security assumptions, generation, distribution, storage, cryptoperiod, replacement and disposal concepts | `random`, `kdf`, `upgrade`; direct existing random/KDF demonstrations to 08; storage/distribution/disposal concepts remain in 07 where no 08 demonstration exists |
| p49–p56 cryptanalysis, frequency, linear/differential and attacker knowledge | All attack models, assumptions and diagram meanings; resolve p54 labels/title from the source explanation | `caesar`, `caesar-code`, `brute`, `freq-chart`, `freq-code` provide matching introductory demonstrations; linear/differential, known-plaintext and chosen-ciphertext concepts remain in 07 |
| p57–p66 operational and implementation attacks | Pass-the-hash, side channels, brute force, interception, fault injection, implementation, Kerberos and ransomware concepts with verified caveats | `brute`, `gcm-tamper`, `random`, `upgrade` support matching observations; other attack concepts and examples stay in 07 with no new 08 demonstration |

No concept is removed by consolidating overlap. The author receives this topic allocation and the completed item-level coverage map together with 07. Revised 08 retains its original practical outcomes and verifies them by execution before acceptance.

## Risks / Trade-offs

Omitted concepts during recomposition → account for every source item before build and check the complete coverage map during each review. Inherited errors → verify original claims and record paired corrections in slides and notes. Embedded assets → Q18 (R16) reuses no old-deck image or embedded asset: redraw each diagram natively as editable Bento shapes, preserving its meaning, and record other images as not used. Dense sections → split into additional slides at the approved type sizes.

## Migration Plan

Schedule this deck after author review of 01–03, which R16 (2026-12-20) released together in place of the 03-only pilot. Deck 06 follows them; the supervisor sets the remaining order.

The supervisor applies the exact source-to-future path map once where numbering changes. This run will own `slides/07_cryptography.bento.html`, `notes/07_cryptography.md`, its editable plan/assets, fresh screenshots and D07 verification rows. Prior run and selected evaluated candidate: none supplied. The integrated source base is a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e; the future production branch/worktree and evidence directory are assigned before launch under the revision brief. Retain superseded evidence and the source baseline; no teaching-file move occurs in this planning pass.

## Execution and verification

All six shared capabilities and D07 requirements apply. Expand `orchestration/verification-scopes.yaml` from the complete source inventory and planned units to actual slide/state IDs, claims, figures and companion entries. Build and render commands come from the `tools/loop/` harness selected under Q13 and are recorded at production preflight. Planning validation is `openspec validate --all --strict`.

Repair every clear finding within scope, including P2s with P0/P1s. Route semantic/coverage/notes findings to the content writer and layout/runtime findings to the builder, with mixed findings to content first. Correct the plan, slides, speaker notes and companion together and check neighbours for the same claim. Count each underlying defect once across judges and retain all affected IDs. Available missing evidence goes to its assigned verifier before escalation.

Follow `orchestration/termination-policy.yaml` including its single `final_p2_pass` after acceptance. Approved Q14 totals are 48 invocations, five main-loop repair rounds, 90 minutes and a ten-minute action limit, with six invocations/ten minutes reserved for that pass and one invocation/five minutes for goldfish/reporting inside them. Freeze approved values before launch. Retain the accepted candidate unless all final-pass keep conditions pass; record checks, targeted fresh reviews, selected deliverable and unfinished clear fixes with stopping bounds. Goldfish follows the selected deliverable after repairs close and is report-only. Author questions cover only scope/spec changes, versions/tools, licensing, contradictory rules or evidence the run cannot produce.

## Open Questions

Q11 and Q15b remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Q10 affects only the lab index and remains outside this deck’s content work. The author has answered rebuild, notes, cover/title, inherited-correction and overlap scope choices; those are implementation responsibilities rather than new permission requests. Production authorization remains separate from this planning approval.
