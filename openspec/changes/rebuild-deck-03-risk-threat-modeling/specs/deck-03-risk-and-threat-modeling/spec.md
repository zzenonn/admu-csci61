# Risk and Threat Modeling

## Purpose

Rebuild the full risk-analysis and threat-modeling sequence, integrating approved AI examples within its methods, surfaces and actor/vector flow.

A05; sources BASE-03, ATLAS, OWASP-INJECTION, NIST-AML, FBI-SOCIAL.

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
