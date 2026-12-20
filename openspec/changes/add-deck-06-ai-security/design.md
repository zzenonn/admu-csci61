# Design: 06 AI Security lecture

## Context

The integrated baseline is `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. No prior evaluated AI candidate exists. Decks 03, 04 and 05 supply threat modeling, least privilege and input/output boundaries. See proposal.md and the lecture addendum for the approved scope.

## Goals / Non-Goals

Explain one LLM application through consistent boundary diagrams, sourced mechanisms and a full lecture companion. This is a new lecture deck; runtime demonstrations, software setup and learner execution are outside its content plan. This pass is planning only.

## Decisions

Use ordered beats D06-B01–B06 and B08 from `content-pack/decks/06-ai-security.md`. Introduce application anatomy before the dated OWASP map, then direct/indirect injection, retrieval/tools, poisoning/supply chain, layered controls and the recap. Retain the existing beat IDs for source continuity.

R08 (2026-12-20, authority course author) moves all A06 AI design applications from 04 into B04/B06. Retire former planned D04-01/D04-02 and carry their outcomes in D06-06/D06-08. B04 separates untrusted prompts/retrieval, the model, application authorization and tool/data effects; limit agent tools and data through least privilege. B06 applies zero trust to model output through independent validation and policy enforcement, and human approval before risky actions. An absent or denied approval blocks the action; a model-generated approval claim grants no permission. Refer backward to 04's general least privilege, zero trust, approval and trust-zone principles. No AI example is needed in 04 to establish these prerequisites.

Use OWASP-AGENCY's minimum functionality/permissions, human approval and complete mediation guidance with OWASP-INJECTION and OWASP-OUTPUT. Update the existing boundary/control visuals and companion instead of adding a separate principles section. Include all four applications in source and requirement maps; keep outcomes illustrative and lecture-only.

Use three editable visuals: application boundaries, paired injection traces and a control map with expected effects. Label all illustrative outputs and do not imply measurement. This lets the lecture explain application-enforced authorization without a selected model or execution environment.

R12 (2026-12-20, course author) applies DD-09: the traces, control map and companion are presented and explained by the lecture. No slide or note asks students to trace, classify, choose a control or predict an outcome.

Create a canonical content plan with stable slide/state IDs, source/requirement mappings and speaker notes, plus the complete slide-order lecture companion. Use the pinned DISCS theme and numeric contrast choices in the shared profile; the proposed title-bar pair is 5.039:1.

## Risks / Trade-offs

Examples mistaken for observed attacks → label their evidence type and cite mechanisms. Outdated editions → resolve Q11 and keep 05/06 OWASP editions aligned. Dense risk lists → explain all ten categories with brief examples and split slides while preserving the ordered beats.

## Migration Plan

R05 (2026-12-16, course author) selects 03 as the first rebuild pilot and 06 as the follow-up; R16 (2026-12-20) releases 01–03 together, and 06 still follows them. After production authorization and review of 01–03, the supervisor applies the exact old 06–10 to new 07–11 mapping before creating new 06. The deck run owns its deck, companion, content/visual sources, screenshots and D06 rows. No prior judged evidence can establish acceptance.

## Execution and verification

Active requirements: D06-01, D06-02, D06-04, D06-05, D06-06, D06-07, D06-08 and D06-09, plus all applicable shared standards. Expand every planned beat to actual candidate slides/states. Lecture-only applicability means no lab path, software stack or lab host; CA-03 still requires the companion. Freeze tool routes under Q13 and validate planning with `openspec validate --all --strict`.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the approved Q14 totals of 48 invocations and 90 minutes. This leaves at most 41 invocations and 75 minutes for the main loop. Freeze these values with the run. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q11 and Q15b remain open where applicable; Q12–Q14 and Q18 were answered on 2026-12-20 (R16). Required answers and separate production authority precede dependent work; no unanswered author decision is inferred from planning approval.
