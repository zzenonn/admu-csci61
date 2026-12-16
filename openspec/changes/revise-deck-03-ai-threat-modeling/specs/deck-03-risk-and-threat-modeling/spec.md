# AI threat modeling additions

## Purpose

Extend existing actor, methodology and attack-surface examples to AI without changing the course risk-analysis sequence.

A05; sources BASE-03, ATLAS, OWASP-INJECTION, NIST-AML, FBI-SOCIAL.

Baseline preservation uses content-pack/baseline-inventory.csv at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. Shared standards apply; pending legacy remediation cannot be treated as a pass. This specification plans a future revision and authorizes no source edits now.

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

### Requirement: Preserved baseline and limited scope [D03-04]

The revision SHALL preserve every concept, example, qualification, visual and practical in BASE-03, including all 47 ordered source slides, and synchronize additions with its companion. Unrelated corrections SHALL remain pending their numbered decisions.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-03 and the approved outline
- **THEN** every original slide ID has a preserved destination, all approved additions are identified, no original topic or practical disappears, and any semantic replacement has a dated author disposition; unresolved existing issues remain recorded rather than silently fixed
