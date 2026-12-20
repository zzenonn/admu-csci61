# CSCI 61 — teaching outline

Audience: undergraduate computer security students. Basic Python, HTTP, operating systems and networking are recommended; formal prerequisites were not supplied.

The course moves from security goals and governance to risk analysis, design and implementation. AI Security applies those foundations to an LLM application. Cryptography, networks, operations and forensics then develop the remaining security practices. A01 and A03–A11 with R01–R05 (2026-12-16) are refined by R06–R16 (2026-12-20) in `deck-series.yaml`. The 2026-12-20 passes cover 01–06 and shared planning; of 07–11, the 08 seatwork and image-exercise removals (R11, b4159d3/16f73e2) and the series-wide presentation-only rule (R12, DD-09) are reflected, and the other changes await their separate redesign. Under R12, slides, speaker notes and companions present material and ask nothing of students; the learning purposes below describe what each deck explains, not tasks.

Baseline: `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. Baseline slide numbers below refer to the current files, before insertions. Stable source IDs and hashes are in `baseline-inventory.csv`. Every baseline concept, example, caveat, visual meaning and practical is kept or has an explicit author-visible disposition under CP-01; removals and replacements require recorded author approval. The existing files are source material for the eight rebuilds. Ranges identify source coverage and permit a new slide structure. All 43 hashes were confirmed; see `baseline-verification.md`.

## Production modes and order

Rebuild 01, 02, 03, 04, 05, 07, 09 and 10 from scratch to the shared standards, integrating approved additions into the teaching flow. Resolve covers, placeholder titles, inherited claims, visual clarity and recap–End closings in each rebuild. Each rebuild produces its companion in slide order. Preserve source IDs in the coverage map while assigning stable new slide/state IDs.

Keep and revise 08 and 11, completing their companions and executing the required practical material before acceptance. Build new 06 as a lecture deck with a companion. R16 releases 01–03 for production together, superseding the 03-first pilot (R05); runs execute one deck at a time, and 06 follows. Schedule the rest after the author reviews 01–03. Each run still needs its own go; production itself remains outside this planning authorization. Class-time pacing is Q15b.

## Ordered inventory

| New ID | Title | Learning purpose | Required inputs | Handoff |
|---|---|---|---|---|
| 01 | Foundational Information Security Concepts | Classify losses of confidentiality, integrity and availability | Introductory security vocabulary | 02: governance assigns responsibility for these goals |
| 02 | Security Governance Principles | Distinguish governance frameworks, legal duties and internal documents | 01 | 03: turn organizational priorities into risk questions |
| 03 | Risk and Threat Modeling | Identify actors, assets, attack surfaces and risk responses | 01–02 | 04: select controls at trust boundaries |
| 04 | Secure System Design | Apply design principles, access models and operational IAM | 03 | 05: implement boundaries and examine JWT |
| 05 | Secure Software Implementation | Validate inputs, handle outputs and review dependencies | 04; basic HTTP/Python | 06: extend injection reasoning to LLM applications |
| 06 | AI Security | Trace an LLM application's risks and justify boundary controls | Threat modeling in 03, least privilege in 04, injection/input/output handling in 05 | 07: integrity and provenance need cryptographic foundations |
| 07 | Cryptography | Explain encryption, authentication, signatures and key management | 01 and 04 | 08: apply the primitives in code |
| 08 | Cryptography Hands-On | Execute and explain crypto examples and their limits | 07; basic Python | 09: connect cryptographic controls with network protocols |
| 09 | Network Security | Analyze layered communication and network controls | 04 and 07/08 | 10: operate and respond within these systems |
| 10 | Security Operations | Triage, respond, recover and maintain resilient systems | 03, 09; AI context from 06 for the short assisted-triage example | 11: preserve and examine evidence |
| 11 | Digital Forensics | Acquire, examine, corroborate and report digital evidence | 07 integrity, 10 incident handling | Lab 08 applies the evidence workflow (named, not assigned on the slides) |

## 01 — Foundational Information Security Concepts

Purpose: distinguish CIA losses using both familiar and AI examples.

Preserve: slides 1–4 framing; 5–13 confidentiality and review; 14–26 integrity, hashing and signatures; 27–34 availability; 35–41 non-repudiation; 42–47 due care, diligence, negligence and summary.

Add: training-data leakage beside confidentiality; data poisoning beside integrity; model denial of service and runaway resource cost beside availability. Explain the affected asset and security property. A leakage example needs evidence and stated assumptions, not a claim that every model memorizes all training data.

Visual: a small CIA-to-example mapping integrated with the existing triad. No new framework section.

Sources: BASE-01; NIST-AML; OWASP-2025. Baseline material is preserved source; external documents supply cited explanations.

Practical: no new lab. Lab 02 later reinforces hashes/passwords; preserve that assignment. Next 02 assigns governance responsibility; revisit the AI examples in 06. Decision A03. Integrate the examples into the rebuilt CIA sequence; timing remains Q15b.

## 02 — Security Governance Principles

Purpose: explain why a framework, management-system standard, law and internal policy serve different governance roles.

Preserve: slides 1–8 strategy/governance; 9–18 roles and RACI; 19–26 security frameworks including ISO/IEC 27000, PCI and OWASP; 27–35 documentation and summaries.

Add beside slides 22–25: NIST AI RMF, ISO/IEC 42001 and the EU AI Act. Identify each by verified edition and purpose; avoid claiming that all three impose the same obligations. Add an AI acceptable-use policy beside slides 29–31, with purpose, scope, permitted data/use and escalation responsibilities.

Visual: a comparison of document type, purpose and organizational use. ISO and EU details require Q11 evidence before teaching.

Sources: BASE-02; NIST-RMF; ISO-AIMS; EU-ACT. No new lab. Next 03 applies governance priorities to threats; revisit policy constraints in 06. Decision A04/R03. The rebuild resolves the cover wording under answered Q4.

## 03 — Risk and Threat Modeling

Purpose: apply the risk process to threat models, explain a documented risk decision from different stakeholders' views, and extend both to third-party and supply-chain risk.

Preserve: slides 1–12 risk/assets/threat modeling; 13–16 threat agents; 17–22 aggregation, impact and attack surface; 23–41 assessment and registers; 42–47 response, controls and residual risk.

Add MITRE ATLAS beside methodology slide 12. Describe it as a knowledge base of adversary tactics and techniques for AI systems, used alongside the existing methodologies. Map prompts, retrieved documents, tool interfaces and model files onto the attack surface at slides 19–22.

Integrate AI-written phishing, voice/video deepfakes and impersonation into the existing threat-agent content at slides 13–16 and the social-engineering attack vector on RASQ slide 20. Keep actor motivation distinct from technique. Preserve accidental, structural and environmental agents; no standalone social engineering section.

After risk responses and inherent/residual/acceptable risk, add the Apple Pay Express Transit/Visa case as the applied example. The paper reports large ordinary contactless payments from a locked iPhone with a Visa transit card, tests using the researchers' own cards, a High severity rating, and different outcomes for Mastercard on iPhone and Visa on Samsung Pay. Teach consequences and mitigation feasibility at abstract/introduction depth. Section IV-E records Apple and Visa's positions and repeated unflagged tests; Sections I and IV-G support the availability of fixes on either side. Date “neither had deployed a fix” to the paper's writing. The paper's advice is to disable Express Transit for Visa cards; post-paper status remains unverified.

Use exact, attributed excerpts from Section IV-E as the paper's report of company positions. Label BBC's 30 September 2021 coverage as secondary reporting: Visa described such fraud as impractical at scale; Apple described Visa's zero-liability protection. These statements support the lecture's analysis of low assessed likelihood and acceptable residual risk, not a verified internal risk register or undisclosed motive. Separate the asserted fraud checks from the researchers' contrary observations. Explain fraud detection, disputes and remote lock as compensating-control candidates, distinguishing an asserted control from a demonstrated effect. Treat zero-liability and chargebacks as financial risk transfer; allocation, conditions and effectiveness require evidence rather than assumed universal reimbursement.

Map likelihood × impact, accept/mitigate/transfer/avoid, compensating controls, and inherent/residual/acceptable risk. Explain how cheaper or better-known attacks can change likelihood, how financial payouts differ from cardholders' time, stress and disputed charges, and how divided responsibility can leave a risk without a clear owner. Mastercard's comparison shows mitigation was technically feasible. The case is lecture material only (R11/R12): no student activity, risk-register exercise or discussion prompt, and no question addressed to students (DD-09).

Add third-party, vendor and supply-chain risk (R13, answers Q20; D03-09) in two short halves. Threat side, after the attack-surface sequence at slides 19–22: vendors, suppliers, service providers and software dependencies as threat sources and attack surface; access granted to third parties; fourth parties; software supply-chain attacks in general terms (compromised updates, dependencies and build pipelines), with forward links to package verification in 05 and the AI model and data supply chain in 06. Treatment side, after the case and before the recap: assessment before onboarding, contracts and SLAs, right to audit, ongoing monitoring and offboarding. Transfer through contracts or insurance moves cost, not accountability, extending the transfer limits the case has just shown. Illustrations are general and unnamed; the author shares specific incidents in class. Material only: no student activity, exercise or discussion prompt. Planning slide budget: about 61 slides (58–64), of which the vendor part is four (`decks/03-risk-threat-modeling.md`).

Visual: a labelled four-surface LLM application sketch, short actor/vector examples, an editable stakeholder/control comparison, a native supply-chain surface flow and a vendor lifecycle flow. Detailed case sequence and evidence limits are in `decks/03-risk-threat-modeling.md`.

Sources: BASE-03; ATLAS; OWASP-INJECTION; NIST-AML; FBI-SOCIAL; EMV-RP (primary, Sections I, IV-B–E, IV-G and IX); VISA-BBC-2021 (public statements only, secondary); NIST-CSCRM (SP 800-161r1-upd1); NIST-SSC (SP 800-204D); NIST-RISK (SP 800-39). No new lab. Next 04 places controls on these boundaries; revisit the application map and model supply chain in 06. Decisions A05/R03/R05/R06/R11/R13. Released for production with 01 and 02 (R16); its full companion and preservation map are part of author review.

## 04 — Secure System Design

Purpose: apply general design principles and access-control models, then explain how identities and permissions are maintained.

Preserve: slides 1–13 design principles; 14–21 integration, defence in depth and availability; 22–35 controls and trust zones; 36–51 Secure Access; 52–57 evaluation criteria. Secure Access retains the reference monitor, Bell-LaPadula, Biba, Brewer-Nash, HRU, Graham-Denning, access matrix, MAC/DAC/NDAC/RBAC/rule/attribute models and MFA. Correct p49's “Classification Levels — Objects” title to match MFA; consolidate duplicated p50/p39 meaning with both source identities preserved in the coverage map.

Add a short operational IAM part after the access-control models and MFA, before evaluation criteria: joiner/mover/leaver provisioning and deprovisioning; periodic access reviews and recertification; SSO and PAM from BASE-08/p49–p50; conceptual federation with SAML, OAuth 2.0 and OpenID Connect. Explain who authenticates, who authorises access and what each assertion or token conveys. OAuth delegates limited access; OpenID Connect adds authentication and an ID Token; SAML supports authentication, attribute and authorization-decision statements. Receiving a token does not itself grant every application permission. Link forward to 05's JWT material.

Visual: an identity-lifecycle diagram and a compact identity-provider/client/service comparison with the access decision labelled. Use a general organisational example.

Sources: BASE-04; BASE-08/p49–p50 (SSO/PAM only); NIST-IAM; SAML-CORE; OAUTH2; OIDC-CORE. No new lab. Next 05 implements controls and explains JWT. Decisions R08–R10 supersede A06's placement: 04 has no AI content; 06 applies its design principles. The 04 design records the later SSO/PAM removal from 09; the 09 change remains untouched in this pass.

## 05 — Secure Software Implementation

Purpose: connect familiar injection and output problems to LLM application code.

Preserve: slides 1–14 CERT practices, sample code, input validation, output sanitation, errors and XSS; 15–28 authentication, stateful/stateless behavior and JWT; 29–33 vulnerability lists, tools, review and summary.

Add prompt injection beside slides 6–9, with a clear distinction between model instruction confusion and executable XSS. Add unchecked model output as a downstream validation/encoding problem at slide 7. Introduce the dated OWASP LLM Top 10 beside slide 30 and hand off its detailed coverage to 06. Add AI coding tools suggesting nonexistent packages beside slides 31–32; verify package existence and origin before installation.

Visual: input → model → output consumer with the validation/encoding boundary labelled. Reuse the XSS example's teaching purpose.

Sources: BASE-05; OWASP-INJECTION; OWASP-OUTPUT; OWASP-2025; PACKAGE-STUDY. Practical: keep JWT Labs 03/04 and their current numbers. Next 06 extends the threat model through lecture examples; revisit output handling in its control map. Decision A07/R03.

## 06 — AI Security

Purpose: explain an LLM application’s trust boundaries, classify representative risks and justify controls with sourced lecture examples.

Sequence: D06-B01 application anatomy; B02 OWASP risk map; B03 direct/indirect prompt injection; B04 retrieval and tool boundaries; B05 data/model poisoning and supply chain; B06 layered defences; B08 recap and cryptography bridge. R08 integrates all four former 04 AI applications into B04/B06: least privilege for agent tools, zero trust for model output, human approval before risky actions and untrusted context as a trust zone. Refer backward to 04's general principles; model text cannot grant authorization. Detailed outcomes and visuals are in `decks/06-ai-security.md`.

Sources: OWASP-2025; OWASP-INJECTION; OWASP-SUPPLY; OWASP-OUTPUT; OWASP-AGENCY; NIST-AML; ATLAS. Explain all ten OWASP 2025 categories at survey depth, with deeper examples only for the approved scope. No additional AI topic or assessment is inferred.

Practical applicability: lecture-only, with no software stack or execution requirement. Direct and indirect injection remain sourced conceptual examples. Illustrative effects are labelled; no attack result is claimed as measured.

Next 07 introduces the signature foundations for provenance. Revisit tool boundaries in 10’s assisted decisions and provenance/evidence in 11. Decisions A01/R01/R05/R08. Produce after the 03 pilot; class-time pacing remains Q15b.

## 07 — Cryptography (old 06)

Purpose: explain cryptographic primitives, their guarantees and their limits. 07 stands on its own and does not refer back to the 03 Apple Pay/Visa case (R14).

Preserve: old slides 1–8 terminology/XOR/IV; 9–14 symmetric algorithms; 15–23 asymmetric/hybrid systems; 24–32 integrity, MAC/HMAC and signatures; 33–48 implementations, PKI and key management; 49–66 cryptanalysis and attacks.

Add only a brief model-file signing/provenance application beside old slides 30–31. A valid signature supports integrity and origin relative to a trusted key; it does not prove safe model behavior. Keep the existing digital-signature explanation and diagram's teaching purpose; source-backed factual corrections are included in the rebuild under answered Q16.

Visual: reuse signature relationships with “model artifact” as a short example. No model deployment demonstration or new signing lab.

Sources: BASE-06; OWASP-SUPPLY. Existing crypto labs remain: Lab 02 hashes/passwords, Lab 04 JWT ECDSA and Lab 05 RC4. Next 08 demonstrates signatures in code; revisit model provenance in 11. Decision A08/R03. The rebuild resolves the placeholder/title issue and keeps crypto concepts in 07 while directing code demonstrations to 08. Its design records keep/move decisions per topic for author review.

## 08 — Cryptography Hands-On (old 07)

Purpose: connect executable examples to the guarantees taught in 07.

Preserve: old slides 1–14 setup/classical ciphers/XOR/one-time pad; 15–32 block ciphers and modes; 33–44 hashing/HMAC/passwords; 45–52 public keys/signatures/hybrid encryption; 53–56 key exchange; 57–64 PKI/key management; 65 closing. Old slide 65 seatwork and its notebook cells were removed by the author in b4159d3 (R11): 66 → 65 slides. 16f73e2 also removed the notebook's ECB/CBC image exercise (cells 21–22) and the notes wording that pointed students to it; slides and notes present code and output without asking students to run it (R12).

Add a brief model-artifact interpretation beside signature slides 49–50 (`sign-v`, `sign`). A changed byte must fail verification in the existing signature example; the model analogy is conceptual unless separately executed. Preserve the meaning of the existing code examples, outputs and notebook; no seatwork or notebook exercise is restored. Execute the notebook and all demos end to end in a recorded environment before acceptance; compare observed outputs and expected invariants with the slides, repair mismatches, and retain the evidence. No new model download, training or model-specific code exercise.

Sources: BASE-07; NOTEBOOK-07; OWASP-SUPPLY. Practical: preserve the notebook and existing crypto labs. Next 09 applies controls to communication; revisit the signature caveat in 11. Decisions A08/R04/R11; the 07 keep/move map identifies the existing 08 demonstration destinations. Complete the companion in this revision.

## 09 — Network Security (old 08)

Purpose: explain communication layers, protocol controls and network attack surfaces.

Preserve all 65 slides: 1–34 OSI/TCP-IP, encryption, attacks and botnets; 35–46 networking evolution and multilayer protocols; 47–53 access and remote connectivity; 54–65 breach example and summary.

Rebuild the network deck from scratch using all 65 source slides under CP-01 and the shared standards. Preserve the network subject scope, explain inherited diagrams in editable form and produce its complete companion. No AI content or AI recap pointer is added.

Sources: BASE-08. Practical: Lab 01 Python SSH provides remote-access preparation; Lab 07 penetration testing supports network assessment. These are conceptual links, not a newly imposed chronological syllabus. Next 10 operates these systems; revisit network artifacts in 11. Decision A09/R03. Standards adoption and the companion are included in the rebuild under answered Q8/Q17.

## 10 — Security Operations (old 09)

Purpose: explain how people operate, triage and respond while retaining responsibility for decisions.

Preserve: old slides 1–7 logs/detection/monitoring/intelligence; 8–19 incident handling and SOC; 20–29 backup, availability and RAID; 30–35 change/configuration management and summary.

Add AI-assisted triage beside old slide 14 and assisted incident handling beside 16–18. Use a short illustrative alert summary or draft response recommendation that a person checks against the actual evidence before action. No effectiveness metrics or autonomous response claims.

No new prompt logging, tool-call logging, AI telemetry, model monitoring or new logging infrastructure. Existing general Log Management slide 3 remains unchanged in subject.

Sources: BASE-09; OWASP-2025 for limits of model information; NIST-RMF for accountable use. Practical: preserve Lab 06 RAID. No new AI operations lab. Next 11 preserves incident evidence; revisit judgment limits when evaluating evidence. Decision A10/R03. Resolve the image-slide titles and verify/date the inherited NIST incident-response model within the rebuild under answered Q7/Q16; preserve the RAID concepts and diagrams.

## 11 — Digital Forensics (old 10)

Purpose: preserve and corroborate evidence while distinguishing observations from conclusions.

Preserve: old slides 1–5 purpose; 6–10 evidence/custody; 11–12 process; 13–18 acquisition/integrity; 19–27 disks/carving; 28–31 artifacts/timelines; 32–34 limits; 35–36 reporting; 37–39 Lab 08/closing.

Add deepfake limits and C2PA provenance beside evidence/authenticity and limits (old 7–9, 34). A valid C2PA manifest supports provenance assertions, not the truth of an event; absent credentials do not prove a fake. Add agent logs as documentary evidence beside old slides 8 and 31: preserve original bytes, hash copies, record custody and time assumptions, and corroborate actions with independent records.

Visual: content → signed provenance → validation → bounded inference; a short illustrative agent-record timeline with source/time caveats. No required AI detector, new collection service or logging curriculum.

Sources: BASE-10; C2PA; FBI-SOCIAL; NIST-FORENSICS. Preserve Lab 08 The Sleuth Kit and Autopsy, its image/checksum bytes and reporting outcomes. Execute all 11 demos and the complete lab on a recorded evidence image before acceptance. Compare observed outputs with slides, lab and companion, and route semantic mismatches to the content writer and runtime/setup failures to the builder. Closing: the recap names Lab 08, whose own instructions include the evidence memo and custody record, without assigning it on the slide (DD-07/DD-09). Further resource: NIST SP 800-86 and the pinned C2PA specification. Decision A11/R04. Keep this deck and complete its companion within the revision.

## Lab continuity and pacing

| Stable identity | Existing assignment | Related new decks | Planned disposition |
|---|---|---|---|
| LAB-01 | Python SSH | 09 remote access; preparatory Python use | Preserve number and path |
| LAB-02 | Hashes and Passwords | 01 integrity, 07/08 crypto | Preserve |
| LAB-03 | Introduction to JWT | 05, with crypto follow-through in 07/08 | Preserve number and path |
| LAB-04 | JWT with ECDSA | 05 and 07/08 signatures | Preserve |
| LAB-05 | FindIt for RC4 | 07/08 cryptography | Preserve |
| LAB-06 | RAID 1/5 on Linux | 10 resilience | Preserve |
| LAB-07 | Penetration Testing | 09 networks and 03 risk | Preserve |
| LAB-08 | Sleuth Kit and Autopsy | 11 forensics | Preserve |

There are eight existing lab identities with unchanged numbers and paths. The 08 notebook/demos and 11 demos/Lab 08 require recorded execution before their respective deck acceptances. The evidence contract is `.agents/skills/spec-driven-decks/references/labs-and-notes.md`. No practical is executed during planning. No weekly schedule, contact-hour total or assessment weight is asserted; Q15b retains that decision.
