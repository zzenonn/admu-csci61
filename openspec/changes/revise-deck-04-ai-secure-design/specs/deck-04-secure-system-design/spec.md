# AI secure-design additions

## Purpose

Apply the existing privilege, output-trust and trust-zone principles to a constrained AI agent without replacing core design material.

A06; sources BASE-04, OWASP-INJECTION, OWASP-OUTPUT, OWASP-2025.

Baseline preservation uses content-pack/baseline-inventory.csv at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. Shared standards apply; pending legacy remediation cannot be treated as a pass. This specification plans a future revision and authorizes no source edits now.

## ADDED Requirements

### Requirement: Agent privilege and action approval [D04-01]

The deck SHALL apply least privilege to agent tools and require human approval before risky actions. An explanation SHALL distinguish model-proposed actions from application authorization and execution.

#### Scenario: Compare permitted and risky actions

- **WHEN** the learner reviews the least-privilege and approval example
- **THEN** the agent has only the tools/data needed for its task; a risky action cannot proceed with approval absent or denied; a model-generated approval claim does not satisfy the control.

### Requirement: Output and context trust zones [D04-02]

The deck SHALL treat model output as untrusted under zero trust and place user/retrieved context in an untrusted zone. The diagram SHALL show validation or policy enforcement before crossing into trusted effects.

#### Scenario: Follow a trust boundary

- **WHEN** the learner reviews the output/context example beside existing zero-trust and zone material
- **THEN** the model, untrusted context, application enforcement and tool/data effects are distinct; labels explain why neither a fluent output nor a retrieved document grants authority.

### Requirement: Preserved baseline and limited scope [D04-03]

The revision SHALL preserve every concept, example, qualification, visual and practical in BASE-04, including all 57 ordered source slides, and synchronize additions with its companion. Unrelated corrections SHALL remain pending their numbered decisions.

#### Scenario: Compare the revised deck with its source

- **WHEN** the revised deck is compared with BASE-04 and the approved outline
- **THEN** every original slide ID has a preserved destination, all approved additions are identified, no original topic or practical disappears, and any semantic replacement has a dated author disposition; unresolved existing issues remain recorded rather than silently fixed
