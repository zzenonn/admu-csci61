# Deck 08 — Asymmetric Cryptography and Cryptographic Implementation (rebuild addendum)

Decision R17 (2026-12-20, course author; Q30): rebuild 08 from scratch, integrating theory and code; 08 is no longer a revision (R04's revision mode for 08 is superseded). Sources are BASE-06, BASE-07 and NOTEBOOK-07 through `07-08-coverage-map.md`. Requirements are D08-01–D08-12 in `openspec/changes/rebuild-deck-08-asymmetric-cryptography` (renamed from `revise-deck-08-model-signing`). Slides, speaker notes and companion present material and ask nothing of students (DD-09). Examples are general illustrations, with no instructor war stories on slides.

Future paths: `slides/08_asymmetric_cryptography.bento.html`, `notes/08_asymmetric_cryptography.md`, `slides/screenshots/08_asymmetric_cryptography/` (visible and hidden slides), `notebooks/08_asymmetric_cryptography.ipynb` (NB08, Q31). Background for the hidden PQC slides: `content-pack/decks/08-pqc-background.md`. Theme pin `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39`.

## Purpose

Explain how public-key cryptography solves key distribution and origin, and how each mechanism fails when used naively or without authentication. Show how certificates bind keys to names, why key management and implementation decide whether cryptography works in practice, and what quantum computing changes. The PQC part explains what post-quantum cryptography is, why it matters and what makes it difficult, both technically and for a business. It closes with model signing as a brief application and hands off to 09 Network Security.

## Topic pattern (D08-05)

As in 07: **concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway**. Code panels show NB08 cells with outputs recorded at build (D08-03). Shell demonstrations (the certificate-chain capture and the OpenSSL post-quantum sizes) are recorded cells with the command, the tool version and the capture date. Keys, signatures, nonces and certificate serials are labelled as varying per run.

## Hidden slides (D08-12)

The PQC mechanics live on hidden slides (`"hidden": true` in Bento). Presentation skips them, PDF export leaves them out, and an element `link` reaches them. Each hidden slide is linked from the visible slide that raises its question and links back to it. Each source visible slide's speaker notes, and the companion entry for it, carry the same explanation, so a reader of the PDF or the notes loses nothing. `check.py` must report no broken links. The renders and both judges cover hidden slides as well as visible ones.

## Planned sequence and slide budget

| Unit | Part / beat | Kind | Slides | Sources and claims | Demonstration and invariant |
|---|---|---|---|---|---|
| D08-U01 | Cover: 08 Asymmetric Cryptography and Cryptographic Implementation | cover | 1 | p01; cover | — |
| D08-U02 | What the deck covers and where the code comes from (NB08 path) | content | 1 | p02; agenda | — |
| D08-U03 | **Part 1 — Public-key cryptography** | section | 1 | p15; sec-pk | — |
| D08-U04 | The key-pair rule, stated per use: encryption, signatures, key agreement; RSA, ECC and Diffie-Hellman as families; the private key never leaves its owner | content | 1 | p16, p17, p18, p19, p23 (corrected); DSS-01 | — |
| D08-U05 | Confidentiality with a key pair: encrypt to Bob's public key | diagram | 1 | p20 | — |
| D08-U06 | RSA by hand: p = 61, q = 53, e = 17, d = 2753 | diagram, code | 2 | rsa-toy-v, rsa-toy; RSA-01; cells 42–44 | n = 3233, φ = 3120, d = 2753, c = 2790 for m = 65; decrypt(c) = 65 |
| D08-U07 | Break: textbook RSA is deterministic and malleable | code + attack | 1 | RSA-01; p56 | encrypting 65 twice gives the same c; c′ = c · 2^e mod n decrypts to 130 = 2m mod n; the attacker code never uses d |
| D08-U08 | OAEP adds randomness and structure | code | 1 | rsa-oaep; RSA-02; cells 45–46 | two encryptions of one message differ; both decrypt to it; the ciphertext is 384 bytes for RSA-3072; a ciphertext multiplied as in D08-U07 fails to decrypt |
| D08-U09 | Digital signatures, described correctly: the private key produces a signature over a digest, and the public key verifies it. “Encrypting the hash” describes only RSA's arithmetic | diagram | 1 | p21, p30, p31, sign-v (corrected); DSS-01 | — |
| D08-U10 | RSA-PSS in code; break attempts: a changed document and a tampered signature | code + attack | 1 | sign; RSA-03; cells 47–48 | valid signature verifies; a changed document raises `InvalidSignature`; one flipped signature bit raises `InvalidSignature` |
| D08-U11 | Hybrid encryption: AES-GCM for the body, RSA-OAEP for the session key (digital envelope) | diagram, code | 2 | p22, hybrid-v, hybrid; cells 49–50 | body length = plaintext length + 16; wrapped key 384 bytes; the receiver recovers the plaintext |
| D08-U12 | Non-repudiation and its limits: evidence of who signed, as strong as the key's protection and the certificate's binding | content | 1 | p37; DSS-02, PKI-01 | — |
| D08-U13 | **Part 2 — Key exchange** | section | 1 | sec-dh | — |
| D08-U14 | Diffie-Hellman as mixing paint: g = 5, p = 23 | diagram | 1 | dh-v; DH-01 | — |
| D08-U15 | Diffie-Hellman by hand | code | 1 | dh-toy; cells 51–53 | A = 8, B = 19; both sides compute 2 |
| D08-U16 | X25519 and HKDF | code | 1 | x25519; DH-02, KM-06; cells 54–55 | both shared secrets are equal; derived keys are equal; keys vary per run |
| D08-U17 | Break: a man in the middle on unauthenticated Diffie-Hellman | diagram, code + attack | 2 | p61; DH-03 | Mallory's key with Alice equals Alice's key; Mallory's key with Bob equals Bob's; Alice's key ≠ Bob's key; Mallory decrypts and re-encrypts a message and both parties still decrypt successfully |
| D08-U18 | Authentication closes the gap: sign the exchanged values with a key the other side already trusts, which needs PKI | code + takeaway | 1 | DH-03, DSS-01 | Bob verifies Alice's signed share; Mallory's substituted share fails verification |
| D08-U19 | **Part 3 — Public key infrastructure** | section | 1 | p33; sec-pki | — |
| D08-U20 | The trust problem: a public key is only as good as knowing whose it is | content | 1 | p34 (rewritten) | — |
| D08-U21 | CAs and RAs: certification, signing and policies | diagram | 1 | p35, p36 | — |
| D08-U22 | A real chain: server certificate → intermediate → root in the trust store | diagram | 1 | pki-v; PKI-01 | names and dates come from the build-time capture, not the 21 Oct 2026 capture |
| D08-U23 | Read a site's certificate with OpenSSL | shell output | 1 | openssl; cell 61 | subject, issuer and dates recorded with the capture date; the chain is re-captured at build |
| D08-U24 | Acting as a CA: sign a certificate for `csci61.example` | code | 1 | ca; cells 56–58 | certificate built; subject and issuer as specified |
| D08-U25 | Read and verify the certificate | code | 1 | cert-read; PKI-01; cells 59–60 | the CA public key verifies the certificate signature |
| D08-U26 | Revocation: CRLs, OCSP and short-lived certificates without revocation; validity periods falling from 398 to 47 days by 2029 | content | 1 | p36, p38; PKI-03, PKI-04, PKI-05 | — |
| D08-U27 | Break: certificates that must fail validation (expired, wrong name, untrusted issuer) | table, code | 2 | p38; PKI-01, PKI-02 | the valid certificate passes path validation for `csci61.example`; the expired one fails on validity; the valid certificate fails for another name; one signed by a CA outside the trust store fails path building; each failure gives its reason |
| D08-U28 | PKI takeaway; Lab 04 (`labs/lab04_jwt_ecdsa.md`) validates ECDSA-signed JWTs against a published public key | content | 1 | LAB-04 | — |
| D08-U29 | **Part 4 — Key management** | section | 1 | p39 | — |
| D08-U30 | The key lifecycle: generation, distribution, storage, rotation, recovery, disposal; failing to protect keys defeats the cryptography | diagram | 1 | p41, p48; KM-01 | — |
| D08-U31 | Generation needs real randomness: `random` versus `secrets` | content, code | 2 | p42 (corrected), random; PY-01, PY-02, KM-07; cells 62–63 | the same seed gives the same `random` sequence twice; `secrets` output varies per run |
| D08-U32 | Distribution: manual or out of band, key agreement, key transport | content | 1 | p43; DH-01 | — |
| D08-U33 | Storage: HSMs and smart cards, password wallets, backup and recovery (“escrow”) | content | 1 | p44; KM-03, KM-05 | — |
| D08-U34 | Rotation and cryptoperiods | content | 1 | p45 (corrected); KM-02 | — |
| D08-U35 | Key derivation: PBKDF2 from a password, HKDF from a shared secret | code | 1 | kdf; PW-01, PW-03, KM-06; cells 64–65 | PBKDF2 at 600,000 iterations gives a 32-byte key; HKDF with the same inputs gives the same key, and a different `info` gives a different key |
| D08-U36 | Disposal: destroying keys and media, including cryptographic erase | content | 1 | p46; KM-04 | — |
| D08-U37 | **Part 5 — Cryptographic implementation** | section | 1 | p33 | — |
| D08-U38 | Attack vectors beyond the algorithm: message, user, device, key; side channels (timing, power) | diagram | 1 | p50, p58; SIDE-01 | — |
| D08-U39 | Break: an early-exit comparison leaks how much of a tag matched; `hmac.compare_digest` does not | code + attack | 1 | hmac notes; PY-03, SIDE-01 | an instrumented naive comparison examines k + 1 bytes for a guess with k correct leading bytes; `compare_digest` gives the same result for equal and unequal inputs without the early exit; any timing shown is a labelled measurement |
| D08-U40 | Fault injection at concept level: physical access, voltage and laser; one faulty RSA-CRT signature can reveal the key | content | 1 | p62 (DNN bullet Q33 answered (R19): dropped); SIDE-02 | — |
| D08-U41 | Common implementation mistakes: reused nonces and IVs, weak randomness, poor key storage, old algorithms, insecure APIs, untrained users | content | 1 | p47, p63 | — |
| D08-U42 | Old habits and what to use instead | table | 1 | upgrade, p66; TRANS-01–03, MD5-01, SHA1-01, RSA-02, RSA-03, PW-03, PY-01, PY-03 | — |
| D08-U43 | **Part 6 — Post-quantum cryptography** | section | 1 | — | — |
| D08-U44 | What a quantum computer changes: Shor breaks RSA, Diffie-Hellman and ECC; Grover only weakens symmetric keys and hashes | content | 1 | Q-01, Q-03, IR-07 | links to D08-H1 |
| D08-U45 | Shor at concept level: factoring reduces to period finding; N = 15, a = 7 has period 4, giving 3 × 5 | diagram + worked example | 1 | Q-02 | links to D08-H1, D08-H2, D08-H3, D08-H4 |
| D08-U46 | Grover: a quadratic speed-up that parallelises poorly; AES-128 is Category 1 and AES-256 Category 5 | content | 1 | Q-03, Q-04, IR-07, TRANS-03 | links to D08-H5 |
| D08-U47 | Harvest now, decrypt later, and Mosca's X + Y > Z | diagram | 1 | IR-03, IR-04 | links to D08-H6 |
| D08-U48 | The NIST standards: FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA; HQC selected (2025) and FN-DSA in development | table | 1 | PQC-01, PQC-04, PQC-05, IR-08, HQC-01, HQC-02 | links to D08-H7 |
| D08-U49 | The transition timeline: deprecated after 2030, disallowed after 2035 (NIST IR 8547, October 2026); earlier U.S. federal deadlines for the most sensitive systems | timeline | 1 | IR-01, IR-02 | — |
| D08-U50 | Hybrid key exchange in TLS 1.3: X25519MLKEM768 | diagram | 1 | IR-06, HYB-01, HYB-02, HYB-03 | — |
| D08-U51 | Sizes: classical versus ML-KEM and ML-DSA, measured with real tooling | table, shell output | 2 | PQC-02–PQC-04, HYB-01, HYB-03, KM-08 | with OpenSSL 3.5 or later (or another verified implementation): measured ML-KEM-768 encapsulation key 1,184 B and ciphertext 1,088 B; ML-DSA-65 public key 1,952 B and signature 3,309 B; SLH-DSA-SHA2-128s public key 32 B and signature 7,856 B, all equal to the FIPS tables; the classical RSA-3072, P-256/ECDSA, Ed25519 and X25519 sizes are measured in the same run; the tool version and every command are recorded |
| D08-U52 | The business side, part 1: a cryptographic inventory, crypto-agility, vendor and hardware dependencies | content | 1 | IR-05 | — |
| D08-U53 | The business side, part 2: costs and timelines of migration and of hybrids; nobody knows when a large quantum computer will arrive (estimates have fallen) | content | 1 | IR-04, IR-06, Q-05, Q-06 | links to D08-H6 |
| D08-U54 | PQC takeaway | content | 1 | — | — |
| D08-H1 | Hidden: how Shor finds the period: superposition over exponents, modular exponentiation into a second register | hidden | 1 | Q-02; 08-pqc-background §2 | links back to D08-U44/U45 |
| D08-H2 | Hidden: the quantum Fourier transform turns the period into peaks; N = 15 distribution computed classically | hidden | 1 | Q-02; background §2 | classical simulation in NB08: for q = 256 the peaks fall at 0, 64, 128 and 192 (multiples of q/r with r = 4); labelled a simulation; back to D08-U45 |
| D08-H3 | Hidden: continued fractions recover r, and gcd(a^(r/2) ± 1, N) gives the factors | hidden | 1 | Q-02; background §2 | the expansion of 192/256 yields denominator 4; gcd(48, 15) = 3, gcd(50, 15) = 5; back to D08-U45 |
| D08-H4 | Hidden: why ECC is expected to fall before RSA at comparable security | hidden | 1 | Q-05, Q-07, Q-08, KM-08; background §3 | back to D08-U45 |
| D08-H5 | Hidden: why Grover gives √N and what that means for AES-128 and AES-256 | hidden | 1 | Q-03, Q-04, IR-07; background §4 | back to D08-U46 |
| D08-H6 | Hidden: published resource estimates, dated and attributed (Gidney and Ekerå 2019; Gidney 2025; elliptic-curve estimates 2017 and 2026) | hidden | 1 | Q-05–Q-08; background §5 | back to D08-U47 and D08-U53 |
| D08-H7 | Hidden: why lattice- and hash-based schemes expose no known hidden period | hidden | 1 | Q-09, PQC-01, PQC-04, PQC-05; background §6 | back to D08-U48 |
| D08-U55 | **Part 7 — Model signing and provenance (brief):** signing a model artifact; a valid signature supports integrity and origin relative to a trusted key and does not prove safe model behaviour | diagram | 1 | OWASP-SUPPLY, DSS-01; A08 | — |
| D08-U56 | Model signing in code: a changed byte and an untrusted key both fail. Revisited in 11 | code + attack | 1 | OWASP-SUPPLY | a signature over a small generated artifact file verifies with the publisher's key; changing one byte raises `InvalidSignature`; verifying with a different, untrusted public key fails; no model is downloaded, trained or run |
| D08-U57 | Recap: three takeaways (public keys need authentication; implementation and key management decide security; plan the PQC migration now). Next: 09 Network Security applies TLS, certificates and key exchange to protocols. Revisited later: 11 (signature and hash limits in evidence) | recap | 1 | p23, p32, p66; DD-07 | — |
| D08-U58 | End: sign-off only (wording pending Q26) | end | 1 | end | — |

Estimate: **64 visible slides** (planning range 60–68) **plus 7 hidden slides**: Part 1 has 12, Part 2 7, Part 3 11, Part 4 9, Part 5 6, Part 6 13 visible + 7 hidden, Part 7 2, plus cover, map, recap and End. That is about two 50–60 minute sessions or one 90-minute block; the hidden slides are optional depth. It is an estimate, not a schedule (Q15b).

## Demonstration notebook (D08-03; Q31 default)

NB08 holds one cell per demonstrated unit, in order, with a header naming the deck and the recorded environment. It runs from a clean kernel at build. Every invariant in the table is asserted in the notebook as well as shown. The certificate-failure cases use the library's path validation (or `openssl verify`) against a test trust store built in the notebook. The shell cells record the command, `openssl version`, the exit status, stdout/stderr and the capture time. The N = 15 Fourier-transform distribution is a classical simulation and is labelled so.

Environment: Python 3 with Jupyter and pyca/cryptography; an OpenSSL 3.5 or later CLI, or another verified ML-KEM/ML-DSA/SLH-DSA implementation; network access for the certificate-chain capture. Exact versions, OS/architecture and hardware are recorded and the commands verified at preflight (Q29). The planning host's OpenSSL 3.0.13 does not support the post-quantum algorithms.

## Handoffs

- From 07: key distribution and scalability open Part 1; GCM and HKDF return in hybrid encryption and X25519.
- To 09: TLS 1.3, certificates, revocation and hybrid key exchange are applied to network protocols.
- Later: 11 revisits signature limits (model signing, C2PA) and hash-based evidence integrity.

## Exclusions

No seatwork, exercise, quiz, check or discussion prompt (R17, DD-09). No model download, training or model-specific exercise (A08). No pass-the-hash, Kerberos or ransomware (R17). No reused old-deck image (Q18). No prediction of when a cryptographically relevant quantum computer will exist. No claim from the unverified items listed in `source-verification.md`. Teaching the U.S. federal directives as duties for other organizations is also excluded.

Execution status: NOT RUN. This planning pass edits no notebook, slide, lab or notes file.
