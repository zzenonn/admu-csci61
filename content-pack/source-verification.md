# Source verification record

Checked 2026-12-16, with case/IAM/agency and vendor/supply-chain verification added 2026-12-20 through local source reading and bounded public HTTP reads. These are claim-level planning records, not lab or runtime evidence. SHA-256 values identify response bytes or the supplied PDF at the recorded location; source text can change. External documents are depth references for original explanations with citations. No external artwork is approved by these reads. Reverify the exact teaching claims at production freeze.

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
| EMV-10 | The paper supports feasible fixes on either side and formally evaluates them. | I; IV-D; IV-G. I states either proposed solution would limit relaying's impact; IV-G supports countermeasures for the ordinary-payment issue. State the result and scope, with no protocol fields, message contents, proof details or attack steps. |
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
