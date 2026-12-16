# Design: Curriculum restructure

## Context

The baseline is the ten-deck forensics stack at d96678ff68f68f2f0f8da30b7c260df6c5407fd3. See proposal.md for the placement decision.

Baseline: `d96678ff68f68f2f0f8da30b7c260df6c5407fd3`. No prior evaluated candidate or production run was supplied. Source identities are preservation evidence only. Planning follows the approved 2026-12-16 brief.

## Goals / Non-Goals

Goal: Keep deck/lab identities, paths and handoffs consistent through one controlled migration.

Non-goals: no existing teaching-file edits in this task, no implementation, renders, labs, judges or servers. Additional teaching topics and unrelated corrections require a recorded decision.

## Decisions

Use exact old/new maps and descending upward renames. Preserve old source IDs in the evidence inventory; new requirement prefixes follow the new deck numbers. No accepted capabilities exist to rename. Reserve the network identity without adding AI requirements.

Renaming by repeated numeric replacement could shift references twice. Use exact old path/title matches, one supervisor-owned transaction and subsequent deck-owned content runs. Q1 retains two explicit lab alternatives; no number is selected by planning.

Keep the baseline meaning, order and all practical outcomes. The remove list is empty. Each future added slide/state gets a stable ID and source/requirement mapping; inherited slides keep lineage even if split. Sources and permissions follow the inventory, not assumptions about an embedded asset.

Use DISCS at `273a19dfb8c749415a5aeb84ad8e5ffc51cc7c39` and the course theme contract. Proposed `#FFFFFF` on `#0077A3` measures 5.039:1; actual pairs need candidate evidence. No role route or execution environment is selected.

## Risks / Trade-offs

Stack drift → Q3 selects the later integrated baseline and reconciles changes once. Hidden internal references → inspect JSON, wrapper titles, speaker notes, notebook markdown and indexes. Old screenshots → retain historical identity and obtain fresh evidence after content changes.

Incomplete notes or demonstrated legacy defects → record FAIL; missing evaluation or permission evidence → record UNKNOWN. Resolve Q8/Q17/Q18 before acceptance. Preserving source content does not establish correctness. A changed source/model/environment invalidates dependent evidence; all deterministic checks and affected reviews must recur.

## Migration Plan

The full future deck/lab/file/reference map below is reproduced from content-pack/restructure-map.md. Its unchanged source identities govern preservation; no physical rename occurs here.

## Deck identities

| Old number / title | New number / title | Source identity | New capability / prefix | Disposition |
|---|---|---|---|---|
| 01 Foundational Information Security Concepts | 01 Foundational Information Security Concepts | BASE-01 | `deck-01-foundational-information-security-concepts` / D01- | Preserve all content |
| 02 Security Governance Principles | 02 Security Governance Principles | BASE-02 | `deck-02-security-governance-principles` / D02- | Preserve all content |
| 03 Risk and Threat Modeling | 03 Risk and Threat Modeling | BASE-03 | `deck-03-risk-and-threat-modeling` / D03- | Preserve all content |
| 04 Secure System Design | 04 Secure System Design | BASE-04 | `deck-04-secure-system-design` / D04- | Preserve all content |
| 05 Secure Software Implementation | 05 Secure Software Implementation | BASE-05 | `deck-05-secure-software-implementation` / D05- | Preserve all content |
| 06 Cryptography | 07 Cryptography | BASE-06 | `deck-07-cryptography` / D07- | Preserve all content |
| 07 Cryptography Hands-On | 08 Cryptography Hands-On | BASE-07 | `deck-08-cryptography-hands-on` / D08- | Preserve all content |
| 08 Network Security | 09 Network Security | BASE-08 | `deck-09-network-security` / D09- | Preserve all content; no AI additions |
| 09 Security Operations | 10 Security Operations | BASE-09 | `deck-10-security-operations` / D10- | Preserve all content |
| 10 Digital Forensics | 11 Digital Forensics | BASE-10 | `deck-11-digital-forensics` / D11- | Preserve all content |
| None | 06 AI Security | New D06-B01–B08 beats | `deck-06-ai-security` / D06- | Add; remove nothing from existing decks |

The Network Security identity is reserved by CS-01/CS-06; it has no AI revision change and no D09 requirements in this planning set. Existing slide IDs such as `p54`, `sign` and `custody` remain stable inside their source lineage; qualify them with deck identity in cross-deck evidence. Old 06 is BASE-06 / new D07, never the new D06 AI deck.

## Exact path map

For screenshot directory rows, every existing `sNN.jpg` retains its basename during a directory rename. New or revised decks later require fresh screenshots; preserve earlier evidence outside the delivery tree.

| Existing path | Future path |
|---|---|
| `slides/01_foundational_information_security_concepts.bento.html` | `slides/01_foundational_information_security_concepts.bento.html` (unchanged) |
| `slides/screenshots/01_foundational_information_security_concepts/` | `slides/screenshots/01_foundational_information_security_concepts/` (unchanged) |
| `notes/01_foundational_information_security_concepts.md` | `notes/01_foundational_information_security_concepts.md` (unchanged) |
| `slides/02_security_governance_principles.bento.html` | `slides/02_security_governance_principles.bento.html` (unchanged) |
| `slides/screenshots/02_security_governance_principles/` | `slides/screenshots/02_security_governance_principles/` (unchanged) |
| `notes/02_security_governance_principles.md` | `notes/02_security_governance_principles.md` (unchanged) |
| `slides/03_risk_and_threat_modeling.bento.html` | `slides/03_risk_and_threat_modeling.bento.html` (unchanged) |
| `slides/screenshots/03_risk_and_threat_modeling/` | `slides/screenshots/03_risk_and_threat_modeling/` (unchanged) |
| `notes/03_risk_and_threat_modeling.md` | `notes/03_risk_and_threat_modeling.md` (unchanged) |
| `slides/04_secure_system_design.bento.html` | `slides/04_secure_system_design.bento.html` (unchanged) |
| `slides/screenshots/04_secure_system_design/` | `slides/screenshots/04_secure_system_design/` (unchanged) |
| `notes/04_secure_system_design.md` | `notes/04_secure_system_design.md` (unchanged) |
| `slides/05_secure_software_implementation.bento.html` | `slides/05_secure_software_implementation.bento.html` (unchanged) |
| `slides/screenshots/05_secure_software_implementation/` | `slides/screenshots/05_secure_software_implementation/` (unchanged) |
| `notes/05_secure_software_implementation.md` | `notes/05_secure_software_implementation.md` (unchanged) |
| `slides/06_cryptography.bento.html` | `slides/07_cryptography.bento.html` |
| `slides/screenshots/06_cryptography/` | `slides/screenshots/07_cryptography/` |
| `notes/06_cryptography.md` | `notes/07_cryptography.md` |
| `slides/07_cryptography_hands_on.bento.html` | `slides/08_cryptography_hands_on.bento.html` |
| `slides/screenshots/07_cryptography_hands_on/` | `slides/screenshots/08_cryptography_hands_on/` |
| `notes/07_cryptography_hands_on.md` | `notes/08_cryptography_hands_on.md` |
| `slides/08_network_security.bento.html` | `slides/09_network_security.bento.html` |
| `slides/screenshots/08_network_security/` | `slides/screenshots/09_network_security/` |
| `notes/08_network_security.md` | `notes/09_network_security.md` |
| `slides/09_security_operations.bento.html` | `slides/10_security_operations.bento.html` |
| `slides/screenshots/09_security_operations/` | `slides/screenshots/10_security_operations/` |
| `notes/09_security_operations.md` | `notes/10_security_operations.md` |
| `slides/10_digital_forensics.bento.html` | `slides/11_digital_forensics.bento.html` |
| `slides/screenshots/10_digital_forensics/` | `slides/screenshots/11_digital_forensics/` |
| `notes/10_digital_forensics.md` | `notes/11_digital_forensics.md` |
| `notebooks/07_cryptography_hands_on.ipynb` | `notebooks/08_cryptography_hands_on.ipynb` |
| None | `slides/06_ai_security.bento.html` |
| None | `slides/screenshots/06_ai_security/sNN.jpg` |
| None | `notes/06_ai_security.md` |

The generated source plan and any editable diagram sources for new 06 will use `content-pack/decks/06-ai-security/` in a future production change. The planning addendum is `content-pack/decks/06-ai-security.md`; it is not a built slide plan.

## Lab map and unresolved numbering

Lab identity and lab display number are distinct. A02 places LAB-AI first in the 05/06 lab block; current JWT Labs 03/04 follow within that block. Q1 chooses display numbers. The recommended column is a proposal, not an approved rename.

| Identity / existing path | Recommended Q1 choice: keep existing numbers | Alternative Q1 choice: insert at 03 |
|---|---|---|
| LAB-01 / `labs/lab01_python_ssh_assignment.md` | `labs/lab01_python_ssh_assignment.md` | `labs/lab01_python_ssh_assignment.md` |
| LAB-02 / `labs/lab02_hashes_and_passwords.md` | `labs/lab02_hashes_and_passwords.md` | `labs/lab02_hashes_and_passwords.md` |
| LAB-03 / `labs/lab03_introduction_to_jwt.md` | `labs/lab03_introduction_to_jwt.md` | `labs/lab04_introduction_to_jwt.md` |
| LAB-04 / `labs/lab04_jwt_ecdsa.md` | `labs/lab04_jwt_ecdsa.md` | `labs/lab05_jwt_ecdsa.md` |
| LAB-05 / `labs/lab05_findit_for_rc4.md` | `labs/lab05_findit_for_rc4.md` | `labs/lab06_findit_for_rc4.md` |
| LAB-06 / `labs/lab06_configuring_raid_1_and_raid_5_on_linux_machine.md` | `labs/lab06_configuring_raid_1_and_raid_5_on_linux_machine.md` | `labs/lab07_configuring_raid_1_and_raid_5_on_linux_machine.md` |
| LAB-07 / `labs/lab07_penetration_testing.md` | `labs/lab07_penetration_testing.md` | `labs/lab08_penetration_testing.md` |
| LAB-08 / `labs/lab08_sleuthkit_and_autopsy.md` | `labs/lab08_sleuthkit_and_autopsy.md` | `labs/lab09_sleuthkit_and_autopsy.md` |
| LAB-AI / no existing path | `labs/lab09_prompt_injection.md` | `labs/lab03_prompt_injection.md` |
| LAB-08 evidence bundle `labs/lab08/` | `labs/lab08/` | `labs/lab09/` with identical dataset/checksum bytes |

Until Q1 is answered, LAB-AI has no assigned production filename and no lab renames are authorized. Both choices retain nine distinct lab identities and all existing assignments. The alternative shifts old 03→04, 04→05, 05→06, 06→07, 07→08, 08→09. Update lab headings, index links, assessment references, forensics `sec-lab` / `lab` slide text, notes links and dataset paths once through the selected map. Do not change scenario data or integrity values merely because the folder number changes.

## Changes inside renamed artifacts

| Location | Exact responsibility |
|---|---|
| Each renamed deck | Update document title/metadata if it contains a module number, cover module number, course-topic list, section labels, recap bridges, forward/back deck references and lab references. Check both visible text and speaker notes. Keep slide/element IDs unless an explicit collision requires a recorded ID map. |
| Bento wrapper and duplicate captions | Synchronize HTML title, editable JSON text, accessible captions and any content-plan exports. Never blindly replace the number 06 inside code, protocol values, dates or data. |
| Notes 06–10 → 07–11 | Update leading number, relative deck links, notebook/lab links and references to other modules. Completion beyond these identity edits awaits Q8. |
| Crypto notebook 07 → 08 | Update title markdown, module references and any path links. Keep code cells, expected data and execution evidence; do not rerun or invent outputs during a rename. |
| `slides/README.md` | Replace exact deck/path map; insert new AI deck; update hands-on notebook reference; revise counts only from built candidates. |
| `notes/README.md` | Replace exact notes/path map and add AI notes when they exist. |
| `labs/README.md` | Add selected LAB-AI filename and display number, apply only Q1-approved renames; Q10 governs the existing Lab 01 broken link. |
| Root README and `problem_sets/` references | Search exact old titles/paths and apply necessary current references. Do not rewrite assignments or assessment weights. |
| Screenshot indexes | Bind new paths and counts to actual new render manifests; never certify old JPGs as new renders. |
| OpenSpec/content pack | Use the new IDs once; update active addenda, verification ownership and source-to-slide maps. Historical baseline records and archived evidence retain old names. |

A named module number may be absent from a cover; do not invent a second numbering system. Check actual text before replacing. The cover wording issues in Q4/Q5 are distinct from necessary identity changes.

## Ownership and order

Planning owns AGENTS, the copied skill, content-pack, OpenSpec changes and orchestration contracts. The supervisor owns the future repository rename transaction and shared indexes. Each subsequent deck run owns its deck content, companion, source map and requirement rows. The new AI run owns LAB-AI; existing lab owners retain their assignments. No concurrent writer is active in this task.

After Q3 resolves the integration baseline, rename old 10→11, 09→10, 08→09, 07→08, then 06→07 before adding new 06. The slugs differ, but descending order keeps index/identity reasoning clear. If Q1 selects lab insertion, process old Lab 08 down to 03 and then create the new Lab 03. Use collision-free temporary names for any later swap. Inspect tracked and untracked remnants; keep historical caches separate from source and do not delete them casually.

Stale references already observed: `slides/README.md` and `notes/README.md` list 01–10; old crypto hands-on notes link the 07 notebook; old forensics notes and `sec-lab` name Lab 08; eight note headings need numeric shifts where applicable; `labs/README.md` has the Q10 Lab 01 mismatch. The notebook is present despite its absence from the initial non-notebook file listing. These are follow-ups for future owners, not edits made now.

## Teaching continuity and checks

03 threat model → 04 boundary controls → 05 input/output handling → 06 application/lab → 07 signature foundations → 08 signature practice → 09 network controls → 10 assisted incident decisions → 11 provenance/evidence. Keep 09 free of AI teaching. Shared examples may recur with a new purpose; no repeated topic is removed without approval.

Verify eleven unique deck numbers, nine lab identities, exact destinations and no old current links. Compare every old deck's ordered slide IDs/content against its mapped descendant and record each approved addition or identity edit. Preserve baseline counts as evidence, not as a fixed future slide limit. Every slide remains covered even if split. Q15 governs pacing and Q9 governs crypto overlap. No assignment weights are changed.

## Execution and verification

Requirements: CS-01, CS-02, CS-03, CS-04, CS-05, CS-06. Scenario assignments are in `orchestration/verification-map.csv`; scope sets are in `orchestration/verification-scopes.yaml`.

Planning validation: `openspec validate --all --strict`. Future build/render commands remain unbound until Q13 and production authorization. Future evaluation requires all required rendered slides/states, source and preservation checks, full companion coverage, structured runtime outcomes and separate fresh visual/academic reports under the frozen policy. The raw checker’s zero exit cannot establish a pass. Goldfish is report-only after the main loop and any final P2 pass close.

The supervisor owns integration and shared renames; each deck run owns only its content/companion/lab and assigned rows. Keep prior artifacts and evidence; if a migration fails, retain the baseline and stop integration for an explicit correction rather than discarding work. This plan authorizes no rollback command.

Repair every clear finding requiring no spec or scope change, including P2s with P0/P1s in each round. Route facts, meaning, coverage and notes to the content writer; layout and runtime to the builder; mixed findings to content first. Correct slides, speaker notes and lecture notes together and check neighbouring slides for the same claim. Count each underlying defect once across judges while retaining every affected slide and evidence reference. The assigned verifier attempts available missing evidence within budget. Register only scope/spec changes, version/tool choices, licensing, contradictory author rules or evidence the run cannot produce. Unfinished clear fixes stay in the findings ledger with their owner and stopping bound.

Follow `final_p2_pass` in `orchestration/termination-policy.yaml` after acceptance. Reserve six invocations and ten minutes for that single pass, plus one invocation and five minutes for goldfish/reporting, inside the proposed totals of 32 invocations and 60 minutes. This leaves at most 25 invocations and 45 minutes for the main loop. Q14 selects the final values before freeze. Retain the accepted candidate unless all final-pass checks and targeted fresh reviews pass; record the selected deliverable and disposition. Goldfish reads that deliverable after the main loop and any final pass close and remains report-only.

## Open Questions

Q1, Q3, Q4–Q10, Q15–Q17 in `content-pack/questions.md`. These are explicit production gates or existing-issue choices requested by the approved planning brief. They remain unanswered; this plan does not select a lab number, provider, budget or expanded correction scope. The future run cannot freeze dependent work until the needed decisions are recorded.
