# Secure Software Implementation

## Purpose

Rebuild secure software implementation with preserved code, authentication and JWT teaching, integrating the approved input, output and dependency examples.

A07/R03; sources BASE-05, OWASP-INJECTION, OWASP-OUTPUT, OWASP-2025, PACKAGE-STUDY.

Baseline preservation uses content-pack/baseline-inventory.csv at a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e. Shared standards apply to the whole rebuilt deck; R03 includes legacy corrections and a complete slide-order companion. This specification plans a future rebuild from scratch and authorizes no teaching-file edits now. Source slide numbers identify coverage anchors, not fixed final positions.

## ADDED Requirements

### Requirement: Prompt injection beside validation and XSS [D05-01]

The deck SHALL introduce prompt injection beside input validation and XSS, distinguishing instruction/data confusion in model context from script execution in a browser. It SHALL retain the original examples and their controls.

#### Scenario: Compare injection mechanisms

- **WHEN** old slides 6–9 and the nearby AI addition are reviewed
- **THEN** both mechanisms and their boundaries are explained, and ordinary sanitization is not presented as a complete prompt-injection defence.

### Requirement: Unchecked output as a downstream risk [D05-02]

The output-sanitation sequence SHALL treat model output as untrusted input to downstream renderers or actions and explain context-appropriate validation/encoding.

#### Scenario: Inspect an output consumer

- **WHEN** an illustrative LLM response is passed to a browser or application action
- **THEN** the example shows the consumer boundary and the needed check or encoding before interpretation; a safe-looking prompt does not make raw output trusted.

### Requirement: OWASP map and package verification [D05-03]

The deck SHALL introduce the dated OWASP LLM Top 10 beside vulnerability lists and explain that AI coding tools can suggest nonexistent packages beside code review. Package suggestions SHALL require existence and origin checks before installation.

#### Scenario: Review a suggested dependency

- **WHEN** the vulnerability references and a suggested package name are reviewed
- **THEN** the OWASP edition matches 06; the example shows a check of a real registry and authoritative project origin rather than installing a name merely because a coding tool proposed it; illustrative examples make no universal prevalence claim.

### Requirement: Baseline concepts accounted for in the rebuild [D05-04]

The rebuild SHALL use BASE-05, including all 33 source slide identities, as source material under CP-01. Every concept, example, qualification, visual meaning and practical outcome SHALL be kept or have an explicit author-visible disposition. Removals and semantic replacements SHALL have recorded author approval. Approved additions SHALL be integrated into the relevant teaching sequence.

#### Scenario: Compare the rebuilt deck with its source

- **WHEN** the rebuilt deck and companion are compared with BASE-05 and the outline
- **THEN** every source item maps to stable candidate slide/state and companion destinations or a dated author-approved disposition; the coverage map records keeps, moves, corrections, additions and replacements, and missing required meaning blocks acceptance.
- **AND** factual corrections retain source evidence and explain the changed claim; splitting or combining source slides preserves every required concept and its prerequisites.
- **AND** authentication, code examples and JWT Labs 03/04 retain their meaning and current lab numbers.

### Requirement: Rebuilt deck and complete companion meet shared standards [D05-05]

The deck SHALL be rebuilt from scratch to the shared design, accuracy, visual, runtime and review standards. Its lecture companion SHALL explain every slide in presentation order. The rebuild SHALL resolve the Secure Software Implementation cover and retained code/JWT teaching within the approved scope.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** the rebuilt deck is evaluated for acceptance
- **THEN** its cover, assertion titles/kickers, editable visuals, numeric contrast, readable type and recap–End closing satisfy the shared standards, and inherited/new claims agree with sourced speaker and lecture notes.
- **AND** all required candidate scopes have fresh evidence; each clear fix stays in the bounded loop, including P2s with P0/P1s, paired slide/notes repairs and neighbouring-claim checks. Run-close evaluation follows DR-03/DR-04 after the candidate loop.
