# Deck 03 — Risk and Threat Modeling (first production batch with 01 and 02)

Decision R03/R05, 2026-12-16, authority course author: rebuild this deck first. R16 (2026-12-20, course author) supersedes that order: 01–03 are released for production together and run one deck at a time. The author reviews them before the remaining schedule is set; lecture-only 06 follows. Each run still needs its own go. This is a planning addendum. No slides or companion are produced in this pass.

## Source and content plan

Use BASE-03 at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`: `slides/03_risk_and_threat_modeling.bento.html`, with 47 source slide identities. The source ranges and complete teaching sequence are recorded in `content-pack/outline.md`. Build a fresh editable deck with a source-item disposition map under CP-01. The source count does not fix the new layout or slide count.

Preserve the complete risk-management and threat-modeling sequence, risk-analysis methods, examples, threat actors and vectors. Integrate ATLAS into the methods discussion. Use a labelled application sketch to explain prompt, retrieval, tool and model-artifact surfaces. Place AI-enabled phishing and deepfake examples within the existing actor/vector structure, including the RASQ vector example. Keep a human actor, a tool and an attack technique conceptually distinct.

Use ATLAS, OWASP injection, NIST adversarial-ML and FBI social-engineering source records for the exact claims. Label application examples illustrative. Preserve existing risk-analysis examples and the Lab 07 connection. Under R15, labs and student activities are planned later by the author; the existing lab link stays.

## Applied case: Apple Pay Express Transit and Visa

R06, 2026-12-20, authority course author, adds this case within the pilot. Place it after risk responses and inherent/residual/acceptable risk, before the closing. Its purpose is to explain a documented decision to leave a known vulnerability unfixed at the time of the paper, using the deck's risk vocabulary.

| Planned unit | Required explanation and takeaway | Sources / requirements |
|---|---|---|
| D03-VISA-context | Express Transit permits transport payments on a locked iPhone. The researchers made large ordinary contactless payments with a Visa transit card using their own cards; the paper rates the issue High. Mastercard on iPhone and Visa on Samsung Pay were not affected in the same way. This comparison establishes mitigation feasibility for this issue. | EMV-RP I, IV-B/C, IX; D03-06 |
| D03-VISA-mechanics | The attack mechanics, from `03-visa-mechanics.md` in five units: EMV contactless basics; unlocking and relaying; in-flight modifications; why Visa's checks missed it while Mastercard's did not; the verified fixes and the MAC lesson. Two native diagrams: relay chain and field-and-check. The magic-bytes value stays withheld; no CTQ bit position; TTQ coverage marked unresolved. | EMV-RP II-A, II-B, IV-A–G; D03-10; R19 |
| D03-VISA-positions | Distinguish Apple's and Visa's reported positions, the researchers' repeated unflagged tests, and Visa's public argument about practicality at scale. Date the absence of a fix to the paper's writing. Explain that the paper supports fixes on either side and advises disabling Express Transit for Visa cards. | EMV-RP I, IV-D/E/G; VISA-BBC-2021, 2021-09-30, secondary public statements only; D03-06 |
| D03-VISA-risk | Apply likelihood × impact and all four response options. Compare inherent risk, controls, residual risk and the stakeholder's acceptable threshold. Financial transfer through zero-liability and chargebacks does not remove the vulnerability or every user cost. Explain how likelihood can change and how shared ownership can leave the risk unresolved. | Source facts above; explicitly labelled lecture analysis; D03-07 |

These are planning units, not authored slides. The future canonical plan assigns slide/state IDs, visible text, assertions, source sections, speaker notes and companion destinations to each unit. Use an editable stakeholder/control comparison. Preserve the existing risk sequence and worked examples.

R11, 2026-12-20, authority course author: the case is lecture material only. It has no student activity, risk-register exercise, discussion prompt or seatwork; the earlier D03-VISA-register unit and D03-08 are retired. Labs and activities are planned separately. R12 (same date and authority) applies DD-09 to the whole deck: slides, speaker notes and companion present the case and its analysis and ask nothing of students.

Source of technical and disclosure facts: A.-I. Radu, T. Chothia, C. J. P. Newton, I. Boureanu and L. Chen, “Practical EMV Relay Protection,” IEEE S&P 2022, pp. 1737–1756, DOI 10.1109/SP46214.2022.9833642. Section-level verification is in `content-pack/source-verification.md`. The explanation stays at abstract/introduction depth; protocol fields, message contents, attack steps and attack demonstrations are outside the case.

For positions, use short exact excerpts with their actual attribution. Section IV-E says Apple regarded this as a “serious security issue” and that Visa “would be responsible”; it reports Visa “suggested Apple were best placed to fix the issues.” These are excerpts of the paper's reported speech, not a verbatim transcript of the companies. Visa's fraud-check position is conditional on fraud alerts; the researchers report repeated large-value tests were never blocked or flagged. Sections I and IV-G establish the proposed fixes' effectiveness within the paper's scope; they do not establish deployment.

Label BBC's 30 September 2021 reporting as secondary. It quotes Visa saying such schemes “have proven to be impractical to execute at scale in the real world.” Its zero-liability quotation comes from Apple describing Visa's policy. Neither quotation establishes the companies' internal numerical risk calculations, the actual allocation of losses, or today's vulnerability status. The source record retains the unavailable university-release corroboration and precise attribution limits.

Present low assessed likelihood and an acceptable residual risk as an interpretation of the public argument. Fraud detection is an asserted compensating control; contrast the paper's unflagged tests without inferring real-world prevalence. Dispute handling and remote lock are control candidates the lecture names; their conditions and effectiveness are not verified by the permitted case sources. Explain chargebacks and zero-liability as financial transfer without assuming universal coverage, a particular payer, or a measured payout.

Explain that likelihood can change as attacks become cheaper and better known, that organizational fraud costs may not account for a cardholder's time and stress, and that responsibilities split between two organizations can leave a risk unresolved. Compare technically feasible mitigation with acceptance, transfer and avoiding the affected feature, without assigning unsupported motives. Keep the analysis qualitative unless a cited source supports a number. The companion explains why High severity is not a probability estimate and why the two stakeholders can reach different responses.

## Third-party and supply-chain risk

R13, 2026-12-20, authority course author (“This vendor risks supply chain attacks. I think it can go into number 3”), answers Q20 and adds D03-09. The part is split between the threat side and the treatment side; the design records why each half sits where it does.

| Planned unit | Placement | Required explanation and takeaway | Sources / requirements |
|---|---|---|---|
| D03-VENDOR-surface | After the attack-surface sequence (source slides 19–22, including the four LLM surfaces and RASQ), before risk management at source slide 23 | Vendors, suppliers, service providers and software dependencies are threat sources and attack surface. The access an organization grants them is part of that surface. Fourth parties, the suppliers' own suppliers, add risk the organization cannot see directly. Software supply-chain attacks, in general terms, compromise an update, a dependency or a build pipeline and reach the organization through a trusted channel. Model files (D03-02) are one such artifact. Forward links: package verification in 05; the AI model and data supply chain in 06. | NIST-CSCRM SCRM-01–SCRM-04; NIST-SSC SSC-01–SSC-04; D03-09/S01 |
| D03-VENDOR-treatment | After the Apple Pay/Visa case, before the recap | The vendor lifecycle: assess before onboarding, contracts and SLAs, right to audit, ongoing monitoring and offboarding with access revocation and data removal. Transfer through contracts or insurance moves cost, not accountability. The acquirer remains accountable for outsourced services, and transfer reduces neither likelihood nor harm. This extends the case, where financial transfer left the vulnerability and the cardholder's costs in place and divided ownership left the risk unresolved. | NIST-CSCRM SCRM-05–SCRM-10; NIST-RISK RISK-01; D03-07 link; D03-09/S02 |

Use general, unnamed illustrations, such as a vendor whose remote access becomes the path into a network, a library update that carries malicious code, or a build server whose signing credentials are stolen. The author shares specific incidents in class. Teach no named incident, prevalence, incidence or cost figure. Present no contract clause, SLA value, audit frequency or insurance term as standard. Label the cost-not-accountability statement as the lecture's interpretation of SCRM-09 and RISK-01. Federal-acquisition duties in NIST SP 800-161r1-upd1 are not taught as general law. Visuals are native editable Bento flows: a supply-chain surface flow from supplier, dependency, build and update to the organization, and the vendor lifecycle loop. Neither reuses an old-deck image (Q18).

The part is material only (DD-09, R15): no student activity, exercise, discussion prompt or seatwork. BASE-03 has no vendor slide; p42's “risk transference (sharing)” is the preserved anchor the treatment half extends. Old Network Security p51 “Third Party Connectivity” remains a 09 connectivity topic.

## Planning slide budget

This is the first slide budget recorded for 03. It is a planning estimate for pacing (Q15b) and production budgeting, not a target that overrides CP-01. The rebuild may split or combine source slides while preserving every concept.

| Part | Planned slides |
|---|---|
| Preserved BASE-03 sequence (47 source slides, including the p47 summary rebuilt as the recap) | 47 |
| ATLAS beside the methodologies (D03-01) | +1 |
| Four LLM application surfaces (D03-02) | +2 |
| AI-enabled social-engineering examples within existing agent/vector slides (D03-03) | +1 |
| Third-party threats and supply-chain attack surface (D03-VENDOR-surface) | +2 |
| Apple Pay/Visa case: context, positions and risk decision (D03-06/D03-07) | +5 |
| Apple Pay/Visa attack mechanics (D03-10, R19) | +5 |
| Vendor risk treatment and transfer limits (D03-VENDOR-treatment) | +2 |
| End slide (absent from BASE-03; DD-07) | +1 |
| **Estimated total** | **66, expected range 63–69** |

The vendor and supply-chain part is four slides and should not exceed five. Exceeding the range needs an author-visible reason in the content plan.

## Deliverables and author review

Future owned paths are the 03 deck, `notes/03_risk_and_threat_modeling.md`, its content plan and evidence fragment. Produce the complete companion in slide order, covering every baseline and added concept. Resolve the cover, placeholder titles, inherited claims and shared design/runtime/accessibility standards within this rebuild. Use numeric contrast requirements from the profile.

The pilot review includes the source-item map, content flow, full slides and companion, readability at approved sizes, all applicable verification results and remaining findings. The closing connects risk analysis to Secure System Design (04) and revisits the application boundaries in AI Security (06). Q15b retains class-time pacing and Q11 source editions. Q12–Q14 and Q18 are answered (R16): approved theme adaptations, routes and Hermes host, 48/5/90/10 budgets and no old-deck image reuse.

## Future repair and completion

Apply the shared CP/DR requirements and `orchestration/termination-policy.yaml`. Repair clear P2s with P0/P1s, synchronize slide/speaker/lecture notes, check neighbouring claims and count each underlying defect once across judges. Mandatory failures always block.

Bind the final-pass reserve of six invocations/ten minutes and the handoff reserve of one invocation/five minutes inside the approved 48/90 totals (Q14). After ACCEPTED, one final P2 pass may replace the accepted candidate only after all required checks and targeted fresh reviews pass without a preservation regression. Otherwise retain the accepted candidate and all evidence, record the stopping bound, close repairs without retry and complete report-only goldfish.

Production status: NOT RUN. The plan is ready for its own production go under R16; the current task permits planning and local commits only.
