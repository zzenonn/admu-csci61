# Lecture companion planning scaffold

This is a planning scaffold in content-pack. It does not replace or edit any existing notes file. Future companions use `notes/NN_<slug>.md`, including the pilot and Network Security.

Every teaching slide needs its stable ID, assertion, explanation, diagram relationships, example/caveat, transition and sources. Cover and divider entries explain their narrative role. Under R12/DD-09 every entry presents material for the instructor to explain; no entry poses a task, question or prompt to students, and labs or the notebook are named with their paths rather than assigned. Preserve slide order and source meaning when an insertion shifts display numbers. Rebuilt decks allocate new stable IDs and map every baseline item to its destination or explicit disposition before freeze. Retained decks preserve their source IDs where possible.

| Deck | Companion explanation scope | Practical / application scope |
|---|---|---|
| 01 | All CIA, non-repudiation, due-care and diligence material; explain the four AI examples and their asset/property mapping | Worked CIA classifications explained in the companion; reference the preserved hashes/passwords lab |
| 02 | Governance, roles, frameworks and documents; distinguish the three AI instruments and acceptable-use policy | Worked comparison of a policy statement and its implementation procedure, explained in the companion |
| 03 | Full risk sequence; ATLAS, four LLM surfaces, embedded social-engineering examples and the documented Apple Pay/Visa case | Explain the case after responses and residual/acceptable risk; distinguish facts, reported positions and analysis; no student activity or risk-register exercise (R11) |
| 04 | Full general principles and Secure Access models/MFA; lifecycle, access reviews, SSO/PAM and conceptual federation; no AI teaching | Worked joiner/mover/leaver access trace and SAML/OAuth/OIDC role and assertion comparison, explained in the companion; link forward to 05 JWT |
| 05 | Full coding/authentication/JWT sequence; explain injection versus XSS, output consumers and package checks | Preserve JWT Labs 03/04 and connect the application concepts to lecture 06 |
| 06 | D06-B01–B06 and B08; explain diagrams, risks, mechanisms and limits; apply 04's principles through all four relocated AI examples in B04/B06 | Sourced illustrative request/control traces with least privilege, untrusted context/output and granted/absent/denied human approval; no execution claims |
| 07 | R17: classical and symmetric cryptography, theory and code together; each topic's concept, diagram, code and output, attack and takeaway | Execute the 07 demonstration notebook; bind displayed outputs and invariants to the recorded run; no Apple Pay/Visa reference |
| 08 | R17: asymmetric cryptography, PKI, key management, implementation and PQC, theory and code together; hidden PQC slides explained in the linking slides' entries (`08-pqc-background.md` §7); model-signing limits | Execute the 08 demonstration notebook and shell captures (OpenSSL 3.5+); bind displayed outputs and invariants to the recorded run |
| 09 | All existing network content; no AI additions | Preserve SSH and penetration-testing connections |
| 10 | Existing operations material plus short assisted triage/handling explanation | Preserve RAID lab; illustrative AI example has no claimed performance results |
| 11 | Full evidence/acquisition/disks/timeline/reporting sequence plus deepfakes, C2PA and agent records | Execute all demos and Lab 08 using The Sleuth Kit and Autopsy; record image integrity, outputs and custody |

## Pilot explanation outline

The 03 rebuild is in the first production batch with 01 and 02 (R16). Explain the complete risk process and the preserved analysis examples; place ATLAS within threat-modeling methods, trace four LLM application surfaces, and integrate phishing/deepfake examples into the existing actor/vector structure. Each source concept receives a destination or explicit author-visible disposition. After responses and residual/acceptable risk, explain the Apple Pay/Visa case using section-cited paper facts and attributed secondary public statements. Explain how financial transfer, mitigation and remaining user costs differ from Visa's and a cardholder's positions. Preserve the case's historical and evidential limits. End with the 04 design bridge and later 06 application.

The following 06 companion explains context assembly and permission enforcement, all ten pinned risk categories, direct/indirect entry, retrieval trust, tool permissions, poisoned data, model artifacts, layered controls and residual limits. Label its request/control traces illustrative and connect origin/integrity to 07 and later evidence interpretation to 11.

## Practical evidence fields

07, 08 (R17) and 11 require recorded execution under the installed labs-and-notes contract. Bind exact software versions, OS/architecture, hardware, network needs, input hashes, ordinary learner user and working directory under Q13. Instructions contain numbered literal commands/actions, actual output excerpts with transcript references, known failures/fixes, reset and cleanup. 11 additionally records the evidence image, checksum verification and custody. Preserve all attempts; identify variable output fields without inventing results.

Verification status: NOT RUN. No practical, notebook, renderer or judge was executed. No illustrative value may be promoted to a measurement. Source records are in `content-pack/source-verification.md`. Q8 is answered: notes for rebuilt decks are produced in the rebuild; notes for revise-only decks are completed in their revision. Missing companions or required execution remain acceptance failures.

Future repairs update the plan, slide, speaker notes and companion together, including clear P2s with P0/P1s, and check neighbours for repeated claims. Deduplicate defects across judges. Apply the final-P2 reserve and acceptance-preserving candidate selection in the termination policy before report-only goldfish; unresolved author decisions belong in questions, while unfinished clear fixes retain their owner and stopping bound.
