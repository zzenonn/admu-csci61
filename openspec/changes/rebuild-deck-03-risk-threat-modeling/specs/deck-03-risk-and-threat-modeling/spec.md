# Risk and Threat Modeling

## Purpose

Rebuild the full risk-analysis and threat-modeling sequence, integrating approved AI examples and a documented payment risk decision that students assess from two stakeholder perspectives.

A05/R06; sources BASE-03, ATLAS, OWASP-INJECTION, NIST-AML, FBI-SOCIAL, EMV-RP and VISA-BBC-2021. R06 is dated 2026-12-20, authority course author.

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

- **WHEN** the learner reviews the attack-surface content beside old slides 19–22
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

The deck SHALL place the Apple Pay Express Transit/Visa case after risk responses and inherent/residual/acceptable risk. Technical and disclosure facts SHALL cite EMV-RP sections. Public statements SHALL identify their speaker and 2021 secondary source. Technical depth SHALL remain at abstract/introduction level, without protocol fields, message contents or attack steps.

#### Scenario: Check the case facts and limits

- **WHEN** the case and companion are checked against EMV-RP
- **THEN** they explain locked-phone transit convenience, a large ordinary payment using a Visa transit card, the researchers' own cards and the paper's High severity rating (Sections I, IV-B); Mastercard on iPhone and Visa on Samsung Pay are distinguished as unaffected by this same ordinary-payment issue (IV-B/C, IX).
- **AND** mitigation feasibility is supported by those comparisons and the paper's formal findings about fixes on either side (I, IV-G); no wider immunity or deployed fix is inferred.

#### Scenario: Attribute positions and historical status

- **WHEN** the disclosure and public statements are reviewed
- **THEN** Section IV-E's report that Apple considered it serious but assigned the fix to Visa, Visa's Apple-side position and conditional fraud-check argument, and the researchers' repeated unflagged tests are distinguished and cited.
- **AND** the companies' positions use the source's wording with attribution as reported speech; Visa's “impractical to execute at scale in the real world” statement is labelled secondary BBC reporting, 30 September 2021; BBC's zero-liability quotation is attributed to Apple describing Visa's policy.
- **AND** the absence of a deployed fix is explicitly limited to the paper's writing (I), disabling Express Transit for Visa cards is identified as the paper's advice (IV-E), and post-paper status remains unverified without primary evidence.

### Requirement: Risk decision and stakeholder costs [D03-07]

The case SHALL apply likelihood × impact, accept/mitigate/transfer/avoid, compensating controls and inherent/residual/acceptable risk. It SHALL distinguish source-supported positions from classroom analysis and compare organizational financial loss with cardholder costs. It SHALL explain financial transfer without claiming that it removes the vulnerability.

#### Scenario: Assess the risk argument

- **WHEN** students examine the reported decision not to deploy a fix at paper time
- **THEN** they can connect Visa's low assessed likelihood argument to acceptance, identify fraud detection, dispute handling and remote lock as controls to assess, and distinguish asserted or proposed controls from verified effectiveness.
- **AND** zero-liability and chargebacks are discussed as financial transfer with unverified conditions/allocation explicitly bounded; cardholder time, stress and disputed charges remain part of the analysis, with no invented payout or universal coverage claim.
- **AND** the discussion considers likelihood changing as attacks become cheaper or better known, divided ownership leaving a risk unresolved, and the technically feasible mitigation shown by the comparisons; no unsupported motives or real-world incidence figures are asserted.

### Requirement: Two-perspective risk-register discussion [D03-08]

The case SHALL close with a short activity in which students complete one risk-register row from Visa's view and one from a cardholder's view, then choose and justify a risk response. The activity and companion guidance SHALL accept different defensible responses grounded in the case evidence and stated assumptions.

#### Scenario: Compare two risk-register rows

- **WHEN** students complete the case discussion
- **THEN** each row identifies the asset/loss and owner, likelihood/impact assumptions, controls and evidence, residual risk, acceptable threshold, chosen response and rationale, and a review trigger.
- **AND** the comparison explains whose costs and control responsibilities are counted, separates severity from likelihood, and avoids presenting an illustrative row as either company's actual internal register.
