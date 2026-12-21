# 01 Foundational Information Security Concepts: content plan

Canonical plan: `01-foundational-infosec.plan.json` (56 slides). Preservation map: `01-foundational-infosec-preservation.json`. Run slide map: `/home/hermes/work/csci61/d01/run-2/`; source register: `/home/hermes/work/csci61/d01/run-1/sources/`. Authority: A03, R03, R12, R16. No section slides; topic kickers carry the sections. No hidden slides, demonstrations or interactions. No old-deck image or embedded asset is reused; all diagrams are native editable shapes.

## Sequence

Course framing -> CIA triad -> confidentiality (with training-data leakage) -> integrity (with data poisoning) -> availability (with model resource exhaustion and runaway cost) -> CIA-to-AI map -> non-repudiation -> due care, due diligence and negligence -> recap -> End. Each figure is introduced by a 24px 'Next figure:' or 'Next table:' line on the immediately preceding slide and explained in its own notes.

## Title-only progression

| # | ID | Kicker | Title | Figure |
|---|---|---|---|---|
| 1 | `cover` |  | Foundational Information Security Concepts |  |
| 2 | `framing-module-map` | Course framing | Security concepts come first because governance and risk build on them. |  |
| 3 | `framing-principles` | Course framing | Three principles frame every security decision in this course. |  |
| 4 | `framing-key-terms` | Course framing | Information security protects information and systems from unauthorized harm. |  |
| 5 | `cia-triad` | CIA triad | Confidentiality, integrity and availability each prevent a different loss. | yes |
| 6 | `conf-definition` | Confidentiality | Confidentiality protects sensitive assets from improper disclosure. |  |
| 7 | `conf-breach-forms` | Confidentiality | Confidentiality breaches can be intentional or accidental. |  |
| 8 | `conf-covert-channels` | Confidentiality | Covert channels move information through features not meant for communication. | yes |
| 9 | `conf-display-protection` | Confidentiality | Displayed and printed data needs protection too. |  |
| 10 | `conf-breach-effects` | Confidentiality | Confidentiality breaches can cause legal, financial and reputational harm. |  |
| 11 | `conf-policy-access` | Confidentiality | Confidentiality starts with policy and access control. | yes |
| 12 | `conf-hiding-methods` | Confidentiality | Encryption, masking, obfuscation and tokenization hide data differently. |  |
| 13 | `conf-tokenization-flow` | Confidentiality | Tokenization lets a merchant keep a token instead of the card number. | yes |
| 14 | `conf-ai-leakage-intro` | Confidentiality: AI example | AI models can expose sensitive data from their training. |  |
| 15 | `conf-ai-leakage-flow` | Confidentiality: AI example | Training-data leakage is a confidentiality loss through model output. | yes |
| 16 | `conf-key-points` | Confidentiality | Confidentiality is one part of an interrelated triad and begins with policy. |  |
| 17 | `int-definition` | Integrity | Integrity keeps information and its processing accurate and trustworthy. | yes |
| 18 | `int-authenticity-reliability` | Integrity | Integrity supports authentic and reliable records. | yes |
| 19 | `int-breach-types` | Integrity | Unauthorized changes come from intent, accident or transmission errors. |  |
| 20 | `int-breach-effects` | Integrity | Integrity breaches can endanger lives, equipment and contracts. |  |
| 21 | `int-separation-of-duties` | Integrity | Separation of duties prevents one person completing a sensitive task alone. | yes |
| 22 | `int-check-values` | Integrity | Integrity checks add a computed value that reveals change. | yes |
| 23 | `int-error-checks-table` | Integrity | Four simple checks detect accidental changes to data. | yes |
| 24 | `int-hash-function` | Integrity | A cryptographic hash function turns any input into a fixed-length digest. | yes |
| 25 | `int-password-storage` | Integrity | Salted password hashing protects stored passwords against disclosure. |  |
| 26 | `int-password-flow` | Integrity | Login recomputes the salted hash and compares it with the stored value. | yes |
| 27 | `int-signature-concept` | Integrity | A digital signature binds a document to the signer's private key. | yes |
| 28 | `int-signature-flow` | Integrity | Verification checks a document against the signer's public key. | yes |
| 29 | `int-code-signing` | Integrity | Code signing lets a system verify a patch before installing it. | yes |
| 30 | `int-ai-poisoning-intro` | Integrity: AI example | Poisoned training data can corrupt what a model learns. |  |
| 31 | `int-ai-poisoning-flow` | Integrity: AI example | Data poisoning is an integrity loss in the training data and the model. | yes |
| 32 | `int-enforcement-controls` | Integrity | Policy, access control, validation, audit and WORM storage enforce integrity. |  |
| 33 | `int-key-points` | Integrity | Integrity protects information and processing in storage and in transit. |  |
| 34 | `avail-definition` | Availability | Availability means resources are accessible when they are needed. | yes |
| 35 | `avail-intentional-causes` | Availability | Deliberate attacks and sabotage interrupt availability. |  |
| 36 | `avail-other-causes` | Availability | Mistakes, failures and natural events also interrupt availability. |  |
| 37 | `avail-loss-effects` | Availability | Lost availability can threaten lives, operations and contracts. |  |
| 38 | `avail-ai-consumption-intro` | Availability: AI examples | AI services run on finite compute that every request consumes. |  |
| 39 | `avail-ai-consumption-flows` | Availability: AI examples | Resource exhaustion and runaway cost each threaten service continuity. | yes |
| 40 | `avail-resilience-methods` | Availability | Redundancy, clustering, scaling and failover keep services running. |  |
| 41 | `avail-replication-vs-backups` | Availability | Replication supports continuity; backups support recovery. | yes |
| 42 | `avail-enforcement` | Availability | Policy, architecture, access control and cross-training enforce availability. |  |
| 43 | `avail-key-points` | Availability | Availability protection matches how critical each resource is. |  |
| 44 | `cia-ai-map` | CIA triad | Each AI example maps to the same property as a familiar one. | yes |
| 45 | `nr-definition` | Non-repudiation | Non-repudiation links an action to a specific identity with proof. |  |
| 46 | `nr-breaches-effects` | Non-repudiation | Non-repudiation fails when the identity link is missing or false. |  |
| 47 | `nr-evidence-chain` | Non-repudiation | Certificate-based non-repudiation needs an unbroken evidence chain. | yes |
| 48 | `nr-ensuring-controls` | Non-repudiation | Unique IDs, signatures, protected logs and PKI provide the evidence. |  |
| 49 | `nr-limits` | Non-repudiation | Signatures and blockchains prove which key acted, not who held it. |  |
| 50 | `nr-key-points` | Non-repudiation | Non-repudiation protects every party to an electronic transaction. |  |
| 51 | `care-due-care` | Due care and due diligence | Due care means taking the precautions a reasonable person would take. |  |
| 52 | `care-due-diligence` | Due care and due diligence | Due diligence keeps due care in force by checking that it works. |  |
| 53 | `care-negligence-relationship` | Due care and due diligence | Failing due care or due diligence can amount to negligence. | yes |
| 54 | `care-leadership-accountability` | Due care and due diligence | Senior managers and the board are accountable for due care and diligence. |  |
| 55 | `closing-recap` | Closing | These concepts underpin designing, implementing and managing a security programme. |  |
| 56 | `end` |  | Thank you |  |

## Approved AI additions (D01-01)

| Unit | Slides | Asset and property |
|---|---|---|
| D01-AI-confidentiality | conf-ai-leakage-intro, conf-ai-leakage-flow, cia-ai-map | Sensitive records in training data; confidentiality. Leakage depends on sensitive data being present, memorized and exposed through output; not every model memorizes or leaks every record. |
| D01-AI-integrity | int-ai-poisoning-intro, int-ai-poisoning-flow, cia-ai-map | Training data and model behaviour; integrity (unauthorized modification). |
| D01-AI-availability | avail-ai-consumption-intro, avail-ai-consumption-flows (top lane), cia-ai-map | Model serving capacity; availability through resource exhaustion. |
| D01-AI-runaway-cost | avail-ai-consumption-intro, avail-ai-consumption-flows (bottom lane), cia-ai-map | Operating budget on metered service; availability through suspension or withdrawal. |

No operational attack steps are given. Sources: NIST AI 100-2 E2025; OWASP Top 10 for LLM Applications 2025 (LLM02, LLM04, LLM10).

## Corrections record (R03, CA-01)

| Baseline | Inherited claim | Correction | Evidence |
|---|---|---|---|
| p01 | Deck title 'Foundational Information Security Concepts' | Duplicate cover heading resolved: the cover keeps one unique title; the module name moves to the module-map slide as course framing (D01-03, CA-01). | Author decision recorded in D01 design (cover title). |
| p05 | Confidentiality, Integrity, Availability | Triad and its interrelation redrawn natively. Inaccurate claim that the triad was 'formerly known as' destruction/modification/disclosure corrected: these are the losses each property prevents (disclosure; modification or destruction; disruption). | FIPS-199 p. 2 'A loss of confidentiality is the unauthorized disclosure...'; SP800-12R1 §1.4. |
| p12 | Flow: Client -> Payment card -> Gasoline pump -> Bank -> Token -> Gasoline merchant | Payment/gasoline flow redrawn natively, labelled hypothetical; 'Bank' clarified as bank or payment processor running the tokenization system with a card data vault; arrows distinguish card number from token; caveat that the vault still needs protection. | PCI-TOKEN §§1.3, 2.2. |
| p23 | User -> Password -> Hashing function -> Digest figure | Corrected to salted password hashing with salt and cost factor, presented as the recommended practice; its purpose stated as password verification and protection against disclosure, distinct from detecting changes to records; enrolment and login lanes; Lab 02 named as coverage only. | SP800-63B4 §3.1.1.2. |
| p24 | Document -> hashing function -> digest -> asymmetric encryption algorithm with sender's private key -> digital signature -> to recipient | 'Asymmetric encryption algorithm' corrected to signing algorithm (signing is not generally encryption); verification half with public key added so the function is complete. | FIPS-186-5 Abstract and DSS explanation; SP800-12R1 §9.1.3.2. |
| p32 | Replication - backups | All kept; fault tolerance and failover related (failover can contribute to fault tolerance); replication and backups distinguished with a native two-lane figure: live replication copies updates, so deletions or corruption may propagate; backups keep separate recovery points; neither guarantees recovery without configuration and restore tests. | SP800-53R5 CP-6, CP-8(2), CP-9, CP-9(6), SC-5; NIST-GLOSSARY failover, fault tolerance; SP800-12R1 §8.4. |
| p39 | Access controls: no shared IDs | All kept; blockchain defined visibly on nr-limits as a shared ledger of linked records, then given accurate limits (tamper-evident/resistant, not strictly immutable; no real-world identity binding) and signature limit (stolen key). | SP800-53R5 IA-2, AU-9(1), SC-17; FIPS-186-5; NISTIR-8202 §§3.4.1, 7.1, 7.10. |
| p41 | Non-repudiation essential in e-commerce to protect all parties | 'Cannot be modified' corrected to 'changes to signed transaction details can be detected' (signatures make change evident, not impossible). | FIPS-186-5 Applications; SP800-53R5 AU-10. |
| p44 | Enforcement of the principles of due care | Meaning kept and made precise: due diligence keeps due care in force through ongoing verification (audits, control tests, backup restore tests). | SP800-12R1 §2.1 note 4, §§8.4, 10.3 (primary); LII-WEX due diligence (terminology). |
| p45 | Failure to act with due care or due diligence | Kept, with qualification that liability depends on the applicable law, the duty owed, harm and causation; a security failure is not automatically negligence. | PH-CIVIL-CODE Arts. 1173, 2176 (primary); LII-WEX negligence (terminology). |

## Dispositions

| Baseline | Disposition | Destinations |
|---|---|---|
| p01 Security and Risk Management: Concepts and Principles | correct | cover, framing-module-map |
| p02 Key Points Review | keep | framing-principles |
| p03 Information Security Concepts | structural consolidation (R03) | framing-module-map, framing-key-terms |
| p04 Module Topic Areas | keep | framing-module-map |
| p05 The Information Security Triad | correct | framing-key-terms, cia-triad, cia-ai-map |
| p06 Confidentiality | keep | conf-definition |
| p07 Breaches of Confidentiality | keep | conf-breach-forms |
| p08 Breaches of Confidentiality | keep | conf-covert-channels, conf-display-protection |
| p09 Effect of Confidentiality Breaches | keep | conf-breach-effects, care-negligence-relationship |
| p10 Ensuring Confidentiality | keep | conf-policy-access |
| p11 Enforcing Confidentiality | keep | conf-hiding-methods |
| p12 Tokenization | correct | conf-hiding-methods, conf-tokenization-flow |
| p13 Key Points Review | keep | conf-key-points |
| p14 Describe Integrity | structural consolidation (R03) | conf-key-points, int-definition |
| p15 Integrity | keep | int-definition |
| p16 Integrity usage | keep | int-authenticity-reliability |
| p17 Breaches of Integrity | keep | int-breach-types |
| p18 Effect of Integrity Breaches | keep | int-breach-effects |
| p19 Ensuring Integrity | keep | int-separation-of-duties |
| p20 Ensuring Integrity | keep | int-check-values, int-error-checks-table |
| p21 Ensuring Integrity | keep | int-hash-function, int-signature-concept, int-code-signing |
| p22 Hashing Uses | keep | int-hash-function |
| p23 Hashing Uses | correct | int-password-storage, int-password-flow |
| p24 Digital Signature | correct | int-signature-concept, int-signature-flow |
| p25 Enforcing Integrity | keep | int-enforcement-controls |
| p26 Key Points Review | keep | int-key-points |
| p27 Describe Availability | structural consolidation (R03) | int-key-points, avail-definition |
| p28 Availability | keep | avail-definition |
| p29 Breaches of Availability | keep | avail-intentional-causes, avail-other-causes |
| p30 Breaches of Availability | keep | avail-other-causes |
| p31 Effect of Lost Availability | keep | avail-loss-effects |
| p32 Ensuring Availability | correct | avail-resilience-methods, avail-replication-vs-backups |
| p33 Enforcing Availability | keep | avail-enforcement |
| p34 Key Points Review | keep | avail-key-points |
| p35 Describe Non-repudiation | structural consolidation (R03) | cia-ai-map, nr-definition |
| p36 Non-repudiation | keep | nr-definition |
| p37 Breaches of Non-repudiation | keep | nr-breaches-effects, nr-evidence-chain |
| p38 Effect of Repudiation | structural consolidation (R03) | nr-breaches-effects |
| p39 Ensuring Non-repudiation | correct | nr-ensuring-controls, nr-limits, nr-evidence-chain |
| p40 Enforcing Non-repudiation | structural consolidation (R03) | nr-ensuring-controls |
| p41 Key Points Review | correct | nr-key-points |
| p42 Due Care and Due Diligence | structural consolidation (R03) | nr-key-points, care-due-care |
| p43 Due Care | keep | care-due-care |
| p44 Due Diligence | correct | care-due-diligence |
| p45 Negligence | correct | care-negligence-relationship |
| p46 Key Points Review | keep | care-leadership-accountability |
| p47 Summary | rewrite audience ask (R12) | closing-recap |

p47's audience-directed sentence is rewritten as presented material under R12. Lab 02 (`labs/lab02_hashes_and_passwords.md`) is named on `int-password-flow` as coverage only.

## Sources

| ID | Citation |
|---|---|
| FIPS-199 | NIST FIPS 199, Standards for Security Categorization of Federal Information and Information Systems, February 2004 |
| SP800-12R1 | NIST SP 800-12 Rev. 1, An Introduction to Information Security, June 2017 |
| SP800-53R5 | NIST SP 800-53 Rev. 5, Security and Privacy Controls (OSCAL catalog release 5.2.0) |
| NIST-GLOSSARY | NIST CSRC Glossary entries (covert channel, covert timing/storage channel, need-to-know, separation of duty, salt, hash function, digital signature, non-repudiation, public key infrastructure, denial of service, failover, fault tolerance) |
| SP800-63B4 | NIST SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management, July 2025, §3.1.1.2 |
| FIPS-186-5 | NIST FIPS 186-5, Digital Signature Standard, February 2023 |
| FIPS-180-4 | NIST FIPS 180-4, Secure Hash Standard, August 2015 |
| NIST-AML | NIST AI 100-2 E2025, Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations, March 2025 |
| OWASP-2025 | OWASP Top 10 for LLM Applications 2025: LLM02 Sensitive Information Disclosure, LLM04 Data and Model Poisoning, LLM10 Unbounded Consumption |
| PCI-TOKEN | PCI SSC, Information Supplement: PCI DSS Tokenization Guidelines, August 2011 |
| NISTIR-8202 | NISTIR 8202, Blockchain Technology Overview, October 2018 |
| LII-WEX | Legal Information Institute, Cornell Law School, Wex: due care, due diligence, negligence, reasonable person (reviewed 2025) |
| PH-CIVIL-CODE | Republic Act No. 386, Civil Code of the Philippines (1949), Articles 1173 and 2176 |
| IRS-P1220 | IRS Publication 1220 (Rev. 5-2026), Specifications for Electronic Filing of Forms 1097, 1098, 1099, 3921, 3922, 5498 and W-2G |
| GS1-CHECK | GS1 US, Check Digit Calculator (web page, retrieved 2026-12-20) |
| SP800-34R1 | NIST SP 800-34 Rev. 1, Contingency Planning Guide for Federal Information Systems, May 2010, §3.4.6 |

Verification details, exact passages and limits: `/home/hermes/work/csci61/d01/run-1/sources/content-source-register.md`.

## Requirements coverage

| Requirement | Where met |
|---|---|
| D01-01 | Four AI units above, each in its CIA section with asset, property, effect and controls; consolidated in `cia-ai-map`. |
| D01-02 | All 47 baseline identities mapped item by item in the preservation JSON; every pNN appears in a slide's `baseline_ids`. |
| D01-03 | Unique cover title; assertion titles with kickers; 22 native figures and tables each introduced on the preceding slide; recap with three takeaways, exact `Next: security governance principles` and `Revisited later: AI security (06)`; End 'Thank you'. Companion drafted after construction from these notes. |
| CA-01, CA-04 | Every claim cited in notes by source ID and section; no provenance wording in teaching text. |
| CA-02 | Examples labelled hypothetical or illustrative; no measured results claimed. |
| DD-01-DD-03, VE-01 | One message per slide; titles read as an argument; figure introductions; native editable diagrams with label/line-style encodings. |
| DD-04, DD-05 | 50px titles, 32px body, 24px kickers/captions, 28px table; meaning by labels, position and line style. |
| DD-07 | `closing-recap` and `end`. |
| DD-09 | No questions, tasks or prompts in slides or notes; R12 rewrite of p47. |
| CP-02, VE-02, VE-03 | No old images reused; no photos or artwork. |

## Pre-construction content review (2026-12-20)

Applied wording and sequence repairs: hedged leakage conditions and AI defined visibly; qualified FIPS 199 public-content example; authenticity defined and non-repudiation deferred to its section; cryptographic hash with trusted reference digest; salted hashing as recommended practice; publisher identity via trusted certificate; poisoning stated as possible, data origin in plain words; availability causes split into intentional and other causes with visible definitions of DoS, DDoS, malware and ransomware; rate limits, quotas, continuity and recovery defined; replication illustration hedged; PKI spelled out and blockchain defined before its limits; detectable changes to signed transactions; due diligence anchored to NIST SP 800-12 Rev. 1; negligence liability depends on applicable law, anchored to the Philippine Civil Code; leadership accountable for oversight; all bullets declarative.

## Source reconciliation (companion stage, 2026-12-20)

- `int-error-checks-table` speaker notes: check-digit claim now 'helps detect typing errors' with GS1-CHECK; source_ids add GS1-CHECK. Visible text unchanged.
- `avail-enforcement` speaker notes: cross-training supported by SP800-34R1 §3.4.6 (alternate trained teams); source_ids add SP800-34R1. Visible text unchanged.
- SP800-63B4 edition date recorded as July 2025 (NIST CSRC publication record).

## Candidate-1 repairs (2026-12-20)

Figure previews added before conf-policy-access, int-definition, int-authenticity-reliability, int-separation-of-duties, int-check-values, int-signature-concept, int-code-signing and avail-definition; covert-channel label, tokenization legend, check-match meaning, salt expectation, password-flow arrows, poisoning legend, signature transition, repudiation effects, PKI-scoped evidence chain and identity-binding wording repaired. See run-1/content-repair-2.md.

## Run-2 repairs (2026-12-21)

Continuation from run-1 candidate-2. The eight figure previews and the other candidate-1 repairs are retained. Changes:
- `int-breach-types`: example lead-in 'A small change can matter'.
- `int-password-storage`, `int-password-flow`: purpose stated visibly as password verification and protection against disclosure, not detecting changes to records; `int-password-storage` title now 'Salted password hashing protects stored passwords against disclosure.'; `int-hash-function` and `int-password-flow` transitions mark the change of purpose and the return to change detection; `int-key-points` companion list matches.
- `int-signature-flow` notes: non-repudiation glossed at first use and deferred to its section.
- `int-ai-poisoning-flow`: training-data controls connect only to Training data; model and output controls connect only to Model; restricted write access cited to SP800-53R5 AC-3.
- `avail-loss-effects`: 'An outage can also' replaces an unsupported frequency comparison.
- `avail-resilience-methods`: fault tolerance is continued operation despite component failure; failover can contribute to it.
- `nr-limits` notes: 'usually without a central authority'.
- `care-negligence-relationship`: visual intent and companion describe the single upward diligence-to-care arrow.
- `nr-breaches-effects`: figure preview and transition scoped to 'a certificate-based example of the evidence chain'.
- `closing-recap` notes and companion: general identity-to-protected-evidence takeaway; the certificate chain is scoped as one example.

See `/home/hermes/work/csci61/d01/run-2/content-repair-0.md`.

## Final P2 pass (2026-12-21)

int-ai-poisoning-intro title hedged ('can corrupt'); int-authenticity-reliability bridge 'Integrity protects against unauthorized changes'; int-signature-flow 'A changed document is expected to fail verification'; cia-ai-map transition introduces attribution evidence; nr-limits blockchain definition no longer universal about signing. See `/home/hermes/work/csci61/d01/run-2/final-p2-content.md`.

## Open source items

- Life safety first: course principle; FIPS 199 supports only the severity ranking.
- Replication propagating deletions or corruption: reasoning from SP 800-53 CP-9(6) mirroring, hedged as 'may'.
- OWASP 2025 list: edition label verified, exact release date not established.
- SP 800-53 Rev. 5 cited from the OSCAL catalog release 5.2.0.
- Philippine Civil Code Arts. 1173 and 2176: Lawphil statutory reproduction; official hosts (Supreme Court e-library, Official Gazette) could not be verified.
