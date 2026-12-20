# Proposal: Rebuild 07 Classical and Symmetric Cryptography

## Why

The old theory deck (BASE-06) taught every topic in prose, and the old hands-on deck (BASE-07) taught it again in code. The course author decided on 2026-12-20 (R17, Q30): “Instead of talking about it theoretically and then hands-on, we integrate the theory and hands-on together.” 07 becomes Classical and Symmetric Cryptography; asymmetric cryptography and implementation move to a rebuilt 08.

## What Changes

- **BREAKING**: retitle 07 and rebuild it from scratch from BASE-06, BASE-07 and NOTEBOOK-07 through `content-pack/decks/07-08-coverage-map.md`, teaching each duplicate topic once.
- Follow concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway for each topic.
- Part 1: foundations (goals, terminology, Kerckhoffs, Shannon, XOR, IVs/nonces), classical ciphers and their breaks, and attack models tied to those breaks, including linear and differential cryptanalysis.
- Part 2 (new): stream ciphers, keystream reuse, RC4's retirement, ChaCha20-Poly1305 and CTR as a stream cipher; Lab 05 link.
- Part 3: AES, current guidance in place of the dated algorithm list, padding, ECB/CBC/CTR/GCM with the ECB image, CBC bit-flipping and nonce reuse, and the which-mode table.
- Part 4: hashes, MACs (correcting old p26), HMAC against length extension, password storage; Lab 02 link.
- A recap with the handoff to 08, a demonstration notebook in slide order executed at build, and a full companion.
- Remove pass-the-hash, Kerberos attacks and ransomware (R17). Move the model-signing example (former D07-01) to 08. Retire the theory/hands-on allocation (former D07-04).

## Capabilities

### New Capabilities

- `deck-07-classical-and-symmetric-cryptography`: the rebuilt 07 scope, its demonstrations and acceptance. Renamed from the unaccepted `deck-07-cryptography` plan.

### Modified Capabilities

None; no accepted capabilities exist.

## Impact

Future `slides/07_classical_symmetric_cryptography.bento.html`, `notes/07_classical_symmetric_cryptography.md`, `notebooks/07_classical_symmetric_cryptography.ipynb` (Q31), editable visual sources and fresh screenshots. BASE-06/BASE-07/NOTEBOOK-07 remain historical sources; the old files' retirement is Q32. Labs 02 and 05 keep their paths.

Authority: R17 (2026-12-20, course author), refining R03 (rebuild) and superseding Q9 and the 07 placement of A08. Schedule after the author reviews 01–03 (R16). This change contains planning artifacts only; all tasks remain unchecked.
