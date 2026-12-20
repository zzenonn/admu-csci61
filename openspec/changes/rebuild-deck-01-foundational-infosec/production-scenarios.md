# Production explanation scenarios — DECK 01

Authority: the course author's 2026-12-20 production brief, R03, R12 and R16.
Run: `/home/hermes/work/csci61/d01/run-1/`.

These scenarios record the explanatory detail used to realize the existing
D01-01–D01-03 requirements and their shared accuracy, preservation and sequence
requirements. Their destinations are the canonical plan and preservation map in
`content-pack/decks/01-foundational-infosec*`. The frozen requirement IDs retain
ownership of these scenarios in the run's slide map.

## Requirement coverage: prerequisite explanations [D01-03, CA-03, DD-01]

### Scenario: Introduce terminology before its dependent example

- **WHEN** the framing, confidentiality and availability sequences introduce a
  security term
- **THEN** the plan explains asset, control, policy, covert channel, artificial
  intelligence, training data, inference, denial of service, distributed denial
  of service, malware, ransomware, rate limits, quotas, continuity and recovery
  at first use.
- **AND** the existing causes of availability loss remain visible after splitting
  intentional causes from mistakes, failures and natural events.

Destinations: `framing-key-terms`, `conf-breach-forms`,
`conf-covert-channels`, `conf-ai-leakage-intro`,
`avail-intentional-causes`, `avail-other-causes`,
`avail-ai-consumption-intro`, `avail-ai-consumption-flows`,
`avail-key-points`.

## Requirement coverage: reliable integrity explanations [D01-02, D01-03, CA-01]

### Scenario: Make an unauthorized modification concrete

- **WHEN** the integrity sequence explains changed information
- **THEN** the illustrative changes from “do” to “do not” and from $1,000 to
  $10,000 show why a small alteration can change meaning.
- **AND** NIST SP 800-12 Rev. 1 §9.1.2 supports the examples; they are presented
  as illustrations rather than observations of an incident.

Destination: `int-breach-types`; preservation anchor: BASE-01 p17.

### Scenario: Explain what integrity and signature evidence establishes

- **WHEN** the hash, password and signature diagrams are presented
- **THEN** a digest comparison uses a trusted reference, password verification
  uses a salt and cost factor, and signing and verification use the appropriate
  members of an established key pair.
- **AND** genuine source identity remains distinct from unchanged content;
  signatures do not establish that software is free of flaws or that a
  particular person controlled a signing key.

Destinations: `int-authenticity-reliability`, `int-hash-function`,
`int-password-storage`, `int-password-flow`, `int-signature-concept`,
`int-signature-flow`, `int-code-signing`, `nr-limits`.
Preservation anchors: BASE-01 p16 and p21–p24, p39–p41.

## Requirement coverage: availability dependencies [D01-02, D01-03, CA-03]

### Scenario: Distinguish continuity copies from recovery points

- **WHEN** the replication and backup illustration follows its introduction
- **THEN** live replication is identified as an illustration in which updates,
  including damaging changes, may propagate to a replica.
- **AND** separate backup recovery points support restoration; correct
  configuration and restoration tests remain necessary.
- **AND** the availability sequence retains people and trained alternate
  personnel alongside technical resources.

Destinations: `avail-resilience-methods`,
`avail-replication-vs-backups`, `avail-enforcement`.
Preservation anchors: BASE-01 p28, p32–p34.

## Requirement coverage: bounded AI examples [D01-01, CA-01, CA-02]

### Scenario: Explain the assumptions and effects of the four AI examples

- **WHEN** the AI examples are read within their respective CIA sections
- **THEN** training-data leakage depends on sensitive data being present,
  retained and exposed; poisoning can alter learned behaviour; resource
  exhaustion and runaway operating cost have separate paths to lost service.
- **AND** each path identifies the affected asset and property, without
  asserting that every model leaks or every altered training record changes
  its behaviour.

Destinations: the confidentiality and integrity AI introduction/flow pairs,
`avail-ai-consumption-intro`, `avail-ai-consumption-flows`, `cia-ai-map`.

## Requirement coverage: care and accountability [D01-02, D01-03, CA-01]

### Scenario: Separate prudent precautions from a finding of liability

- **WHEN** due care, diligence and negligence are related
- **THEN** the explanation distinguishes reasonable precautions, ongoing
  verification and the possibility of liability under applicable law.
- **AND** duties, harm and causation are discussed with source limitations;
  a security failure does not automatically establish negligence.
- **AND** leadership oversight remains explicit when operational tasks are
  delegated.

Destinations: `care-due-care`, `care-due-diligence`,
`care-negligence-relationship`, `care-leadership-accountability`.
Preservation anchors: BASE-01 p43–p46.
