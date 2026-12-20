# Classical and Symmetric Cryptography

## Purpose

Rebuild 07 from scratch as Classical and Symmetric Cryptography, integrating theory and code (R17, 2026-12-20, course author; Q30). Sources: BASE-06, BASE-07 and NOTEBOOK-07 through `content-pack/decks/07-08-coverage-map.md`. The planned content is in `content-pack/decks/07-classical-symmetric-cryptography.md`. Claim IDs refer to `content-pack/source-verification.md`.

R17 retires D07-01 (model signing moves to D08-01) and D07-04 (the theory/hands-on allocation). Their IDs are not reused. R12/R17 apply DD-09: slides, speaker notes and companion present material and ask nothing of students. R14: 07 does not refer to the Apple Pay/Visa case. This specification plans a future rebuild and authorizes no teaching-file edits now.

## ADDED Requirements

### Requirement: Source material accounted for in the rebuild [D07-02]

The rebuild SHALL take every BASE-06, BASE-07 and NOTEBOOK-07 item that the coverage map assigns to 07 and teach it in its mapped unit, or carry its recorded disposition. Removals SHALL cite R17 or another dated author decision. Duplicate topics SHALL be taught once. Corrections SHALL cite their verified claim.

#### Scenario: Compare the rebuilt deck with the coverage map

- **WHEN** the rebuilt deck and companion are compared with `07-08-coverage-map.md`
- **THEN** every source slide and notebook cell mapped to a D07 unit appears in that unit's candidate slides and companion entry, or has its recorded disposition; a missing item blocks acceptance.
- **AND** the p05, p12, p26, p40, p52 and `pw-code` corrections appear with claims MODES-01/GCM-01, AES-02/TRANS-01/RC4-01, HAC-9a/HAC-9b/BCK-01, KERCK-01, SHAN-01 and PW-03; the p54 diagram is explained as linear (known-plaintext) and differential (chosen-plaintext) cryptanalysis (HAC-7, Q6).
- **AND** no unit teaches pass-the-hash, Kerberos attacks or ransomware (R17), and no slide or note refers to the Apple Pay/Visa case.

### Requirement: Rebuilt deck and companion meet shared standards [D07-03]

The deck SHALL be rebuilt to the shared design, accuracy, visual, runtime and review standards, with a slide-order companion. It SHALL close with a three-takeaway recap naming 08 as next and a sign-off End. Its size SHALL stay near the planned 67 slides (62–70), or the plan SHALL record why.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles and kickers, editable diagrams, numeric contrast, readable type and recap–End pair satisfy the shared standards; the recap's “Next:” names 08 Asymmetric Cryptography and Cryptographic Implementation, with key distribution as the bridge.
- **AND** every planned slide has a companion entry with explanation, caveats, sources and transition; the slide count and any departure from the 62–70 range are recorded in the content plan.
- **AND** each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks; run-close evaluation follows DR-03/DR-04.

### Requirement: Integrated topic pattern [D07-05]

Each topic SHALL follow concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway. A topic without an attack of its own SHALL name the failure it prevents. Displayed output SHALL come from the recorded build-time run.

#### Scenario: Follow one topic from concept to takeaway

- **WHEN** a reviewer reads any planned topic in order (for example XOR, ECB, CBC, CTR/GCM, HMAC or password storage)
- **THEN** the concept precedes its native editable diagram, the code panel matches an NB07 cell, the output matches the recorded run, the attack on the naive form follows with its own output, and a takeaway closes the topic.
- **AND** random values are labelled as varying per run; no output is copied from the old decks, their screenshots or these planning records.

### Requirement: Foundations, classical ciphers and attack models [D07-06]

Part 1 SHALL teach security goals, terminology, Kerckhoffs's principle, Shannon's confusion, diffusion and perfect secrecy, XOR, IVs and nonces, then Caesar, frequency analysis and the one-time pad with their breaks. It SHALL end with the four attack models, each tied to a break already shown, and linear and differential cryptanalysis.

#### Scenario: Break the classical ciphers

- **WHEN** the Caesar, brute-force, frequency-analysis and one-time-pad demonstrations run
- **THEN** exactly one of the 26 shifts yields the known-English line and the recovered shift is 3; the most frequent ciphertext letter maps to E, the recovered shift equals the encryption shift (7) and the decryption equals the original message.
- **AND** for two messages under one pad key, `c1 ⊕ c2` equals `m1 ⊕ m2` over their common length and `(c1 ⊕ c2) ⊕ m1` yields `m2` there; the recovery code never reads the key.

#### Scenario: Tie each attack model to a break

- **WHEN** the attack-model slides are reviewed
- **THEN** ciphertext-only is tied to Caesar/frequency analysis, known-plaintext to pad-key reuse, chosen-plaintext to ECB (forward) and differential cryptanalysis, and chosen-ciphertext to CBC/padding (forward) and RSA in 08; definitions follow HAC-1, and Kerckhoffs and Shannon are attributed per KERCK-01 and SHAN-01 with paraphrases labelled.

### Requirement: Stream ciphers [D07-07]

Part 2 SHALL teach keystream generation and synchronous stream ciphers, why keystream reuse is fatal (recalling pad reuse), RC4 and its retirement, ChaCha20 with Poly1305 as its MAC partner, and CTR mode as a block cipher used as a stream cipher. It SHALL name Lab 05 and its path.

#### Scenario: Reuse a stream-cipher nonce

- **WHEN** the keystream-reuse demonstration encrypts two messages with ChaCha20 under the same key and nonce
- **THEN** `c1 ⊕ c2` equals `p1 ⊕ p2` over their common length; repeated with a fresh nonce, the equality fails.
- **AND** a ChaCha20-Poly1305 round trip succeeds and a one-bit change raises `InvalidTag`.

#### Scenario: Explain RC4's retirement

- **WHEN** the RC4 slide and its notes are reviewed
- **THEN** they state keystream biases and RFC 7465's prohibition in TLS (RC4-01), name `labs/lab05_findit_for_rc4.md` and what it covers without restating its tasks, and claim no bias measurement.

### Requirement: Block ciphers and modes [D07-08]

Part 3 SHALL teach AES at concept level, current algorithm guidance with one history line in place of the dated list, PKCS#7 padding, and the ECB, CBC, CTR and GCM modes with breaks in code: the ECB image, CBC bit-flipping, CTR malleability and nonce reuse in CTR/GCM. It SHALL end with the which-mode table.

#### Scenario: Show the ECB pattern leak

- **WHEN** the ECB block and image demonstrations run
- **THEN** three identical plaintext blocks give three identical ciphertext blocks and CBC under the same key gives three distinct ones.
- **AND** the ECB and CBC images are regenerated by an NB07 cell from an author-owned bitmap (Q28; no old-deck image is reused); the count of repeated ciphertext blocks in the ECB image equals the count of repeated plaintext blocks, and the CBC image has none.

#### Scenario: Flip bits in CBC and CTR ciphertext

- **WHEN** the CBC bit-flip demonstration XORs a chosen difference δ into byte j of the IV
- **THEN** decryption changes only byte j of the first plaintext block, which becomes `p[j] ⊕ δ`; every other byte is unchanged and no key is used.
- **AND** when δ is XORed into ciphertext block i−1, byte j of plaintext block i becomes `p[j] ⊕ δ`, block i−1 decrypts to unrelated bytes and every other block is unchanged (MODES-02).
- **AND** in CTR, XORing `ord('1') ⊕ ord('9')` into the amount byte turns “PAY 100” into “PAY 900” and changes no other byte (MODES-02, GCM-02).

#### Scenario: Detect tampering and reuse in GCM

- **WHEN** the GCM demonstrations run
- **THEN** the output length is the plaintext length plus 16; decryption returns the plaintext; a one-bit change to the ciphertext, the tag or the associated data raises `InvalidTag`.
- **AND** two encryptions under the same key and nonce satisfy `ct1 ⊕ ct2 = p1 ⊕ p2` over their ciphertext parts, tags excluded; the slide explains tag forgery from GCM-03 without forgery code.

#### Scenario: Replace the dated algorithm list

- **WHEN** the algorithm-guidance slide is reviewed
- **THEN** it recommends AES-GCM or ChaCha20-Poly1305 (TLS13-01), states that DES is withdrawn, TDEA encryption is disallowed and RC4 is prohibited in TLS (TRANS-01, RC4-01), and gives one dated history line on the AES finalists (AES-02); draft proposals (MODES-04, TRANS-03) are labelled as drafts with their dates.

### Requirement: Hashes, MACs and password storage [D07-09]

Part 4 SHALL teach hash properties, the avalanche effect and download checks; correct old p26 (parity and CRCs are error-detection codes, not MACs, because they have no key); teach HMAC with the length-extension attack on a naive `H(key ∥ message)` MAC; and teach salted slow password hashing with the measured guess-rate comparison. It SHALL name Lab 02 and its path.

#### Scenario: Forge a naive MAC by length extension

- **WHEN** the length-extension demonstration runs
- **THEN** the notebook's SHA-256 continuation code first reproduces `hashlib.sha256` on test inputs; the forged message (original ∥ glue padding ∥ suffix) and tag verify under the naive `SHA-256(key ∥ message)` check without the key, given only the key length.
- **AND** the same forged pair fails HMAC-SHA256 verification with `hmac.compare_digest`; the attacker code never reads the key (BCK-02, SHS-01).

#### Scenario: Show hashing and password storage results

- **WHEN** the hash, avalanche, HMAC and password demonstrations run
- **THEN** the digests are 256 bits and the empty-string digest begins `e3b0c442`; the avalanche bit count is the one recorded in the run; HMAC verification is true for the original message and false for the changed amount.
- **AND** one password with two salts gives two different scrypt hashes; the correct password verifies and a wrong one does not; the guess rates are measured in the recorded environment, labelled as such, and the 26⁸ search times are recomputed from them; the demonstration's scrypt N is labelled below current guidance (PW-03).

#### Scenario: Correct the MAC examples

- **WHEN** the MAC slide is reviewed
- **THEN** parity, checksums and CRCs are described as keyless error-detection codes (HAC-9b), a plain hash as keyless, HMAC as a MAC (HAC-9a, BCK-01) and signatures as a key-pair mechanism taught in 08; `labs/lab02_hashes_and_passwords.md` is named with what it covers.

### Requirement: Demonstration notebook and recorded execution [D07-10]

Before acceptance, the 07 demonstration notebook SHALL run end to end from a clean kernel in slide order in a recorded environment. Every slide demonstration and invariant SHALL be covered under the labs-and-notes evidence contract. Observed outputs SHALL match the slides and companion; missing execution SHALL block acceptance.

#### Scenario: Verify the 07 notebook

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** a retained clean-kernel run of `notebooks/07_classical_symmetric_cryptography.ipynb` (Q31 default) covers every demonstrated unit; each invariant in D07-06–D07-09 is asserted in the notebook and passes; displayed outputs or labelled variable fields match the run.
- **AND** the evidence records Python, Jupyter, pyca/cryptography and Pillow versions, OS/architecture and hardware, input hashes, cell order, outputs, exit states and timestamps; files the notebook writes are recorded and removed; a successful exit alone is insufficient.
- **AND** semantic mismatches go to the content writer and runtime failures to the builder; affected cells and a full clean-kernel run are repeated after repair.
