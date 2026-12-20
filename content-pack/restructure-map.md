# Curriculum restructure map

Decisions A01 and R01–R05, 2026-12-16, authority: course author. Baseline: `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`. This is a future implementation map. No source, screenshot, lab, notebook or notes file is renamed in planning. There are no pre-existing accepted OpenSpec deck capabilities or requirement prefixes; all capabilities below are newly specified. Source identities BASE-01 through BASE-10 remain historical and never shift.

## Deck identities

| Old number / title | New number / title | Source identity | New capability / prefix | Disposition |
|---|---|---|---|---|
| 01 Foundational Information Security Concepts | 01 Foundational Information Security Concepts | BASE-01 | `deck-01-foundational-information-security-concepts` / D01- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 02 Security Governance Principles | 02 Security Governance Principles | BASE-02 | `deck-02-security-governance-principles` / D02- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 03 Risk and Threat Modeling | 03 Risk and Threat Modeling | BASE-03 | `deck-03-risk-and-threat-modeling` / D03- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 04 Secure System Design | 04 Secure System Design | BASE-04 | `deck-04-secure-system-design` / D04- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 05 Secure Software Implementation | 05 Secure Software Implementation | BASE-05 | `deck-05-secure-software-implementation` / D05- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 06 Cryptography | 07 Cryptography | BASE-06 | `deck-07-cryptography` / D07- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 07 Cryptography Hands-On | 08 Cryptography Hands-On | BASE-07 | `deck-08-cryptography-hands-on` / D08- | Keep and revise; execute notebook/demos before acceptance |
| 08 Network Security | 09 Network Security | BASE-08 | `deck-09-network-security` / D09- | Rebuild from source to shared standards; no AI additions |
| 09 Security Operations | 10 Security Operations | BASE-09 | `deck-10-security-operations` / D10- | Rebuild from source; keep every concept or explicit author-visible disposition |
| 10 Digital Forensics | 11 Digital Forensics | BASE-10 | `deck-11-digital-forensics` / D11- | Keep and revise; execute demos and Lab 08 before acceptance |
| None | 06 AI Security | New D06-B01–B06 and B08 beats | `deck-06-ai-security` / D06- | Add lecture deck and companion |

Network Security has its own `rebuild-deck-09-network-security` change and D09 requirements. Source slide IDs remain stable in historical lineage; rebuilt slides receive stable candidate IDs mapped to every baseline concept and approved disposition. Old 06 is BASE-06 / new D07, distinct from new D06 AI Security. The integrated base includes PRs #4/#5/#7; all hashes were checked in `baseline-verification.md`.

## Approved content moves within the 2026-12-20 pass

R08–R10, authority course author, retain deck identities while changing these content destinations:

| Source identity or planned outcome | Destination | Disposition |
|---|---|---|
| Former D04-01: agent least privilege and action approval | D06-B04/B06; D06-06/D06-08 | Move all outcomes; retain backward reference to 04 general principles; retire old requirement ID |
| Former D04-02: untrusted model output and context zone | D06-B04/B06; D06-06/D06-08 | Move all outcomes; 04 contains no AI teaching; retire old requirement ID |
| BASE-08/p49 SSO | D04 operational IAM; D04-07 | Move this topic only; 04 design records later 09 removal |
| BASE-08/p50 PAM | D04 operational IAM; D04-07 | Move this topic only; retain the other network topics for 09 |
| BASE-04/p49 MFA | D04 Secure Access; D04-05 | Correct title to match MFA |
| BASE-04/p39 and p50 subject/privilege text | D04 Secure Access; D04-05 | Consolidate duplicate meaning and map both historical identities |

The 09 change and its verification scopes remain untouched for separate redesign. These moves occur in future teaching production; this pass changes planning only.

## Exact path map

For screenshot directory rows, every existing `sNN.jpg` retains its basename during a directory rename. Rebuilt, revised and new decks later require fresh screenshots; preserve earlier evidence outside the delivery tree.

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

## Existing lab identities

Labs 01–08 retain their numbers, assignments and paths under R01.

| Identity | Preserved path |
|---|---|
| LAB-01 | `labs/lab01_python_ssh_assignment.md` |
| LAB-02 | `labs/lab02_hashes_and_passwords.md` |
| LAB-03 | `labs/lab03_introduction_to_jwt.md` |
| LAB-04 | `labs/lab04_jwt_ecdsa.md` |
| LAB-05 | `labs/lab05_findit_for_rc4.md` |
| LAB-06 | `labs/lab06_configuring_raid_1_and_raid_5_on_linux_machine.md` |
| LAB-07 | `labs/lab07_penetration_testing.md` |
| LAB-08 | `labs/lab08_sleuthkit_and_autopsy.md` |

The `labs/lab08/` evidence bundle retains its dataset/checksum bytes. The 11 revision executes its complete lab and demos before acceptance; the 08 revision executes its notebook and demos end to end. Literal execution records, environment and output comparisons follow the package’s labs-and-notes evidence contract.

## Changes inside renamed artifacts

| Location | Exact responsibility |
|---|---|
| Each renamed deck | Update document title/metadata if it contains a module number, cover module number, course-topic list, section labels, recap bridges, forward/back deck references and lab references. Check both visible text and speaker notes. Keep source IDs in lineage; map rebuilt candidate IDs and preserve revise-only IDs where possible. |
| Bento wrapper and duplicate captions | Synchronize HTML title, editable JSON text, accessible captions and any content-plan exports. Never blindly replace the number 06 inside code, protocol values, dates or data. |
| Notes 06–10 → 07–11 | Update leading number, relative deck links, notebook/lab links and references to other modules. Produce rebuild companions with their decks and complete revise-only companions within their revisions under answered Q8. |
| Crypto notebook 07 → 08 | Update title markdown, module references and any path links. Keep code cells, expected data and execution evidence; do not rerun or invent outputs during a rename. |
| `slides/README.md` | Replace exact deck/path map; insert new AI deck; update hands-on notebook reference; revise counts only from built candidates. |
| `notes/README.md` | Replace exact notes/path map and add AI notes when they exist. |
| `labs/README.md` | Preserve Lab 01–08 links and numbers; Q10 remains open for the existing Lab 01 broken link. |
| Root README and `problem_sets/` references | Search exact old titles/paths and apply necessary current references. Do not rewrite assignments or assessment weights. |
| Screenshot indexes | Bind new paths and counts to actual new render manifests; never certify old JPGs as new renders. |
| OpenSpec/content pack | Use the new IDs once; update active addenda, verification ownership and source-to-slide maps. Historical baseline records and archived evidence retain old names. |

A named module number may be absent from a cover; do not invent a second numbering system. Check actual text before replacing. The rebuild owners resolve the cover wording under answered Q4/Q5 while applying the shared standards.

## Ownership and order

This revision owns content-pack, OpenSpec changes and orchestration contracts; the intact package refresh is already a separate commit. The supervisor owns the future repository rename transaction and shared indexes. Each subsequent deck run owns its deck content, companion, source map and requirement rows. The 08 run owns its notebook/demos and the 11 run owns its demos and Lab 08 verification; other existing assignments retain their scope. No concurrent writer is active in this task.

Use integrated baseline `a747b8a`. After production authorization, rebuild 01–03 one deck at a time (R16, superseding the 03-first pilot) and obtain author review. The supervisor applies old 10→11, 09→10, 08→09, 07→08, then 06→07 exactly once before 06 occupies its path; the new 06 follows 01–03. Schedule all other deck runs after the author reviews 01–03. Renumbering is a distinct integration transaction; old teaching sources remain available through the baseline manifest and history. Use collision-free temporary names for any later swap and inspect tracked/untracked remnants without deleting historical caches.

Existing references to inspect: `slides/README.md` and `notes/README.md` list 01–10; old crypto hands-on notes link the 07 notebook; old forensics notes and `sec-lab` correctly name Lab 08 and must keep that lab identity; eight note headings need numeric shifts where applicable; `labs/README.md` has the Q10 Lab 01 mismatch. The notebook is present despite its absence from the initial non-notebook file listing. These are follow-ups for future owners, not edits made now.

## Teaching continuity and checks

03 threat model → 04 boundary controls → 05 input/output handling → 06 application lecture → 07 signature foundations → 08 signature code demonstrations → 09 network controls → 10 assisted incident decisions → 11 provenance/evidence. Keep 09 free of AI teaching. Shared examples may recur with a new purpose; no repeated topic is removed without approval.

Verify eleven unique deck numbers, eight lab identities, exact destinations and no old current links. Compare every baseline concept and source slide ID with its mapped descendant and record each keep, move, correction, addition or approved removal/replacement. Preserve baseline counts as evidence, not as a fixed future slide limit. Every slide remains covered even if split. Q15b governs pacing; the 07 design records the approved concept/demonstration allocation under answered Q9. No assignment weights are changed.
