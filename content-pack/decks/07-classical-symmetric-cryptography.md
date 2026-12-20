# Deck 07 — Classical and Symmetric Cryptography (rebuild addendum)

Decision R17 (2026-12-20, course author; Q30): rebuild 07 from scratch, integrating theory and code. Sources are BASE-06, BASE-07 and NOTEBOOK-07 through `07-08-coverage-map.md`. Requirements are D07-02, D07-03 and D07-05–D07-10 in `openspec/changes/rebuild-deck-07-cryptography`; D07-01 and D07-04 are retired. 07 stands on its own and does not refer to the Apple Pay/Visa case (R14). Slides, speaker notes and companion present material and ask nothing of students (DD-09). Examples are general illustrations, with no instructor war stories on slides.

Future paths: `slides/07_classical_symmetric_cryptography.bento.html`, `notes/07_classical_symmetric_cryptography.md`, `slides/screenshots/07_classical_symmetric_cryptography/`, `notebooks/07_classical_symmetric_cryptography.ipynb` (NB07, Q31). Theme pin `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39`.

## Purpose

Explain how classical and symmetric cryptography provide confidentiality and integrity, and show for each technique the attack that breaks its naive form. The deck runs from security goals and Kerckhoffs's principle through classical ciphers and their breaks, stream ciphers, AES and its modes, to hashes, MACs and password storage. It ends where a shared key runs out: distributing keys, the starting point for 08.

## Topic pattern (D07-05)

Each topic follows **concept → diagram → code with real captured output → the attack that breaks the naive version → takeaway**. A unit may combine adjacent steps on one slide when the code is short. A topic with no attack of its own (padding, the download check) names the failure it guards against. The takeaway is the assertion of the topic's last slide or a final line on it. Code panels show the cell from NB07 and the output recorded by the build-time run (D07-10). Random values (keys, IVs, nonces, salts, digests of random data) are labelled as varying per run.

## Planned sequence and slide budget

The “Slides” column is the planning estimate. Units are planning IDs; production assigns stable slide IDs and keeps this mapping.

| Unit | Part / beat | Kind | Slides | Sources and claims | Demonstration and invariant |
|---|---|---|---|---|---|
| D07-U01 | Cover: 07 Classical and Symmetric Cryptography | cover | 1 | BASE-06 p01; BASE-07 cover | — |
| D07-U02 | What the deck covers and where the code comes from (NB07 path) | content | 1 | p02; agenda | — |
| D07-U03 | **Part 1 — Foundations and classical ciphers** | section | 1 | p49 | — |
| D07-U04 | Security goals: confidentiality, integrity, authenticity; what encryption does not give (availability) | content | 1 | p02, p32 | — |
| D07-U05 | Terminology and the encryption model (M, E, key, ciphertext, D, insecure channel) | diagram | 1 | p03, p04 | — |
| D07-U06 | Kerckhoffs's principle and Shannon's maxim: security rests on the key | content | 1 | p40, p52; KERCK-01, SHAN-01 | — |
| D07-U07 | Confusion, diffusion and perfect secrecy | content | 1 | SHAN-02, SHAN-03 | — |
| D07-U08 | XOR: flip bits where the key is 1; the same key flips them back | concept, diagram, code | 3 | p06; xor-enc, xor-dec, xor-code; cells 10–11 | `xor(xor(m,k),k) == m`; `xor(b"HI", k).hex()` recorded |
| D07-U09 | IVs and nonces: variability without secrecy; per-mode requirements | content + diagram | 1 | p05 (corrected), p07; MODES-01, GCM-01 | — |
| D07-U10 | Caesar cipher: shift the alphabet | diagram, code | 2 | caesar, caesar-code; cell 5 | `caesar(caesar(m,3),-3) == m`; ciphertext `DWWDFN DW GDZQ` |
| D07-U11 | Break: brute force over 26 keys | code + attack | 1 | brute; p60; cells 6–7 | exactly one shift yields a line containing “THE”; recovered shift = 3 |
| D07-U12 | Break: frequency analysis (monoalphabetic ciphertext keeps letter frequencies; polyalphabetic ciphers flatten them) | chart, code + attack | 2 | p53 (rewritten), freq-chart, freq-code; cells 8–9 | top ciphertext letter maps to E; recovered shift = 7 = encryption shift; decryption equals the original |
| D07-U13 | One-time pad: perfect secrecy and its key cost | concept + diagram | 1 | otp; p45 (Vernam); SHAN-02 | — |
| D07-U14 | Break: reusing a pad key cancels the key | diagram, code + attack | 2 | otp, otp-code; cells 12–13 | `c1 ⊕ c2 == m1 ⊕ m2` over the common length; `(c1 ⊕ c2) ⊕ m1 == m2` there; the attacker code never reads the key |
| D07-U15 | Attack models, each tied to a break already shown: ciphertext-only (Caesar, frequency), known-plaintext (pad reuse), chosen-plaintext (ECB, forward), chosen-ciphertext (padding/CBC forward; RSA in 08) | diagram + table | 2 | p49–p51, p55, p56, p08; HAC-1 | — |
| D07-U16 | Linear (known-plaintext) and differential (chosen-plaintext) cryptanalysis; why AES was designed against them | content + diagram | 1 | p54 (Q6); HAC-7 | — |
| D07-U17 | **Part 2 — Stream ciphers** | section | 1 | p09 | — |
| D07-U18 | Keystream generation; synchronous stream ciphers (sender and receiver generate the same keystream from key and nonce) | diagram | 1 | p10; CHACHA-01 | — |
| D07-U19 | Break: keystream reuse is the pad-reuse failure again | diagram, code + attack | 2 | callback to D07-U14; CHACHA-02 | ChaCha20 with a repeated (key, nonce): `c1 ⊕ c2 == p1 ⊕ p2`; with a fresh nonce the equality fails |
| D07-U20 | RC4 and why it was retired: keystream biases; prohibited in TLS (RFC 7465). Lab 05 implements RC4 (`labs/lab05_findit_for_rc4.md`) | content | 1 | RC4-01; LAB-05 | — (no bias demonstration) |
| D07-U21 | ChaCha20 and its MAC partner Poly1305 (forward to Part 4); ChaCha20-Poly1305 as AEAD | diagram, code | 2 | CHACHA-01, CHACHA-03; TLS13-01 | round trip; a one-bit change → `InvalidTag` |
| D07-U22 | CTR mode turns a block cipher into a stream cipher (bridge to Part 3) | diagram | 1 | ctr; MODES-01 | — |
| D07-U23 | **Part 3 — Block ciphers** | section | 1 | p09; sec-block | — |
| D07-U24 | AES: 16-byte block in and out; rounds of substitution, permutation and mixing as confusion and diffusion | diagram | 2 | p10, p11, aes; AES-01, SHAN-03 | — |
| D07-U25 | One AES block in code | code | 1 | aes-code; cells 14–16 | ciphertext length 16; decrypting returns the block |
| D07-U26 | What to use today and a short history: AES-GCM or ChaCha20-Poly1305; DES withdrawn, TDEA encryption disallowed, RC4 prohibited; AES chosen in 2000 from five finalists | content | 1 | p12 (corrected); AES-02, TRANS-01, RC4-01, TLS13-01 | — |
| D07-U27 | Break: ECB repeats patterns, shown in blocks and in an image | diagram, code, image | 3 | ecb, ecb-code, ecb-image; MODES-03, MODES-04 (draft); cells 17–18; Q28 | three identical plaintext blocks → three identical ciphertext blocks; in the regenerated image, the ECB count of repeated ciphertext blocks equals the count of repeated plaintext blocks; the CBC image has none |
| D07-U28 | CBC chains blocks with an unpredictable IV | diagram, code | 2 | cbc, cbc-code; cells 19–20 | same three plaintext blocks → three distinct ciphertext blocks |
| D07-U29 | PKCS#7 padding; badly checked padding leads to padding-oracle attacks (named, not demonstrated) | diagram + code | 1 | padding, pad-code; PAD-01; cells 21–22 | 13 bytes → 16 with three `0x03`; a 16-byte input gains 16 bytes of `0x10` |
| D07-U30 | Break: CBC bit-flipping without the key | diagram, code + attack | 2 | MODES-02 | (a) XOR δ into IV byte j: the decryption changes **only** plaintext byte j of block 1, to `p[j] ⊕ δ`; (b) XOR δ into ciphertext block i−1: plaintext byte j of block i becomes `p[j] ⊕ δ`, block i−1 decrypts to garbage, and all other blocks are unchanged; no key is used |
| D07-U31 | CTR: AES as a keystream generator; break: malleability (PAY 100 → PAY 900) | diagram, steps, code + attack | 3 | ctr, ctr-how, ctr-code; MODES-01, MODES-02, GCM-02; cells 27–28 | 22 bytes in → 22 out; XOR `ord('1') ⊕ ord('9')` into the right byte changes exactly that byte and the rest decrypt unchanged |
| D07-U32 | GCM: CTR plus a tag over ciphertext and associated data | table, code, tamper | 3 | gcm-fix, gcm, gcm-code, gcm-tamper; GCM-02; cells 23–26 | output = plaintext length + 16; decrypt returns the plaintext; a one-bit change to ciphertext, tag or associated data → `InvalidTag` |
| D07-U33 | Break: nonce reuse in GCM leaks the XOR of plaintexts and enables forgery | code + attack | 1 | GCM-01, GCM-03 | same (key, nonce) twice: `ct1 ⊕ ct2 == p1 ⊕ p2` over the ciphertext parts (tags excluded); forgery is explained from GCM-03, not coded |
| D07-U34 | Which mode? ECB never; CBC/CTR only with a MAC; GCM or ChaCha20-Poly1305 by default | table | 1 | modes; TLS13-01; MODES-04, TRANS-03 (drafts, dated) | — |
| D07-U35 | **Part 4 — Hashes, MACs and passwords** | section | 1 | p24; sec-hash | — |
| D07-U36 | A hash maps any input to a fixed-size digest; preimage, second-preimage and collision resistance; MD5 and SHA-1 have practical collisions | diagram, code | 2 | p27, hash, hash-code; SHS-01, TRANS-02, SHA1-01, MD5-01; cells 29–31 | four inputs → four 64-hex digests; the empty-string digest begins `e3b0c442` |
| D07-U37 | Avalanche: one changed character flips about half the digest bits | grid, code | 2 | avalanche, aval-code; cells 32–33 | the bit-difference count is recorded from the run (the old 127 is not reused); digests are 256 bits |
| D07-U38 | A download check proves integrity against the published value, not who published it (forward to signatures in 08) | code | 1 | file-hash; cells 34–35 | the file's digest equals `hashlib.sha256` of its bytes; one changed byte changes the digest |
| D07-U39 | MAC versus plain hash: parity, checksums and CRCs detect accidents; only a keyed MAC resists a deliberate change | content | 1 | p25, p26 (corrected), p28; HAC-9a, HAC-9b, BCK-01 | — |
| D07-U40 | HMAC: a keyed hash; constant-time comparison | diagram, code | 2 | p29, hmac, hmac-code; BCK-01, PY-03; cells 36–37 | verify(original) is True; verify(changed amount) is False |
| D07-U41 | Break: length extension forges a naive `SHA-256(key ∥ message)` MAC; HMAC stops it | diagram, code + attack | 2 | BCK-02, SHS-01 | the notebook's SHA-256 compression code matches `hashlib.sha256` on test vectors first; the forged (message ∥ glue padding ∥ suffix, tag′) verifies under the naive MAC without the key; the same forgery fails HMAC-SHA256 verification; the attacker code takes the key length as a parameter and never reads the key |
| D07-U42 | Storing passwords: per-user salt and a slow hash | table, code | 2 | passwords, pw-code; p60; PW-01–PW-03; cells 38–39 | same password with different salts → different hashes; correct password verifies, a wrong one does not; N = 2^14 labelled a demonstration value |
| D07-U43 | How fast an attacker guesses: fast hash versus scrypt; Lab 02 (`labs/lab02_hashes_and_passwords.md`) covers hashes and password storage | figure, code | 1 | speed, speed-code; p60; LAB-02; cells 40–41 | rates measured in the recorded environment and labelled as such; the 26⁸ search-time arithmetic is recomputed from the recorded rates |
| D07-U44 | Recap: three takeaways (security rests on the key; patterns and reuse break ciphers; encryption needs integrity). Next: 08 — sharing a key with everyone does not scale, which public-key cryptography solves. Revisited later: 09 (TLS uses these modes and MACs). | recap | 1 | p08, p13, p14, p32; DD-07 | — |
| D07-U45 | End: sign-off only (wording pending Q26) | end | 1 | end | — |

Estimate: **67 slides** (planning range 62–70): Part 1 has 20, Part 2 8, Part 3 21, Part 4 14, plus cover, map, recap and End. That is about two 50–60 minute sessions or one 90-minute block, assuming 1–1.5 minutes per slide with live code. It is an estimate, not a schedule; class-time pacing stays Q15b.

## Demonstration notebook (D07-10; Q31 default)

NB07 holds one cell per demonstrated unit, in the order above, with a header naming the deck and recorded environment (no instructions to students). It runs from a clean kernel at build. Its recorded outputs are the only source of displayed results, and every invariant in the table is asserted in the notebook as well as shown. The ECB/CBC images are regenerated by an NB07 cell from a native, author-owned bitmap (Q28). A new cell holds the SHA-256 length-extension helper, written in the notebook and checked against `hashlib`. A cell that writes a file records it and removes it afterwards.

Environment: Python 3 with Jupyter, pyca/cryptography and Pillow; exact versions, OS/architecture and hardware are recorded at preflight (Q29). No network access is needed.

## Handoffs

- From 06: “Next: 07” introduces integrity and confidentiality foundations; signatures and provenance follow in 08.
- To 08: key distribution and scalability (p13/p14) motivate public-key cryptography; the GCM nonce rule returns in TLS and hybrid encryption; the download check's missing origin returns as signatures.
- Later: 09 applies TLS 1.3's AEAD suites; 11 relies on hashes for evidence integrity.

## Exclusions

No Apple Pay/Visa reference (R14). No seatwork, exercise, quiz, check or discussion prompt (R17, DD-09). No pass-the-hash, Kerberos or ransomware (R17). No reused old-deck image (Q18). No RC4 bias demonstration or padding-oracle attack code.
