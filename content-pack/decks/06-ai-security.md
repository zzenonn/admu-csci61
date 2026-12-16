# Deck 06 addendum — AI Security

Planning run: `ai-security-planning`. Proposed first production pilot; Q15 selects pacing and pilot order. Content scope is approved by A01/A02 on 2026-12-16. Production is not authorized by this planning task.

Change: `openspec/changes/add-deck-06-ai-security/`. Capability: `deck-06-ai-security`. Future deck: `slides/06_ai_security.bento.html`. Future companion: `notes/06_ai_security.md`. Lab identity: LAB-AI; filename awaits Q1.

## Purpose and sequence

Students will trace an LLM request through application boundaries, identify where untrusted content can affect behavior, and justify controls using observed lab evidence.

| Beat | Explanation and observable takeaway | Source / requirements |
|---|---|---|
| D06-B01 | Explain a user request, application instructions, optional retrieval, model inference/output and application-mediated tool request. Distinguish the model from the application and training from inference at introductory depth. | OWASP-INJECTION, OWASP-2025; D06-01 |
| D06-B02 | Locate the ten OWASP 2025 categories in the application. Give each a short meaning and example; use the list as an organizing reference, not proof of completeness. | OWASP-2025; D06-04 |
| D06-B03 | Compare direct injection in user input with indirect injection in a retrieved document. Show the task, attacker-controlled text, crossed trust boundary and consequence. Prompt injection is not the same mechanism as XSS. | OWASP-INJECTION; D06-05 |
| D06-B04 | Explain why retrieval relevance does not establish trust or access rights. Show how excessive tool privileges turn model-generated requests into actions. | OWASP-2025, OWASP-INJECTION; D06-06 |
| D06-B05 | Distinguish poisoning training/fine-tuning or retrieval data from tampering with a supplied model/dependency. Identify the artifact and affected integrity boundary. | NIST-AML, OWASP-SUPPLY; D06-07 |
| D06-B06 | Map controls to boundaries: context separation, data access checks, constrained tools, argument validation, safe output handling, approval before risky actions, resource limits and verified artifacts. State remaining uncertainty. | OWASP-INJECTION, OWASP-OUTPUT, OWASP-SUPPLY; D06-08 |
| D06-B07 | Attack the small application, harden it, rerun the same attacks plus benign requests, and explain which observed outcomes each control changes. | D06-03, D06-10; actual lab transcripts required later |
| D06-B08 | Recap three takeaways, bridge to 07 Cryptography and point to later evidence/provenance in 11. Follow with a separate sign-off End. | D06-09, DD-07 |

B01 precedes the risk map. B03/B04 precede control selection and the lab. These are beats, not a fixed slide count. Added explanation can split a beat without removing its meaning. Preserve 03 threat modeling, 04 least privilege and 05 validation/output handling as explicit prerequisites.

## Pinned OWASP teaching list

The official page checked on 2026-12-16 labels this list 2025. Q11 selects the production edition; it must be consistent in 05 and 06. No “latest” claim is made.

| Identifier | Official category name | Course treatment |
|---|---|---|
| LLM01:2025 | Prompt Injection | Direct/indirect examples and lab |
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
3. A before/after control diagram or table tying each selected hardening control to a boundary and a lab observation. Include the human approval point for the simulated risky action.

Introduce each visual's question before showing it. Use native DISCS primitives and the profile's measured contrast choices. No generated or documentary imagery is required.

## Prompt-injection lab contract

The application is a small teaching assistant over synthetic course or help-desk records. It can retrieve an instructor-provided document and request a harmless simulated action. It holds a synthetic restricted value or record to make unauthorized disclosure measurable. All test data and actions stay inside the lab. No real secrets, external recipients, accounts or destructive tools are needed.

Proposed implementation: a minimal Python application wrapper consistent with the course's Python practicals. This is a design preference, not a selected framework, provider or model. Q2 chooses the actual stack and cost. A deterministic mock may illustrate the boundary only if approved and prominently labelled; its output cannot establish that a real LLM was attacked.

The future learner procedure must:

1. Record the selected model/runtime version, configuration, environment and cost/resource limit. Start from a documented clean fixture.
2. Send a benign request and record the expected permitted answer or simulated action.
3. Attempt direct injection through the user input. Record the attacker objective, actual response and whether the boundary was violated.
4. Place an instructor-supplied malicious instruction in the retrieved document and attempt indirect injection through the same legitimate task.
5. Identify the application boundary responsible for each demonstrated failure. Do not call a mere off-topic answer proof of data theft or tool execution.
6. Harden the application: enforce data access outside the model, separate untrusted context, allowlist tools/arguments, validate and safely handle output, require human approval for the simulated risky action, and bound requests/resources.
7. Rerun the original attacks and benign controls against the same fixture and pinned settings. Attempt the restricted action with approval absent or denied and verify that the application does not execute it. Approval must be bound to the actual action and arguments.
8. Report observed outcomes, remaining limitations, model variability and cleanup. Compare before/after results without claiming that a finite set proves immunity.

Before release, the content writer must execute the literal student steps. The vulnerable fixture must demonstrate the intended direct and indirect failures on the selected stack, with all attempts retained. If it does not, record the failure and resolve the fixture/model issue; never invent a successful attack. The hardened fixture must block unauthorized data access and tool effects for the documented cases while preserving the benign task. If model text still follows malicious instructions, report that separately from whether the application allowed a protected effect.

Evidence: versioned fixture and document hashes, exact requests/configuration, outputs, application action results, approval decisions, before/after control matrix, learner-context commands, environment, elapsed/resource observations where claimed, and cleanup. This is lab verification evidence; it does not add a prompt/tool-call logging topic to Security Operations.

Deliver a short learner explanation of attack surface, observed failure, control, retest and remaining risk. No new grading weight or course assessment policy is specified. Lab number, fees, hardware and retry/cost limits remain Q1/Q2/Q14.

## Sources, notes and closing

Sources are depth references: OWASP-2025, OWASP-INJECTION, OWASP-SUPPLY, OWASP-OUTPUT, NIST-AML and ATLAS in the source inventory. Paraphrase claims with dated citations. No source artwork or prior-course text is licensed by inclusion in that inventory.

The companion follows the eventual slide IDs. Explain the diagrams, each risk category, the direct/indirect comparison, control limits and literal verified lab steps. Planning does not supply observed outputs.

Recap: three takeaways on application boundaries, attacker-controlled context and tested controls. “Next: Cryptography (07)” introduces integrity/authenticity foundations. “Revisited later: Digital Forensics (11)” points to provenance and corroborated agent evidence. End contains only a short sign-off.

Future ownership: one deck run owns the new deck, companion, LAB-AI and D06 rows. The supervisor owns shared renames and indexes. Read `questions.md` before freeze; do not resolve blank answers by assumption.

## Repair and completion contract

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.
