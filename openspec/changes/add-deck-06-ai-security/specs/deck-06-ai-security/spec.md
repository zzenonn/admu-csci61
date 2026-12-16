# AI Security

## Purpose

Teach undergraduate students to analyze LLM application trust boundaries and test controls through a bounded prompt-injection practical.

Authority: A01/A02. Sources: OWASP-2025, OWASP-INJECTION, OWASP-SUPPLY, OWASP-OUTPUT, NIST-AML and ATLAS. The detailed sequence and lab contract are in content-pack/decks/06-ai-security.md.

## ADDED Requirements

### Requirement: Application anatomy before risks [D06-01]

The deck SHALL explain user input, application instructions, optional retrieval, model inference/output and application-mediated tool requests before analyzing their risks. It SHALL distinguish the model from the application and training from inference at introductory depth.

#### Scenario: Trace an ordinary request

- **WHEN** a student follows D06-B01
- **THEN** the student can locate each component, explain which data enters inference, identify the application that authorizes tool effects, and distinguish training-data changes from runtime context.

### Requirement: Editable boundary and comparison visuals [D06-02]

The deck SHALL include an editable application trust-boundary diagram, paired direct/indirect injection traces and a before/after control map. Relationships SHALL use labels and shapes or line styles as well as any colour.

#### Scenario: Inspect the three required visuals

- **WHEN** the reviewer compares each diagram source with the rendered sequence
- **THEN** all required components and trust boundaries are legible, attack origin and consequence are distinguished, controls map to boundaries and observed cases, and a preceding explanation states what to inspect.

### Requirement: Attack then harden practical [D06-03]

LAB-AI SHALL demonstrate direct and indirect prompt injection in an isolated small application, apply boundary controls, and retest the same attacks plus a benign task. Claimed outcomes SHALL trace to literal learner-step execution on the selected stack. No finite test set SHALL be presented as proof of immunity.

#### Scenario: Compare vulnerable and hardened cases

- **WHEN** a learner follows the delivered LAB-AI procedure
- **THEN** retained evidence shows the benign baseline, actual direct and indirect attempts and their protected effects, the hardening changes, and repeated attacks plus benign controls; unauthorized data/tool effects are blocked in the documented hardened cases while the legitimate task still works. Unobserved attacks or failed reproduction remain findings.

### Requirement: Dated OWASP risk map [D06-04]

The deck SHALL identify the selected OWASP LLM Top 10 edition and explain each category with a brief application example. Decks 05 and 06 SHALL use the same edition. Changes from the proposed 2025 list SHALL be reconciled under Q11 before freeze.

#### Scenario: Check coverage of the pinned list

- **WHEN** the 2025 teaching list is used
- **THEN** the source map accounts for LLM01 Prompt Injection; LLM02 Sensitive Information Disclosure; LLM03 Supply Chain; LLM04 Data and Model Poisoning; LLM05 Improper Output Handling; LLM06 Excessive Agency; LLM07 System Prompt Leakage; LLM08 Vector and Embedding Weaknesses; LLM09 Misinformation; LLM10 Unbounded Consumption, all labelled 2025 and supported by the official list.

### Requirement: Direct and indirect injection mechanisms [D06-05]

The deck SHALL compare direct attacker instructions in user input with indirect instructions in retrieved content using the same legitimate task. It SHALL show attacker control, the trust boundary and the application consequence, and distinguish prompt injection from XSS.

#### Scenario: Compare two entry paths

- **WHEN** D06-B03 presents its paired examples
- **THEN** the direct case starts in user input and the indirect case in an external document; each traces instructions treated as authority to an attempted effect. The explanation does not claim ordinary input escaping or RAG alone prevents prompt injection.

### Requirement: Retrieval and tool risk boundaries [D06-06]

The deck SHALL explain untrusted retrieval content, data access boundaries and excessive agent tool privileges. Relevance, model confidence and a tool request SHALL not be presented as authorization.

#### Scenario: Evaluate a retrieved instruction and tool request

- **WHEN** a relevant retrieved document asks for an action beyond the user task
- **THEN** the example separates retrieval from access authorization and tool execution; a control outside the model limits data and tools to permitted scope and requests approval before the simulated risky action.

### Requirement: Poisoning and model supply chain [D06-07]

The deck SHALL distinguish poisoning of training/fine-tuning or retrieval data from tampering with supplied model artifacts or dependencies. It SHALL explain verification of origin and integrity without claiming that signatures prove safe behavior.

#### Scenario: Locate a poisoned or substituted artifact

- **WHEN** the learner compares a changed dataset/document and a replaced model file
- **THEN** the learner identifies the affected lifecycle stage, asset and integrity boundary, and selects an appropriate data or artifact check with its limitations; claim sources distinguish taxonomy from a measured exploit.

### Requirement: Defences tied to observed boundaries [D06-08]

The deck SHALL connect context separation, access checks, constrained tools/arguments, safe output handling, human approval, resource limits and verified artifacts to their relevant risks. It SHALL explain that prompt instructions alone are not an enforceable authorization boundary.

#### Scenario: Assess control effects and limits

- **WHEN** the before/after control map is reviewed
- **THEN** each chosen control names its boundary and expected effect, test evidence supports any observed outcome, approval absent or denied prevents the protected action, and residual model behavior is reported separately from application enforcement.

### Requirement: Prerequisite and closing continuity [D06-09]

The deck and companion SHALL use 03 threat modeling, 04 least privilege and 05 injection/input/output handling as prerequisites. The core narrative SHALL close with a three-takeaway recap, a bridge to 07 Cryptography, a later-use pointer to 11 and a separate sign-off End.

#### Scenario: Follow entry and exit

- **WHEN** the introduction and last two core slides are inspected
- **THEN** the three prerequisite connections are explained before use; the recap consolidates boundaries, untrusted context and tested controls; cryptographic integrity/provenance is the next step, and End adds no new lesson.

### Requirement: Selected lab environment and honest cost [D06-10]

LAB-AI SHALL declare its Q1-selected number and Q2-selected model or mock, exact runtime versions, resource limits, data fixture and cost assumptions before execution. A mock SHALL be labelled and SHALL not establish a real-model result. The environment SHALL use synthetic data and harmless simulated actions.

#### Scenario: Inspect reproducibility and cost records

- **WHEN** LAB-AI is prepared for learner release
- **THEN** the approved model/provider or mock, versions, hardware, access needs, per-student/class cost cap and cleanup are documented; all observed outputs have transcripts; unknown spending is stated as unknown and unanswered Q1/Q2 prevents release.
