# Risk and Threat Modeling

## Purpose

Rebuild the full risk-analysis and threat-modeling sequence, integrating approved AI examples, a documented payment risk decision and third-party and supply-chain risk, all explained as lecture material.

A05/R06/R11/R13; sources BASE-03, ATLAS, OWASP-INJECTION, NIST-AML, FBI-SOCIAL, EMV-RP, VISA-BBC-2021, NIST-CSCRM, NIST-SSC and NIST-RISK. R06 and R11 are dated 2026-12-20, authority course author. R11 retires D03-08 without reusing its ID; the case adds no student activity. R12 (same date and authority) applies DD-09 to the whole deck. R13 (same date and authority) adds D03-09 and answers Q20.

Baseline preservation uses content-pack/baseline-inventory.csv at a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e. Shared standards apply to the whole rebuilt deck; R03 includes legacy corrections and a complete slide-order companion. This specification plans a future rebuild from scratch and authorizes no teaching-file edits now. Source slide numbers identify coverage anchors, not fixed final positions.

## ADDED Requirements

### Requirement: ATLAS beside existing methodologies [D03-01]

The deck SHALL introduce MITRE ATLAS beside methodology slide 12 as an AI adversary tactics/techniques knowledge base. It SHALL retain existing methodologies and identify a verified ATLAS snapshot for cited techniques.

#### Scenario: Use ATLAS with a threat model

- **WHEN** the methodology sequence is reviewed
- **THEN** ATLAS has a stated supporting role and authoritative citation; it is not described as replacing the risk assessment process or confused with an OWASP risk list.

### Requirement: Four LLM application attack surfaces [D03-02]

The attack-surface sequence SHALL identify prompts, retrieved documents, tools and model files, connecting each to attacker access and an affected asset or trust boundary.

#### Scenario: Trace an LLM application surface

- **WHEN** the attack-surface content beside old slides 19–22 is reviewed
- **THEN** all four surfaces are present and labelled, with at least one concrete attacker-controlled input or artifact and a reason the boundary matters.

### Requirement: Social engineering inside existing content [D03-03]

AI-written phishing, voice deepfakes, video deepfakes and impersonation SHALL appear within existing threat-agent slides 13–16 and the social-engineering vector on slide 20. The deck SHALL preserve actor categories and SHALL not create a standalone social engineering section.

#### Scenario: Inspect placement and actor distinctions

- **WHEN** the actor and RASQ sequences are compared with the baseline
- **THEN** all four approved examples are accounted for; actor motivation remains distinct from technique; accidental, structural and environmental categories remain, and no new social engineering divider or separate section appears.

### Requirement: Baseline concepts accounted for in the rebuild [D03-04]

The rebuild SHALL use BASE-03, including all 47 source slide identities, as source material under CP-01. Every concept, example, qualification, visual meaning and practical outcome SHALL be kept or have an explicit author-visible disposition. Removals and semantic replacements SHALL have recorded author approval. Approved additions SHALL be integrated into the relevant teaching sequence.

#### Scenario: Compare the rebuilt deck with its source

- **WHEN** the rebuilt deck and companion are compared with BASE-03 and the outline
- **THEN** every source item maps to stable candidate slide/state and companion destinations or a dated author-approved disposition; the coverage map records keeps, moves, corrections, additions and replacements, and missing required meaning blocks acceptance.
- **AND** factual corrections retain source evidence and explain the changed claim; splitting or combining source slides preserves every required concept and its prerequisites.

### Requirement: Rebuilt deck and complete companion meet shared standards [D03-05]

The deck SHALL be rebuilt from scratch to the shared design, accuracy, visual, runtime and review standards. Its lecture companion SHALL explain every slide in presentation order. The rebuild SHALL resolve the unique cover title, complete risk process and existing actor/vector structure within the approved scope.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles/kickers, editable visuals, numeric contrast, readable type and recap–End closing satisfy the shared standards, and inherited/new claims agree with sourced speaker and lecture notes.
- **AND** all required candidate scopes have fresh evidence; each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks. Run-close evaluation follows DR-03/DR-04 after the candidate loop.

### Requirement: Documented Apple Pay and Visa case [D03-06]

The deck SHALL place the Apple Pay Express Transit/Visa case after risk responses and inherent/residual/acceptable risk. Technical and disclosure facts SHALL cite EMV-RP sections. Public statements SHALL identify their speaker and 2021 secondary source. Its attack mechanics SHALL be taught by D03-10 (R19). The transit magic-bytes value SHALL NOT appear.

#### Scenario: Check the case facts and limits

- **WHEN** the case and companion are checked against EMV-RP
- **THEN** they explain locked-phone transit convenience, a large ordinary payment using a Visa transit card, the researchers' own cards and the paper's High severity rating (Sections I, IV-B); Mastercard on iPhone and Visa on Samsung Pay are distinguished as unaffected by this same ordinary-payment issue (IV-B/C, IX).
- **AND** mitigation feasibility is supported by those comparisons and the paper's formal findings about fixes on either side (I, IV-G); no wider immunity or deployed fix is inferred.

#### Scenario: Attribute positions and historical status

- **WHEN** the disclosure and public statements are reviewed
- **THEN** Section IV-E's report that Apple considered it serious but assigned the fix to Visa, Visa's Apple-side position and conditional fraud-check argument, and the researchers' repeated unflagged tests are distinguished and cited.
- **AND** the companies' positions use the source's wording with attribution as reported speech; Visa's “impractical to execute at scale in the real world” statement is labelled secondary BBC reporting, 30 September 2021; BBC's zero-liability quotation is attributed to Apple describing Visa's policy.
- **AND** the absence of a deployed fix is explicitly limited to the paper's writing (I), disabling Express Transit for Visa cards is identified as the paper's advice (IV-E), and post-paper status remains unverified without primary evidence.

### Requirement: Apple Pay and Visa attack mechanics [D03-10]

The deck SHALL explain the attack mechanics after the case context (D03-06/S01) and before the reported positions and the risk decision. Its content source SHALL be `content-pack/decks/03-visa-mechanics.md` and its authority EMV-RP. It SHALL cover the five units of that file in order: EMV contactless basics; unlocking and relaying; in-flight modifications; why Visa's checks missed the attack while Mastercard's did not; and the verified fixes, closing with the lesson that a MAC protects only the fields it covers, and only if the verifier checks them. It SHALL use two native editable diagrams: the relay chain (victim phone, reader emulator, relay server, card emulator, shop reader) and a field-and-check diagram showing which fields the cryptogram covers and which values each scheme checks. The field diagram SHALL mark Visa cryptogram coverage of the TTQ as unresolved (EMV-RP II-B text versus Fig. 2). The deck SHALL NOT state a bit position for the CTQ “CDCVM performed” flag, which the paper gives inconsistently (II-A versus IV-B). The transit magic-bytes value, which the paper withholds, SHALL NOT appear, and Tamarin rule and lemma code SHALL NOT be reproduced. The part SHALL add no student activity (DD-09). Authority: R19, 2026-12-20, course author.

#### Scenario: Trace the mechanics to the paper

- **WHEN** the mechanics slides, speaker notes and companion entries are checked against EMV-RP
- **THEN** every technical sentence matches its cited section (II-A, II-B, IV, IV-A, IV-B, IV-D, IV-E, IV-F or IV-G), the five units appear in order, and the Visa/Mastercard difference is attributed to which fields are authenticated and which values the issuer back end checks.
- **AND** the magic-bytes value, any CTQ bit position and Tamarin code are absent, and TTQ coverage by the Visa cryptogram is marked unresolved.

#### Scenario: Read the two mechanics diagrams

- **WHEN** the relay-chain and field-and-check diagrams are reviewed in the rendered deck
- **THEN** each is a native editable Bento diagram that reads in one pass, names every device, message and field in text, and carries meaning with labels, line styles and position rather than colour alone.
- **AND** each diagram is introduced by its own slide's title or the slide before it, and no old-deck image is used.

### Requirement: Risk decision and stakeholder costs [D03-07]

The case SHALL explain likelihood × impact, accept/mitigate/transfer/avoid, compensating controls and inherent/residual/acceptable risk as lecture material. It SHALL distinguish source-supported positions from the lecture's analysis and compare organizational financial loss with cardholder costs. It SHALL explain financial transfer without claiming that it removes the vulnerability. It SHALL add no student activity, risk-register exercise, discussion prompt or seatwork (DD-09).

#### Scenario: Assess the risk argument

- **WHEN** the risk-decision part and its companion entries are reviewed
- **THEN** they connect Visa's low assessed likelihood argument to acceptance, present fraud detection, dispute handling and remote lock as controls whose effectiveness the case evidence does not establish, and distinguish asserted or proposed controls from verified effectiveness.
- **AND** zero-liability and chargebacks are explained as financial transfer with unverified conditions/allocation explicitly bounded; cardholder time, stress and disputed charges remain part of the analysis, with no invented payout or universal coverage claim.
- **AND** the explanation addresses likelihood changing as attacks become cheaper or better known, divided ownership leaving a risk unresolved, and the technically feasible mitigation shown by the comparisons; no unsupported motives or real-world incidence figures are asserted.
- **AND** the slides, speaker notes and companion contain no student activity, risk-register exercise, discussion prompt or seatwork for the case.

### Requirement: Third-party and supply-chain risk [D03-09]

The deck SHALL present vendors, suppliers, service providers and software dependencies as threat sources and attack surface within the threat-agent and attack-surface sequence. It SHALL explain their risk treatment after the Apple Pay/Visa case, before the recap. Illustrations SHALL be general and unnamed, cited to NIST-CSCRM, NIST-SSC and NIST-RISK. The part SHALL add no student activity, exercise or discussion prompt (DD-09). Authority: R13, 2026-12-20, course author.

#### Scenario: Trace third-party threats and surfaces

- **WHEN** the threat-agent and attack-surface sequence and its companion entries are reviewed
- **THEN** vendors, suppliers, service providers and software dependencies appear both as threat sources and as attack surface, including access granted to third parties and risk from fourth parties, the suppliers' own sub-tier suppliers (SCRM-01–SCRM-04).
- **AND** software supply-chain attacks are explained in general terms: compromised updates, dependencies and build pipelines (SSC-01–SSC-04). Forward links point to package verification in 05 and the AI model and data supply chain in 06. No incident is named, no prevalence or cost figure is given and no attack procedure is described.

#### Scenario: Treat vendor risk across the relationship

- **WHEN** the treatment part after the case and its companion entries are reviewed
- **THEN** vendor assessment before onboarding, contracts and SLAs, the right to audit, ongoing monitoring and offboarding are explained as one lifecycle (SCRM-05–SCRM-08); no contract clause, SLA value or audit frequency is presented as standard.
- **AND** transfer through contracts or insurance is explained as moving cost, not accountability. The acquirer stays accountable for outsourced services (SCRM-09), and transfer reduces neither likelihood nor harm (RISK-01). The explanation connects to the transfer limits taught in the case (D03-07) and is labelled as the lecture's interpretation.
- **AND** the slides, speaker notes and companion for this part contain no student activity, exercise or discussion prompt.
