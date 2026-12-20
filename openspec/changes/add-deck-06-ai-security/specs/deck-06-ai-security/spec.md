# AI Security

## Purpose

Explain LLM application trust boundaries and the controls that address them to undergraduate students through sourced lecture examples and editable diagrams.

Authority: A01/R01, 2026-12-16, and R08, 2026-12-20, course author. Sources: OWASP-2025, OWASP-INJECTION, OWASP-SUPPLY, OWASP-OUTPUT, OWASP-AGENCY, NIST-AML and ATLAS. R08 relocates former D04-01/D04-02 outcomes into D06-06/D06-08. R12, 2026-12-20, course author: slides, speaker notes and companion ask nothing of students (DD-09). The detailed lecture sequence is in content-pack/decks/06-ai-security.md.

## ADDED Requirements

### Requirement: Application anatomy before risks [D06-01]

The deck SHALL explain user input, application instructions, optional retrieval, model inference/output and application-mediated tool requests before analyzing their risks. It SHALL distinguish the model from the application and training from inference at introductory depth.

#### Scenario: Trace an ordinary request

- **WHEN** D06-B01 and its companion entries are reviewed
- **THEN** they show each component, explain which data enters inference, identify the application that authorizes tool effects, and distinguish training-data changes from runtime context.

### Requirement: Editable boundary and comparison visuals [D06-02]

The deck SHALL include an editable application trust-boundary diagram, paired direct/indirect injection traces and a before/after control map. Relationships SHALL use labels and shapes or line styles as well as any colour.

#### Scenario: Inspect the three required visuals

- **WHEN** the reviewer compares each diagram source with the rendered sequence
- **THEN** all required components and trust boundaries are legible, attack origin and consequence are distinguished, controls map to boundaries and clearly labelled illustrative cases, and a preceding explanation states what each visual shows.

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

The deck SHALL place prompts and retrieved context in an untrusted zone and apply least privilege to agent tools and data. It SHALL distinguish the model, application authorization and tool effects, referring backward to 04's general principles. Relevance, model confidence and a tool request SHALL not be presented as authorization.

#### Scenario: Evaluate a retrieved instruction and tool request

- **WHEN** a relevant retrieved document asks for an action beyond the user task
- **THEN** the example separates retrieval from access authorization and tool execution; a control outside the model limits data and tools to permitted scope and requests approval before the illustrative risky action.
- **AND** B04's labelled boundary diagram and companion identify untrusted context, model output, application enforcement and protected effects; all four relocated AI applications are integrated with B06 and attributed to 04's general design principles.

### Requirement: Poisoning and model supply chain [D06-07]

The deck SHALL distinguish poisoning of training/fine-tuning or retrieval data from tampering with supplied model artifacts or dependencies. It SHALL explain verification of origin and integrity without claiming that signatures prove safe behavior.

#### Scenario: Explain a poisoned or substituted artifact

- **WHEN** D06-B05 presents a changed dataset/document and a replaced model file
- **THEN** the explanation names the affected lifecycle stage, asset and integrity boundary, and the appropriate data or artifact check with its limitations; claim sources distinguish taxonomy from a measured exploit.

### Requirement: Defences tied to application boundaries [D06-08]

The deck SHALL connect context separation, access checks, constrained tools/arguments, zero trust for model output, safe output handling, human approval, resource limits and verified artifacts to their risks. It SHALL apply 04's general principles through enforcement outside the model. Prompt instructions or model-authored approval claims SHALL not constitute authorization.

#### Scenario: Assess control effects and limits

- **WHEN** the before/after control map is reviewed
- **THEN** each chosen control names its boundary and expected effect, the lecture traces how application policy handles approval absent or denied before a protected action, and distinguishes expected control effects from observed results. Illustrative outputs remain labelled; no execution result is asserted.
- **AND** B06 shows validation/policy enforcement before model output affects tools or data, limits tools to the task's privileges, and requires human approval before the risky action; granted approval still passes the application's other access checks. The companion cites OWASP-AGENCY, OWASP-INJECTION and OWASP-OUTPUT and connects to B04's untrusted context zone.

### Requirement: Prerequisite and closing continuity [D06-09]

The deck and companion SHALL use 03 threat modeling, 04 least privilege and 05 injection/input/output handling as prerequisites. The core narrative SHALL close with a three-takeaway recap, a bridge to 07 Classical and Symmetric Cryptography, a later-use pointer to 11 and a separate sign-off End.

#### Scenario: Follow entry and exit

- **WHEN** the introduction and last two core slides are inspected
- **THEN** the three prerequisite connections are explained before use; the recap consolidates boundaries, untrusted context and layered controls; cryptographic integrity/provenance is the next step, and End adds no new lesson.
