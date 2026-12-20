# Deck 06 addendum — AI Security

Planning run: `ai-security-planning`. 01–03 are the first production batch (R16, superseding the 03-only pilot); 06 follows. R01/R05, dated 2026-12-16 with authority course author, make this a lecture deck. Class-time pacing remains Q15b. Production is outside this planning pass.

R08, dated 2026-12-20 with authority course author, relocates all four former A06 applications from 04 into D06-B04/B06. 04 provides general design principles and contains no AI teaching.

Change: `openspec/changes/add-deck-06-ai-security/`. Capability: `deck-06-ai-security`. Future deck: `slides/06_ai_security.bento.html`. Future companion: `notes/06_ai_security.md`. Practical applicability: none; software stack `[]`; host and lab path not applicable because this deck is lecture-only.

## Purpose and sequence

The lecture traces an LLM request through application boundaries, shows where untrusted content can affect behavior, and explains the controls through sourced conceptual examples. Under R12 (2026-12-20, course author), slides, speaker notes and companion present this material and ask nothing of students (DD-09).

| Beat | Explanation and observable takeaway | Source / requirements |
|---|---|---|
| D06-B01 | Explain a user request, application instructions, optional retrieval, model inference/output and application-mediated tool request. Distinguish the model from the application and training from inference at introductory depth. | OWASP-INJECTION, OWASP-2025; D06-01 |
| D06-B02 | Locate the ten OWASP 2025 categories in the application. Give each a short meaning and example; use the list as an organizing reference, not proof of completeness. | OWASP-2025; D06-04 |
| D06-B03 | Compare direct injection in user input with indirect injection in a retrieved document. Show the task, attacker-controlled text, crossed trust boundary and consequence. Prompt injection is not the same mechanism as XSS. | OWASP-INJECTION; D06-05 |
| D06-B04 | Explain why retrieval relevance does not establish trust or access rights. Place prompts/retrieved context in an untrusted zone and apply least privilege to agent tools and data. Separate the model, application authorization and tool effects; refer backward to 04. | OWASP-2025, OWASP-INJECTION, OWASP-AGENCY; D06-06; former D04-01/D04-02 |
| D06-B05 | Distinguish poisoning training/fine-tuning or retrieval data from tampering with a supplied model/dependency. Identify the artifact and affected integrity boundary. | NIST-AML, OWASP-SUPPLY; D06-07 |
| D06-B06 | Apply 04's general principles to the B04 boundaries: least privilege, zero trust for model output, context separation and human approval before risky actions. Map access checks, constrained tools/arguments, safe output handling, resource limits and verified artifacts to their risks. Model text grants no authority; show granted/absent/denied approval and remaining limits. | OWASP-INJECTION, OWASP-OUTPUT, OWASP-AGENCY, OWASP-SUPPLY; D06-08; former D04-01/D04-02 |
| D06-B08 | Recap three takeaways, bridge to 07 Classical and Symmetric Cryptography (integrity foundations; signatures and provenance follow in 08, R17) and point to later evidence/provenance in 11. Follow with a separate sign-off End. | D06-09, DD-07 |

B01 precedes the risk map. B03/B04 precede control selection. B01–B06 and B08 retain their stable beat identities. These are beats, not a fixed slide count. Added explanation can split a beat without removing its meaning. Preserve 03 threat modeling, 04 least privilege and 05 validation/output handling as explicit prerequisites.

## Pinned OWASP teaching list

The official page checked on 2026-12-16 labels this list 2025. Q11 selects the production edition; it must be consistent in 05 and 06. No “latest” claim is made.

| Identifier | Official category name | Course treatment |
|---|---|---|
| LLM01:2025 | Prompt Injection | Direct/indirect lecture examples |
| LLM02:2025 | Sensitive Information Disclosure | Brief confidentiality example and access boundary |
| LLM03:2025 | Supply Chain | Model/dependency origin and integrity |
| LLM04:2025 | Data and Model Poisoning | Integrity attack and affected lifecycle stage |
| LLM05:2025 | Improper Output Handling | Downstream encoding/validation; revisit 05 |
| LLM06:2025 | Excessive Agency | Tool permissions and action approval |
| LLM07:2025 | System Prompt Leakage | Brief survey; prompts are not a place to rely on secret enforcement |
| LLM08:2025 | Vector and Embedding Weaknesses | Retrieval data trust and authorization |
| LLM09:2025 | Misinformation | Brief survey; check claims against evidence |
| LLM10:2025 | Unbounded Consumption | Requests, resources and budget limits |

Do not expand brief survey categories into extra course sections. Proposed missing topics belong in the question register.

## Required editable visuals

1. An application diagram: user → application → optional retrieval → model → application output/tool mediation. Distinguish trusted policy/configuration, untrusted input/context, data access and tools. Use text labels and boundary shapes; no colour-only meaning.
2. A paired direct/indirect injection trace using the same benign task. Label attacker control, instruction/data confusion, attempted action and application consequence.
3. A before/after control diagram or table tying each selected hardening control to a boundary and its expected effect in a labelled lecture example. Include the human approval point for the illustrative risky action, independent validation of model output, least-privilege tool/data permissions and the untrusted context zone. Show that missing or denied approval blocks execution and a model-generated approval claim is insufficient.

State what each visual shows before showing it. Use native DISCS primitives and the profile's measured contrast choices. No generated or documentary imagery is required.

## Lecture evidence

Use a consistent illustrative application and legitimate task to explain direct/indirect entry paths, retrieval, tool permissions and layered controls. The control map shows expected application behavior with approval granted, absent or denied. Label invented text and effects as illustrative; no runtime, model selection or measured attack/retest result is required or claimed.

Use authoritative source passages to support each mechanism and limit. The academic judge evaluates the explanation and the evidence labels alongside the slides and companion. Additional practical scope requires a later author decision.

## Sources, notes and closing

Sources are depth references: OWASP-2025, OWASP-INJECTION, OWASP-SUPPLY, OWASP-OUTPUT, OWASP-AGENCY, NIST-AML and ATLAS in the source inventory. The former D04 OWASP occurrences move into B04/B06 and are recorded there without duplicating active source rows. Paraphrase claims with dated citations. No source artwork or prior-course text is licensed by inclusion in that inventory.

The companion follows the eventual slide IDs. Explain the diagrams, each risk category, the direct/indirect comparison, control limits and the distinction between expected effects and observations. Planning does not supply observed outputs.

Recap: three takeaways on application boundaries, attacker-controlled context and layered controls. “Next: Classical and Symmetric Cryptography (07)” introduces integrity foundations (hashes and MACs); signatures and model-artifact provenance follow in 08 (R17). “Revisited later: Digital Forensics (11)” points to provenance and corroborated agent evidence. End contains only a short sign-off.

Future ownership: one deck run owns the new deck, companion and D06 rows. The supervisor owns shared renames and indexes. Read `questions.md` before freeze; do not resolve blank answers by assumption.

## Repair and completion contract

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the approved Q14 totals of 48 invocations and 90 minutes. This leaves at most 41 invocations and 75 minutes for the main loop. Freeze these values with the run. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.
