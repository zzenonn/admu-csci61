# Source verification record

Checked 2026-12-16, with case/IAM/agency, vendor/supply-chain, R17 cryptography and R18 Network Security verification added 2026-12-20 through local source reading and bounded public HTTP reads. These are claim-level planning records, not lab or runtime evidence. SHA-256 values identify response bytes or the supplied PDF at the recorded location; source text can change. External documents are depth references for original explanations with citations. No external artwork is approved by these reads. Reverify the exact teaching claims at production freeze.

The approved brief supplies scope. It does not supply evidence for factual claims. NIST’s publication-specific record is used for AI RMF 1.0 instead of the changing general landing page. ISO and EUR-Lex access gaps remain open under Q11.

## OWASP-2025 — OWASP Top 10 for LLM Applications, 2025 list

Source: https://genai.owasp.org/llm-top-10/

Resolved URL: https://genai.owasp.org/llm-top-10/

Edition/date: 2025 edition label verified; exact initial release date not established. 2026 navigation is not a verified replacement list.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `37297ca3b6c3b75cdf55e2fa4a0e0d3cbc60f8f2cce953937229fc5784f7c207`.

Evidence excerpts (ellipses indicate selected surrounding text):

- P Top 10 for LLMs 2023-24 Download LLM01:2025 Prompt Injection A Prompt Injection Vulnerability occurs when user prompts alter the... Read More LLM02:2025 Sensitive Information Disclosure Sensitive information can affect both
- M and its application... Read More LLM03:2025 Supply Chain LLM supply chains are susceptible to various vulnerabilities, which can... Read More LLM04:2025 Data and Model Poisoning Data poisoning occurs when pre-training, fine
-  or embedding data is... Read More LLM05:2025 Improper Output Handling Improper Output Handling refers specifically to insufficient validation, sanitization, and... Read More LLM06:2025 Excessive Agency An LLM-based system is
- ed a degree of agency... Read More LLM07:2025 System Prompt Leakage The system prompt leakage vulnerability in LLMs refers to the... Read More LLM08:2025 Vector and Embedding Weaknesses Vectors and embeddings vulnerabilities
- rity risks in systems... Read More LLM09:2025 Misinformation Misinformation from LLMs poses a core vulnerability for applications relying... Read More LLM10:2025 Unbounded Consumption Unbounded Consumption refers to the proce
- urity Advisor × Send Scroll to Top LLM10:2025 Unbounded Consumption Loading Comments... Write a Comment... Email (Required) Name (Required) Website

## OWASP-INJECTION — OWASP LLM01:2025 Prompt Injection

Source: https://genai.owasp.org/llmrisk/llm01-prompt-injection/

Resolved URL: https://genai.owasp.org/llmrisk/llm01-prompt-injection/

Edition/date: 2025 category; checked 2026-12-16.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `604850244588db5a80bdd19ff17d0018b3fec58bd7ea3bf7c437975cab65055f`.

Evidence excerpts (ellipses indicate selected surrounding text):

- l decisions. While techniques like Retrieval Augmented Generation (RAG) and fine-tuning aim to make LLM outputs more relevant and accurate, research shows that they do not fully mitigate prompt injection vulnerabilities. While prompt
- f Prompt Injection Vulnerabilities Direct Prompt Injections Direct prompt injections occur when a user’s prompt input directly alters the behavior of the model in unintended or unexpected ways. The input can be either intentional (i.e., a
- hat triggers unexpected behavior). Indirect Prompt Injections Indirect prompt injections occur when an LLM accepts input from external sources, such as websites or files. The content may have in the external content data that when interprete
- s work, it is unclear if there are fool-proof methods of prevention for prompt injection. However, the following measures can mitigate the impact of prompt injections: 1. Constrain model behavior Provide specific instructions
- al for high-risk actions Implement human-in-the-loop controls for privileged operations to prevent unauthorized actions. 6. Segregate and identify external content Separate and clearly denote untrusted content to limit its influence
- ecurity risks in systems utilizing Retrieval Augmented Generation (RAG) with Large Language Models... LLM09:2025 Misinformation Misinformation from LLMs poses a core vulnerability for applications relying on these models. Misinformati

## OWASP-SUPPLY — OWASP LLM03:2025 Supply Chain

Source: https://genai.owasp.org/llmrisk/llm032025-supply-chain/

Resolved URL: https://genai.owasp.org/llmrisk/llm032025-supply-chain/

Edition/date: 2025 category; checked 2026-12-16.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `17a25969f8ae0b962cdb72b7cfa66bf553fb0078ebaad9a15c0ecd1221f96232`.

Evidence excerpts (ellipses indicate selected surrounding text):

- here . Common Examples of Risks 1. Traditional Third-party Package Vulnerabilities Such as outdated or deprecated components, which attackers can exploit to compromise LLM applications. This is similar to “A06:2021 – Vulnerable and Outdat
- E also known as lobotomisation. 5. Weak Model Provenance Currently there are no strong provenance assurances in published models. Model Cards and associated documentation provide model information and relied upon users, but they offer n
- -party model integrity checks with signing and file hashes to compensate for the lack of strong model provenance. Similarly, use code signing for externally supplied code. Implement strict monitoring and auditing practices for collaborati

## OWASP-OUTPUT — OWASP LLM05:2025 Improper Output Handling

Source: https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/

Resolved URL: https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/

Edition/date: 2025 category; checked 2026-12-16.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `20b8a74cebf1d539c8fac13b47f336dbda085b0aba900d4c11de169fdac6862e`.

Evidence excerpts (ellipses indicate selected surrounding text):

- LM05:2025 Improper Output Handling Improper Output Handling refers specifically to insufficient validation, sanitization, and handling of the outputs generated by large language models before they are passed downstream to other components and sys
- ndling vulnerability can result in XSS and CSRF in web browsers as well as SSRF, privilege escalation, or remote code execution on backend systems. The following conditions can increase the impact of this vulnerability
- reted by the browser, resulting in XSS. LLM-generated SQL queries are executed without proper parameterization, leading to SQL injection. LLM output is used to construct file paths without proper sanitization, potentia
- ance on output encoding. Implement context-aware output encoding based on where the LLM output will be used (e.g., HTML encoding for web content, SQL escaping for database queries). Use parameterized queries or prepared statemen
- cies (CSP) to mitigate the risk of XSS attacks from LLM-generated content. Implement robust logging and monitoring systems to detect unusual patterns in LLM outputs that might indicate exploitation attempts. Example At
- zed JavaScript payload, leading to XSS when rendered on a victim’s browser. Insufficient validation of prompts enabled this attack. Attack Scenario # 5 An LLM is used to generate dynamic email templates for a marketing
- the LLM output, this could lead to XSS attacks on recipients who view the email in vulnerable email clients. Attack Scenario #6 An LLM is used to generate code from natural language inputs in a software company, aiming
- LM05:2025 Improper Output Handling Improper Output Handling refers specifically to insufficient validation, sanitization, and handling of the outputs generated by large language models... LLM06:2025 Excessive Agency An LLM-based system is often g

## ATLAS — MITRE ATLAS — Adversarial Threat Landscape for AI Systems

Source: https://raw.githubusercontent.com/mitre-atlas/atlas-data/main/README.md

Resolved URL: https://raw.githubusercontent.com/mitre-atlas/atlas-data/main/README.md

Edition/date: Living knowledge base; source hash identifies this read. Exact content release and technique IDs must be pinned before production.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `fac4976fca1de64e70bb244a1ab70442fe817be40024024b8d9420a0ae409395`.

Evidence excerpts (ellipses indicate selected surrounding text):

- ATLAS™](https://atlas.mitre.org/) (Adversarial Threat Landscape for AI Systems), a public knowledge base of adversary TTPs targeting AI systems. It includes the supporting tooling for parsing, validating, and managing ATLAS data. The ATLAS YAM
- ollows two versioning schemes: - **Content version**: data content version in `collection.version` that follows YYYY.MM.N versioning (e.g. `2026.05`). - **Format version**: data format version in `format-version` that follows sema
- ships connect the objects within a content version. #### Collection A **Collection** identifies a versioned release of ATLAS content. It records the release's `version` and descriptive metadata. Each export includes one Collection
- "2026.05" name: ATLAS description: Adversarial Threat Landscape for AI Systems matrix: id: ATLAS-matrix name: ATLAS tactics: AML.TA0002: id: AML.TA0002 object-type: tactic name: Reconnaissance techniques: AML.T0005: id: AML.T0005 object-type:

## NIST-RMF — Artificial Intelligence Risk Management Framework (AI RMF 1.0), NIST AI 100-1

Source: https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10

Resolved URL: https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10

Edition/date: Published 2023-01-26; verified publication record. Cite DOI 10.6028/NIST.AI.100-1.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `9df1043c620f80d110b53ba14868087803ba17c07cf14392e526ee6ce858149e`.

Evidence excerpts (ellipses indicate selected surrounding text):

-  Management Framework (AI RMF 1.0) Published January 26, 2023 Author(s) Elham Tabassi Abstract As directed by the National Artificial Intelligence Initiative Act of 2020 (P.L. 116-283), the goal of the AI RMF is to offer a resource to the or
- se of AI systems. The Framework is intended to be voluntary, rights-preserving, non-sector specific, and use-case agnostic, providing flexibility to organizations of all sizes and in all sectors and throughout society to implement the appr
- T Trustworthy and Responsible AI - NIST AI 100-1 Report Number NIST AI 100-1 Pub Type NIST Pubs Read publication Download publication Keywords Artificial Intelligence (AI), AI, AI RMF, AI RMF 1.0, AI systems, trustworthy and res

## NIST-AML — Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations, NIST AI 100-2 E2025

Source: https://csrc.nist.gov/pubs/ai/100/2/e2025/final

Resolved URL: https://csrc.nist.gov/pubs/ai/100/2/e2025/final

Edition/date: Final 2025-03-24; verified document history. Cite DOI 10.6028/NIST.AI.100-2e2025.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `88f9bd69e21a0979d4adf81dff6854a055aa6979d013bdc6b87fb6508e997894`.

Evidence excerpts (ellipses indicate selected surrounding text):

- d Responsible AI report provides a taxonomy of concepts and defines terminology in the field of adversarial machine learning (AML). The taxonomy is arranged in a conceptual hierarchy that includes key types of ML methods, life cycle st
- d Responsible AI report provides a taxonomy of concepts and defines terminology in the field of adversarial machine learning (AML). The taxonomy is arranged in a conceptual hierarchy that includes key types of ML methods, life cycle st
- d Responsible AI report provides a taxonomy of concepts and defines terminology in the field of adversarial machine learning (AML). The taxonomy is arranged in a conceptual hierarchy that includes key types of ML methods, life cycle st
- arning ; attack taxonomy ; abuse ; data poisoning ; evasion ; attack mitigation ; large language model ; chatbot ; privacy breach Control Families None selected Documentation Publication: https://doi.org/10.6028/NIST.AI.100-2e202
- 02 E2026 (Draft) Document History: 03/24/25: AI 100-2 E2025 (Final) Topics Security and Privacy advanced persistent threats , botnets , information sharing , intrusion detection & prevention , malware Technologies machine l

## ISO-AIMS — ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system

Source: https://www.iso.org/standard/81230.html

Resolved URL: https://www.iso.org/standard/81230.html

Edition/date: NEEDS VERIFICATION: proposed 2023 designation/title; official page inaccessible here. Verify edition, publication date and exact claims; no clause-level claims permitted.

Verification: `needs_verification`; HTTP result `HTTP Error 403: Forbidden`. SHA-256: `unavailable`.

Evidence needed: official publication metadata and supporting passage. Do not turn the proposed metadata into a verified teaching claim. Owner: content writer; author resolves access/edition under Q11.

## EU-ACT — EU AI Act; proposed legal identifier Regulation (EU) 2024/1689

Source: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng

Resolved URL: https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng

Edition/date: NEEDS VERIFICATION: official response empty. Verify full title, adoption/publication dates, amendments and phased applicability. No dates, coverage or compliance advice are asserted here.

Verification: `needs_verification`; HTTP result `202`. SHA-256: `unavailable_empty_response`.

Evidence needed: official publication metadata and supporting passage. Do not turn the proposed metadata into a verified teaching claim. Owner: content writer; author resolves access/edition under Q11.

## C2PA — C2PA Technical Specification 2.2

Source: https://spec.c2pa.org/specifications/specifications/2.2/specs/C2PA_Specification.html

Resolved URL: https://spec.c2pa.org/specifications/specifications/2.2/specs/C2PA_Specification.html

Edition/date: Version history section 5.2.1 dates 2.2 to May 2025; verified. Pinned for teaching, not claimed latest.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `e824c6e21a8e18b634f1b3c076760e1da87baf90bd96e83743b9fec44cb71a1e`.

Evidence excerpts (ellipses indicate selected surrounding text):

- shing 13.2. Digital Signatures 14. Trust Model 14.1. Overview 14.2. Identity of Signers 14.3. Validation states 14.4. Trust Lists 14.5. X.509 Certificates 15. Validation 15.1. Validation Process 15.2. Returning Validation Resu
- can be assessed based on a defined trust model . Included in this document is information about how to create and process a C2PA Manifest and its components, including the use of digital signature technology for enabling tampe
- ng principles: C2PA specifications SHOULD NOT provide value judgments about whether a given set of provenance data is 'good' or 'bad,' merely whether the assertions included within can be validated as associated with the underlying asset, correctly
- aking trust decisions in C2PA, our trust model , is the identity of the signer associated with the cryptographic signing key used to sign a claim in a C2PA Manifest. The claim signatures of C2PA Manifests, when combined with t
-  a thumbnail of the image and some cryptographic hashes that bind the photograph to the manifest. These assertions would then be listed in the Claim, which would be digitally signed and then the entire C2PA Manifest (see Figure 2, “Exa
- . 2.3.12. Hard binding One or more cryptographic hashes that uniquely identifies either the entire asset or a portion thereof. 2.3.13. Soft binding A content identifier that is either (a) not statistically unique, such as a fingerprint
-  signer upon which the fundamental trust model relies. 2.3.15. C2PA Trust List A C2PA-managed list of X.509 certificate trust anchors that issue certificates to hardware & software signers that use them to sign claims . 2.4. A
- riate. 5.2. Version History 5.2.1. 2.2 - May 2025 This version focuses on both technical and editorial changes to the specification to clarify some of the new features of 2.1, while addressing requests from implementers. The spec
- red_assertions with respect to the Trust Model Clarified terminology around "signer" and "claim generator", with respect to their roles Changes and improvements in various hard binding assertions Allow c2pa.hash.data to exclud
- . Improvements to the Validation & Trust Model sections Introduces the concepts of "well-formed" and "valid" C2PA Manifests Clarifies various aspects of the validation process Refined metadata handling removed the deprecated E

## FBI-SOCIAL — Criminals Use Generative Artificial Intelligence to Facilitate Financial Fraud

Source: https://www.ic3.gov/PSA/2024/PSA241203

Resolved URL: https://www.ic3.gov/PSA/2024/PSA241203

Edition/date: FBI IC3 alert I-120324-PSA, 2024-12-03; verified.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `12a716b39f1934b9f0cd2d6b3fb8c763164bf1173af009170cc829a7373706a4`.

Evidence excerpts (ellipses indicate selected surrounding text):

- to main Alert Number: I-120324-PSA December 3, 2024 Criminals Use Generative Artificial Intelligence to Facilitate Financial Fraud The FBI is warning the public that criminals exploit generative artificial intelligence ( AI ) to co
- e public recognition and scrutiny. AI-Generated Text Criminals use AI-generated text to appear believable to a reader in furtherance of social engineering, 2 spear phishing, 3 and financial fraud schemes such as romance, investment,
- ictitious social media profiles in social engineering, spear phishing, romance schemes, confidence fraud, and investment fraud. Criminals generate fraudulent identification documents, such as fake driver's licenses or credentials (la
- and payment in sextortion schemes. AI-Generated Audio, aka Vocal Cloning Criminals can use AI-generated audio to impersonate well-known, public figures or personal relations to elicit payments. Criminals generate short audio clips co
- tain access to bank accounts using AI-generated audio clips of individuals and impersonating them. AI-Generated Videos Criminals use AI-generated videos to create believable depictions of public figures to bolster their fraud schemes
- o create fraudulent identities for social engineering. Verify the identity of the person calling you by hanging up the phone, researching the contact of the bank or organization purporting to call you, and call the phone number direc
- ine-learning-based techniques. ↩ 2 Social engineering is the act of obtaining or attempting to obtain otherwise secure data by conning an individual into revealing secure information. ↩ 3 Spear phishing is a directed attempt to trick

## PACKAGE-STUDY — We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs

Source: https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen

Resolved URL: https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen

Edition/date: Title and 34th USENIX Security Symposium (USENIX Security 25), 2025, verified from the official presentation and citation record. Use existence-risk evidence, not general frequency claims.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `fac2f37d1b60e1e6b8c9d6de1b531d69e9293e2a5763c9d5f6e27a66df2068a0`.

Evidence excerpts (ellipses indicate selected surrounding text):

-  We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs | USENIX Back to USENIX Sign In Conferences Attend Registration Information Registration Discou
- Policies Code of Conduct Questions We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs Authors: Joseph Spracklen, Raveen Wijewickrama, and A H M Nazmus Sakib, University of Texas at
- the software supply chain: package hallucinations. These hallucinations, which arise from fact-conflicting errors when generating code using LLMs, represent a novel form of package confusion attack that poses a critical threa
- omprehensive evaluation of package hallucinations across different programming languages, settings, and parameters, exploring how a diverse set of models and configurations affect the likelihood of generating erroneous packag
- guages that we analyze for package hallucinations. Our findings reveal that that the average percentage of hallucinated packages is at least 5.2% for commercial models and 21.7% for open-source models, including a staggering
- this problem, we implement several hallucination mitigation strategies and show that they are able to significantly reduce the number of package hallucinations while maintaining code quality. Our experiments and findings high
- h and Murtuza Jadliwala}, title = {We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating {LLMs}}, booktitle = {34th USENIX Security Symposium (USENIX Security 25)}, year = {2025}, isbn = {9

## NIST-FORENSICS — NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response

Source: https://csrc.nist.gov/pubs/sp/800/86/final

Resolved URL: https://csrc.nist.gov/pubs/sp/800/86/final

Edition/date: August 2006, verified from the NIST publication record. Supports collection, examination, analysis, reporting and evidence handling.

Verification: `verified_selected_claims`; HTTP result `200`. SHA-256: `50e26f1b3086f86dfae40100d681a49d8db44cf4804122880213620f07a1b5ea`.

Evidence excerpts (ellipses indicate selected surrounding text):

-  SP 800-86, Guide to Integrating Forensic Techniques into Incident Response | CSRC You are viewing this page in an unauthorized frame window. This is a potential security issue, you are being redirected to https://csrc.ni
- IST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response Share to Facebook Share to X Share to LinkedIn Share ia Email Documentation Topics Date Published: August 2006 Author(s) Karen Kent (NIST) , Suza
- on performing computer and network forensics. The guide presents forensics from an IT view, not a law enforcement view. Specifically, the publication describes the processes for performing effective forensics activities and
- step guide for executing a digital forensic investigation or construed as legal advice. Its purpose is to inform readers of various technologies and potential ways of using them in performing incident response or troublesho
- on performing computer and network forensics. The guide presents forensics from an IT view, not a... See full abstract This publication is intended to help organizations in investigating computer security incidents and trou
- on performing computer and network forensics. The guide presents forensics from an IT view, not a law enforcement view. Specifically, the publication describes the processes for performing effective forensics activities and
- step guide for executing a digital forensic investigation or construed as legal advice. Its purpose is to inform readers of various technologies and potential ways of using them in performing incident response or troublesho
- ide full abstract Keywords FISMA ; Forensics ; Incident Response Control Families Audit and Accountability ; Configuration Management ; Contingency Planning ; Identification and Authentication ; Media Protection ; Physical
- Final) Topics Security and Privacy incident response Applications forensics Laws and Regulations Federal Information Security Modernization Act HEADQUARTERS 100 Bureau Drive Gaithersburg, MD 20899 X (link is external) facebook (link

## Claim boundaries

- OWASP 2025 supplies the ten named risk categories. Deck 05 introduces the map; deck 06 explains it. The source’s recommendations do not expand the approved curriculum. In particular, no prompt or tool-call logging is added to Security Operations.
- Prompt injection can enter through a user prompt or externally retrieved content. RAG does not by itself prevent it. Layered controls reduce consequences; a prompt instruction alone is not a security boundary.
- NIST AI 100-2 supports poisoning and privacy attack terminology. Do not equate every disclosure with proven extraction of training data. Use a labelled example with stated assumptions.
- The package-hallucination paper supports the risk that generated dependency names may not exist. Do not quote a universal prevalence or claim that every suggested package is malicious. Verify names, maintainers and provenance before installation.
- Model signatures can bind bytes to a trusted signing key. They do not establish safe model behavior, correct training data or truthful outputs.
- C2PA supports tamper-evident provenance assertions and signer validation. It does not establish the truth of depicted events. Missing credentials do not prove fabrication.
- AI triage is a proposed assisted workflow with human verification. No speed, accuracy or autonomous containment claim is made.
- Agent logs are records to preserve, authenticate and corroborate. A log records what the system reports; it is not proof of a human actor’s identity or intent. NIST SP 800-86 supports the general evidence process, not a claim that it defines AI-specific log schemas.

## EMV-RP — Practical EMV Relay Protection

Primary source: A.-I. Radu, T. Chothia, C. J. P. Newton, I. Boureanu and L. Chen, “Practical EMV Relay Protection,” 2022 IEEE Symposium on Security and Privacy (SP), pp. 1737–1756, DOI https://doi.org/10.1109/SP46214.2022.9833642.

Accepted version supplied at `/home/hermes/.hermes/cache/scratch/csci61-ai-spec/practical_emv_rp.pdf`. Project URL: https://practical_emv.gitlab.io/. Checked 2026-12-20. PDF SHA-256: `3067a2ef42962b9e93853e09a3b46a3f653b08eea65e020492387ba5fceceb6b`. The supplied PDF was readable; the project site's HTTPS certificate did not validate in this environment. The DOI registration at https://api.crossref.org/works/10.1109/SP46214.2022.9833642 confirmed authors, title, venue, May 2022 publication and pages. Sections I, all of IV (including IV-B, IV-D and IV-E), and IX Conclusions were read in full. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Primary evidence and qualification |
|---|---|---|
| EMV-01 | Express Transit permits payments at transport barriers without unlocking the iPhone. | I; IV opening. Describe the convenience and user-authentication boundary only. |
| EMV-02 | With a Visa card selected for transit, researchers made large ordinary contactless payments from a locked iPhone. | I; IV-B. The paper reports tests up to £1,000; use “large amount” unless the amount helps the risk discussion. This is a reported research observation, not a course measurement or a real-world incidence estimate. |
| EMV-03 | The researchers used their own cards. | IV-B, “Disclaimer”: “we used our own personal cards”. |
| EMV-04 | The paper rates the issue High severity. | IV-B: “Severity Score of 7.1 and a High Severity rating” using CVSS v3.1. Severity does not establish likelihood at scale. |
| EMV-05 | Mastercard on iPhone and Visa on Samsung Pay were not affected by the same ordinary-payment issue. | I; IV-B Mastercard comparison; IV-C Samsung comparison; IX. This supports technically feasible mitigation for the case, not immunity to every possible payment attack. |
| EMV-06 | Apple regarded the issue as serious and assigned responsibility for the fix to Visa. | IV-E reports a “serious security issue” and says Apple believed Visa “would be responsible”. These are exact excerpts of the researchers' reported speech, not a verbatim company transcript. |
| EMV-07 | Visa pointed to Apple Pay and suggested Apple was best placed to fix it. Its fraud-check argument was conditional. | IV-E: Visa “suggested Apple were best placed to fix the issues”; the paper reports checks applied when needed and a claim that fraud would eventually be stopped if it raised alerts. Do not strengthen this into guaranteed detection. |
| EMV-08 | Repeated large-value test payments were not blocked or flagged. | IV-E: “we were never blocked and flagged for fraud.” Attribute the observation to the researchers; it does not prove that detection never works elsewhere. |
| EMV-09 | Neither party had deployed a fix when the paper was written. | I: “At the time of writing neither side has implemented a fix”. The source establishes that historical status only. |
| EMV-10 | The paper supports feasible fixes on either side and formally evaluates them. | I; IV-D; IV-G. I states either proposed solution would limit relaying's impact; IV-G supports countermeasures for the ordinary-payment issue. The mechanics part (D03-10) states which checks the Tamarin analysis covers; Tamarin rule and lemma code is not reproduced. |
| EMV-11 | The paper advises iPhone owners to disable transit mode for Visa cards. | IV-E final sentence. Present as the paper's advice at the time, with later status unverified. |

The case uses this primary source for every technical and disclosure fact. The classroom interpretation of acceptance, mitigation, transfer and avoidance is not a claim that the paper reproduces either company's internal risk register or motives.

## VISA-BBC-2021 — Reported public risk argument

Secondary source: BBC, “Researchers find Apple Pay, Visa contactless hack,” 30 September 2021, https://www.bbc.com/news/technology-58719891. Checked 2026-12-20; HTTP `200`; SHA-256: `7cc93c43df9458df74e2eafb14ee0cb6ecf77b16244aa4a6ce179b778f5d6e16`. Verification: `verified_selected_claims`. Destination: D03 public statements only. Technical/disclosure facts use EMV-RP.

- VISA-01: BBC quotes Visa: “Variations of contactless fraud schemes have been studied in laboratory settings for more than a decade and have proven to be impractical to execute at scale in the real world”. Label this Visa's public assessment, as reported by BBC on that date, rather than an independently established probability.
- VISA-02: BBC attributes the following to **Apple**: “In the unlikely event that an unauthorised payment does occur, Visa has made it clear that their cardholders are protected by Visa's zero liability policy”. This supports a reported protection argument, not a direct Visa quotation or verified policy terms. Preserve that attribution in slides and companion.
- University of Birmingham/Surrey 2021 release corroboration was not obtained: attempted public release paths returned 404 and search access did not identify a readable canonical release. No unavailable release is represented as a verified source or cited for a claim. BBC supplies the verified secondary statements above.

### Case evidence limits

Post-paper vulnerability/fix status is `unverified`; do not describe the issue as currently live or fixed. Section IV-E supplies reported positions rather than verbatim company quotations. Direct Visa confirmation of the quoted zero-liability wording was not obtained. No source here establishes a numerical likelihood, actual fraud payout, universal reimbursement conditions or specific chargeback allocation.

Fraud detection is a reported control claim, with the researchers' test observations stated alongside it. Dispute handling and remote lock remain **classroom control candidates**: their operation and effectiveness for this issue are not verified by the permitted case evidence. Zero-liability/chargebacks illustrate financial transfer, not elimination of the vulnerability or every cardholder loss. Time, stress, disputed charges, changing likelihood and divided ownership are analytical considerations, not measured outcomes or inferred motives. These limitations bound the content; they do not require a new production decision. Q11 continues to cover source evidence needed for any stronger future claim.

## NIST-IAM — Account and privilege management

Source: NIST SP 800-53 Revision 5, *Security and Privacy Controls for Information Systems and Organizations*, https://doi.org/10.6028/NIST.SP.800-53r5; PDF https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf.

Checked 2026-12-20; HTTP `200`; SHA-256: `fc63bcd61715d0181dd8e85998b1e6201ae3515fc6626102101cab1841e11ec6`. Verification: `verified_selected_claims`. Cite Revision 5 and the identified controls; no claim that this is the latest release.

- AC-2 (printed p. 19): requires creating, enabling, modifying, disabling and removing accounts under policy; notifications for termination, transfer and changed need-to-know; account review at an organization-defined frequency; alignment with personnel termination and transfer. Supports the joiner/mover/leaver explanation, provisioning/deprovisioning and periodic access reviews.
- AC-6 and AC-6(1), (2), (5) (pp. 36–37): least privilege, approved access to security functions, ordinary accounts for nonsecurity functions and restricted privileged accounts. Supports conceptual PAM and continuing access authorization, not a particular vendor product.
- AC-6(7) (p. 38): “validate the need for such privileges” and “Reassign or remove privileges, if necessary”. Supports access recertification and removal when continued need cannot be established. Review intervals are organization-defined; no universal cadence is taught.

## SAML-CORE — SAML 2.0 assertions and roles

Source: OASIS, *Assertions and Protocols for the OASIS Security Assertion Markup Language (SAML) V2.0*, OASIS Standard, 15 March 2005, https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf.

Checked 2026-12-20; HTTP `200`; SHA-256: `dc0890f88bfe862c9b39672bed76e2dcb0bedb03491cc41c161aea472b0468ab`. Verification: `verified_selected_claims`.

Section 2, “SAML Assertions,” explains an asserting identity provider and relying service providers using assertions to control access. It identifies authentication statements (method/time), attribute statements and authorization-decision statements (grant/deny for a resource). This supports the conceptual role/assertion comparison in D04-07. The application still applies its access policy; the deck does not imply every SAML deployment uses every statement type.

## OAUTH2 — OAuth 2.0 authorization

Source: D. Hardt (ed.), RFC 6749, *The OAuth 2.0 Authorization Framework*, October 2012, https://www.rfc-editor.org/rfc/rfc6749.txt.

Checked 2026-12-20; HTTP `200`; SHA-256: `f204fc8661d6c92d2ec6e0b54808f961a9ad26e792f57f312d9528335519bd71`. Verification: `verified_selected_claims`.

Sections 1 and 1.1 define limited delegated access, resource owner, client, authorization server and resource server. Section 1.4 calls an access token a representation of authorization with particular scopes/durations, enforced by the resource and authorization servers; its format can vary and is usually opaque to the client. These sections support D04's role comparison and the caveat that an access token need not be a JWT. OAuth alone does not specify end-user authentication for the client; OIDC-CORE supplies that added layer. This is a conceptual reference, not an implementation prescription for every flow in the 2012 RFC.

## OIDC-CORE — OpenID Connect authentication

Source: OpenID Foundation, *OpenID Connect Core 1.0 incorporating errata set 2*, 15 December 2023, https://openid.net/specs/openid-connect-core-1_0.html.

Checked 2026-12-20; HTTP `200`; SHA-256: `4d016752a645e8a3c259baa4173b5a90cb6c82898ce868fc8444adde262a5aed`. Verification: `verified_selected_claims`.

Abstract and Sections 1.2–1.3 distinguish the OpenID Provider that authenticates the end user and the relying-party client that consumes authentication/identity claims. Section 2 defines the ID Token as a JWT containing claims about authentication and possibly other requested claims. Section 3.1.2.1 permits use of existing authentication under stated conditions, supporting the conceptual SSO explanation. An ID Token is not interchangeable with an access token or a grant of every application permission. Link the JWT representation forward to 05.

## OWASP-AGENCY — Relocated agent permissions and approval

Source: OWASP LLM06:2025 Excessive Agency, https://genai.owasp.org/llmrisk/llm062025-excessive-agency/.

Checked 2026-12-20; HTTP `200`; SHA-256: `6e5d658a91141b96e225bf9ea70edaf96eeb1ac3b7fa65a7b9332ac1b61ecbc7`. The page is labelled 2025; newer navigation is not an edition claim. Verification: `verified_selected_claims`.

“Prevention and Mitigation Strategies” items 1–4 limit extensions, functionality and permissions; item 6 requires human approval before high-impact actions; item 7 places authorization in downstream systems under complete mediation. These support D06-B04/B06 and D06-06/D06-08. OWASP-INJECTION additionally supports separating untrusted external content, and OWASP-OUTPUT supports validating/encoding model output before use. Apply 04's zero-trust principle by checking model output independently; do not call context labels or prompt wording an enforceable boundary.

R08 moves the existing D04 OWASP source occurrences to the corresponding D06 occurrences. 04 has no AI source assignment; the four outcomes remain in 06 with their backward reference. The source's additional recommendations do not add new course topics.

## BASE-04 / BASE-08 — IAM source dispositions

Static Bento JSON text was checked 2026-12-20 without rendering. BASE-04/p36 begins “Secure Access”; p38 covers the reference monitor; p41–p48 identify the preserved security/access models; p49's text concerns SFA/MFA but is titled “Classification Levels — Objects”; p50 repeats p39's subject/privilege text. BASE-08/p49 includes SSO among remote-access topics and p50 includes PAM beside VPNs. Their baseline hashes remain those in `baseline-inventory.csv`. This verifies the location and wording of source content, not inherited factual correctness.

R09/R10 authorize the SSO/PAM move to 04, the MFA title correction and consolidation of duplicate meaning. Keep both p39/p50 identities in the preservation map. Retain other networking topics for the future 09 owner; its change is untouched.

## NIST-CSCRM — Cybersecurity supply chain risk management

Source: J. Boyens, A. Smith, N. Bartol, K. Winkler, A. Holbrook and M. Fallon, NIST SP 800-161 Revision 1 Update 1, *Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations*, May 2022, includes updates as of 1 November 2024, https://doi.org/10.6028/NIST.SP.800-161r1-upd1; record https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final; PDF https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-161r1-upd1.pdf.

Checked 2026-12-20; record and PDF HTTP `200`. PDF SHA-256: `d2bacbf4053adbbe11628f74f071077d8fd59ba99754a3aab34d7813c1cb3d40`; record SHA-256: `a1fd625f209e7f37cecc125b1e55d06da971c2659acbbb2c76e20e46fec003cb`. The NIST record shows the original Revision 1 (5 May 2022) as withdrawn on 1 November 2024 and superseded by this update; cite `SP 800-161r1-upd1`. Page numbers are printed pages. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| SCRM-01 | Supply-chain cybersecurity risk is the potential for harm or compromise arising from suppliers, their supply chains, and their products or services. Threats can exploit weaknesses in what is delivered or in the supply chain itself. | Section 1, pp. 1–2. Section 1 uses “suppliers, developers, system integrators, external system service providers, and other ICT/OT-related service providers” for the parties; the deck may call them vendors and service providers. |
| SCRM-02 | Risk can come from beyond direct suppliers. A disruption at a supplier several tiers down can affect the acquirer, and a vendor's access to an organization's systems can become a path to a breach. | Section 1, pp. 1–2: unnamed examples of a ransomware disruption “three tiers down” and a breach “tied to an HVAC vendor with access”. Present them as general patterns; no named incident is taught from this source. “Fourth party” is the lecture's name for a supplier's own supplier; NIST says “sub-tier” suppliers and contractors and asks for controls to be flowed down to them (Section 1.4.3, p. 6; Appendix A). |
| SCRM-03 | Organizations have limited visibility into how acquired technology is built and delivered. Software commonly includes smaller components from multiple tiers, and known-vulnerable components can go undetected inside larger products. | Abstract; Section 1, p. 2. Supports dependencies as attack surface; no prevalence figure is taught. |
| SCRM-04 | Developers often hold privileged access, and outsourcing reduces the acquirer's visibility into and control of outsourced functions. Agreements set out responsibilities between the parties. | Appendix A.1.1.1, p. 66; Section 1.5.1, p. 10. Supports “access granted to third parties” as attack surface. |
| SCRM-05 | Before onboarding: carry out due diligence and a supplier risk assessment, evaluate bidders against security criteria, and assess the product or service before deployment. | Section 3.1.2, pp. 40–41. The initial due-diligence assessment is not exhaustive (p. 41). |
| SCRM-06 | Contracts and service-level agreements carry the security requirements. They can define audit-information coordination, supplier audits, the end of the relationship and termination when a risk cannot be brought within acceptable levels. | Section 3.1.2, p. 41 (termination provisions); Appendix A.2.3 AC-24, p. 76 (service-level agreements); A.2.5 AU-1 and AU-16, pp. 80 and 83 (supplier audits; contract language on audit information); A.2.19 SA-9(3) items g–h, p. 142 (contract completion and safe termination). “Right to audit” is the lecture's name for these audit provisions; NIST does not use the phrase. |
| SCRM-07 | After the contract starts, monitor for changes in the supplier, the product and the environment, and reassess when they change. | Section 3.1.2, p. 41; Section 3.6, p. 55 (“continuously monitoring suppliers”); Appendix G.2.4, p. 291 (ongoing monitoring and reassessment triggers). |
| SCRM-08 | At offboarding, revoke supplier access promptly, have credentials returned, and plan a secure termination that includes removing data. | Appendix A.2.3 AC-3(8), p. 71; A.2.19 SA-9(3) h, p. 142. |
| SCRM-09 | Regardless of who performs an outsourced service, the acquirer remains ultimately responsible and accountable for the resulting risk to its systems and data. | Appendix A.1.1.1, p. 66, quoted: “the acquirer is ultimately responsible and accountable for the risk to the enterprise’s systems and data that result from the use of these services.” This statement covers outsourced services; extending it to every transfer is the lecture's interpretation (see RISK-01). |
| SCRM-10 | Supply-chain risk responses combine acceptance, avoidance, mitigation, transfer and sharing; an enterprise may share part of its risk with a supplier through contract terms. | Appendix G, Task 3-2, p. 283; Appendix H glossary, “risk response”, p. 295. |

## NIST-SSC — Software supply chain attacks

Source: R. Chandramouli, F. Kautz and S. Torres-Arias, NIST SP 800-204D, *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*, February 2024, https://doi.org/10.6028/NIST.SP.800-204D; record https://csrc.nist.gov/pubs/sp/800/204/d/final; PDF https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf.

Checked 2026-12-20; HTTP `200`. PDF SHA-256: `74e404d98c9dd74722b678246e5127ffeede71c4b80d0c631c995650128174e8`; record SHA-256: `3e621f7a6f494f6421234e45bb30ac227bedf6c783ba90f3dbb5268e1f364de9`. Printed pages. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| SSC-01 | The software supply chain includes writing code, managing dependencies, and building, packaging and delivering software. Attacks can subvert or insert a step, steal build-system credentials to sign malicious software, or cause naming collisions between packages. | Section 2.1, p. 4. General terms only. |
| SSC-02 | Supply-chain attacks are attractive because they enter through legitimate channels such as software updates and spread widely through implicit trust in those channels. | Section 2.2, pp. 4–5. The section names two incidents; the deck keeps illustrations unnamed, and the author shares specific incidents in class. |
| SSC-03 | A supply-chain attack compromises an artifact, step or actor, propagates through the chain and is then exploited against downstream consumers. A defect differs from an attack by intent. | Sections 2.4.1–2.4.2, pp. 6–7. |
| SSC-04 | Attack vectors include malware, ingested libraries and dependencies, social engineering of developers, and network or physical attacks. Targets include source code, credentials, signing keys and build systems. The provenance of ingested components needs checking. | Sections 3.1.3–3.1.4, p. 9. The forward links to 05 (package verification) and 06 (model and data supply chain) rely on those decks' own sources (PACKAGE-STUDY, OWASP-SUPPLY, NIST-AML). |

## NIST-RISK — Risk transfer limits

Source: Joint Task Force Transformation Initiative, NIST SP 800-39, *Managing Information Security Risk: Organization, Mission, and Information System View*, March 2011; record https://csrc.nist.gov/pubs/sp/800/39/final; PDF https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-39.pdf.

Checked 2026-12-20; HTTP `200`. PDF SHA-256: `cf680760d171fc590396c1d98eef184af96efa971ef9880830cd2912ea1a54a8`; record SHA-256: `98ec8b402af00dc96898ae05ece4b9017a8d081e01a6b05bede758184963bb75`. The record lists no withdrawal; no later edition is claimed. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| RISK-01 | Insurance is an example of risk transfer. Transfer “reduces neither the likelihood of harmful events occurring nor the consequences in terms of harm”. Suppliers and service providers are external risk relationships to which risk can be transferred or from which it can be imposed. | Section 3.3, “Risk Sharing or Transfer”, p. 43; Section 2.1, pp. 7–8. SP 800-39 also describes transfer as shifting “responsibility or liability”. The lecture's statement that transfer moves cost but not accountability therefore rests on SCRM-09 for outsourced services, the Visa case's transfer limits (D03-07) and this harm statement. Label it lecture interpretation, not a quotation from SP 800-39. |

### Vendor-risk evidence limits

The illustrations stay general and unnamed. Named incidents that appear in these sources are not taught from them, and no incidence, prevalence or cost figure is taught. Contract and insurance terms vary; no specific clause, SLA value, audit frequency or insurance coverage is presented as standard. NIST's federal-acquisition context (FASCSA, Executive Order 14028) is not taught as a legal duty for other organizations. The lecture's terms for NIST's concepts are its own: vendor for supplier or service provider, fourth party for a sub-tier supplier, right to audit for supplier-audit provisions, and offboarding for the end of the relationship with access revocation and data removal.

## R17 cryptography sources — 07 Classical and Symmetric Cryptography and 08 Asymmetric Cryptography and Cryptographic Implementation

Checked 2026-12-20 through bounded public HTTP reads, for the R17 re-plan of 07 and 08. Each record gives the resolved location, the HTTP result, the SHA-256 of the response bytes and the claims the decks may teach from it. Claim IDs are cited in `orchestration/verification-map.csv` and in the deck addenda (`content-pack/decks/07-classical-symmetric-cryptography.md`, `content-pack/decks/08-asymmetric-cryptography.md`, `content-pack/decks/08-pqc-background.md`). Page numbers are the source's printed pages unless marked “PDF p.”. These are planning reads. Every claim is re-read at production freeze, and every number shown as program output comes from the build-time notebook run (D07-10, D08-03), not from these records.

Status values: `verified_selected_claims` (the listed claims were read in the source); `verified_abstract_only` (only the author's or publisher's abstract page was read); `draft` (the source is a public draft; teach it as a proposal with its date); `unverified` (could not be read; nothing may be taught from it until verified).

### Classical foundations

#### KERCKHOFFS — Kerckhoffs's principle

Source: Auguste Kerckhoffs, “La cryptographie militaire”, *Journal des sciences militaires*, vol. IX, January 1883, pp. 5–38; scan hosted by Fabien Petitcolas, https://www.petitcolas.net/kerckhoffs/crypto_militaire_1.pdf. HTTP `200`; SHA-256 `ffe04e2c1e700993bcd18d1bd8d5a0818792da8be348282ff3c9f14edb15e9fc`. Verification: `verified_selected_claims` (scan of the original French text; the decks give an English paraphrase).

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| KERCK-01 | A cipher system must not need to be kept secret; it must be able to fall into the enemy's hands without harm. Security rests on the key. | Second of six requirements, PDF p. 10 (journal p. 12): « Il faut qu'il n'exige pas le secret, et qu'il puisse sans inconvénient tomber entre les mains de l'ennemi ». The old deck's “Auguste Kerckhoff” is corrected to Kerckhoffs. The slide quotation “secure even if everything about the system, except the key, is public knowledge” is a later paraphrase and is labelled as one. |

#### SHANNON — Communication theory of secrecy systems

Source: C. E. Shannon, “Communication Theory of Secrecy Systems”, *Bell System Technical Journal* 28(4), 656–715, 1949, https://doi.org/10.1002/j.1538-7305.1949.tb00928.x; copy read at https://pages.cs.wisc.edu/~rist/642-spring-2014/shannon-secrecy.pdf. HTTP `200`; SHA-256 `a5d14830f62a4dbfe92d32a86077d7a5ee30c70c76588618f9c7b15505ca8f23`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| SHAN-01 | Shannon assumes “the enemy knows the system being used”: the family of transformations and the key probabilities. | PDF p. 7. The old `p52` wording (“assume the adversary has your ciphertext and knows your algorithm”) is a paraphrase and is labelled as one. |
| SHAN-02 | Perfect secrecy means the intercepted ciphertext leaves the probabilities of the possible messages unchanged. It is possible but needs at least as many keys as messages, so key must be generated as fast as message. | Introduction summary, PDF p. 4. Supports the one-time pad's security and its key-length cost. |
| SHAN-03 | Diffusion dissipates the plaintext's statistical structure over long stretches of ciphertext; confusion makes the relation between the key and the ciphertext statistics complex. Both frustrate statistical analysis. | pp. 708–710 (PDF pp. 53–54). The deck explains AES's rounds as a modern use of both ideas; that link is lecture interpretation. |

#### HAC — Handbook of Applied Cryptography

Source: A. J. Menezes, P. C. van Oorschot and S. A. Vanstone, *Handbook of Applied Cryptography*, CRC Press, 1996 (5th printing 2001), chapters released by the authors at https://cacr.uwaterloo.ca/hac/. Chapter 1: HTTP `200`, SHA-256 `5de3d24deb279f5bc7669a90742876d2807200eabc9195bb6e8714b400b0532a`. Chapter 7: HTTP `200`, SHA-256 `d8eb02f9aeb407f9fddf8bc9df00bc556b62b981e05a5fceb3d380eb9c3c6fed`. Chapter 9: HTTP `200`, SHA-256 `f203be51f8ddd0c2272c4a57130ea80f53e5fb8c7610ca879d20f9fe0c4a5c7e`. Depth reference; the chapter files are licensed for personal copies only, so nothing is reproduced. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| HAC-1 | Attack models on encryption: ciphertext-only (only ciphertext is observed), known-plaintext (plaintext–ciphertext pairs are known), chosen-plaintext (the attacker chooses plaintexts and receives their ciphertexts) and chosen-ciphertext (the attacker chooses ciphertexts and receives their plaintexts). A scheme broken by a ciphertext-only attack is completely insecure. | §1.13.1 (ch. 1, PDF p. 42). NIST's glossary has no definition pages for these terms (two returned HTTP `404`; two list only abbreviations). |
| HAC-7 | Linear cryptanalysis is a known-plaintext attack; differential cryptanalysis is “primarily a chosen-plaintext attack” and one of the most general tools against iterated block ciphers. | Ch. 7, Note 7.91 (PDF p. 37). Resolves the old `p54` diagram's “?” labels (Q6). |
| HAC-9a | A MAC is a family of functions parameterized by a secret key. | Ch. 9, Definition 9.7 (PDF p. 6). |
| HAC-9b | Parity bits, checksums and CRCs detect accidental errors. They are non-cryptographic: they use no secret key, and anyone can compute a matching value for altered data (CRCs are linear codes). | Ch. 9, §9.6.4 and Example 9.80, pp. 363–364. Corrects old `p26`, which listed them as MACs. |

### Symmetric ciphers

#### NIST-AES — AES

Source: NIST FIPS 197-upd1, *Advanced Encryption Standard (AES)*, published 26 November 2001, updated 9 May 2023, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197-upd1.pdf. HTTP `200`; SHA-256 `62c86eb567f13edb8f71826e985da870b04ef6381634f303cdb16e84d47becd1`. History: NIST AES Development page, https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines/archived-crypto-projects/aes-development, HTTP `200`, SHA-256 `cd588d580cabc166d23790bf106aff8ac700658115266d535a04bea101dca59d`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| AES-01 | AES is a block cipher on 128-bit (16-byte) blocks with 128-, 192- or 256-bit keys and 10, 12 or 14 rounds; each round applies SubBytes, ShiftRows, MixColumns and AddRoundKey. | FIPS 197-upd1 §§4–5 (Nr definition, PDF p. 12). Concept level only. |
| AES-02 | History: NIST announced fifteen candidates in August 1998; the finalists were MARS, RC6, Rijndael, Serpent and Twofish; Rijndael was selected on 2 October 2000 and published as FIPS 197 on 26 November 2001. | AES Development page. This one history line replaces the old `p12` list; Blowfish and RC4/RC5 are not described as AES candidates. |

#### NIST-MODES — Block cipher modes

Source: M. Dworkin, NIST SP 800-38A, *Recommendation for Block Cipher Modes of Operation: Methods and Techniques*, December 2001, https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf. HTTP `200`; SHA-256 `66821162de1e7130c5fb5eedb22140d8d6d013ec51af4550bb095c2a9481a00e`. Record https://csrc.nist.gov/pubs/sp/800/38/a/final (SHA-256 `59b5ddc121b81d8bb3b20e6fdc4cf8563fc7f9659ea740187a4b9e2053f022f3`). Draft revision: NIST SP 800-38A Rev. 1 (Initial Public Draft), 9 December 2026, comments due 29 January 2027, https://csrc.nist.gov/pubs/sp/800/38/a/r1/ipd, HTTP `200`, SHA-256 `191bcc46928cb1a3deb4cf5669a89f07f52e037c86dd0314cff3e73711d8be7b`. Verification: `verified_selected_claims`; MODES-04 is `draft`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| MODES-01 | CTR mode requires every counter block to be distinct across all messages encrypted under a key. | §6.5 (PDF p. 22). |
| MODES-02 | Bit errors: in CTR, a flipped ciphertext bit flips the same plaintext bit and nothing else. In CBC, a flipped bit in a ciphertext block garbles that block's decryption and flips the same bit position in the next block's plaintext. ECB and CTR errors stay within their block. | Appendix D (PDF p. 28). Basis of the CBC bit-flip and CTR malleability demonstrations; a flipped IV bit flips only the same bit of the first plaintext block. |
| MODES-03 | ECB encrypts each block independently under the same key, so equal plaintext blocks give equal ciphertext blocks. | §6.1. The image demonstration (Q28) shows the consequence. |
| MODES-04 | Draft (December 2026): Rev. 1 would limit ECB approval to uses that other NIST standards or guidelines specifically allow, clarify IV and counter-block requirements, and add guidance on the importance of authentication. | Rev. 1 ipd announcement. Teach as a proposal with its date; recheck its status at production freeze. SP 800-131A Rev. 3 ipd (NIST-TRANS-03) also proposes retiring ECB for confidentiality. |

#### NIST-GCM — Galois/Counter Mode

Source: M. Dworkin, NIST SP 800-38D, *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*, November 2007, https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf. HTTP `200`; SHA-256 `d99f3921ccebca049e7522426553aba071dae14ec3d5b6041e8c111a6cb57bba`. Record https://csrc.nist.gov/pubs/sp/800/38/d/final (SHA-256 `5a7730ecbe38b7e2315ddf2983516ec442413b0b990d584019f68485a345c45e`; planning note of 6 March 2024: NIST has decided to revise it). Supporting: A. Joux, “Authentication Failures in NIST version of GCM”, comment to NIST, https://csrc.nist.gov/csrc/media/projects/block-cipher-techniques/documents/bcm/comments/800-38-series-drafts/gcm/joux_comments.pdf, HTTP `200`, SHA-256 `ec10522f50463213e20fae55ffbab903b3585dc7d1f3dcd4cdf76153124edd0e`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| GCM-01 | GCM's security depends on IVs never repeating under a key; a breach of this requirement “may compromise the security assurance almost entirely”. | §3 and §8, PDF p. 10. |
| GCM-02 | CTR ciphertext is malleable: flipping ciphertext bits flips the corresponding plaintext bits. GCM adds authentication to stop altered ciphertext from being accepted. | Appendix A. Supports the CTR malleability and GCM tamper demonstrations. |
| GCM-03 | If a GCM IV repeats under a key, an adversary is likely to recover the hash subkey and can then forge ciphertexts with valid tags; GCM then inherits CTR's malleability. | Appendix A; Joux, abstract. The deck demonstrates only the keystream XOR leak; tag forgery is explained, not coded. |

#### RFC-7465 — RC4 prohibited in TLS

Source: A. Popov, RFC 7465, *Prohibiting RC4 Cipher Suites*, February 2015, https://www.rfc-editor.org/rfc/rfc7465.txt. HTTP `200`; SHA-256 `0c619db38176f199f739dc696a2d3faabbe658ee82d59621c6d040d0b7cce2dd`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| RC4-01 | RC4 has long-known weaknesses; cryptanalysis exploiting biases in its keystream recovers repeatedly encrypted plaintexts. TLS clients and servers must never negotiate RC4 cipher suites. | §1–§2. The RFC's attack figures (2^26 sessions or 13×2^30 encryptions, 2015) may be quoted with that date. Lab 05 implements RC4; the deck does not demonstrate a bias attack. |

#### RFC-8439 — ChaCha20 and Poly1305

Source: Y. Nir and A. Langley, RFC 8439, *ChaCha20 and Poly1305 for IETF Protocols*, June 2018, https://www.rfc-editor.org/rfc/rfc8439.txt. HTTP `200`; SHA-256 `25bef70fbf7a07ff45c2fe4cb7c6ce954eac687413d8610603268b4e4415324c`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| CHACHA-01 | ChaCha20 is a stream cipher producing a keystream from a 256-bit key, a 96-bit nonce and a block counter; ChaCha20-Poly1305 combines it with the Poly1305 MAC as an AEAD. | §2.3–§2.8. |
| CHACHA-02 | Nonce uniqueness is the most important security consideration. A repeated nonce repeats both the keystream and the one-time Poly1305 key, revealing the XOR of the plaintexts. | §4. |
| CHACHA-03 | ChaCha20 was designed to be easy to implement in constant time to avoid side-channel vulnerabilities. | §4. |

#### RFC-8446 — TLS 1.3 cipher suites

Source: E. Rescorla, RFC 8446, *The Transport Layer Security (TLS) Protocol Version 1.3*, August 2018, https://www.rfc-editor.org/rfc/rfc8446.txt. HTTP `200`; SHA-256 `47871bc8820a2c3b6ea89f061055577058862cf543686b82d10131239702b3bd`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| TLS13-01 | TLS 1.3 defines only AEAD cipher suites: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305, AES-128-CCM and AES-128-CCM-8. | Appendix B.4. Supports the “which mode?” table and the 08 handoff to 09. |

#### RFC-5652 — PKCS#7 padding

Source: R. Housley, RFC 5652, *Cryptographic Message Syntax (CMS)*, September 2009, https://www.rfc-editor.org/rfc/rfc5652.txt. HTTP `200`; SHA-256 `dbd209ae7844031f51722c4d9e2d1fa3fff3081319851d581f914f5f0147f918`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| PAD-01 | The input is padded with k − (l mod k) octets, each of that value; an input that already fills a block gains a whole block of padding, so removal is unambiguous. | §6.3, p. 27. Padding-oracle attacks are named in the notes as a consequence of badly checked padding, without a demonstration. |

#### NIST-TRANS — Algorithm transitions

Sources: E. Barker and A. Roginsky, NIST SP 800-131A Rev. 2, *Transitioning the Use of Cryptographic Algorithms and Key Lengths*, March 2019, https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf, HTTP `200`, SHA-256 `5c81a1095e0eee35ce0e627b8cc672c1c2239367b0de9bb53d7271c9ab9d7d27`. SP 800-131A Rev. 3 (Initial Public Draft), 21 October 2024, https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar3.ipd.pdf, HTTP `200`, SHA-256 `5ffdb907e0e2375901151579422a370b655e131223a2588ea418c5df1dea6e7f`; record https://csrc.nist.gov/pubs/sp/800/131/a/r3/ipd (SHA-256 `be6dce22a99a670bfaa4dc0d08a02e6c869297a8a53b6bb2e2b155c9262c6e8b`) still lists it as a draft on 2026-12-20. FIPS 46-3 record, https://csrc.nist.gov/pubs/fips/46-3/final, HTTP `200`, SHA-256 `2caf258ff2b2115ce2b622fed1b24154c49001e6618eeb8dfd0e335b3a1f0e20`. NIST news, “NIST Retires SHA-1 Cryptographic Algorithm”, 15 December 2022, https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm, HTTP `200`, SHA-256 `77d1005d1837d46169bebadd6abc9f4d16d8a4401f5bb6106237516e1fde724b`. Verification: `verified_selected_claims`; NIST-TRANS-03 is `draft`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| TRANS-01 | DES (FIPS 46-3) was withdrawn on 19 May 2005. Under SP 800-131A Rev. 2, two-key TDEA encryption is disallowed and three-key TDEA encryption is disallowed after 2023; TDEA decryption remains for legacy use. AES-128, -192 and -256 are acceptable. | FIPS 46-3 record; SP 800-131A Rev. 2 §2, Table 1, p. 5 (PDF p. 13). Replaces the old `p12` “DES – 3DES – withdrawn” line and supports the `upgrade` table. |
| TRANS-02 | NIST announced in December 2022 that SHA-1 should be phased out by 31 December 2030 in favour of SHA-2 and SHA-3. | NIST news item. |
| TRANS-03 | Draft (October 2024): Rev. 3 would retire ECB for confidentiality and deprecate SHA-1 and 224-bit hashes through 2030, disallowing them afterwards. It states that AES-128, -192 and -256 “will remain secure for the foreseeable future” even with quantum computers. | Rev. 3 ipd, Note to Reviewers; §1, PDF p. 14; §2, footnote 4, PDF p. 15. Teach as a proposal with its date. |

#### SHA1-COLLISION and RFC-6151 — SHA-1 and MD5 collisions

Source: M. Stevens, E. Bursztein, P. Karpman, A. Albertini and Y. Markov, “The first collision for full SHA-1”, CRYPTO 2017; IACR ePrint 2017/190, https://eprint.iacr.org/2017/190. HTTP `200`; SHA-256 `be5b67c0c81451f590b72a9eb0e55c6d9b25abd38e96c03c6e4c228ebbfb4fd6`. Verification: `verified_abstract_only` for SHA1-01; `verified_selected_claims` for MD5-01.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| SHA1-01 | A collision for full SHA-1 was published in 2017. | ePrint title and record. |
| MD5-01 | MD5 is no longer acceptable where collision resistance is required, such as digital signatures; by 2007 collisions could be found in seconds on a PC, and collision attacks were applied to X.509 certificates. New designs should not use HMAC-MD5. | RFC 6151 §2 and §2.1 (S. Turner and L. Chen, *Updated Security Considerations for the MD5 Message-Digest and the HMAC-MD5 Algorithms*, March 2011, https://www.rfc-editor.org/rfc/rfc6151.txt, HTTP `200`, SHA-256 `4e5599d99a0d335560c0a47a959e91469ee47d49edcd224aa2b7b0b0a6b8588d`). With SHA1-01 this supports “MD5 and SHA-1 have practical collision attacks”. |

### Hashes, MACs and passwords

#### NIST-SHS — Secure Hash Standard

Source: NIST FIPS 180-4, *Secure Hash Standard (SHS)*, August 2015, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf. HTTP `200`; SHA-256 `0455b406d89648d20cbde375561e19c245b9815e894164c2670772e3d54deb82`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| SHS-01 | SHA-256 produces a 256-bit digest. The message is padded with a 1 bit, zeros and its 64-bit length, then processed block by block, and the final hash value is the last chaining value. | §§5.1.1, 6.2. The iterated structure is what makes length extension possible (BCK-02). The empty-string digest `e3b0c442…` is checked against the build run. |

#### NIST-HMAC, RFC-2104 and BCK-1996 — HMAC and length extension

Sources: NIST FIPS 198-1, *The Keyed-Hash Message Authentication Code (HMAC)*, July 2008, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.198-1.pdf, HTTP `200`, SHA-256 `67661ba1407b391c799ff407471de18f36697af51d78a777e817c067ac30da23`. H. Krawczyk, M. Bellare and R. Canetti, RFC 2104, *HMAC: Keyed-Hashing for Message Authentication*, February 1997, https://www.rfc-editor.org/rfc/rfc2104.txt, HTTP `200`, SHA-256 `64d5245a9101929025336e470e3737f118704001249d503c85a86e19fe9fbb01`. M. Bellare, R. Canetti and H. Krawczyk, “Keying Hash Functions for Message Authentication”, CRYPTO '96, full version at https://cseweb.ucsd.edu/~mihir/papers/kmd5.pdf, HTTP `200`, SHA-256 `69013ff255612c4f18e9ea07a7a9dd46a3ee8b71553650292777d2774c2046ad`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| BCK-01 | HMAC is a MAC that uses a secret key with a hash function; a MAC is the cryptographic checksum this produces. | FIPS 198-1 §2 definitions; RFC 2104 §1–§2. |
| BCK-02 | In the “prepend-only” construction MAC_k(x) = H(k ∥ x), anyone who knows MAC_k(x) can compute MAC_k on an extension of x by continuing the hash from that value, without knowing k. HMAC's outer hash application prevents this. | BCK-1996 §6, “The extension attack”, pp. 16–17. The demonstration's padding (“glue”) follows SHS-01. |

#### NIST-PBKDF, RFC-7914 and OWASP-PASSWORD — Password storage

Sources: M. Sönmez Turan, E. Barker, W. Burr and L. Chen, NIST SP 800-132, *Recommendation for Password-Based Key Derivation, Part 1*, December 2010, https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-132.pdf, HTTP `200`, SHA-256 `ddeb9007f37f952744f3ce177f1c8cd09f6ad7600786c1713d2bbfc0f2ed6a89`. C. Percival and S. Josefsson, RFC 7914, *The scrypt Password-Based Key Derivation Function*, August 2016, https://www.rfc-editor.org/rfc/rfc7914.txt, HTTP `200`, SHA-256 `df55932f8b6a5d271f36a634d91a25903724e189ba6c120bf7257cd47f10b197`. OWASP, *Password Storage Cheat Sheet*, https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html, HTTP `200`, SHA-256 `5d377e5ee5ebe8b87a0d92424489ba671e2bb11fb40bd0b7db39714c8f03cc33` (living document; recheck at freeze). Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| PW-01 | PBKDF2 uses a salt whose randomly generated part is at least 128 bits, and an iteration count that sets the cost of each guess. | SP 800-132 §5.1–§5.2 (PDF p. 10). |
| PW-02 | scrypt is a password-based KDF designed to need large amounts of memory, which makes large-scale custom-hardware attacks costly. | RFC 7914, Abstract (“based on memory-hard functions”) and §2. |
| PW-03 | Current OWASP guidance: Argon2id (19 MiB, 2 iterations, parallelism 1); otherwise scrypt with N = 2^17, r = 8, p = 1; bcrypt cost 10 or more for legacy systems; PBKDF2-HMAC-SHA-256 with 600,000 or more iterations where FIPS-140 compliance is required. | Cheat sheet, summary. The old notebook's scrypt N = 2^14 is a demonstration value and is labelled as below current guidance. |

### Public-key cryptography and key exchange

#### RFC-8017 — RSA (PKCS #1 v2.2)

Source: K. Moriarty, B. Kaliski, J. Jonsson and A. Rusch, RFC 8017, *PKCS #1: RSA Cryptography Specifications Version 2.2*, November 2016, https://www.rfc-editor.org/rfc/rfc8017.txt. HTTP `200`; SHA-256 `1e72dc473d18df3fc5598cdc12795a9f18f36f1aef15abc23a55eb0d58151d11`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| RSA-01 | The RSA encryption primitive is c = m^e mod n. Textbook use of this primitive is deterministic and multiplicative: (m₁^e)(m₂^e) ≡ (m₁m₂)^e (mod n). | §5.1.1 for the primitive; multiplicativity follows from it. The demonstration's invariant (D08-06) is the evidence for the malleability claim. |
| RSA-02 | RSAES-OAEP is required for new applications; PKCS #1 v1.5 encryption is kept only for compatibility and is open to Bleichenbacher's chosen-ciphertext attack unless countermeasures are taken. OAEP is semantically secure against adaptive chosen-ciphertext attacks under its stated assumptions. | §7, §7.1, §7.2. |
| RSA-03 | RSASSA-PSS is required in new applications; RSASSA-PKCS1-v1_5 is kept for compatibility, although no attacks on it are known. | §8. Corrects the impression that v1.5 signatures are broken; the `upgrade` row says “prefer PSS”. |

#### NIST-DSS — Digital signatures

Source: NIST FIPS 186-5, *Digital Signature Standard (DSS)*, February 2023, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf. HTTP `200`; SHA-256 `fbb9c7c2ba442f03c57b63b43c888311903c9d0f29f89b06efdebd9b619140c5`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| DSS-01 | Signature generation uses a private key and verification uses the corresponding public key; a hash of the data is usually what the algorithm signs. The standard specifies RSA, ECDSA and EdDSA signatures. | Explanation, item 3, p. ii (PDF p. 4). ECDSA and EdDSA do not encrypt anything, so “signing = encrypting the hash with the private key” describes only RSA's arithmetic and is not a general definition. Corrects old `p31`, `p21` and `p18`. |
| DSS-02 | A signature lets the recipient show a third party that the claimed signatory generated it, so the signatory “cannot easily repudiate” it later. | Abstract, PDF p. 3. The limits taught beside it (a stolen key signs for anyone; the binding of key to person rests on a certificate and key protection) are lecture interpretation built on DSS-01 and PKI-01. |

#### DH-1976, RFC-7748 and STS-1992 — Key exchange and the man in the middle

Sources: W. Diffie and M. E. Hellman, “New Directions in Cryptography”, *IEEE Transactions on Information Theory* IT-22(6), 644–654, November 1976, https://ee.stanford.edu/~hellman/publications/24.pdf, HTTP `200`, SHA-256 `03fa2f493a1448a309586b9cf9e5c3a4dfd14735e0786cc94674519570b890ff`. A. Langley, M. Hamburg and S. Turner, RFC 7748, *Elliptic Curves for Security*, January 2016, https://www.rfc-editor.org/rfc/rfc7748.txt, HTTP `200`, SHA-256 `279ca0ecc5e92e2962e27b846986aeb74729d9dd34bd4a04a362f80dcb596ad3`. W. Diffie, P. C. van Oorschot and M. J. Wiener, “Authentication and Authenticated Key Exchanges”, *Designs, Codes and Cryptography* 2, 107–125, 1992, https://people.scs.carleton.ca/~paulv/papers/sts-final.pdf, HTTP `200`, SHA-256 `6ed8e0642741ea7e3dfd2b3616f7ce2be731d9dbb31ccff5f2108e7f136f3f17`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| DH-01 | Public key distribution lets two users agree on a key over an open channel without a prior secure channel. | DH-1976, p. 644. |
| DH-02 | X25519 is Diffie-Hellman on Curve25519 with 32-byte keys and shared secret; the shared secret goes through a KDF, and an all-zero result is rejected. | RFC 7748 §6.1. |
| DH-03 | Without authentication of the exchanged values, an attacker in the middle substitutes her own values and ends up sharing one key with each party, while the two parties compute different keys. | STS-1992, “classical intruder-in-the-middle attack” (PDF p. 12). Supports the D08-07 MITM demonstration. |

#### PKI — Certificates, validation and revocation

Sources: D. Cooper et al., RFC 5280, *Internet X.509 Public Key Infrastructure Certificate and CRL Profile*, May 2008, https://www.rfc-editor.org/rfc/rfc5280.txt, HTTP `200`, SHA-256 `a2f2628c0a83b873fc4786abd921f9b2c02395954b655d190bf16b831633345d`. S. Santesson et al., RFC 6960, *X.509 Internet PKI Online Certificate Status Protocol – OCSP*, June 2013, https://www.rfc-editor.org/rfc/rfc6960.txt, HTTP `200`, SHA-256 `7e63ffa1ea2ce2737d9aaf895a63776e9105ddbdfc97b8ae4029e3e825b4cdea`. R. Housley, T. Okubo and J. Mandel, RFC 9608, *No Revocation Available for X.509 Public Key Certificates*, June 2024, https://www.rfc-editor.org/rfc/rfc9608.txt, HTTP `200`, SHA-256 `4952984e5b76585753daf6bf7fc83ad891e6fc40488a2df19752fa90c9abb0c5`. P. Saint-Andre and R. Salz, RFC 9525, *Service Identity in TLS*, November 2023, https://www.rfc-editor.org/rfc/rfc9525.txt, HTTP `200`, SHA-256 `ed8116c2435376dffe37ec2ca688c3a8515e36820852b29e0b6cdfbe92abd2c5`. CA/Browser Forum, Ballot SC081v3, *Introduce Schedule of Reducing Validity and Data Reuse Periods*, April 2025, https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/, HTTP `200`, SHA-256 `c1a71f6b22772596ee9540f89a5362cfbc2e5587db7325d7d6844aeb01f1b8cc`. Verification: `verified_selected_claims`; the SC081v3 intermediate steps are `unverified`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| PKI-01 | For each certificate in a path, the relying party checks that the signature verifies with the issuer's public key, the validity period includes the current time, the certificate is not revoked, and the issuer name matches; the path ends at a trust anchor. | RFC 5280 §6.1, §6.1.3(a)(1)–(4). Supports the three failing certificates (expired, untrusted issuer) together with PKI-02. |
| PKI-02 | A TLS client also checks that the certificate's presented identifiers match the name it intended to reach. | RFC 9525 §6. Supports the wrong-name failure. |
| PKI-03 | Revocation status comes from CRLs or from OCSP, which gives timely status for identified certificates. | RFC 5280 §3.3, §5; RFC 6960 §2. |
| PKI-04 | CAs that issue short-lived certificates may publish no revocation information, because the certificate expires before revocation could be detected, reported and distributed; RFC 9608 defines the noRevAvail extension to mark this. | RFC 9608, Abstract and §1. |
| PKI-05 | CA/Browser Forum Ballot SC081v3 (adopted 2025; certificate issuers 25 yes, 0 no, 5 abstain; consumers 4 yes) phases the maximum public TLS certificate validity down from 398 days to 47 days between March 2026 and March 2029. | Ballot page, summary and voting results. The intermediate steps were not visible in the page text read; do not teach them until verified. |

#### NIST-KM, NIST-SANITIZE and NIST-FIPS140 — Key management

Sources: E. Barker, NIST SP 800-57 Part 1 Rev. 5, *Recommendation for Key Management: Part 1 – General*, May 2020, https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf, HTTP `200`, SHA-256 `cc32391022c1382ac7c91490f6bcc8838e0f889925270da23ef4e800e2ecb7ad`; record SHA-256 `1d60a8601d5fdf439d0eccae99cd62defa73deb54ea150628302b31d55b00b52`, no later revision listed. NIST SP 800-88 Rev. 2, *Guidelines for Media Sanitization*, September 2025, record https://csrc.nist.gov/pubs/sp/800/88/r2/final, HTTP `200`, SHA-256 `aaab8944831f85105428b0c76ca3d9979442ba6ce921741e35a825fe3b080827`. NIST FIPS 140-3, *Security Requirements for Cryptographic Modules*, 22 March 2019, record https://csrc.nist.gov/pubs/fips/140-3/final, HTTP `200`, SHA-256 `ebc88194abf46172cdc1ea93a16c554cc29bae89c384f66afd570a534c7e1f04`. H. Krawczyk and P. Eronen, RFC 5869, *HMAC-based Extract-and-Expand Key Derivation Function (HKDF)*, May 2010, https://www.rfc-editor.org/rfc/rfc5869.txt, HTTP `200`, SHA-256 `7a40eb3835b35fc947eb12a2ed614db079d43b26e50dbc537c31fba16397089c`. Verification: `verified_selected_claims` for SP 800-57 and RFC 5869; record level only for SP 800-88 Rev. 2 and FIPS 140-3.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| KM-01 | A key moves through states: pre-activation, active, suspended, deactivated, compromised and destroyed. | SP 800-57 Pt 1 §7. The deck's lifecycle (generation, distribution, storage, rotation, recovery, disposal) maps onto these states. |
| KM-02 | A cryptoperiod is the time span during which a key is authorized for use. It limits the material available for cryptanalysis, the exposure if a key is compromised and the use of an algorithm beyond its expected lifetime. | §5.3 (PDF p. 47). Corrects the old `p45` claim “the more often a key is used the more vulnerable it becomes” into these stated reasons. |
| KM-03 | Key recovery retrieves or reconstructs a key from backups or archives for authorized entities. | Glossary (“Key recovery”). The old `p44` “escrow” is taught under this term; SP 800-57 Pt 1 does not define escrow. |
| KM-04 | Media sanitization guidance (SP 800-88 Rev. 2, September 2025) includes cryptographic erase. | Record keywords only; read the relevant section before teaching details of old `p46`. |
| KM-05 | FIPS 140-3 sets security requirements for cryptographic modules, the basis for validating HSMs. | Record abstract only. |
| KM-06 | HKDF follows extract-then-expand: it extracts a fixed-length pseudorandom key from input keying material, then expands it into further keys. | RFC 5869 §1–§2. Supports the X25519 → AES key step and the HKDF demonstration. |
| KM-07 | DES is a block cipher, not a key-generation method; Diffie-Hellman is key agreement. | TRANS-01 and DH-01. Corrects old `p42` (“Diffie-Hellman / DES” under generation). |
| KM-08 | Comparable security strengths: 128-bit security corresponds to AES-128, RSA with a 3072-bit modulus and elliptic-curve groups of 256–383 bits; 192-bit to AES-192, RSA-7680, ECC 384–511; 256-bit to AES-256, RSA-15360, ECC 512+. The estimates will change once quantum computing is practical. | SP 800-57 Pt 1 §5.6.1.1, Table 2, pp. 54–55. Supports the D08-U51 classical sizes and D08-H4. |

#### PY-DOCS — Python randomness and comparison

Sources: Python 3.15.3 documentation: `random` (https://docs.python.org/3/library/random.html, SHA-256 `87ba6d4b614eaab25126f8b0c2cda7f50bc3a399470bca073543d256a4c72282`), `secrets` (https://docs.python.org/3/library/secrets.html, SHA-256 `34ddf3aa6cf799a74ad939aeabac9bebd41f5cf0cf1be19866243d80ac7f775f`) and `hmac` (https://docs.python.org/3/library/hmac.html, SHA-256 `e72a024cbc13c272d3c89101979708690714c9109c276202515403d258eed221`); all HTTP `200`. Verification: `verified_selected_claims`; the build records the Python version actually used.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| PY-01 | The `random` module's generators “should not be used for security purposes”; use `secrets`. | `random`, Warning. |
| PY-02 | `secrets` gives cryptographically strong random numbers for passwords, tokens and related secrets, from the most secure source the operating system provides. | `secrets`, introduction. |
| PY-03 | `hmac.compare_digest` should replace `==` when comparing digests, to reduce exposure to timing attacks. | `hmac`, warnings under `digest()` and `hexdigest()`. |

#### SIDE-CHANNEL — Timing and fault attacks

Sources: P. C. Kocher, “Timing Attacks on Implementations of Diffie-Hellman, RSA, DSS, and Other Systems”, CRYPTO '96, https://paulkocher.com/doc/TimingAttacks.pdf, HTTP `200`, SHA-256 `e69002938f296eb2f735aa8f654a33834750103fb257ab04286c77b9fe98ae4c`. D. Boneh, R. A. DeMillo and R. J. Lipton, “On the Importance of Checking Cryptographic Protocols for Faults”, EUROCRYPT '97; *Journal of Cryptology* 14(2), 101–119, 2001; author abstract page https://crypto.stanford.edu/~dabo/pubs/abstracts/faults.html, HTTP `200`, SHA-256 `9e87fccff1195833db43dab234a5d0d20a8d628920d09b36fe156c6f517a1ea3`. The Springer chapter page returned a JavaScript challenge and was not read. Verification: Kocher `verified_selected_claims`; Boneh et al. `verified_abstract_only`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| SIDE-01 | By measuring how long private-key operations take, attackers may find Diffie-Hellman exponents, factor RSA keys and break other systems; against a vulnerable system the attack is computationally cheap. | Kocher, Abstract. |
| SIDE-02 | Hardware faults can break cryptographic implementations: an RSA implementation based on the Chinese Remainder Theorem can be broken with a single erroneous signature. | Boneh et al., abstract. Concept level only. The old `p62` laser/voltage and PIN bullets are taught as general fault-injection examples without a further source; the DNN bullet waits for Q33. |

### Post-quantum cryptography

#### NIST-PQC-FIPS — ML-KEM, ML-DSA and SLH-DSA

Sources: NIST FIPS 203, *Module-Lattice-Based Key-Encapsulation Mechanism Standard*, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf (SHA-256 `fe1f12f32a7e44ec9fdebbf400cda843a40b506dee676725234dc6f7923b6cac`; record SHA-256 `14332dfd57b60499b809dcf56af9b4d7b8d311fecd98a90424b25ba10a121a54`, planning note of 17 November 2025 on a correction for a future update). NIST FIPS 204, *Module-Lattice-Based Digital Signature Standard*, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf (SHA-256 `57239b9f84c03227eda3ca0991204dc7764c79af9ce2e6824eda774918d46b6b`; record SHA-256 `eae72a5d99692f377ba5402d20e90abd07755c585b0d173c5567c9554382901d`, planning note of 31 July 2026 on minor errata). NIST FIPS 205, *Stateless Hash-Based Digital Signature Standard*, https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf (SHA-256 `8ef34228276f3386d23cb0da8c14592b8cfb0db3358016bba64df7a004f8d13d`; record SHA-256 `b61ae2b22da78082d67797b527b71b87052d4a80260865649db0a3d7853850c5`). All published 13 August 2024; all HTTP `200`. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| PQC-01 | FIPS 203 specifies ML-KEM, a key-encapsulation mechanism whose security is related to the Module Learning with Errors problem and which “is believed to be secure, even against adversaries who possess a quantum computer”. Parameter sets ML-KEM-512, -768 and -1024. | FIPS 203 Abstract. |
| PQC-02 | ML-KEM sizes in bytes (encapsulation key / decapsulation key / ciphertext / shared secret): 512: 800 / 1632 / 768 / 32; 768: 1184 / 2400 / 1088 / 32; 1024: 1568 / 3168 / 1568 / 32. | FIPS 203 §8, Table 3. The D08-11 size demonstration must reproduce the ML-KEM-768 values. |
| PQC-03 | ML-DSA sizes in bytes (private key / public key / signature): 44: 2560 / 1312 / 2420; 65: 4032 / 1952 / 3309; 87: 4896 / 2592 / 4627. | FIPS 204 §4, Table 2. The demonstration must reproduce the ML-DSA-65 public-key and signature values. |
| PQC-05 | ML-DSA's security is based on the Module Learning With Errors problem and a nonstandard variant of Module Short Integer Solution (SelfTargetMSIS); ML-DSA “is believed to be secure, even against adversaries in possession of a large-scale quantum computer”. | FIPS 204 Abstract and §3.2. |
| PQC-04 | SLH-DSA's security relies on the presumed difficulty of finding preimages for hash functions and related properties. Public keys and signatures are 32 and 7,856 bytes for the SHA2/SHAKE-128s parameter sets and 32 and 17,088 bytes for 128f. | FIPS 205 §1 and §11, Table 2. |

#### NIST-IR8547 — Transition to post-quantum cryptography (final)

Source: D. Moody, R. Perlner, A. Regenscheid, A. Robinson and D. Cooper, NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*, October 2026, https://doi.org/10.6028/NIST.IR.8547; PDF https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf, HTTP `200`, SHA-256 `3049cdfdd7c20417cf588a3d55ace6e8813982d1499502b7ef69e9593b2dc280`; record https://csrc.nist.gov/pubs/ir/8547/final, HTTP `200`, SHA-256 `6c50219016815e1bde144a5c6bdeabb61ae25e83bc810dddc228b3792fe2060e`. The initial public draft (12 November 2024; PDF SHA-256 `bed27fff9520b6e02e0919d43bbe0942eb567644dd933100fda0b07f6a18a2dc`) was obsoleted on 27 October 2026 and is not cited; its timeline differs from the final's. Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| IR-01 | NIST will deprecate quantum-vulnerable public-key cryptography after 2030 and disallow it under NIST standards and guidelines after 2035; the 2030–2035 window accommodates lower-risk and legacy systems. | §4, p. 13. Not the draft's 112-bit/128-bit split. |
| IR-02 | The report cites Executive Order 14412 and OMB Memorandum M-26-15, which direct U.S. federal agencies to adopt PQC for key establishment in their most sensitive systems by 31 December 2030 and for signatures by 31 December 2031. | §1 (PDF p. 8) and §4, p. 13. Attribute to IR 8547; the executive order and memorandum themselves were not read. Teach as U.S. federal policy, not as a duty on other organizations. |
| IR-03 | “Harvest now, decrypt later”: adversaries collect encrypted data now to decrypt it once quantum computers mature. Signatures are not exposed to it, but their migration is also urgent because it takes longer and needs more parties. | §1 (PDF p. 8); §3, p. 8. |
| IR-04 | Mosca's inequality: if X is how long data must stay secure and Y how long the migration takes, migration must start before X + Y exceeds Z, the expected time until a cryptanalytically relevant quantum computer exists. No such computer exists today; past migrations took over a decade. | §3, p. 8. Z is uncertain; the deck gives no arrival date. |
| IR-05 | Migration starts with cryptographic inventories and planning, and needs long-term crypto-agility. Protocols, software libraries, hardware modules, PKIs and applications all need updates; hardware lead times make vendor PQC support a high priority. | §1, §1.1, §2.2.1–§2.2.5. Business-side claims. |
| IR-06 | Hybrid key establishment combines a traditional and a PQC shared secret through an approved KDF so the derived key stays secure if either component holds. Hybrids add complexity, cost and risk and are expected to be temporary. | §3.2.1–§3.2.2, p. 10–11. |
| IR-07 | NIST's symmetric standards are significantly less vulnerable to known quantum attacks; all approved symmetric primitives with at least 128 bits of classical security are believed to meet at least Category 1. AES-128, -192 and -256 are Categories 1, 3 and 5; Category 1 is defined as key search on a 128-bit block cipher. | §4.1.3, Table 6, p. 18; Table 1, p. 15. |
| IR-08 | HQC was selected as an alternative to ML-KEM and a FIPS for HQC-KEM is under development; NIST is developing a FIPS for a signature algorithm derived from FALCON (FN-DSA). | §2.1.1–§2.1.2, p. 4. |

#### NIST-HQC and NIST-PQC-PROJECT — Fourth-round selection and status

Sources: NIST IR 8545, *Status Report on the Fourth Round of the NIST Post-Quantum Cryptography Standardization Process*, March 2025, record https://csrc.nist.gov/pubs/ir/8545/final, HTTP `200`, SHA-256 `ebc379cae1a39b329db876d48284105fdeeb48c8b9ad79ec29257b69e72486fe`. NIST news, “NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption”, 11 March 2025, https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption, HTTP `200`, SHA-256 `ff5e8a08ce04858f362922b9aff3d8143cab5db35b89a1a5900a92efd17a7669`. NIST PQC project page, https://csrc.nist.gov/projects/post-quantum-cryptography, HTTP `200`, SHA-256 `cf8552c7f9cbf6fc16bcd2da718f11aba088fc2d41ba75a7a5419999ffc0853d`. The CSRC FIPS list (SHA-256 `28243c34f6d0c382bdffce5903c98d3bff1ad7b468c09875f4ccfc1eaa8ef9e1`) shows FIPS 203–205 final and no FIPS 206; https://csrc.nist.gov/pubs/fips/206/ipd returned HTTP `404`. Verification: `verified_selected_claims`; FN-DSA's draft status is `unverified`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| HQC-01 | NIST selected HQC on 11 March 2025 as a backup to ML-KEM, built on error-correcting codes rather than structured lattices, with a draft standard planned about a year later and a final standard expected in 2027. | News item. Whether the HQC draft has appeared is unverified on 2026-12-20; teach the selection and IR-08's “under development”. |
| HQC-02 | Falcon (FN-DSA) and HQC were selected for ongoing standardization; that process is under way. | Project page. No published FN-DSA draft was located; say “in development” (IR-08), not “FIPS 206 draft”. |

#### TLS-HYBRID and OPENSSL-35 — Hybrid key exchange in practice

Sources: D. Stebila, S. Fluhrer and S. Gueron, RFC 9954, *Hybrid Key Exchange in TLS 1.3*, Informational, July 2026, https://datatracker.ietf.org/doc/rfc9954/ (was draft-ietf-tls-hybrid-design), HTTP `200`, SHA-256 `d4739a17d6418740619c6aa2f19289abdb5af2281444eb8248c32e6a81711970`. K. Kwiatkowski, P. Kampanakis, B. E. Westerbaan and D. Stebila, RFC 10024, *Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3*, Proposed Standard, August 2026, https://datatracker.ietf.org/doc/rfc10024/ (was draft-ietf-tls-ecdhe-mlkem), HTTP `200`, SHA-256 `70a3b155a29c1fa12ead44888560e8affab747c087a98268fbaf1ff2b8771ca1`. OpenSSL 3.5 release notes, https://openssl-library.org/news/openssl-3.5-notes/, HTTP `200`, SHA-256 `4071cc54e3f98458c859010d1f2e505721f68eb6cf8def7ad53d39ec3ee19e60`; manual pages EVP_PKEY-ML-KEM (SHA-256 `f3f0e42d897b26360128f2ec11218d4cc3a8a1d15f059b98d2472f52dce71e47`) and EVP_PKEY-ML-DSA (SHA-256 `4b98be2de1203232598cd4ccb0fac22b6e76e2da1c0d9c6bd0d5cdc15ce79082`). Verification: `verified_selected_claims`.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| HYB-01 | RFC 10024 defines X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024 for TLS 1.3. With X25519MLKEM768 the client share is 1,216 bytes (1,184 ML-KEM + 32 X25519) and the server share 1,120 bytes (1,088 + 32). | RFC 10024 Abstract, §4.1–§4.2. Compare with 32 bytes for X25519 alone (DH-02). |
| HYB-02 | The combined secret is meant to stay secure as long as at least one component key exchange is unbroken. | RFC 9954 §6 (“hybrid” property); RFC 10024 applies RFC 9954's framework. |
| HYB-03 | OpenSSL 3.5 adds ML-KEM, ML-DSA and SLH-DSA, and its default TLS key shares offer X25519MLKEM768 and X25519. | Release notes. The build environment needs OpenSSL 3.5 or later (or another verified implementation); the planning host has 3.0.13. |

#### QUANTUM — Shor, Grover and resource estimates

Sources (arXiv abstract pages unless noted; all HTTP `200`):
- P. W. Shor, “Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer”, *SIAM Journal on Computing* 26(5), 1484–1509, 1997, https://doi.org/10.1137/S0097539795293172; arXiv quant-ph/9508027 (abstract SHA-256 `c72a23f71bb39fab8c25138a58d4b2275d80057b2d9917be9821aa5a17fac33e`; full text SHA-256 `96ba03bbfa27ea6a9ab5f1795cb62166948a6de4d8da84f9f43044bb5ab58838`).
- L. K. Grover, “A fast quantum mechanical algorithm for database search”, STOC 1996, pp. 212–219; arXiv quant-ph/9605043 (SHA-256 `731c6fe969fa6fb97d6f01ed34405170b2b71021bba19e6a1df2b123e2e173e1`).
- C. Zalka, “Grover's quantum searching algorithm is optimal”, *Physical Review A* 60, 2746–2751, 1999; arXiv quant-ph/9711070 (SHA-256 `2e83f5421267a77509e748427a3de512f1f9b999c9de9514a057c657ae87dd12`).
- C. Gidney and M. Ekerå, “How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits”, *Quantum* 5, 433, 2021 (arXiv May 2019); arXiv 1905.09749 (SHA-256 `9cf02a4059f69918323420c83f480718e40851d5c898c4b43e5abfea19dfb128`).
- C. Gidney, “How to factor 2048 bit RSA integers with less than a million noisy qubits”, arXiv 2505.15917, May 2025 (SHA-256 `2314b37de3c8fd5a977228b5e9b262b8a061f0b3d45ee6b7828a99376731e52b`); preprint.
- M. Roetteler, M. Naehrig, K. M. Svore and K. Lauter, “Quantum resource estimates for computing elliptic curve discrete logarithms”, ASIACRYPT 2017; arXiv 1706.06752 (SHA-256 `610e777316ed736992637b9a89d0fc0469a973305a0525d42a0278660e2e8da5`).
- R. Babbush, A. Zalcman, C. Gidney et al., “Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations”, arXiv 2603.28846, March 2026, revised April 2026 (SHA-256 `19a451c9dc0fc178cf1aa497cafe33103546c7173d85e45b939c0040d80aa9df`); whitepaper preprint.
- O. Regev, “Quantum Computation and Lattice Problems”, *SIAM Journal on Computing* 33(3), 2004 (FOCS 2002); arXiv cs/0304005 (SHA-256 `06c9280ab96270c8883e33f0a97e3f4bcd9245b4062b0d2bded86459376c7cb0`).

Verification: `verified_selected_claims` from the abstracts, and from the full text for Shor.

| Claim ID | Permitted teaching claim | Evidence and qualification |
|---|---|---|
| Q-01 | Shor gives polynomial-time quantum algorithms for factoring and discrete logarithms, problems believed hard classically and underlying RSA and Diffie-Hellman. | Shor, Abstract. |
| Q-02 | Factoring reduces to finding the order r of a random x mod n (Miller 1976): if r is even and x^(r/2) ≢ −1 (mod n), gcd(x^(r/2) − 1, n) is a non-trivial factor. The quantum part uses reversible modular exponentiation and a quantum Fourier transform; a continued-fraction expansion of the measured value c/q recovers r. | Shor §§3–5, pp. 13–19 of the arXiv version. Worked example N = 15, a = 7: powers 7, 4, 13, 1, so r = 4; gcd(48, 15) = 3 and gcd(50, 15) = 5 (arithmetic checked 2026-12-20). For a random x the reduction yields a factor with probability at least 1 − 1/2^(k−1), k the number of distinct odd prime factors (p. 16). |
| Q-03 | Grover searches N unstructured items in O(√N) steps; about (π/4)√N oracle queries for near-certain success, and this is optimal. | Grover, Abstract; Zalka, Abstract. |
| Q-04 | Quantum search cannot be parallelized better than by splitting the search space among independent quantum computers. | Zalka, Abstract. With IR-07 this explains why AES-128 is not treated as broken: a √N attack needs about 2^64 sequential Grover iterations, and splitting the work over many machines saves only the square root of the machine count. The 2^64 figure is lecture arithmetic. |
| Q-05 | Gidney and Ekerå (2019) estimated that 2048-bit RSA could be factored in about 8 hours with 20 million noisy qubits, under stated assumptions (planar grid, 10^-3 gate error, 1 µs surface-code cycle, 10 µs reaction time); their abstract circuit uses about 3n + 0.002 n lg n logical qubits for n-bit RSA. | GE2019 title and Abstract. |
| Q-06 | Gidney (2025) estimated, under the same assumptions, that 2048-bit RSA could be factored in less than a week with fewer than a million noisy qubits. | G2025 Abstract. A preprint; present both estimates as dated and attributed, showing that estimates have fallen, not as a prediction of when such a machine will exist. |
| Q-07 | Elliptic-curve discrete logarithms over an n-bit prime field need at most about 9n + 2⌈log₂ n⌉ + 10 qubits, and for current parameters at comparable classical security they need fewer qubits than attacking RSA. | RNSL2017 Abstract. With Q-05 (about 6,100 logical qubits for RSA-2048), this supports “ECC is expected to fall before RSA”. |
| Q-08 | A 2026 estimate puts Shor's algorithm for 256-bit ECDLP at under 1,200 logical qubits and 90 million Toffoli gates (or under 1,450 and 70 million), running in minutes on fewer than half a million physical qubits under stated superconducting assumptions. | BZG2026 Abstract. A whitepaper preprint whose circuits are validated by a zero-knowledge proof rather than disclosed; label it as such. |
| Q-09 | Regev connected lattice problems to the hidden subgroup problem on the dihedral group, for which no efficient quantum algorithm is known. Shor-style period finding solves the abelian case. | Regev, Abstract. “Lattice and hash-based schemes expose no known hidden period” is lecture interpretation from Q-02, Q-09, PQC-01 and PQC-04; it says no efficient quantum attack is known, not that none can exist. |

### R17 evidence limits

- 07 does not refer to the Apple Pay/Visa case (R14, R17).
- Illustrations stay general; no incident is named on a slide unless a verified source supports it.
- Numbers shown as program output (digests, timings, sizes, certificate dates) come from the build-time notebook run and the recorded environment, never from these planning reads or the old deck's screenshots.
- The ateneo.edu certificate chain (old `pki-v`/`openssl`, captured 21 October 2026) is re-captured at build. The old dates are not taught.
- Unverified in this pass, and not taught until verified: the SC081v3 intermediate validity steps; whether drafts of the HQC and FN-DSA FIPS have been published; the full text of Boneh, DeMillo and Lipton beyond its abstract; the text of EO 14412 and OMB M-26-15 beyond IR 8547's account.
- Drafts (SP 800-38A Rev. 1, SP 800-131A Rev. 3) are taught as dated proposals and rechecked at freeze.

## R18 — 09 Network Security sources (2026-12-20)

Planning-only verification by bounded public HTTP reads and static source-deck JSON inspection. Responses and `manifest.json` are retained at `/home/hermes/.hermes/cache/scratch/csci61-ai-spec/network-09-sources/`; PDF text was extracted with pypdf 7.4.2 in a scratch-only dependency directory. No deck was constructed or rendered and no lab/demo was run. The following source register gives exact response hashes; retrieval alone is not verification. Claims below identify the passages actually read and the permitted interpretation. The section's short source labels map to `NETSRC-<label>` in `orchestration/source-asset-inventory.csv`.

### Claim-to-unit ledger

`verified_selected_claims` means the listed passages support the bounded statement, not every claim in the source. Syntheses and limitations are identified explicitly. No current-version or product-effectiveness claim is inferred from an old standard. Recheck final teaching prose and source status at production freeze.

| Claim | Planned units | Verified statement / qualification | Passage and evidence status |
|---|---|---|---|
| NET-01 | U02 | Layer controls address different protection boundaries. Physical control, link admission, IP filtering/tunnels and application channels complement one another. OSI/TCP-IP is a compact teaching reference, not a rigid placement of every real protocol. | NIST-FW executive summary, §§2–3; NIST-WLAN §§2–3; RFC-4301 §3.2; RFC-8446 §1. **Verified synthesis** of the named controls; BASE-08 p03/p04/p30 supplies model lineage, not factual authority. |
| NET-02 | U03 | A rogue AP can appear to belong to an organisation's WLAN; a client connecting to it can expose communications to an untrusted intermediary. An SSID alone is not verified identity. | NIST-WLAN §3.1.1, p.9: rogue AP “configured to appear as part” of the infrastructure. **Verified selected claim**; no particular café/incident or exploit procedure. |
| NET-03 | U04 | Unauthorised DHCP servers can supply incorrect routing and nameserver addresses. Admission and trusted configuration sources are defensive boundaries, not a claim that ordinary DHCP authenticates a server. | RFC-2131 §7, pp.43–44, explicitly lists incorrect routing and domain-nameserver information. **Verified**. Detailed DHCP-snooping configuration is not taught or verified. |
| NET-04 | U05 | ARP maps protocol addresses to link addresses; untrusted bindings can misdirect local traffic. Dynamic ARP inspection checks IP-to-MAC bindings using trusted data such as DHCP-snooping bindings; it is a local enforcement control. | RFC-826, packet reception/translation-table description; CISCO-DAI, “ARP Spoofing Attacks”, “Dynamic ARP Inspection”, and “Interface Trust States and Network Security”. **Verified selected claims**; vendor guidance is implementation-specific, with no universal default/configuration claim. |
| NET-05 | U06/U08 | DNSSEC provides data-origin authentication and integrity for signed RRsets, including authenticated denial where supported, not DNS confidentiality. Validation starts from a trusted key/delegation anchor; unsigned data is not thereby authenticated. | RFC-4033 §§3–5; RFC-4034 §§2–3 (DNSKEY/RRSIG purpose); RFC-4035 §5 opening and §§5.2–5.3. **Verified**; teach the validation contract, not wire formats or algorithm internals. |
| NET-06 | U06 | DoH encrypts/authenticates the client-to-DoH-server channel. It does not replace DNSSEC's origin/integrity validation of DNS data; the resolver still sees requests. | RFC-8484 §§8.1–8.2 and §9: “DNSSEC and DoH are independent and fully compatible protocols”. **Verified**; privacy is bounded to the channel and resolver relationship. |
| NET-07 | U06 | DoT protects DNS transport with TLS, typically between stub and recursive resolver. Server authentication depends on the profile; opportunistic privacy must not be presented as authenticated protection against every intermediary. | RFC-7858 abstract, §§3.2 and 4.1–4.2. **Verified**; teach authenticated use as the desired deployment and explicitly qualify the profile. |
| NET-08 | U07/U08 | HSTS requires a known HSTS host to be accessed over HTTPS and treats certificate errors as hard failures. A preload or prior policy is relevant before first sensitive contact. | RFC-6797 §§8.3–8.4, 12.1–12.3 and the first-contact limitation referenced by §12.3. **Verified defensive policy explanation**. “SSL stripping” names the failure to establish HTTPS; no operational downgrade method is specified. |
| NET-09 | U08/U09/U13/U28 | TLS 1.3's goal is an authenticated confidential integrity-protected channel between peers; the handshake establishes traffic keys. The certificate-authenticated example is explicitly one mode, with client authentication optional; TLS also supports PSKs. | RFC-8446 §§1–2 and certificate/authentication sections §4.4. **Verified selected claims**. Validation/key trust comes from 08; no claim that TLS proves benign application content or endpoint health. |
| NET-10 | U10/U13 | IPsec applies to selected IP traffic; AH provides integrity/origin authentication without confidentiality, while ESP can provide confidentiality and integrity. Transport and tunnel modes protect different packet scopes between hosts/gateways. | RFC-4301 §§3.2, 4.1 and 4.4.1 policy overview. **Verified**; do not say every ESP configuration encrypts or that every IPsec use covers all traffic. |
| NET-11 | U11/U13 | WireGuard is a layer-3 tunnel carried over UDP; peers are identified by public keys associated with allowed addresses. Provisioned peer identity differs from web-certificate identity. | WIREGUARD abstract and §2 “Cryptokey Routing”; draft revision e2da747, 1 June 2020. **Verified selected functional claims**. No comparative security/performance ranking, protocol attack analysis or setup demo is adopted from the paper. |
| NET-12 | U12/U13 | WPA2/WPA3 are Wi-Fi link protections; WPA3-Personal uses SAE and WPA3 requires PMF. The station/AP link is a different boundary from an application-to-service channel. | WFA-WPA3-2018, WPA2 interoperability and WPA3-Personal/PMF paragraphs; WPA3 live security overview, WPA3 and PMF sections; NIST-WLAN §2 WLAN components. **Verified selected claims/synthesis**. The 2018 announcement is dated; no assertion that every WPA3 network uses the optional 192-bit enterprise suite, and no weakness analysis. |
| NET-13 | U14/U15 | Compromised endpoints and malicious authorised insiders can misuse resources despite a protected channel. Layered controls still matter. | NIST-ZT §5.3, pp.29–30: valid credentials/insiders may access authorised resources; §2.1 ongoing asset posture and access evaluation. RFC-8446 §1 bounds confidentiality to endpoints. **Verified synthesis**. BASE-04 p14–p21 is the backward teaching link. |
| NET-14 | U16 | Firewalls enforce traffic policy; NGFW products combine stateful filtering with application/user awareness and intrusion-prevention features. Their visibility and capabilities depend on placement/configuration. | NIST-FW executive summary, §§2.1.1–2.1.4 and 2.3; CISCO-NGFW opening definition. **Verified selected claims**; Cisco is authoritative for its product terminology, not a universal standard or efficacy guarantee. |
| NET-15 | U17/U18 | A DMZ and internal zones allow policy at boundaries rather than treating all internal hosts alike; explicit permitted flows limit reachability. | NIST-FW §3 and Figure 3-2 discussion, §4 firewall policy; NIST-ZT §2.1. **Verified**; original editable diagram only, not copied artwork. |
| NET-16 | U19 | Microsegmentation places enforcement at individual/grouped resources or hosts; cloud resources can use these same principles. | NIST-ZT §3.1.2, p.12, and §4.2 multi-cloud use case. **Verified**; neither cloud deployment nor microsegmentation alone establishes complete zero trust. |
| NET-17 | U20 | 802.1X regulates network access through controlled ports and uses EAP/EAPOL. EAP distinguishes authenticator, peer/supplicant and backend authentication server; NAC can include identity and device-policy checks. | IEEE-8021X official project/standard scope for IEEE Std 802.1X-2020; RFC-3748 §1.2; NIST-FW §2.1.7. **Verified at scope/role level**. IEEE's complete normative standard and listed 2026 corrigendum were not read; no detailed conformance/configuration claim. |
| NET-18 | U21 | Required topic: VLAN hopping as unintended cross-VLAN access, with accurate switch-policy controls. | **UNKNOWN**: BASE-08 p43 names VLAN hopping but is not authoritative validation. Official Cisco candidate pages failed (404 or generic content); NSA PDF returned 403. Specific double-tagging/trunk-negotiation mechanisms and mitigations are not asserted as verified. Q35 and D09-07 keep this content required before production acceptance. |
| NET-19 | U22–U24 | Zero trust grants no implicit trust from location; access is resource/session-specific and dynamically evaluated. PE decides, PA establishes/shuts access, PEP enforces. ZTNA is a network/application-access pattern implementing these principles. | NIST-ZT abstract, §§2.1, 3, 3.1 and 3.2.1. **Verified**, with “ZTNA” presented as the lecture's application-access label rather than a NIST product certification. An encrypted tunnel alone is insufficient. |
| NET-20 | U25 | The organisation does not control the public internet or all upstream capacity; encryption limits passive payload visibility. These limits motivate controls before the local bottleneck and at application endpoints. | CISA-DDOS pp.9,12 provider/capacity recommendations; NIST-ZT §5.4, pp.30–31; NIST-FW §2.3. **Verified synthesis**. Do not imply traffic is wholly invisible: metadata remains observable. |
| NET-21 | U26 | In reflection, replies travel toward a spoofed source; amplification means larger responses than requests. A reflector need not be a compromised bot. | CISA-AMPLIFICATION “Description”; CISA-DDOS p.13 reflection caveat. **Verified conceptual claims**. The CISA alert is archived (initially 17 January 2014); no protocol list, command, numerical amplification factor or current prevalence is adopted. |
| NET-22 | U27 | DDoS often involves compromised computers; botnet requests can resemble legitimate demand and need not spoof sources. | CISA-DDOS p.4 “Often, a multitude of compromised computers”; RFC-4732 §4.1.2 on discrimination limits and bots with real reachable addresses. **Verified qualitative claim**. **UNVERIFIED**: “most DDoS” is a majority assertion unsupported by these sources; no dated population/measurement was established. Withhold it, retain the required botnet explanation, track Q35. |
| NET-23 | U28 | Valid TLS can transport malicious application requests; channel authentication/confidentiality does not establish request safety or limit resource consumption. | RFC-8446 §1 channel goals; CISA-DDOS pp.7,10 application-layer exhaustion/security; NIST-FW §2.1.9. **Verified synthesis**, no novel attack or payload. |
| NET-24 | U29–U31 | Rate limits and traffic filters constrain demand; provider mitigation can filter/divert traffic before the protected network. Upstream capacity constrains what a local control can remedy. | CISA-DDOS pp.9–10 and 12, especially provider/traffic-filtering/mitigation-service steps. **Verified**; “scrubbing” is the lecture's name for the described filtering/diversion function. The local-bottleneck limit follows from placement/capacity, not a measured performance guarantee. |
| NET-25 | U30 | Source-address validation reduces forged-source traffic; it does not address every attack generated by reachable bots or valid application requests. | RFC-2827 §§3,6, with RFC-4732 §4.1.2 and CISA-DDOS p.4. **Verified synthesis**; no claim that BCP 38 is universally deployed or defeats every DDoS mechanism. |
| NET-26 | U32 | Anycast distributes a service across instances and can localise/mitigate DDoS effects; it has operational/stateful-service and failure limits. | RFC-7094 §§2,3.1,4.4; §4.4 warns of cascade when remaining instances absorb load. **Verified**. No BGP/RPKI lesson or unrelated case from the RFC is reproduced. |
| NET-27 | U33 | CDN distribution improves delivery resilience and reduces origin work for cacheable content; cache misses/dynamic requests still need origin controls. | RFC-6707 abstract and §1's cacheable-content framing; CISA-DDOS p.12 CDN recommendation. **Verified bounded synthesis**. No assertion that all content is cacheable or every CDN provides complete DDoS protection. |
| NET-28 | U34 | WAFs examine web requests at application boundaries and supplement application security. HTTPS inspection requires a point with plaintext; an edge endpoint and origin are distinct channel endpoints. | NIST-FW §§2.1.9 and 2.3; AWS-WAF “What is AWS WAF?” (HTTP/HTTPS request monitoring); RFC-8446 §1. **Verified functional synthesis**. The diagram's separate TLS origin leg is an explicit defensive design choice, not a guarantee of every vendor's default. |
| NET-29 | U35 | The selected retailer case is Target's 2013 breach. The Senate report records the December 2013 disclosure of approximately 40 million payment-card accounts. | RETAIL-SENATE, executive summary and §A.1 (printed p.1). **Verified as an attributed report**, not an independently examined forensic finding. Report dated 26 March 2014; its executive summary explicitly relies on contemporary media/expert analysis. No combined victim count is needed. |
| NET-30 | U36/U37 | The report describes stolen HVAC-vendor credentials used for business-related network access and apparent inadequate isolation toward payment systems; it says the exact movement to POS is unclear. | RETAIL-SENATE printed pp.4–5 and executive summary. **Verified attributed/qualified claims**. “Vendor default passwords” and exact BMS ingress are unsupported; the separate possible internal BMC default account on pp.5,10 is hypothetical and does not establish a default vendor password. Original topology is illustrative only. |
| NET-31 | U38 | The report describes missed warnings and quotes Target's statement that a payment-card network portion had been assessed as compliant in autumn 2013. Compliance scope and operation of controls are distinct. | RETAIL-SENATE executive summary, printed pp.3,7,9–10 and 12. **Verified attribution/synthesis**; no blanket assurance or claimed verified SIEM deployment. Actual alert handling details remain reported, not direct forensic observations. |

### Remaining evidence and production decisions

- Q35: NET-18's detailed VLAN claim remains UNKNOWN; it is a required content/evidence obligation. NET-22's “most DDoS” remains unverified and is withheld from teaching.
- IEEE 802.1X is cited at the official public scope level with RFC 3748 for roles, not as a full normative-standard review. Detailed implementation or conformance statements need additional evidence.
- The retailer report cannot establish the old exact BMS/default-password/SIEM topology. The plan corrects those inherited assertions and labels its control model illustrative; no final forensic report was examined.
- CISA's archived amplification alert supports the mechanism only. The 2024 joint guide supports the current pinned DDoS treatment; neither provides the requested global majority statistic.
- Q36 retains the cut-slide register for author sign-off. Source text, borrowed slide concepts and edited specifications do not count as rendered, executed or independently judged evidence.

### R18 primary and authoritative source register

All following responses were HTTP 200 on 2026-12-20; only the selected claims above are verified. URL titles link to the fetched locations; the manifest records any redirects. Hashes identify response bytes.

| Source label | Document / fetched URL | SHA-256 |
|---|---|---|
| RFC-8446 | [The Transport Layer Security (TLS) Protocol Version 1.3; August 2018](https://www.rfc-editor.org/rfc/rfc8446.txt) | `47871bc8820a2c3b6ea89f061055577058862cf543686b82d10131239702b3bd` |
| RFC-6797 | [HTTP Strict Transport Security (HSTS); November 2012](https://www.rfc-editor.org/rfc/rfc6797.txt) | `7cefa03f77547532580b7f877b4e6388bb66c20631b624667a0065c14ae3d364` |
| RFC-4033 | [DNS Security Introduction and Requirements; March 2005](https://www.rfc-editor.org/rfc/rfc4033.txt) | `b6803149a879dff56cbaffcb8c5a1795d2a2d2facdc3400ebd9937e38724e4cd` |
| RFC-4034 | [Resource Records for the DNS Security Extensions; March 2005](https://www.rfc-editor.org/rfc/rfc4034.txt) | `6c32963b76808ec4e5f1282b5e13c5216df4670d21e1590bf29af4066f49b355` |
| RFC-4035 | [Protocol Modifications for the DNS Security Extensions; March 2005](https://www.rfc-editor.org/rfc/rfc4035.txt) | `8978b120636c69b2080b12768266ec48cd4c0879583310863a62f7c409908084` |
| RFC-8484 | [DNS Queries over HTTPS (DoH); October 2018](https://www.rfc-editor.org/rfc/rfc8484.txt) | `c2cb41fb72bf45935ba7372fef9d83478ed2ecc7f3749ea9a16b52b06ef0f343` |
| RFC-7858 | [Specification for DNS over TLS; May 2016](https://www.rfc-editor.org/rfc/rfc7858.txt) | `872e634c8d5ca4219a90147d356570e7d10046ad12d560e7d8b24f3aa340fdf0` |
| RFC-4301 | [Security Architecture for the Internet Protocol; December 2005](https://www.rfc-editor.org/rfc/rfc4301.txt) | `a2411e90515f59665e1059b1bb66d8123bd9e384ccfc8b7ccca65db85d5d7736` |
| RFC-2131 | [Dynamic Host Configuration Protocol; March 1997](https://www.rfc-editor.org/rfc/rfc2131.txt) | `a043b705785b81762505ded4cf71d61392b2b1da2b4ce1e32c13bc984de5f4a5` |
| RFC-826 | [Ethernet Address Resolution Protocol; November 1982](https://www.rfc-editor.org/rfc/rfc826.txt) | `01bc62fe6a37e90f1246ac43e8e145f1322b4ed1474836145c3da93d2bd3c8a6` |
| RFC-3748 | [Extensible Authentication Protocol; June 2004](https://www.rfc-editor.org/rfc/rfc3748.txt) | `47b3a35dcc8b52f8e0ff67477a8d38b3d801a5478e62b9f6b3c20246428d1d74` |
| RFC-2827 | [Network Ingress Filtering; BCP 38; May 2000](https://www.rfc-editor.org/rfc/rfc2827.txt) | `6eaa66f058ad3b7b6ddb7010e1a71939e2085b0604d0e1950d43609642135c44` |
| RFC-7094 | [Architectural Considerations of IP Anycast; January 2014](https://www.rfc-editor.org/rfc/rfc7094.txt) | `0a23bfce72e47035f669bfd4607958ed01f9f3f1594b34e3cce44ec9d0a883c5` |
| RFC-4732 | [Internet Denial-of-Service Considerations; November 2006](https://www.rfc-editor.org/rfc/rfc4732.txt) | `27b3234d711d81f19c004c9387de4741ebd54ed6dd4c4c541587c064d5151eff` |
| RFC-6707 | [Content Distribution Network Interconnection Problem Statement; September 2012](https://www.rfc-editor.org/rfc/rfc6707.txt) | `381ca412539f72a592d518665f12eeafc2b3135b74f421e77b74b1d3cbfa4c71` |
| NIST-ZT | [NIST SP 800-207 Zero Trust Architecture; August 2020](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) | `0290d6ece24874287316f4bf430fef770aa4ec08a2227c8f2c1e5b2ff975e03d` |
| NIST-FW | [NIST SP 800-41 Rev. 1 Guidelines on Firewalls and Firewall Policy; September 2009](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-41r1.pdf) | `06642409a8f0dcc9de8725f2d76d6feedea2d4d1faa860c2ee18488863dd1f4f` |
| NIST-WLAN | [NIST SP 800-153 Guidelines for Securing Wireless Local Area Networks; February 2012](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-153.pdf) | `6e8d44de32789ecb3267c8a7778eb3088c15f5c860cf6e823243c8030ed3ec09` |
| WIREGUARD | [WireGuard: Next Generation Kernel Network Tunnel; Jason A. Donenfeld; draft e2da747; 1 June 2020](https://www.wireguard.com/papers/wireguard.pdf) | `b4cf398c21d054e8774af568395b0f7cd0e2b01322809c5dbd66c4135021ca57` |
| IEEE-8021X | [IEEE Std 802.1X-2020 Port-Based Network Access Control; official public scope; full standard not read](https://1.ieee802.org/security/802-1x/) | `594bfc8551ab96132b52a5f43fb0ea51e908f1d5d587d3e6b7a5e9ee937dccbf` |
| WPA3 | [Wi-Fi Alliance Security overview; living page read 2026-12-20](https://www.wi-fi.org/discover-wi-fi/security) | `8bcef5c5ed08d43694647a81bc23748fa91ac38f06bcfd20b7bad72a8f9053a3` |
| WFA-WPA3-2018 | [Wi-Fi Alliance introduces Wi-Fi CERTIFIED WPA3 security; 25 June 2018](https://www.wi-fi.org/news-events/newsroom/wi-fi-alliance-introduces-wi-fi-certified-wpa3-security) | `a6a7834b885c80121932cbd457463065da17f27befb3e9b531a42a4374f3a130` |
| CISA-DDOS | [CISA/FBI/MS-ISAC Understanding and Responding to DDoS Attacks; version 2.0; 21 March 2024](https://www.cisa.gov/sites/default/files/2024-03/understanding-and-responding-to-distributed-denial-of-service-attacks_508c.pdf) | `ab8b18c6ed702f07bd38aa24f3e97bef34975903c2ba04cc3f686efea2ccbbbf` |
| CISA-AMPLIFICATION | [CISA UDP-Based Amplification Attacks; initially 17 January 2014; archived page](https://www.cisa.gov/news-events/alerts/2014/01/17/udp-based-amplification-attacks) | `4d56ac7ad4e2ceac900961541ee4b868d56b667c89ac535a0cb0a75f9424b5a9` |
| RETAIL-SENATE | [A Kill Chain Analysis of the 2013 Target Data Breach; Senate majority staff report; 26 March 2014](https://www.commerce.senate.gov/services/files/24d3c229-4f2f-405d-b8db-a3a67f183883) | `a54f2d71461f754ae53b6b9f7f9ba89606005933932c8b54973fe12929057e9c` |
| CISCO-DAI | [Cisco Catalyst 9300 IOS XE 17.12 Security Configuration Guide; Dynamic ARP Inspection](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-12/configuration_guide/sec/b_1712_sec_9300_cg/configuring_dynamic_arp_inspection.html) | `9854cae0ff0b5bd4c1d36ba32cecfc6a35be0face1af8cbd09d94352dac93625` |
| CISCO-NGFW | [Cisco What Is a Next-Generation Firewall?; living page read 2026-12-20](https://www.cisco.com/site/us/en/learn/topics/security/what-is-a-next-generation-firewall.html) | `66e8ca45c3d4a4ff00e28152bfa1585fded8db5380b6c29256e5ce2891797cca` |
| AWS-WAF | [AWS WAF documentation; What is AWS WAF?; living page read 2026-12-20](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) | `0fb152a1f57793a4fd3288500306db3a032be07b8a2a932cfa66f4d9fca1dd06` |

### R18 unsuccessful or unused candidate evidence

| Candidate | Result | Disposition |
|---|---|---|
| [CISCO-L2](https://www.cisco.com/c/en/us/about/security-center/securing-layer-2.html) | HTTP 404; Unavailable; SHA-256 `45772ef507df0f65c1a8bcca49862bb47a547fcb1304721b646c0950245997a1` | Not cited for a teaching claim |
| [CISCO-VLAN](https://www.cisco.com/c/en/us/products/collateral/switches/catalyst-6500-series-switches/white_paper_c11_605972.html) | HTTP 200; Generic/empty content, not supporting text; SHA-256 `b43f295bc663f307ebebc7c912096c301b532c7e9fb0dceb2cda3abe4db54f8f` | Not cited for a teaching claim |
| [AWS-DDOS](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/edge-locations.html) | HTTP 200; Generic/empty content, not supporting text; SHA-256 `4d0ca20cda44343379dd439cc15281cebfff25ae50292044c0bd2afefec4007b` | Not cited for a teaching claim |
| [NSA-NETWORK](https://media.defense.gov/2022/Mar/01/2002947139/-1/-1/0/CTR_NSA_NETWORK_INFRASTRUCTURE_SECURITY_GUIDANCE_20220301.PDF) | HTTP 403; Unavailable; SHA-256 `c3bdcf9bd5ec49ddf1a4a245864027d51a9be5beee595d926140f0521cccc3b2` | Not cited for a teaching claim |
| [CISCO-DHCP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-12/configuration_guide/sec/b_1712_sec_9300_cg/configuring_dhcp.html) | HTTP 404; Unavailable; SHA-256 `45772ef507df0f65c1a8bcca49862bb47a547fcb1304721b646c0950245997a1` | Not cited for a teaching claim |
| [CISCO-BASELINE](https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Security/Baseline_Security/securebasebook/sec_chap2.html) | HTTP 404; Unavailable; SHA-256 `45772ef507df0f65c1a8bcca49862bb47a547fcb1304721b646c0950245997a1` | Not cited for a teaching claim |
| [CISCO-SNOOP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-12/configuration_guide/sec/b_1712_sec_9300_cg/configuring_dhcp_snooping.html) | HTTP 404; Unavailable; SHA-256 `45772ef507df0f65c1a8bcca49862bb47a547fcb1304721b646c0950245997a1` | Not cited for a teaching claim |

## RASQ-HPW03 — Howard, Pincus and Wing, Measuring Relative Attack Surfaces

Source: M. Howard, J. Pincus and J. M. Wing, "Measuring Relative Attack Surfaces," CMU-CS-03-169, Carnegie Mellon University, August 2003, https://www.cs.cmu.edu/~wing/publications/Howard-Wing03.pdf (also Ch. 8 in *Computer Security in the 21st Century*, Springer, 2005).

Verification: `verified_selected_claims`; retrieved by the supervisor 2026-12-22 (abstract and Sec. I read). Replaces the earlier Crossref metadata-only record. Used by D03 slide `d03-attack-surface-rasq`.

Evidence excerpts:

- Abstract: "We propose a metric for determining whether one version of a system is more secure than another with respect to a fixed set of dimensions."
- Sec. I: "Based on these 17 attack vectors, he computes a 'measure' of the attack surface, which he calls the Relative Attack Surface Quotient (RASQ), for seven running versions of Windows."
- Sec. I: "the attack surface of Windows Server 2003 increases only marginally when IIS is enabled" (a configuration comparison).

Permitted interpretation: RASQ is a relative measure that compares attack surfaces across versions and configurations of a system over a set of attack vectors. No formula is taught.
