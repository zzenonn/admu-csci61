# Source verification record

Checked 2026-12-16 through bounded public HTTP reads. These are claim-level planning records, not lab or runtime evidence. SHA-256 values identify response bytes at the recorded URL; source text can change. External documents are depth references for original explanations with citations. No external artwork is approved by these reads. Reverify the exact teaching claims at production freeze.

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
