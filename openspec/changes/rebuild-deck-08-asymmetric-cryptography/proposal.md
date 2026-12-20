# Proposal: Rebuild 08 Asymmetric Cryptography and Cryptographic Implementation

## Why

R17 (2026-12-20, course author; Q30) integrates theory and code: “Instead of talking about it theoretically and then hands-on, we integrate the theory and hands-on together.” The old hands-on deck stops being a separate practice deck. 08 becomes Asymmetric Cryptography and Cryptographic Implementation and is rebuilt from scratch instead of revised. This change was `revise-deck-08-model-signing`; it is renamed to keep its history.

## What Changes

- **BREAKING**: retitle 08 and rebuild it from BASE-06, BASE-07 and NOTEBOOK-07 through `content-pack/decks/07-08-coverage-map.md`, replacing the R04 revision plan.
- Follow concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway for each topic.
- Public key (RSA by hand, textbook-RSA malleability and OAEP, signatures described correctly, PSS, hybrid encryption, non-repudiation limits); key exchange with a man-in-the-middle demonstration; PKI with a build-time chain capture, revocation and failing certificates (Lab 04 link); key management, randomness and key derivation; implementation attacks and current practice.
- Post-quantum cryptography: visible slides on what changes, Shor and Grover at concept level, harvest now/decrypt later, the NIST standards and the final IR 8547 timeline, hybrid TLS, a measured size comparison and the business case; seven hidden slides for the mechanics, linked both ways, with the explanation repeated in the notes because PDF export drops hidden slides. Background: `content-pack/decks/08-pqc-background.md`.
- Model signing and provenance as a brief application (A08), moved here from 07, with a forward link to 11.
- A recap with the handoff to 09, a demonstration notebook executed at build and a full companion.
- Remove pass-the-hash, Kerberos attacks and ransomware (R17).

## Capabilities

### New Capabilities

- `deck-08-asymmetric-cryptography-and-implementation`: the rebuilt 08 scope, its demonstrations and acceptance. Renamed from the unaccepted `deck-08-cryptography-hands-on` plan.

### Modified Capabilities

None; no accepted capabilities exist.

## Impact

Future `slides/08_asymmetric_cryptography.bento.html`, `notes/08_asymmetric_cryptography.md`, `notebooks/08_asymmetric_cryptography.ipynb` (Q31), editable visual sources and fresh screenshots of visible and hidden slides. The build environment needs OpenSSL 3.5 or later (or another verified implementation) and network access for the chain capture (Q29). Old files' retirement is Q32. Lab 04 keeps its path.

Authority: R17 (2026-12-20, course author), superseding R04 for 08 and moving A08's model-signing example from 07 to 08. Schedule after the author reviews 01–03 (R16). This change contains planning artifacts only; all tasks remain unchecked.
