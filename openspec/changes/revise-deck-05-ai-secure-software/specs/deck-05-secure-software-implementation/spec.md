# AI secure-software additions

## Purpose

Extend existing input, output and dependency review examples to LLM applications while preserving secure-software and JWT teaching.

A07/A02; sources BASE-05, OWASP-INJECTION, OWASP-OUTPUT, OWASP-2025, PACKAGE-STUDY.

Baseline preservation uses content-pack/baseline-inventory.csv at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. Shared standards apply; pending legacy remediation cannot be treated as a pass. This specification plans a future revision and authorizes no source edits now.

## ADDED Requirements

### Requirement: Prompt injection beside validation and XSS [D05-01]

The deck SHALL introduce prompt injection beside input validation and XSS, distinguishing instruction/data confusion in model context from script execution in a browser. It SHALL retain the original examples and their controls.

#### Scenario: Compare injection mechanisms

- **WHEN** the learner reaches old slides 6–9 and the nearby AI addition
- **THEN** both mechanisms and their boundaries are explained, and ordinary sanitization is not presented as a complete prompt-injection defence.

### Requirement: Unchecked output as a downstream risk [D05-02]

The output-sanitation sequence SHALL treat model output as untrusted input to downstream renderers or actions and explain context-appropriate validation/encoding.

#### Scenario: Inspect an output consumer

- **WHEN** an illustrative LLM response is passed to a browser or application action
- **THEN** the example shows the consumer boundary and the needed check or encoding before interpretation; a safe-looking prompt does not make raw output trusted.

### Requirement: OWASP map and package verification [D05-03]

The deck SHALL introduce the dated OWASP LLM Top 10 beside vulnerability lists and explain that AI coding tools can suggest nonexistent packages beside code review. Package suggestions SHALL require existence and origin checks before installation.

#### Scenario: Review a suggested dependency

- **WHEN** the learner reviews vulnerability references and a suggested package name
- **THEN** the OWASP edition matches 06; the learner checks a real registry and authoritative project origin rather than installing a name merely because a coding tool proposed it; illustrative examples make no universal prevalence claim.

### Requirement: Preserved baseline and limited scope [D05-04]

The revision SHALL preserve every concept, example, qualification, visual and practical in BASE-05, including all 33 ordered source slides, and synchronize additions with its companion. Unrelated corrections SHALL remain pending their numbered decisions. LAB-AI SHALL be the first lab tied to 05/06; existing JWT labs remain required and their numbers await Q1.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-05 and the approved outline
- **THEN** every original slide ID has a preserved destination, all approved additions are identified, no original topic or practical disappears, and any semantic replacement has a dated author disposition; LAB-AI is scheduled first in the 05/06 block, existing JWT labs remain, and any changed lab numbers match the dated Q1 answer.
