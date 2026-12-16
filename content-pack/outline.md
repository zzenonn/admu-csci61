# CSCI 61 — teaching outline

Audience: undergraduate computer security students. Basic Python, HTTP, operating systems and networking are recommended; formal prerequisites were not supplied.

The course moves from security goals and governance to risk analysis, design and implementation. AI Security applies those foundations to an LLM application. Cryptography, networks, operations and forensics then develop the remaining security practices. AI additions stay within decisions A01–A11, recorded on 2026-12-16 in `deck-series.yaml`.

Baseline: `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`. Baseline slide numbers below refer to the current files, before insertions. Stable source IDs and hashes are in `baseline-inventory.csv`. Every existing concept, example, caveat, diagram and practical remains required. Ranges describe preservation scope, not a fixed future slide count.

## Ordered inventory

| New ID | Title | Learning purpose | Required inputs | Handoff |
|---|---|---|---|---|
| 01 | Foundational Information Security Concepts | Classify losses of confidentiality, integrity and availability | Introductory security vocabulary | 02: governance assigns responsibility for these goals |
| 02 | Security Governance Principles | Distinguish governance frameworks, legal duties and internal documents | 01 | 03: turn organizational priorities into risk questions |
| 03 | Risk and Threat Modeling | Identify actors, assets, attack surfaces and risk responses | 01–02 | 04: select controls at trust boundaries |
| 04 | Secure System Design | Apply privilege, trust zones and control models | 03 | 05: implement boundaries in software |
| 05 | Secure Software Implementation | Validate inputs, handle outputs and review dependencies | 04; basic HTTP/Python | 06: extend injection reasoning to LLM applications |
| 06 | AI Security | Trace an LLM application's risks and harden a small example | Threat modeling in 03, least privilege in 04, injection/input/output handling in 05 | 07: integrity and provenance need cryptographic foundations |
| 07 | Cryptography | Explain encryption, authentication, signatures and key management | 01 and 04 | 08: apply the primitives in code |
| 08 | Cryptography Hands-On | Execute and explain crypto examples and their limits | 07; basic Python | 09: connect cryptographic controls with network protocols |
| 09 | Network Security | Analyze layered communication and network controls | 04 and 07/08 | 10: operate and respond within these systems |
| 10 | Security Operations | Triage, respond, recover and maintain resilient systems | 03, 09; AI context from 06 for the short assisted-triage example | 11: preserve and examine evidence |
| 11 | Digital Forensics | Acquire, examine, corroborate and report digital evidence | 07 integrity, 10 incident handling | Apply the evidence workflow in Lab 08, subject to Q1 numbering |

## 01 — Foundational Information Security Concepts

Purpose: distinguish CIA losses using both familiar and AI examples.

Preserve: slides 1–4 framing; 5–13 confidentiality and review; 14–26 integrity, hashing and signatures; 27–34 availability; 35–41 non-repudiation; 42–47 due care, diligence, negligence and summary.

Add: training-data leakage beside confidentiality; data poisoning beside integrity; model denial of service and runaway resource cost beside availability. Explain the affected asset and security property. A leakage example needs evidence and stated assumptions, not a claim that every model memorizes all training data.

Visual: a small CIA-to-example mapping integrated with the existing triad. No new framework section.

Sources: BASE-01; NIST-AML; OWASP-2025. Baseline material is preserved source; external documents supply cited explanations.

Practical: no new lab. Lab 02 later reinforces hashes/passwords; preserve that assignment. Next 02 assigns governance responsibility; revisit the AI examples in 06. Decision A03. Scope: short additions, timing under Q15.

## 02 — Security Governance Principles

Purpose: explain why a framework, management-system standard, law and internal policy serve different governance roles.

Preserve: slides 1–8 strategy/governance; 9–18 roles and RACI; 19–26 security frameworks including ISO/IEC 27000, PCI and OWASP; 27–35 documentation and summaries.

Add beside slides 22–25: NIST AI RMF, ISO/IEC 42001 and the EU AI Act. Identify each by verified edition and purpose; avoid claiming that all three impose the same obligations. Add an AI acceptable-use policy beside slides 29–31, with purpose, scope, permitted data/use and escalation responsibilities.

Visual: a comparison of document type, purpose and organizational use. ISO and EU details require Q11 evidence before teaching.

Sources: BASE-02; NIST-RMF; ISO-AIMS; EU-ACT. No new lab. Next 03 applies governance priorities to threats; revisit policy constraints in 06. Decision A04. Existing cover wording is Q4.

## 03 — Risk and Threat Modeling

Purpose: identify where AI changes an existing threat model without replacing the risk process.

Preserve: slides 1–12 risk/assets/threat modeling; 13–16 threat agents; 17–22 aggregation, impact and attack surface; 23–41 assessment and registers; 42–47 response, controls and residual risk.

Add MITRE ATLAS beside methodology slide 12. Describe it as a knowledge base of adversary tactics and techniques for AI systems, used alongside the existing methodologies. Map prompts, retrieved documents, tool interfaces and model files onto the attack surface at slides 19–22.

Integrate AI-written phishing, voice/video deepfakes and impersonation into the existing threat-agent content at slides 13–16 and the social-engineering attack vector on RASQ slide 20. Keep actor motivation distinct from technique. Preserve accidental, structural and environmental agents; no standalone social engineering section.

Visual: a labelled four-surface LLM application sketch and short actor/vector examples in the existing sequence.

Sources: BASE-03; ATLAS; OWASP-INJECTION; NIST-AML; FBI-SOCIAL. No new lab. Next 04 places controls on these boundaries; revisit the application map in 06. Decision A05.

## 04 — Secure System Design

Purpose: apply existing design principles to an agent whose output can request actions.

Preserve: slides 1–13 design principles; 14–21 integration, defence in depth and availability; 22–35 controls and trust zones; 36–51 access and security models; 52–57 evaluation criteria.

Add least privilege for agent tools at slide 5; zero trust for model output beside slides 7–9; human approval for risky actions beside those control discussions; untrusted prompts and retrieved context as a trust zone beside slide 26. Model text cannot grant authorization.

Visual: an editable boundary diagram separating context, model, application authorization and tools. Show the human approval point before a risky action.

Sources: BASE-04; OWASP-INJECTION; OWASP-OUTPUT; OWASP-2025. No new lab. Next 05 implements controls; revisit this diagram in 06. Decision A06.

## 05 — Secure Software Implementation

Purpose: connect familiar injection and output problems to LLM application code.

Preserve: slides 1–14 CERT practices, sample code, input validation, output sanitation, errors and XSS; 15–28 authentication, stateful/stateless behavior and JWT; 29–33 vulnerability lists, tools, review and summary.

Add prompt injection beside slides 6–9, with a clear distinction between model instruction confusion and executable XSS. Add unchecked model output as a downstream validation/encoding problem at slide 7. Introduce the dated OWASP LLM Top 10 beside slide 30 and hand off its detailed coverage to 06. Add AI coding tools suggesting nonexistent packages beside slides 31–32; verify package existence and origin before installation.

Visual: input → model → output consumer with the validation/encoding boundary labelled. Reuse the XSS example's teaching purpose.

Sources: BASE-05; OWASP-INJECTION; OWASP-OUTPUT; OWASP-2025; PACKAGE-STUDY. Practical: hand off to LAB-AI, the first lab tied to 05/06; keep JWT Labs 03/04 and clarify their schedule under Q1. Next 06 extends the threat model; revisit output handling in the hardening exercise. Decision A07.

## 06 — AI Security

Purpose: explain an LLM application's trust boundaries, classify representative risks and justify tested controls.

Sequence: D06-B01 application anatomy; B02 OWASP risk map; B03 direct/indirect prompt injection; B04 retrieval and tool boundaries; B05 data/model poisoning and supply chain; B06 layered defences; B07 attack-then-harden lab; B08 recap and cryptography bridge. Detailed outcomes and visuals are in `decks/06-ai-security.md`.

Sources: OWASP-2025; OWASP-INJECTION; OWASP-SUPPLY; OWASP-OUTPUT; NIST-AML; ATLAS. Explain all ten OWASP 2025 categories at survey depth, with deeper examples only for the approved scope. No additional AI topic or assessment is inferred.

Practical: LAB-AI uses synthetic records, a small LLM application, an untrusted retrieval document and harmless simulated actions. Learners observe a baseline, attempt direct/indirect injection, harden application boundaries, rerun attacks and benign controls, and explain remaining limits. Model, number, runtime and cost await Q1/Q2; nothing has been executed.

Next 07 introduces the signature foundations for provenance. Revisit tool boundaries in 10's assisted decisions and provenance/evidence in 11. Decisions A01/A02. Proposed first production pilot; timing under Q15.

## 07 — Cryptography (old 06)

Purpose: explain cryptographic primitives, their guarantees and their limits.

Preserve: old slides 1–8 terminology/XOR/IV; 9–14 symmetric algorithms; 15–23 asymmetric/hybrid systems; 24–32 integrity, MAC/HMAC and signatures; 33–48 implementations, PKI and key management; 49–66 cryptanalysis and attacks.

Add only a brief model-file signing/provenance application beside old slides 30–31. A valid signature supports integrity and origin relative to a trusted key; it does not prove safe model behavior. Keep the existing digital-signature explanation and diagram's teaching purpose; any factual correction needs Q16.

Visual: reuse signature relationships with “model artifact” as a short example. No model deployment demonstration or new signing lab.

Sources: BASE-06; OWASP-SUPPLY. Existing crypto labs remain: Lab 02 hashes/passwords, Lab 04 JWT ECDSA and Lab 05 RC4. Next 08 exercises signatures; revisit model provenance in 11. Decision A08. Placeholder and overlap issues are Q6/Q9.

## 08 — Cryptography Hands-On (old 07)

Purpose: connect executable examples to the guarantees taught in 07.

Preserve: old slides 1–14 setup/classical ciphers/XOR/one-time pad; 15–32 block ciphers and modes; 33–44 hashing/HMAC/passwords; 45–52 public keys/signatures/hybrid encryption; 53–56 key exchange; 57–64 PKI/key management; 65–66 seatwork/closing.

Add a brief model-artifact interpretation beside signature slides 49–50 (`sign-v`, `sign`). A changed byte must fail verification in the existing signature example; the model analogy is conceptual unless separately executed. Keep the original code, outputs, seatwork and notebook content. No new model download, training or model-specific code exercise.

Sources: BASE-07; NOTEBOOK-07; OWASP-SUPPLY. Practical: preserve the notebook and existing crypto labs. Next 09 applies controls to communication; revisit the signature caveat in 11. Decision A08; overlap decision Q9.

## 09 — Network Security (old 08)

Purpose: explain communication layers, protocol controls and network attack surfaces.

Preserve all 65 slides: 1–34 OSI/TCP-IP, encryption, attacks and botnets; 35–46 networking evolution and multilayer protocols; 47–53 access and remote connectivity; 54–65 breach example and summary.

No AI content. Changes in this plan are numbering, paths, indexes and references only. Do not insert an AI recap pointer into this deck.

Sources: BASE-08. Practical: Lab 01 Python SSH provides remote-access preparation; Lab 07 penetration testing supports network assessment. These are conceptual links, not a newly imposed chronological syllabus. Next 10 operates these systems; revisit network artifacts in 11. Decision A09. Shared standards and missing notes need a separately selected disposition under Q8/Q17.

## 10 — Security Operations (old 09)

Purpose: explain how people operate, triage and respond while retaining responsibility for decisions.

Preserve: old slides 1–7 logs/detection/monitoring/intelligence; 8–19 incident handling and SOC; 20–29 backup, availability and RAID; 30–35 change/configuration management and summary.

Add AI-assisted triage beside old slide 14 and assisted incident handling beside 16–18. Use a short illustrative alert summary or draft response recommendation that a person checks against the actual evidence before action. No effectiveness metrics or autonomous response claims.

No new prompt logging, tool-call logging, AI telemetry, model monitoring or new logging infrastructure. Existing general Log Management slide 3 remains unchanged in subject.

Sources: BASE-09; OWASP-2025 for limits of model information; NIST-RMF for accountable use. Practical: preserve Lab 06 RAID. No new AI operations lab. Next 11 preserves incident evidence; revisit judgment limits when evaluating evidence. Decision A10. Existing image-slide titles and NIST edition issue are Q7/Q16.

## 11 — Digital Forensics (old 10)

Purpose: preserve and corroborate evidence while distinguishing observations from conclusions.

Preserve: old slides 1–5 purpose; 6–10 evidence/custody; 11–12 process; 13–18 acquisition/integrity; 19–27 disks/carving; 28–31 artifacts/timelines; 32–34 limits; 35–36 reporting; 37–39 Lab 08/closing.

Add deepfake limits and C2PA provenance beside evidence/authenticity and limits (old 7–9, 34). A valid C2PA manifest supports provenance assertions, not the truth of an event; absent credentials do not prove a fake. Add agent logs as documentary evidence beside old slides 8 and 31: preserve original bytes, hash copies, record custody and time assumptions, and corroborate actions with independent records.

Visual: content → signed provenance → validation → bounded inference; a short illustrative agent-record timeline with source/time caveats. No required AI detector, new collection service or logging curriculum.

Sources: BASE-10; C2PA; FBI-SOCIAL; NIST-FORENSICS. Preserve Lab 08 Sleuth Kit/Autopsy, image and checksum; no AI lab extension. Final action: complete the evidence memo and custody record. Further resource: NIST SP 800-86 and the pinned C2PA specification. Decision A11.

## Lab continuity and pacing

| Stable identity | Existing assignment | Related new decks | Planned disposition |
|---|---|---|---|
| LAB-01 | Python SSH | 09 remote access; preparatory Python use | Preserve; number awaits Q1 only if a global scheme changes |
| LAB-02 | Hashes and Passwords | 01 integrity, 07/08 crypto | Preserve |
| LAB-03 | Introduction to JWT | 05, with crypto follow-through in 07/08 | Preserve; LAB-AI precedes it within the 05/06 block |
| LAB-04 | JWT with ECDSA | 05 and 07/08 signatures | Preserve |
| LAB-05 | FindIt for RC4 | 07/08 cryptography | Preserve |
| LAB-06 | RAID 1/5 on Linux | 10 resilience | Preserve |
| LAB-07 | Penetration Testing | 09 networks and 03 risk | Preserve |
| LAB-08 | Sleuth Kit and Autopsy | 11 forensics | Preserve |
| LAB-AI | Prompt injection: attack then harden | 05/06 | New; first lab tied to 05/06; number/model/cost pending |

There will be nine distinct lab identities. Existing numbers and paths are not changed by planning. `restructure-map.md` records both numbering choices and the exact rename consequences. No weekly schedule, contact-hour total or assessment weight is asserted. Preserve current crypto repetition until Q9 is answered.
