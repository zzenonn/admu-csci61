# Deck 03 — Risk and Threat Modeling pilot

Decision R03/R05, 2026-12-16, authority course author: rebuild this deck first. The author reviews this pilot before the remaining schedule is set; lecture-only 06 follows. This is a planning addendum. No slides or companion are produced in this pass.

## Source and content plan

Use BASE-03 at integrated baseline `a747b8a2ffa75e776f6004d0a3cefe7ebe88af0e`: `slides/03_risk_and_threat_modeling.bento.html`, with 47 source slide identities. The source ranges and complete teaching sequence are recorded in `content-pack/outline.md`. Build a fresh editable deck with a source-item disposition map under CP-01. The source count does not fix the new layout or slide count.

Preserve the complete risk-management and threat-modeling sequence, risk-analysis methods, examples, threat actors and vectors. Integrate ATLAS into the methods discussion. Use a labelled application sketch to explain prompt, retrieval, tool and model-artifact surfaces. Place AI-enabled phishing and deepfake examples within the existing actor/vector structure, including the RASQ vector example. Keep a human actor, a tool and an attack technique conceptually distinct.

Use ATLAS, OWASP injection, NIST adversarial-ML and FBI social-engineering source records for the exact claims. Label application examples illustrative. Preserve existing risk-analysis exercises and the Lab 07 connection.

## Applied case: Apple Pay Express Transit and Visa

R06, 2026-12-20, authority course author, adds this case within the pilot. Place it after risk responses and inherent/residual/acceptable risk, before the closing. Its purpose is to judge a documented decision to leave a known vulnerability unfixed at the time of the paper, using the deck's risk vocabulary.

| Planned unit | Required explanation and takeaway | Sources / requirements |
|---|---|---|
| D03-VISA-context | Express Transit permits transport payments on a locked iPhone. The researchers made large ordinary contactless payments with a Visa transit card using their own cards; the paper rates the issue High. Mastercard on iPhone and Visa on Samsung Pay were not affected in the same way. This comparison establishes mitigation feasibility for this issue. | EMV-RP I, IV-B/C, IX; D03-06 |
| D03-VISA-positions | Distinguish Apple's and Visa's reported positions, the researchers' repeated unflagged tests, and Visa's public argument about practicality at scale. Date the absence of a fix to the paper's writing. Explain that the paper supports fixes on either side and advises disabling Express Transit for Visa cards. | EMV-RP I, IV-D/E/G; VISA-BBC-2021, 2021-09-30, secondary public statements only; D03-06 |
| D03-VISA-risk | Apply likelihood × impact and all four response options. Compare inherent risk, controls, residual risk and the stakeholder's acceptable threshold. Financial transfer through zero-liability and chargebacks does not remove the vulnerability or every user cost. Discuss changing likelihood and shared ownership. | Source facts above; explicitly labelled classroom analysis; D03-07 |
| D03-VISA-register | Complete one risk-register row from Visa's view and one from a cardholder's view. Choose and justify a response, identifying whose costs count and what evidence would trigger reassessment. | Illustrative activity using the case evidence; D03-08 |

These are planning units, not authored slides. The future canonical plan assigns slide/state IDs, visible text, assertions, source sections, speaker notes and companion destinations to each unit. Use an editable stakeholder/control comparison and risk-register table. Preserve the existing risk sequence and exercises.

Source of technical and disclosure facts: A.-I. Radu, T. Chothia, C. J. P. Newton, I. Boureanu and L. Chen, “Practical EMV Relay Protection,” IEEE S&P 2022, pp. 1737–1756, DOI 10.1109/SP46214.2022.9833642. Section-level verification is in `content-pack/source-verification.md`. The explanation stays at abstract/introduction depth; protocol fields, message contents, attack steps and attack demonstrations are outside the case.

For positions, use short exact excerpts with their actual attribution. Section IV-E says Apple regarded this as a “serious security issue” and that Visa “would be responsible”; it reports Visa “suggested Apple were best placed to fix the issues.” These are excerpts of the paper's reported speech, not a verbatim transcript of the companies. Visa's fraud-check position is conditional on fraud alerts; the researchers report repeated large-value tests were never blocked or flagged. Sections I and IV-G establish the proposed fixes' effectiveness within the paper's scope; they do not establish deployment.

Label BBC's 30 September 2021 reporting as secondary. It quotes Visa saying such schemes “have proven to be impractical to execute at scale in the real world.” Its zero-liability quotation comes from Apple describing Visa's policy. Neither quotation establishes the companies' internal numerical risk calculations, the actual allocation of losses, or today's vulnerability status. The source record retains the unavailable university-release corroboration and precise attribution limits.

Present low assessed likelihood and an acceptable residual risk as an interpretation of the public argument. Fraud detection is an asserted compensating control; contrast the paper's unflagged tests without inferring real-world prevalence. Dispute handling and remote lock are candidates to evaluate in the classroom risk register; their conditions and effectiveness are not verified by the permitted case sources. Discuss chargebacks and zero-liability as financial transfer without assuming universal coverage, a particular payer, or a measured payout.

Prompt students to consider whether likelihood changes as attacks become cheaper and better known, whether organizational fraud costs account for a cardholder's time and stress, and how responsibilities split between two organizations can leave a risk unresolved. Compare technically feasible mitigation with acceptance, transfer and avoiding the affected feature. The exercise supports reasoned disagreement without assigning unsupported motives.

Required row fields: perspective; asset and loss; risk owner; likelihood/impact with assumptions; controls and supporting evidence; residual risk; acceptable threshold; chosen response and rationale; review trigger. Keep the rows illustrative and qualitative unless a cited source supports a number. Companion guidance explains why High severity is not a probability estimate and why the two stakeholders may choose different responses.

## Deliverables and author review

Future owned paths are the 03 deck, `notes/03_risk_and_threat_modeling.md`, its content plan and evidence fragment. Produce the complete companion in slide order, covering every baseline and added concept. Resolve the cover, placeholder titles, inherited claims and shared design/runtime/accessibility standards within this rebuild. Use numeric contrast requirements from the profile.

The pilot review includes the source-item map, content flow, full slides and companion, readability at approved sizes, all applicable verification results and remaining findings. The closing connects risk analysis to Secure System Design (04) and revisits the application boundaries in AI Security (06). Q15b retains class-time pacing; Q11–Q14 and Q18 govern applicable source, presentation, environment, budget and permission choices.

## Future repair and completion

Apply the shared CP/DR requirements and `orchestration/termination-policy.yaml`. Repair clear P2s with P0/P1s, synchronize slide/speaker/lecture notes, check neighbouring claims and count each underlying defect once across judges. Mandatory failures always block.

Bind the proposed final-pass reserve of six invocations/ten minutes and the handoff reserve of one invocation/five minutes inside 32/60 totals under Q14. After ACCEPTED, one final P2 pass may replace the accepted candidate only after all required checks and targeted fresh reviews pass without a preservation regression. Otherwise retain the accepted candidate and all evidence, record the stopping bound, close repairs without retry and complete report-only goldfish.

Production status: NOT RUN. The pilot plan is ready for later authorization; the current task permits planning and local commits only.
