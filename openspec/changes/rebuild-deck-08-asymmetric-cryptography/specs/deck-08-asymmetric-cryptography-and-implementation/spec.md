# Asymmetric Cryptography and Cryptographic Implementation

## Purpose

Rebuild 08 from scratch as Asymmetric Cryptography and Cryptographic Implementation, integrating theory and code (R17, 2026-12-20, course author; Q30). This replaces the earlier plan to revise the hands-on deck (R04). Sources: BASE-06, BASE-07 and NOTEBOOK-07 through `content-pack/decks/07-08-coverage-map.md`. The planned content is in `content-pack/decks/08-asymmetric-cryptography.md`, with the hidden-slide background in `content-pack/decks/08-pqc-background.md`. Claim IDs refer to `content-pack/source-verification.md`.

D08-01 (model signing, A08) and D08-03 (recorded execution) keep their IDs with the rebuilt scope. R12/R17 apply DD-09: slides, speaker notes and companion present material and ask nothing of students. This specification plans a future rebuild and authorizes no teaching-file edits now.

## ADDED Requirements

### Requirement: Model signing and provenance as a brief application [D08-01]

After PQC, the deck SHALL briefly apply signatures to model artifacts. A valid signature SHALL be taught as supporting integrity and origin relative to a trusted key, not as proof of safe model behaviour. The deck SHALL point forward to 11 and add no model download, training or student exercise.

#### Scenario: Verify a signed artifact and its limits

- **WHEN** the model-signing demonstration runs on a small generated artifact file
- **THEN** the publisher's signature verifies with the publisher's public key; changing one byte of the file raises `InvalidSignature`; verifying with a different, untrusted public key fails.
- **AND** the slide and notes state that verification shows which key signed these bytes, that trust in the key comes from how it was obtained, and that it says nothing about the model's behaviour or outputs (OWASP-SUPPLY, DSS-01); “Revisited later: 11” appears in the recap.

### Requirement: Source material accounted for in the rebuild [D08-02]

The rebuild SHALL take every BASE-06, BASE-07 and NOTEBOOK-07 item that the coverage map assigns to 08 and teach it in its mapped unit, or carry its recorded disposition. Removals SHALL cite R17 or another dated author decision. Duplicate topics SHALL be taught once. Corrections SHALL cite their verified claim.

#### Scenario: Compare the rebuilt deck with the coverage map

- **WHEN** the rebuilt deck and companion are compared with `07-08-coverage-map.md`
- **THEN** every source slide and notebook cell mapped to a D08 unit appears in that unit's candidate slides and companion entry, or has its recorded disposition; a missing item blocks acceptance.
- **AND** the p16/p18, p21/p30/p31/`sign-v`, p37, p42, p45 and `upgrade` corrections appear with claims DSS-01, DSS-02, KM-07, KM-02, RSA-02 and RSA-03; p34 is stated as the trust problem (R12).
- **AND** no unit teaches pass-the-hash, Kerberos attacks or ransomware (R17); the p62 neural-network bullet appears only as Q33 decides; no seatwork or notebook exercise is restored (R11).

### Requirement: Recorded execution before acceptance [D08-03]

Before acceptance, the 08 demonstration notebook and every slide demonstration, including shell commands, SHALL run end to end from a clean kernel in slide order in a recorded environment, under the labs-and-notes evidence contract. Observed outputs SHALL match the slides and companion; missing execution SHALL block acceptance.

#### Scenario: Verify the 08 notebook and shell demonstrations

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** a retained clean-kernel run of `notebooks/08_asymmetric_cryptography.ipynb` (Q31 default) covers every demonstrated unit; each invariant in D08-01 and D08-06–D08-12 is asserted in the notebook and passes; displayed outputs or labelled variable fields match the run.
- **AND** the certificate-chain capture and the OpenSSL size commands are recorded with the command, `openssl version`, exit status, stdout/stderr and capture time; names and dates on the chain slides come from that capture.
- **AND** the evidence records Python, Jupyter, pyca/cryptography and OpenSSL versions, OS/architecture, hardware and network use; semantic mismatches go to the content writer and runtime failures to the builder, and affected cells plus a full clean-kernel run are repeated after repair.

### Requirement: Rebuilt deck and companion meet shared standards [D08-04]

The deck SHALL be rebuilt to the shared design, accuracy, visual, runtime and review standards, with a slide-order companion. It SHALL close with a three-takeaway recap naming 09 as next and a sign-off End. It SHALL stay near 64 visible slides (60–68) plus its hidden slides, or the plan SHALL record why.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles and kickers, editable diagrams, numeric contrast, readable type and recap–End pair satisfy the shared standards; the recap's “Next:” names 09 Network Security (TLS, certificates and key exchange in protocols) and “Revisited later:” names 11.
- **AND** every visible and hidden slide has a companion entry; the visible and hidden counts and any departure from the planned range are recorded in the content plan.
- **AND** each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks; run-close evaluation follows DR-03/DR-04.

### Requirement: Integrated topic pattern [D08-05]

Each topic SHALL follow concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway. A topic without an attack of its own SHALL name the failure it prevents. Displayed output SHALL come from the recorded build-time run.

#### Scenario: Follow one topic from concept to takeaway

- **WHEN** a reviewer reads any planned topic in order (for example RSA, key exchange, PKI, randomness or comparison)
- **THEN** the concept precedes its native editable diagram, the code panel matches an NB08 cell, the output matches the recorded run, the attack on the naive form follows with its own output, and a takeaway closes the topic.
- **AND** keys, signatures, nonces and serials are labelled as varying per run; no output is copied from the old decks, their screenshots or these planning records.

### Requirement: Public-key encryption, signatures and hybrids [D08-06]

Part 1 SHALL teach the key-pair rule per use, RSA by hand with p = 61 and q = 53, textbook-RSA malleability and OAEP, signatures described correctly (encrypting a hash describes only RSA's arithmetic), RSA-PSS, hybrid encryption with the 16 KB body and 384-byte wrapped key, and non-repudiation with its limits.

#### Scenario: Break textbook RSA and use OAEP

- **WHEN** the RSA demonstrations run
- **THEN** n = 3233, φ = 3120, d = 2753 and m = 65 encrypts to 2790 and decrypts to 65; encrypting 65 twice yields the same ciphertext; `c · 2^e mod n` decrypts to 130 without the attacker using d.
- **AND** two RSA-OAEP encryptions of one message differ and both decrypt to it; the RSA-3072 ciphertext is 384 bytes; a ciphertext modified the same way fails to decrypt (RSA-01, RSA-02).

#### Scenario: Reject altered signatures

- **WHEN** the RSA-PSS demonstration runs
- **THEN** the valid signature verifies; verifying a changed document raises `InvalidSignature`; a signature with one flipped bit raises `InvalidSignature` (RSA-03).
- **AND** the signature slide states that the private key produces the signature and the public key verifies it, and that ECDSA and EdDSA encrypt nothing (DSS-01).

#### Scenario: Wrap a session key

- **WHEN** the hybrid demonstration runs
- **THEN** the AES-GCM body length equals the plaintext length plus 16; the RSA-OAEP wrapped key is 384 bytes; the receiver recovers the plaintext. The non-repudiation slide states DSS-02 and its limits (key theft; the key-to-person binding rests on PKI).

### Requirement: Key exchange and the man in the middle [D08-07]

Part 2 SHALL teach Diffie-Hellman by hand (the paint analogy; g = 5, p = 23) and X25519 with HKDF. It SHALL demonstrate a man in the middle on unauthenticated Diffie-Hellman and show that authenticating the exchanged values defeats it, motivating PKI.

#### Scenario: Attack and authenticate a key exchange

- **WHEN** the key-exchange demonstrations run
- **THEN** A = 8 and B = 19 and both sides compute 2; with X25519 both shared secrets and derived keys are equal.
- **AND** with Mallory in the middle, Mallory's key with Alice equals Alice's key, Mallory's key with Bob equals Bob's, Alice's key differs from Bob's, and a message relayed by Mallory is read by her and still decrypts for both parties (DH-03).
- **AND** when Alice signs her share with a key Bob already trusts, Bob's verification of Mallory's substituted share fails.

### Requirement: Public key infrastructure [D08-08]

Part 3 SHALL teach the trust problem, CAs and RAs, a real certificate chain captured at build, acting as a CA, revocation (CRL, OCSP, short-lived certificates) and certificates that fail validation (expired, wrong name, untrusted issuer). It SHALL name Lab 04 and its path.

#### Scenario: Validate good and bad certificates

- **WHEN** the PKI demonstrations run against a trust store built in the notebook
- **THEN** the certificate signed by the notebook CA verifies with the CA's public key and passes path validation for `csci61.example`.
- **AND** an expired certificate fails on its validity period, the valid certificate fails for a different name, and a certificate from a CA outside the trust store fails path building; each failure reports its reason (PKI-01, PKI-02).

#### Scenario: Show a real chain and revocation

- **WHEN** the chain and revocation slides are reviewed
- **THEN** the subject, issuer, intermediate, root and dates come from the build-time capture with its date; revocation covers CRLs, OCSP and short-lived certificates without revocation (PKI-03, PKI-04) and the falling validity periods (PKI-05, endpoints only).
- **AND** `labs/lab04_jwt_ecdsa.md` is named with what it covers, without restating its tasks.

### Requirement: Key management, randomness and key derivation [D08-09]

Part 4 SHALL teach the key lifecycle (generation, distribution, storage, rotation and cryptoperiod, recovery or escrow, disposal), HSMs, randomness (`random` against `secrets`) and key derivation (PBKDF2, HKDF). It SHALL correct old p42, which lists DES under key generation.

#### Scenario: Generate and derive keys

- **WHEN** the randomness and derivation demonstrations run
- **THEN** seeding `random` twice with the same value yields the same sequence; `secrets` output is labelled as varying per run; PBKDF2-HMAC-SHA256 at 600,000 iterations gives a 32-byte key; HKDF with the same inputs gives the same key and a different `info` gives a different key.
- **AND** the lifecycle and cryptoperiod slides follow KM-01 and KM-02; “escrow” is taught as key backup and recovery (KM-03); generation states that DES is a cipher and Diffie-Hellman is key agreement (KM-07).

### Requirement: Implementation attacks and current practice [D08-10]

Part 5 SHALL teach attack vectors beyond the algorithm, side channels and timing, constant-time comparison with `hmac.compare_digest`, fault injection at concept level, common implementation mistakes and the old-habits table, each table row supported by a verified claim.

#### Scenario: Show the comparison leak

- **WHEN** the comparison demonstration runs
- **THEN** an instrumented early-exit comparison examines k + 1 bytes for a guess whose first k bytes are correct, while `hmac.compare_digest` gives the same results without the early exit; any timing shown is a labelled measurement of the recorded environment (SIDE-01, PY-03).
- **AND** the fault-injection slide states SIDE-02 at concept level, and every old-habits row cites its claim (TRANS-01–03, MD5-01, SHA1-01, RSA-02, RSA-03, PW-03, PY-01, PY-03).

### Requirement: Post-quantum cryptography for engineers and business [D08-11]

The visible PQC slides SHALL explain what quantum computing changes (Shor at concept level with N = 15 and a = 7, Grover in one slide), harvest now/decrypt later, the NIST standards and IR 8547 timeline, hybrid TLS key exchange, a measured size comparison, and the business issues: inventory, crypto-agility, vendors, hardware, cost, timelines and uncertain arrival.

#### Scenario: Measure classical and post-quantum sizes

- **WHEN** the size demonstration runs with OpenSSL 3.5 or later, or another verified ML-KEM/ML-DSA/SLH-DSA implementation
- **THEN** the measured ML-KEM-768 encapsulation key is 1,184 bytes and ciphertext 1,088 bytes, ML-DSA-65 public key 1,952 bytes and signature 3,309 bytes, and SLH-DSA-SHA2-128s public key 32 bytes and signature 7,856 bytes, matching the FIPS tables (PQC-02–PQC-04).
- **AND** RSA-3072, ECDSA P-256, Ed25519 and X25519 sizes are measured in the same run; the tool version and every command are recorded and were verified at preflight; the slide notes that X25519MLKEM768 key shares are 1,216 and 1,120 bytes (HYB-01).

#### Scenario: State the standards, timeline and business case

- **WHEN** the standards, timeline and business slides are reviewed
- **THEN** they name FIPS 203/204/205, HQC's 2025 selection and FN-DSA as in development (IR-08, HQC-01, HQC-02); deprecation after 2030 and disallowance after 2035 from the final IR 8547 (IR-01), with the U.S. federal deadlines attributed to it (IR-02).
- **AND** they explain harvest now/decrypt later and Mosca's X + Y > Z (IR-03, IR-04), inventory, crypto-agility, vendor and hardware dependencies (IR-05), hybrid cost and complexity (IR-06), and dated resource estimates without any arrival date (Q-05, Q-06).

### Requirement: Hidden PQC mechanics with notes for PDF readers [D08-12]

How Shor finds the period, why ECC is expected to fall before RSA, why Grover gives √N for AES, the dated resource estimates and why lattice- and hash-based schemes expose no hidden period SHALL be on hidden slides, each linked from and back to its visible slide. Each linking slide's notes and companion entry SHALL carry the same explanation.

#### Scenario: Follow a hidden-slide link and return

- **WHEN** the presenter follows each link from D08-U44–U48 and U53 to D08-H1–H7
- **THEN** each hidden slide opens, presentation order skips it, PDF export omits it, a link returns to the originating slide, and `check.py` reports no broken link; renders and both judges cover all hidden slides.
- **AND** the notes and companion entry of each linking slide contain the explanation in `08-pqc-background.md` §7, so a PDF reader loses no content.

#### Scenario: Check the hidden-slide content

- **WHEN** the hidden slides are reviewed against `08-pqc-background.md`
- **THEN** the N = 15 example shows period 4, Fourier peaks at 0, 64, 128 and 192 of 256 (a labelled classical simulation), continued fractions giving 3/4 and factors 3 and 5 (Q-02).
- **AND** ECC against RSA uses KM-08, Q-05, Q-07 and Q-08; Grover uses Q-03, Q-04 and IR-07; estimates are dated and attributed (Q-05–Q-08); lattice and hash-based security uses Q-09, PQC-01, PQC-04 and PQC-05 and says “no known attack”, not “impossible”.
