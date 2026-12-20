# 08 post-quantum cryptography — background for the hidden slides

Purpose: the explanation behind 08's hidden PQC slides (D08-H1–H7, requirement D08-12), at the depth of a good undergraduate lecture. The visible slides (D08-U44–U54) state what post-quantum cryptography is, why it matters and what makes it hard, for engineers and for a business. These notes explain the mechanics for readers who follow a link to a hidden slide. PDF export drops hidden slides, so the speaker notes of each linking visible slide, and the companion entry for it, carry the same explanation in shorter form. Section 7 gives that text slide by slide.

Every claim cites a claim ID verified in `content-pack/source-verification.md` (R17 sources, checked 2026-12-20). Statements marked *lecture arithmetic* or *lecture interpretation* are derived in this document and are labelled the same way in the deck. Nothing here predicts when a cryptographically relevant quantum computer will exist. NIST IR 8547 (October 2026) states that none exists today (IR-04).

## 1. What changes, and what does not

Public-key cryptography today rests on two families of problems: factoring (RSA) and discrete logarithms in a group (finite-field Diffie-Hellman, DSA, and the elliptic-curve versions ECDH, ECDSA and EdDSA). Shor showed in 1994 (journal version 1997) that a quantum computer could solve both in time polynomial in the size of the input (Q-01). The break would be complete: a working machine of sufficient size recovers private keys from public keys, so longer keys only delay it modestly.

Symmetric cryptography and hash functions face a different, generic quantum attack: Grover's search. It speeds up brute force from about N to about √N steps, a quadratic and not exponential gain (Q-03). NIST's position is that its approved symmetric primitives with at least 128 bits of classical security already meet the lowest post-quantum category and need no transition (IR-07; SP 800-131A Rev. 3 draft, TRANS-03).

Post-quantum cryptography means classical algorithms, run on ordinary computers, whose security rests on problems for which no efficient quantum algorithm is known. NIST has standardized three: ML-KEM for key establishment (FIPS 203), ML-DSA and SLH-DSA for signatures (FIPS 204, FIPS 205) (PQC-01–PQC-04). It is not quantum key distribution and needs no quantum hardware.

## 2. How Shor's algorithm finds the period (D08-H1–H3)

### 2.1 From factoring to period finding

Pick a random a with 1 < a < N and gcd(a, N) = 1. (If the gcd is not 1, it is already a factor.) The sequence a¹, a², a³, … mod N eventually returns to 1. The smallest r > 0 with a^r ≡ 1 (mod N) is the **order** of a, and the function f(x) = a^x mod N is periodic with period r.

Knowing r factors N (Miller's reduction, used by Shor; Q-02). If r is even, then

  (a^(r/2) − 1)(a^(r/2) + 1) = a^r − 1 ≡ 0 (mod N),

so N divides the product. If also a^(r/2) ≢ −1 (mod N), N divides neither factor, so each of gcd(a^(r/2) − 1, N) and gcd(a^(r/2) + 1, N) is a non-trivial factor. Euclid's algorithm computes these gcds quickly on an ordinary computer. For a random a, this works with probability at least 1 − 1/2^(k−1), where k is the number of distinct odd prime factors of N, which is at least 1/2 for an RSA modulus (k = 2). Otherwise one picks another a (Shor, arXiv version p. 16; Q-02).

So the only hard step is finding r. Classically, no efficient method is known for large N (Q-01). Shor's quantum step does exactly that.

**Worked example (N = 15, a = 7)** (Q-02; arithmetic checked 2026-12-20): 7¹ = 7, 7² = 49 ≡ 4, 7³ ≡ 28 ≡ 13, 7⁴ ≡ 91 ≡ 1 (mod 15). So r = 4, which is even, and 7² = 49 ≡ 4 ≢ −1 (mod 15). Then gcd(4 − 1, 15) = gcd(3, 15) = 3 and gcd(4 + 1, 15) = 5, and 15 = 3 × 5. (Equivalently, gcd(48, 15) = 3 and gcd(50, 15) = 5.) A laptop finds r here by listing powers. For a 2048-bit N, the list could be astronomically long before it returns to 1.

### 2.2 Superposition and modular exponentiation (D08-H1)

The quantum computer uses two registers. The first holds a number x with L qubits, where q = 2^L is chosen with N² ≤ q < 2N² (for N = 15, q = 256). Shor's algorithm:

1. puts the first register into an equal superposition of every x from 0 to q − 1;
2. computes f(x) = a^x mod N into the second register with a reversible modular-exponentiation circuit, so the state is a superposition of all pairs |x, a^x mod N⟩ (Shor §3; Q-02).

Superposition does not mean the machine “tries every x and reads every answer”. A measurement returns just one outcome. Measuring the second register now would give a random value f(x₀) and leave the first register in a superposition of only those x with the same value: x₀, x₀ + r, x₀ + 2r, …, a comb with spacing r. The period is present in that state, but measuring x directly would give one random tooth of the comb and reveal nothing. The next step converts spacing into something measurable. (Measuring the second register is a teaching simplification; the algorithm does not need that measurement. *Lecture interpretation*.)

### 2.3 The quantum Fourier transform (D08-H2)

The quantum Fourier transform (QFT) is the discrete Fourier transform applied to the amplitudes of the first register, and it can be built from polynomially many gates (Shor §4; Q-02). A Fourier transform turns a regular comb with spacing r into peaks at multiples of q/r. Amplitudes at values in step with the period add up (constructive interference) and the rest cancel. Measuring the first register now returns a value c close to some multiple j · q/r.

**N = 15 (classical simulation):** r = 4 divides q = 256 exactly, so the peaks are sharp. Each of c = 0, 64, 128 and 192 occurs with probability 1/4 and every other value with probability 0. NB08 computes this distribution classically for the hidden slide. It is labelled a simulation of the measurement probabilities, not quantum output (D08-H2).

### 2.4 Continued fractions recover r (D08-H3)

The measured c satisfies c/q ≈ j/r for some unknown j. Because q ≥ N² and r < N, there is at most one fraction with denominator smaller than N that close to c/q. The continued-fraction expansion of c/q finds it in polynomial time on an ordinary computer (Shor pp. 18–19; Q-02).

- c = 192: 192/256 = 3/4, so r = 4. Check: 7⁴ ≡ 1 (mod 15). Factor as in 2.1.
- c = 64: 1/4, so r = 4 again.
- c = 128: 1/2 gives candidate 2, but 7² ≡ 4 ≢ 1, so the denominator is only a divisor of r. Repeat the run, or combine results.
- c = 0: no information; repeat.

A few runs suffice with good probability. When r does not divide q, the peaks are spread a little but the same reasoning holds (Shor §5). Every step except the exponentiation and QFT runs classically.

**Why this factors N:** the quantum part supplies r, the classical reduction turns r into factors, and the number of quantum operations grows polynomially with the number of digits of N (Q-01). The same period-finding idea solves discrete logarithms: Shor applies it to a function of two exponents whose period encodes the logarithm (Shor §6). That is why Diffie-Hellman and elliptic-curve schemes fall with RSA.

## 3. Why elliptic-curve cryptography is expected to fall before RSA (D08-H4)

At the same classical security, elliptic-curve keys are far shorter than RSA keys. NIST pairs 128-bit security with AES-128, RSA-3072 and an elliptic-curve group of 256–383 bits (SP 800-57 Pt 1, Table 2; KM-08). Shor's algorithm needs a number of logical qubits roughly proportional to the size of the numbers it manipulates, so the shorter elliptic-curve inputs need a smaller machine:

- Roetteler et al. (2017): at most 9n + 2⌈log₂ n⌉ + 10 logical qubits for an n-bit prime-field curve, about 2,330 for n = 256 (*lecture arithmetic*). They conclude that elliptic curves need fewer qubits than RSA at comparable classical security (Q-07).
- Gidney and Ekerå (2019): about 3n + 0.002 n lg n logical qubits for n-bit RSA, about 6,190 for RSA-2048 and 9,290 for RSA-3072 (*lecture arithmetic* from the formula; Q-05).
- Babbush et al. (2026, preprint): under 1,200–1,450 logical qubits for 256-bit elliptic-curve discrete logarithms, running in minutes on fewer than half a million physical qubits under their superconducting assumptions (Q-08).

So a machine large enough for 256-bit elliptic curves would arrive before one large enough for RSA-2048 or RSA-3072, if both are built on similar technology. Qubit count is not the whole cost (gate counts and run time matter too), so this is an expectation from the published estimates, not a certainty (*lecture interpretation*). For a business it means ECDH, ECDSA and EdDSA deployments are not a safe place to wait out the transition.

## 4. Why Grover gives √N, and what it means for AES (D08-H5)

Grover's algorithm searches N possibilities for one marked item. Classically that takes about N/2 tries on average. Grover starts with an equal superposition and repeats one step about (π/4)√N times. Each step flips the sign of the marked item's amplitude (one evaluation of the test, such as “does this key decrypt the known block correctly?”), then reflects all amplitudes about their average. Each repetition moves amplitude towards the marked item, and measuring after about (π/4)√N steps finds it with near certainty (Q-03). Zalka proved that no quantum algorithm can do better with fewer queries, and that the search parallelizes no better than splitting the space between independent machines (Q-03, Q-04).

For a k-bit key, N = 2^k, so Grover needs about 2^(k/2) sequential iterations, each running the cipher as a reversible quantum circuit. For AES-128 that is on the order of 2^64 iterations, one after another (*lecture arithmetic*). Splitting the work across M machines cuts each machine's run only by √M, so the total work grows instead of shrinking (Q-04). This is why NIST defines its lowest post-quantum security category as key search on a 128-bit block cipher and counts AES-128 as Category 1, AES-192 as Category 3 and AES-256 as Category 5 (IR-07). A NIST draft states that all three AES key sizes “will remain secure for the foreseeable future” (TRANS-03, draft). Systems that want a large margin use AES-256: its 2^128 iterations would be out of reach even for an idealized Grover machine (*lecture arithmetic*).

Hash functions face similar generic speed-ups. NIST's categories 2 and 4 are defined by collision search on SHA-256 and SHA3-384 (IR-07), and SLH-DSA's parameters are chosen with such attacks in mind (PQC-04).

## 5. Resource estimates, dated and attributed (D08-H6)

A **physical qubit** is a noisy hardware element. A **logical qubit** is an error-corrected qubit built from many physical ones (in these papers, a surface code). Estimates state their assumptions; the two RSA papers below assume a square grid of qubits with nearest-neighbour connections, a 0.1% gate error rate, a 1 µs surface-code cycle and a 10 µs control reaction time (Q-05, Q-06).

| Year | Authors | Target | Estimate (under the stated assumptions) | Status |
|---|---|---|---|---|
| 2017 | Roetteler, Naehrig, Svore, Lauter | ECDLP, n-bit prime fields | ≤ 9n + 2⌈log₂ n⌉ + 10 logical qubits; fewer than RSA at comparable security (Q-07) | ASIACRYPT 2017 |
| 2019 | Gidney, Ekerå | RSA-2048 | about 8 hours with 20 million noisy qubits (Q-05) | *Quantum* 5, 433 (2021) |
| 2025 | Gidney | RSA-2048 | under a week with fewer than one million noisy qubits (Q-06) | arXiv preprint |
| 2026 | Babbush, Zalcman, Gidney et al. | 256-bit ECDLP | < 1,200–1,450 logical qubits; minutes on < 0.5 million physical qubits (Q-08) | arXiv whitepaper; results validated by a zero-knowledge proof, circuits not disclosed |

What the table shows: estimated requirements have fallen by more than an order of magnitude in physical qubits in six years, through better algorithms and error-correction techniques, while the hardware assumptions stayed the same (Q-06). What it does not show: when such a machine will exist. That is Mosca's Z, and it is uncertain (IR-04). The business reading is the inequality on the visible slide. If data must stay secret for X years and migration takes Y years, migration has to start before X + Y exceeds Z, so it starts now for long-lived data (IR-04).

## 6. Why lattice- and hash-based schemes expose no hidden period (D08-H7)

Shor's method works because RSA and discrete-logarithm schemes hide a **period in a commutative (abelian) group**: the order of a modulo N, or the exponent relation in a cyclic group. The QFT is the tool that reveals periods in such groups (Q-02). The general problem is called the hidden subgroup problem, and the abelian case is solved efficiently.

- **Lattices (ML-KEM, ML-DSA).** Security rests on Module Learning with Errors: solving linear equations over a structured lattice when every equation has a small random error added. ML-DSA's security is based on the same problem and a variant of the Module Short Integer Solution problem, which asks for a short solution to a linear system (PQC-05). The noise removes the clean algebraic periodicity that Shor exploits. The closest known quantum connection, due to Regev, reduces certain lattice problems to the hidden subgroup problem on the **dihedral** group, a non-commutative group for which no efficient quantum algorithm is known (Q-09). FIPS 203 states that ML-KEM “is believed to be secure, even against adversaries who possess a quantum computer” (PQC-01).
- **Hash-based signatures (SLH-DSA).** Security rests only on properties of the hash function, chiefly that preimages are hard to find (PQC-04). A hash function has no group structure for period finding to exploit. The known quantum attacks are generic searches of the Grover kind, which the parameters absorb.

“No known period” means no efficient quantum attack is known, not that one is impossible (*lecture interpretation* from Q-02, Q-09, PQC-01, PQC-04). That uncertainty is why NIST selected HQC, a KEM built on error-correcting codes rather than lattices, as a backup to ML-KEM (HQC-01), and why hybrid key exchange keeps a classical component during the transition (IR-06, HYB-02).

## 7. Notes text for PDF readers

Each visible slide that links to a hidden slide carries this explanation in its speaker notes and companion entry.

- **D08-U44 → H1:** Shor's algorithm puts all exponents x in superposition and computes a^x mod N into a second register; the result is periodic with the order r of a. Superposition does not let the machine read every answer; the period has to be made measurable.
- **D08-U45 → H2, H3, H4:** A quantum Fourier transform turns the period into peaks at multiples of q/r; for N = 15 and a = 7 the peaks fall at 0, 64, 128 and 192 out of 256. A measured 192 gives 192/256 = 3/4, so r = 4, and gcd(7² ± 1, 15) gives 3 and 5. Elliptic-curve keys are about twelve times shorter than RSA keys at the same classical security (256 against 3,072 bits), and published estimates need fewer logical qubits to break them (about 1,200–2,300 for 256-bit curves against about 6,200 for RSA-2048), so ECC is expected to fall first.
- **D08-U46 → H5:** Grover finds one item among N in about (π/4)√N steps, and that is optimal. Splitting the search across M machines saves only a factor √M. AES-128 would still need about 2^64 sequential iterations; NIST counts it as Category 1 and AES-256 as Category 5.
- **D08-U47 and D08-U53 → H6:** Published estimates for RSA-2048 fell from about 20 million noisy qubits and 8 hours (Gidney and Ekerå, 2019) to under a million qubits and under a week (Gidney, 2025) under the same assumptions. A 2026 estimate for 256-bit elliptic curves is under 1,450 logical qubits. These are estimates, not machines, and none predicts a date.
- **D08-U48 → H7:** Lattice schemes add small random errors to structured equations, and hash-based signatures rely only on the hash. Neither has the commutative-group period Shor's algorithm finds; the nearest known link is to a non-commutative problem with no efficient quantum algorithm. That is a statement about known attacks, which is why NIST keeps HQC as a backup and why hybrids are used during the transition.

## References

Full locations, hashes and claim tables are in `content-pack/source-verification.md`.

- P. W. Shor, *SIAM J. Comput.* 26(5), 1484–1509, 1997; arXiv quant-ph/9508027 (Q-01, Q-02).
- L. K. Grover, STOC 1996, 212–219; arXiv quant-ph/9605043 (Q-03).
- C. Zalka, *Phys. Rev. A* 60, 2746–2751, 1999; arXiv quant-ph/9711070 (Q-03, Q-04).
- C. Gidney and M. Ekerå, *Quantum* 5, 433, 2021; arXiv 1905.09749 (Q-05).
- C. Gidney, arXiv 2505.15917, 2025 (Q-06).
- M. Roetteler, M. Naehrig, K. M. Svore and K. Lauter, ASIACRYPT 2017; arXiv 1706.06752 (Q-07).
- R. Babbush, A. Zalcman, C. Gidney et al., arXiv 2603.28846, 2026 (Q-08).
- O. Regev, *SIAM J. Comput.* 33(3), 2004; arXiv cs/0304005 (Q-09).
- NIST FIPS 203, 204 and 205, 13 August 2024 (PQC-01–PQC-05).
- NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, October 2026 (IR-01–IR-08).
- NIST SP 800-57 Part 1 Rev. 5, May 2020, Table 2 (KM-08).
- NIST SP 800-131A Rev. 3, initial public draft, October 2024 (TRANS-03).
- NIST, HQC selection, 11 March 2025 (HQC-01); RFC 9954 and RFC 10024 (HYB-01, HYB-02).
