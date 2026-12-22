# Risk and Threat Modeling — lecture companion

CSCI 61, Security and Risk Management. This companion follows the slides in order. Each entry is anchored by its slide ID. Sources are cited in each entry and listed at the end.

<a id="d03-cover"></a>
## 1. Risk and Threat Modeling (`d03-cover`)

Risk and Threat Modeling is the third part of the Security and Risk Management module. The first part set out security concepts such as confidentiality, integrity and availability; the second covered governance, meaning who directs the security program and who is accountable. This lecture supplies the information accountable people need to decide what to protect and how much effort to spend. It moves through five parts: what risk is; threat modeling and threat agents; the attack surface, including applications built on large language models and third-party suppliers; risk assessment methods; and risk responses and controls, followed by a documented payment case and vendor risk treatment.

<a id="d03-risk-goal"></a>
## 2. Risk management keeps risk at a level the risk owner accepts; it does not eliminate risk. (`d03-risk-goal`)

Risk cannot be removed from a system that is in use. Every service exposed to users is also exposed to misuse, every stored record can be disclosed, and every device can fail. Risk management therefore aims at an acceptable level, not at zero.

The level is set by the **risk owner**: the person or role accountable for the decision about a risk. Governance defines who those owners are; risk management gives them the information to decide. Two consequences follow. A remaining risk is not automatically a failure, because it can be a deliberate and documented choice. And one risk can be acceptable to one owner and unacceptable to another, which the payment case near the end makes concrete.

The slide closes by introducing the cycle figure that follows.

<a id="d03-risk-cycle"></a>
## 3. Context, assessment, treatment and monitoring inform one another continuously. (`d03-risk-cycle`)

The figure places **Context** in the centre, with **Assess**, **Treatment** and **Monitor** around it. Every connection is two-way.

- *Context* (also called framing) sets assumptions, constraints, risk tolerance and priorities.
- *Assessment* identifies risks and estimates their likelihood and impact.
- *Treatment* (response) selects and implements an action such as a control.
- *Monitoring* checks whether risks, assets and controls change.

NIST SP 800-39 (March 2011, §2.1) describes the same four components as frame, assess, respond and monitor. The arrows are two-way because each activity changes the others: monitoring can reveal a new threat that triggers reassessment, and a treatment decision can change the context. The figure returns implicitly later, when the risk context is examined on its own.

<a id="d03-risk-elements"></a>
## 4. Determining risk requires identifying assets and acknowledging threats and vulnerabilities. (`d03-risk-elements`)

Four definitions carry the rest of the lecture. NIST SP 800-30 Rev. 1 (September 2012) defines a **threat** as any circumstance or event with the potential to adversely affect operations, assets or individuals, and a **vulnerability** as a weakness in a system, procedure, internal control or implementation that a threat source could exploit. An **asset** is something of value to its owner. **Risk** is the combination of how likely an adverse event is and how severe its impact would be; NIST describes it as typically a function of the degree of harm and the likelihood of harm.

Risk is therefore not probability alone. A frequent event with trivial impact and a rare event with severe impact can both deserve attention. For adversarial exploitation all three are needed: without an asset nothing is harmed, without a threat source nothing acts, and without a vulnerability there is no weakness to exploit. Non-adversarial hazards, such as a flood or a power failure, can cause harm without anyone exploiting a weakness.

<a id="d03-assets"></a>
## 5. An asset is anything with value to its owner, whether tangible or intangible. (`d03-assets`)

An asset has value to its owner. **Tangible** assets, such as laptops, servers, network equipment and buildings, have physical form and usually a known price, which makes their replacement cost easier to estimate; their total value to the business also depends on the harm their loss would cause, such as downtime or exposed data. **Intangible** assets, such as customer data, intellectual property, reputation and customer trust, are often worth more but are harder to value, because their worth lies in what would be lost if they were disclosed, altered or unavailable.

Value depends on the owner: the same dataset can be routine for one organization and critical for another. The examples are illustrative, not a complete inventory.

<a id="d03-asset-management"></a>
## 6. Asset management identifies each asset, its value and its owner. (`d03-asset-management`)

Asset management has three steps, in this order. First, **identify the assets**: hardware, software, data, services and the people who operate them. An asset missing from the inventory may still benefit from general controls, but the omission makes systematic protection, risk assessment and clear accountability harder. Second, **identify each asset's value**, so that protection is proportionate to what is at stake. Value is more than purchase price: it includes the wider consequences of loss or disruption, legal and contractual obligations, and the organization's risk tolerance, which NIST SP 800-39 (March 2011, §2.1) places in the risk frame. A control costing more than everything at stake is hard to justify, yet a cheap asset can still need strong protection. Third, **identify each asset's owner**, who is accountable for it and decides how much risk to it is acceptable.

When accountability for an asset is unclear, risk decisions can stall. The payment case later shows a related pattern in reported statements: each company said the other was responsible for the fix.

<a id="d03-section-threat-modeling"></a>
## 7. Threat Modeling (`d03-section-threat-modeling`)

This part covers who or what can harm the assets: threat sources and events, actor characteristics, assessment methodologies including MITRE ATLAS, the categories of threat sources, and two classic schemes for grouping and ranking threats, STRIDE and DREAD.

<a id="d03-threat-modeling-overview"></a>
## 8. Threat modeling identifies threat sources and the events they cause. (`d03-threat-modeling-overview`)

Threat modeling analyzes the threats in the organization's actual operating environment. Two terms are central. A **threat source** is the actor or circumstance that causes harm; a human or organizational source, such as an attacker or an erring user, is also called a threat actor or threat agent. A flood or a hardware fault is a threat source, not an actor. A **threat event** is the event or situation the source initiates or causes. NIST SP 800-30 Rev. 1 states that threat events are caused by threat sources.

NIST's taxonomy (Table D-2) has four types of source: **adversarial**, **accidental**, **structural** and **environmental**. These organize the threat-source slides that follow. One event can have several sources: NIST's example is a server taken offline by a denial-of-service attack, a malicious administrator, an administrative error, a hardware fault or a power failure. The analysis starts from the operating environment because a bank, a hospital and a school face different sources.

<a id="d03-actor-characteristics"></a>
## 9. Threat actors differ in motivation, capabilities and persistence. (`d03-actor-characteristics`)

Three characteristics describe an adversarial actor.

- **Motivation** is why the actor acts, for example money, activism or espionage. It indicates which assets attract attention.
- **Capabilities** are the skills, tools and resources the actor can apply. A casual attacker reuses public tools; a well-resourced group can build new ones.
- **Persistence** is how long and how hard the actor keeps trying after an initial failure.

NIST SP 800-30 Rev. 1 uses related but different characteristics, capability, intent and targeting, which reappear as columns in its assessment template. Targeting describes how specifically an actor aims at this organization; persistence describes how long the actor keeps trying, so the two are not equivalent. These characteristics feed likelihood: a capable, motivated and persistent actor is more likely both to start and to succeed in an attack. The slide ends by introducing the actor-path figure.

<a id="d03-actor-path"></a>
## 10. A threat actor exploits a vulnerability to harm an asset; likelihood and impact describe that path. (`d03-actor-path`)

The figure shows three boxes: **Threat actor → Vulnerability → Asset**. The first arrow is labelled *exploits* with *likelihood*; the second is labelled *harms* with *impact*.

The figure begins with the actor. Whether the actor manages to exploit the vulnerability depends on the actor's characteristics and on how exposed the weakness is; that is likelihood. If the exploit succeeds, the asset is harmed, and the severity of that harm is impact. Risk combines the two.

The figure also shows where defenders act. Removing or reducing the vulnerability lowers likelihood. Protecting the asset, or reducing the value exposed, lowers impact.

<a id="d03-methodologies"></a>
## 11. Established methodologies structure threat and risk assessment for different contexts. (`d03-methodologies`)

Methodologies make the analysis repeatable.

- **HTRA**, the Harmonized Threat and Risk Assessment Methodology (TRA-1), is published by the Canadian government. The Canadian Centre for Cyber Security describes it as a set of tools addressing all assets, employees and services at risk, ready to integrate with project management and system development life cycles (page modified 15 May 2022).
- **NIST SP 800-30 Rev. 1**, *Guide for Conducting Risk Assessments* (September 2012), is the methodology this lecture uses most. It supplies the threat-source taxonomy, the qualitative risk matrix and the adversarial risk template.
- **ISO 31000:2018** provides guidelines on managing risk that "can be customized to any organization and its context" (BSI public Scope preview, checked 21 Dec 2026). It is an ISO standard, not a joint ISO/IEC one.
- **ISO/IEC 27005:2022** gives guidance on managing information security risks, including the "implementation of the information security risk requirements specified in ISO/IEC 27001" (BSI public Introduction preview, checked 21 Dec 2026).

The ISO descriptions stay at the level of the publisher's public previews; clause detail is not taught here.

<a id="d03-atlas"></a>
## 12. MITRE ATLAS adds artificial intelligence (AI) adversary techniques to a threat model. (`d03-atlas`)

MITRE ATLAS, the *Adversarial Threat Landscape for AI Systems* (AI meaning artificial intelligence), is a public knowledge base of adversary tactics, techniques and procedures used against AI systems. A **tactic** is the adversary's goal at a stage, such as reconnaissance; a **technique** is how that goal is achieved.

ATLAS has a supporting role. During threat identification it helps list plausible AI-specific threat events, and NIST SP 800-30 explicitly allows threat events to be described in terms of tactics, techniques and procedures. Likelihood, impact and response still come from the chosen methodology, so ATLAS does not replace the risk process.

ATLAS is also different from the OWASP Top 10 for applications built on large language models. That list ranks categories of application risk, such as prompt injection, whereas ATLAS catalogues adversary behavior.

This lecture cites ATLAS data release 2026.11 (atlas-data commit `1d789c0`, 27 November 2026). No individual technique identifier is taught. The slide ends by introducing the adversarial-agent table.

<a id="d03-adversarial-agents"></a>
## 13. Adversarial agents differ by motivation; capability varies within each group. (`d03-adversarial-agents`)

The table groups adversarial agents by **motivation**, with typical agents and unnamed example patterns:

| Motivation | Typical agents | Example pattern |
|---|---|---|
| Nuisance, curiosity | Insiders, spammers, script kiddies | Website defacement for bragging rights; self-spreading worms |
| Monetary gain | Organized crime | Advance-fee email scams; banking trojans, botnets, exploit kits for hire |
| Notoriety, activism, defamation | Hacktivists | Data leaks and defacement for a cause |
| National security, economic espionage | Nation-state actors, APTs | Long-running espionage; sabotage of industrial control systems |

An **APT** (advanced persistent threat), as NIST SP 800-30 Rev. 1 (Appendix B, citing SP 800-39) defines it, is an adversary with sophisticated expertise and significant resources that uses multiple attack vectors and pursues its objectives repeatedly over an extended period, adapting to defenders' efforts to resist it. Remaining hidden inside a network for a long time is one possible pattern, not the definition.

Advance-fee scams, which promise a reward in exchange for an up-front payment, belong under monetary gain. An actor type can have more than one motive: an insider might act from curiosity or for money. The rows are not a sophistication ladder. NIST SP 800-30 treats capability, intent and targeting as separate characteristics. A criminal group can be more capable than a state-linked one, and an insider can be highly skilled. One point holds across all groups: attacks continue as perpetrators sharpen their skills, so an actor's capability is not fixed. Specific named incidents are discussed in class rather than in these notes.

<a id="d03-ai-techniques"></a>
## 14. Generative AI is a tool that changes an agent’s technique, not its motive or category. (`d03-ai-techniques`)

Generative AI is a **tool**. It changes how an actor carries out an attack, not why the actor attacks or which category the actor belongs to. The FBI's Internet Crime Complaint Center public service announcement I-120324-PSA (3 December 2024) describes criminals using generative AI for fraud.

- **AI-written phishing.** *Phishing* is a deceptive message that tricks someone into revealing data or paying. AI-generated text makes such messages fluent and tailored, including *spear phishing*, which targets a particular person, and produces them at scale.
- **Voice deepfakes.** A *deepfake* is AI-generated audio or video that imitates a real person. The FBI describes vocal cloning used to impersonate relatives or public figures to obtain payments or bank access.
- **Video deepfakes.** AI-generated video of public figures lends credibility to fraud schemes.
- **Impersonation.** AI-generated profile images and fraudulent identity documents support fake personas.

Three things stay distinct: the human **actor** (for example, a fraud group with a monetary motive), the **tool** (generative AI) and the **technique** (phishing or impersonation). AI raises capability and scale; motive and category stay as in the previous table. The FBI's recommended safeguards include verifying a caller by hanging up and calling the organization on a known number. The slide ends by introducing the non-adversarial table.

<a id="d03-non-adversarial-agents"></a>
## 15. Accidental, structural and environmental sources cause harm without any intent to attack. (`d03-non-adversarial-agents`)

NIST SP 800-30 Rev. 1, Table D-2, defines three non-adversarial categories of threat source.

- **Accidental**: users, and privileged users or administrators, whose erroneous actions during everyday work cause harm, such as sending data to the wrong recipient or setting permissions too loosely.
- **Structural**: failures of organization-controlled resources. These include IT equipment (storage, processing, communications, display, sensors, controllers), environmental controls (temperature, humidity, power supply) and software (operating systems, networking, general and mission-specific applications). They fail through aging, resource depletion, or conditions that exceed expected operating parameters.
- **Environmental**: events outside the organization's control. These are natural or man-made disasters such as fire, flood and earthquake; unusual natural events such as sunspots; and failures of infrastructure the organization depends on, such as telecommunications and electrical power.

These sources need controls just as attackers do: training and change control for errors, maintenance and redundancy for failures, and backups and alternate sites for disasters. The slide ends by introducing STRIDE.

<a id="d03-stride"></a>
## 16. STRIDE groups threats by the security property each one violates. (`d03-stride`)

STRIDE is Microsoft's mnemonic for six threat categories. The Microsoft Threat Modeling Tool documentation was last updated 25 August 2022. Each category pairs with the security property it violates:

| Letter | Threat | Property violated |
|---|---|---|
| S | Spoofing: using another identity or its credentials | Authenticity |
| T | Tampering: maliciously modifying data at rest or in transit | Integrity |
| R | Repudiation: denying an action the system cannot prove | Non-repudiation |
| I | Information disclosure: exposing data to people not entitled to it | Confidentiality |
| D | Denial of service: making a service unavailable to valid users | Availability |
| E | Elevation of privilege: gaining privileged access | Authorization |

The category name is *elevation* of privilege. The property column is the standard teaching mapping, consistent with Microsoft's category descriptions. Grouping threats this way exposes gaps: if a model lists no repudiation threats, either the system has none or the analysis missed one property.

<a id="d03-dread"></a>
## 17. DREAD ranks threats on five criteria, of which only two describe impact. (`d03-dread`)

DREAD comes from Microsoft's guidance *Improving Web Application Security: Threats and Countermeasures* (J.D. Meier et al., June 2003, Chapter 3). Microsoft now marks that content as retired, so the lecture presents DREAD as a **historical prioritization heuristic**.

| Criterion | What it rates | Mainly |
|---|---|---|
| Damage potential | Severity of harm | Impact |
| Reproducibility | How reliably the attack repeats | Likelihood |
| Exploitability | Skill and effort needed | Likelihood |
| Affected users | How many people are harmed | Impact |
| Discoverability | How easily the weakness is found | Likelihood |

The guidance rated each criterion 1 to 3 and added the ratings, giving a total of 5 to 15. Totals of 12–15 counted as high, 8–11 as medium and 5–7 as low.

Only two criteria describe impact; the other three describe likelihood. DREAD is therefore not an impact rating. The likelihood/impact grouping in the *Mainly* column is this lecture's analysis. The guidance itself notes that team members often disagree on ratings, and adding ordinal scores hides that subjectivity.

<a id="d03-section-attack-surface"></a>
## 18. The Attack Surface (`d03-section-attack-surface`)

This part defines the attack surface and attack vectors. It extends them to applications built on large language models and to suppliers, and explains how the surface is found and validated.

<a id="d03-attack-surface-rasq"></a>
## 19. The attack surface is every point an attacker can reach; RASQ compared it between versions. (`d03-attack-surface-rasq`)

NIST (SP 800-53 Rev. 5 glossary) defines the **attack surface** as the set of points on the boundary of a system where an attacker can try to enter, cause an effect on, or extract data. An **attack vector** is the path or means by which an attacker reaches one of those points. A smaller, better-understood surface gives fewer opportunities.

The **Relative Attack Surface Quotient (RASQ)** comes from Michael Howard, Jon Pincus and Jeannette Wing, "Measuring Relative Attack Surfaces," Carnegie Mellon University technical report CMU-CS-03-169 (August 2003). The report proposes "a metric for determining whether one version of a system is more secure than another with respect to a fixed set of dimensions." It builds on Howard's measure over 17 attack vectors, applied to seven running versions of Windows, and notes that the attack surface of Windows Server 2003 "increases only marginally when IIS is enabled," a comparison of configurations. Its central idea is *relative*: it compares the attack surface of versions or configurations of the same system, so a team can show whether a release exposes more or less than the one before. It is presented here as a historical idea, and its formula is not taught. The vector list on the next slide is a broader illustrative checklist, not RASQ's formal method.

<a id="d03-attack-vectors"></a>
## 20. Attack vectors span networks, input, hardware, people and physical access. (`d03-attack-vectors`)

Five vector groups give an illustrative checklist for completeness:

- **Network**: services listening on ports, and the protocols they use.
- **Customer-supplied input**: web forms, uploaded files, API calls. Injection attacks start here.
- **Hardware**: processor design flaws, for example side channels that leak data between programs through timing.
- **Social engineering**: deceiving people rather than machines. The AI-written phishing and voice or video deepfakes described with the threat agents belong here, as the same vector made more convincing.
- **Physical access**: stolen devices, exposed ports, entry to buildings.

The checklist is broader than any formal measure and is not a RASQ calculation.

<a id="d03-llm-terms"></a>
## 21. A large language model (LLM) application adds inputs that cross trust boundaries. (`d03-llm-terms`)

Applications built on a **large language model (LLM)**, a model that generates text from its input (the *prompt*), add new entry points.

- **Retrieval**: the application fetches documents such as web pages, emails or files and adds them to the prompt (as in retrieval-augmented generation).
- **Tool**: a function or API the application lets the model call, for example to send email, query a database or run code.
- **Model artifact**: the stored file of model weights and configuration that the application loads, often obtained from a supplier or public repository.
- **Trust boundary**: a line where data or control passes between parts trusted to different degrees, such as from an anonymous user into the application.

Each of the four elements crosses such a boundary. The slide ends by introducing the architecture figure.

<a id="d03-llm-surfaces"></a>
## 22. Prompts, retrieved documents, tools and model files each cross a trust boundary. (`d03-llm-surfaces`)

The figure is an **illustrative architecture**, not a specific product. The **Application** and **LLM** sit inside a dashed trust boundary. Each connection across it carries different trust and authority assumptions: user input and external documents are usually untrusted, while a tool destination such as a database may hold more authority than the application. Four numbered surfaces cross the boundary:

1. **Prompt**: user input enters from *User*.
2. **Retrieved documents**: external content from web pages, email or files enters the prompt.
3. **Tool calls**: the model's output leaves as actions on email, databases or code runners.
4. **Model file**: an artifact from a supplier or repository becomes the model itself.

The direction of the arrows matters. Surfaces 1, 2 and 4 bring untrusted data or code in; surface 3 turns model output into effects outside the application. The OWASP entry LLM01:2025 *Prompt Injection* notes that retrieval-augmented generation and fine-tuning do not fully prevent prompt injection, so each boundary needs its own controls. The slide's caption introduces the table that follows.

<a id="d03-llm-surface-stakes"></a>
## 23. What crosses each surface can change what the application does. (`d03-llm-surface-stakes`)

Each surface links attacker-controlled input to something at risk:

| Surface | Attacker-controlled input | At risk |
|---|---|---|
| Prompt | Instructions typed to override the application | System instructions; other users' data, if the application can reach it |
| Retrieved documents | Hidden instructions in a web page, email or file | The model's answers and actions |
| Tools | Injected request to call a tool | Systems and data the tool can change |
| Model file | Tampered or malicious model artifact | Model behavior; loader host with unsafe loading |

OWASP LLM01:2025 calls the first *direct* and the second *indirect* prompt injection. Other users' data is at risk at the prompt only if the model or application can reach that data; prompt injection alone does not create cross-user access. OWASP's mitigations include least privilege and human approval for high-risk actions, and separating and marking untrusted content. The host risk at the model file is conditional: PyTorch's security policy (SECURITY.md, checked 21 Dec 2026) states that "PyTorch models are programs" and warns that running untrusted models can run untrusted code. Loading an inert weight file through a safe path does not carry that host risk. NIST AI 100-2 E2025 (24 March 2025) provides the wider taxonomy of adversarial machine learning, including attacks on models across the life cycle. The examples are illustrative; secure design (04) places controls on these boundaries, and AI Security (06) revisits them.

<a id="d03-defining-attack-surface"></a>
## 24. Defining the attack surface takes an attacker’s mindset and technical tools. (`d03-defining-attack-surface`)

Defenders find the attack surface in two ways.

**Mindset.** Defining the surface takes an attacker's way of thinking:

- *creative*: imagining uses the designers did not intend;
- *persistent*: not stopping at the first obvious path;
- *methodical* and *structured*: covering every component and vector, which frameworks such as STRIDE support.

**Technical tools.** These supply the evidence:

- *vulnerability assessment tools* scan for known weaknesses;
- *log analysis* shows which services are reached and probed;
- *honeypots* and *honeynets* are decoys. NIST's glossary defines a honeypot as a system or resource designed to be attractive to intruders, and a honeynet is a network of them. Because a decoy has no legitimate users, unexpected or unsolicited activity there is suspicious, apart from the owner's own administration, monitoring and authorized tests, so it reveals what attackers look for.

<a id="d03-validating-attack-surface"></a>
## 25. Penetration testing and SIEM check whether the defined attack surface matches reality. (`d03-validating-attack-surface`)

Validation checks whether the attack surface that has been defined matches the real system.

- **Penetration testing**: a test in which assessors working under agreed constraints try to circumvent or defeat a system's security features (NIST SP 800-12 Rev. 1; SP 800-53 Rev. 5). A successful path proves a vector is real.
- **SIEM (security information and event management)**: a tool that gathers security data from many components and presents it as actionable information in one interface (NIST SP 800-128). It shows which paths attackers actually probe.

Testing shows what is possible; monitoring shows what is happening. The course laboratory [Lab 07: Penetration Testing](../labs/lab07_penetration_testing.md) covers penetration testing, and its instructions stay in the lab.

<a id="d03-vendor-threat-sources"></a>
## 26. Vendors and dependencies are both threat sources and attack surface. (`d03-vendor-threat-sources`)

**Vendors**, suppliers, service providers and software dependencies play two roles.

**As threat sources.** NIST SP 800-161 Rev. 1 Update 1 (May 2022, updated 1 November 2024) describes supply-chain risk as potential harm arising from suppliers, their supply chains and their products or services. NIST SP 800-30 lists *supplier* among the adversarial organization types, and suppliers can also cause accidental harm.

**As attack surface.** The access an organization grants third parties, such as remote support accounts, data feeds and integrations, is part of its surface. Developers often hold privileged access, and outsourcing reduces the acquirer's visibility and control.

**Fourth parties** is this lecture's term for NIST's *sub-tier* suppliers, the suppliers' own suppliers. The organization may have limited visibility into those parties, which supplier disclosures and audits can improve, and a disruption several tiers down can still reach it. A general pattern NIST describes is a breach that entered through a service vendor's network access. Specific incidents are discussed in class. The slide ends by introducing the supply-chain flow.

<a id="d03-supply-chain-flow"></a>
## 27. Supply-chain attacks enter through trusted dependencies, builds and updates. (`d03-supply-chain-flow`)

The flow runs **Supplier and fourth parties → Dependencies → Build pipeline → Update or package → Organization**. Three attack points are marked:

- a **compromised dependency** carries malicious code into every product that includes it;
- **stolen signing credentials** let malicious software be signed as genuine;
- a **malicious update** delivers the result.

The last two arrows form the **trusted channel**. NIST SP 800-204D (February 2024) describes the software supply chain as writing code, managing dependencies, and building, packaging and delivering software. An attack compromises an artifact, a step or an actor and propagates downstream. Such attacks are attractive because they arrive through legitimate channels that consumers already trust. A defect differs from an attack by intent.

Model files from the LLM figure are one such artifact. Package verification is covered in 05 Secure Software Implementation; the AI model and data supply chain is covered in 06 AI Security.

<a id="d03-section-risk-management"></a>
## 28. Risk Management (`d03-section-risk-management`)

This part defines risk management precisely, explains why it is difficult, and sets out the risk context that frames every assessment. Its subtitle introduces the figure on the next slide: risk is first identified and treated, then monitored so that it stays within acceptable limits.

<a id="d03-risk-management-defined"></a>
## 29. Risk management identifies and treats risk, then monitors it within acceptable limits. (`d03-risk-management-defined`)

Risk management identifies each risk, treats it with one of the responses described later, and monitors it so the level of risk stays within acceptable limits. The figure shows this as a two-step flow, from *identify and treat* to *monitor*. Here **risk** means the likelihood of an adverse event combined with its impact on business goals. NIST SP 800-30 Rev. 1 (Task 2-6) states that organizations assess risk as a combination of likelihood and impact.

Probability alone is not risk. A probability says nothing about consequence, and impact alone ignores how often an event happens. Monitoring closes the cycle introduced at the start, because threats, assets and controls all change over time.

<a id="d03-risk-management-qualities"></a>
## 30. Risk management must be structured, thorough and timely. (`d03-risk-management-qualities`)

Risk management needs three qualities.

- **Structured**: it uses the same steps and scales each time, so assessments can be compared and trends tracked.
- **Thorough**: it covers everything in scope, because an omitted asset, threat or vector can leave risks unidentified or inadequately assessed, even where general controls already apply to it.
- **Timely**: it delivers results while they can still inform the decision they support. An assessment meant to decide whether a system should go live is of little use for that decision once the system is live; assessments after deployment remain valuable for ongoing operational decisions such as changes, monitoring priorities and renewals.

The three qualities pull against each other, which is why management sets the scope and depth of an assessment.

<a id="d03-risk-inexact"></a>
## 31. Risk is an inexact science because true likelihood and impact are hard to determine. (`d03-risk-inexact`)

Risk is an inexact science. True likelihood is rarely known: successful attacks are often hidden, adversaries adapt to controls, and data from other organizations may not transfer. Impact estimates rest on assumptions about asset value, recovery time and reputational effect.

NIST SP 800-30 Rev. 1 asks organizations to make uncertainty, assumptions and subjective judgments explicit. It notes that for advanced persistent threats, likelihood can be highly uncertain. The response is not to skip assessment but to treat results as informed estimates, revisit them, and avoid false precision.

<a id="d03-risk-context"></a>
## 32. The risk context sets the laws, appetite, market forces and scope an assessment must respect. (`d03-risk-context`)

Context sits at the centre of the risk-management cycle, and every other activity depends on it. It has four elements.

- **Laws and regulations** impose requirements that are not optional, such as data-privacy obligations.
- **Risk appetite** is how much risk management will take on in pursuit of its goals. It sets the *acceptable levels of risk* that residual risk is later compared against.
- **Market forces**, such as competitors, customers and partners, shape what the business must do and what failures would cost.
- **Scope** fixes which systems, processes and sites are assessed.

A change in any of these can change which risks are acceptable.

<a id="d03-section-risk-assessment"></a>
## 33. Risk Assessment (`d03-section-risk-assessment`)

This part covers where assessment starts and how risks are identified. It then presents three ways to analyze them, including a worked example, followed by NIST's assessment template and the report and register that record the results.

<a id="d03-assessment-scope"></a>
## 34. Assessments start with high-risk areas, at the depth management prescribes. (`d03-assessment-scope`)

Assessment resources are usually limited, so assessment typically starts where risk is likely to be highest; a small scope may allow everything to be assessed at once. **Financial systems** attract fraud and theft. **New or recently changed systems** can introduce weaknesses that have not yet been recognized, such as configuration errors, so they merit reassessment, even though some new systems are tested extensively before release. **Areas management identifies**, for example after an incident, an audit finding or an acquisition, are added to the list. Management also prescribes the **level of assessment**, balancing thoroughness against cost and time.

<a id="d03-assessment-process"></a>
## 35. A risk assessment identifies risk, analyzes it and reports the result. (`d03-assessment-process`)

A risk assessment has three stages.

1. **Identification of risk** through threat modeling. As an elaboration of this first stage, not a separate one, threat identification examines two sides: the threat sources and events that could cause harm (the adversary's side), and the organization's own vulnerabilities and assets (its own side). Both are needed, because a threat list is of little use without knowing which weaknesses the threats can exploit.
2. **Assessment** of each identified risk's likelihood and impact, using the methods that follow.
3. **Reporting** to decision makers, who then choose responses.

<a id="d03-identification-sources"></a>
## 36. Past incidents, reports, audits, tests and scenarios reveal an organization’s vulnerabilities. (`d03-identification-sources`)

Vulnerabilities come to light through several sources.

- **Historical incidents**, whether in the organization itself, in its industry sector or in its region, where actors and conditions may be similar.
- **Trouble reports** from help desks and operations, which reveal recurring weaknesses.
- **Audits**, which test whether controls exist and work.
- **Penetration tests and assessments**, which show exploitable weaknesses directly.
- **Scenarios**, which reason step by step through events that have not yet happened.

Using several sources together gives a more complete picture than any single one.

<a id="d03-analysis-approaches"></a>
## 37. Risk can be analyzed qualitatively, quantitatively or semi-quantitatively. (`d03-analysis-approaches`)

Risk can be analyzed in three ways.

- **Qualitative**: a level of risk for each stakeholder on an ordered scale from very low to very high. It is fast and works when data is scarce, but the levels are judgments.
- **Quantitative**: numerical estimates of likelihood and impact, such as event frequencies, downtime or money. The example used in this lecture models annual financial loss. Quantitative analysis supports cost-benefit comparison but needs reliable data.
- **Semi-quantitative**: qualitative levels mapped to bins or scores. NIST SP 800-30 Rev. 1 gives bins such as 0–15 and 16–35, or scales such as 1–10, which translate easily into qualitative terms while still allowing relative comparison.

Expert judgment remains visible in all three approaches. The slide ends by introducing NIST's matrix.

<a id="d03-qualitative-matrix"></a>
## 38. A qualitative matrix combines likelihood and impact into a level of risk. (`d03-qualitative-matrix`)

The table reproduces NIST SP 800-30 Rev. 1, Table I-2. Each cell combines a likelihood row with an impact column.

| Likelihood ↓ / Impact → | Very Low | Low | Moderate | High | Very High |
|---|---|---|---|---|---|
| Very High | Very Low | Low | Moderate | High | Very High |
| High | Very Low | Low | Moderate | High | Very High |
| Moderate | Very Low | Low | Moderate | Moderate | High |
| Low | Very Low | Low | Low | Low | Moderate |
| Very Low | Very Low | Very Low | Very Low | Low | Low |

Two readings show the pattern: moderate likelihood with high impact gives moderate risk, and very low likelihood with very high impact gives only low risk. *Likelihood* here means that the threat event occurs **and** results in adverse impact. The table is NIST's example scale, and organizations tailor it to their own needs.

<a id="d03-matrix-combination"></a>
## 39. “Likelihood × impact” names a combination; ordinal ratings are looked up, not multiplied. (`d03-matrix-combination`)

"Likelihood × impact" is shorthand for a **combination**, not arithmetic on labels. Very low to very high are *ordinal* categories: they have an order but no fixed numeric gaps. Assigning the values 1 to 5 and multiplying would create false precision and would not reproduce NIST's table.

NIST notes that the risk level is typically not higher than the impact level, and that likelihood can reduce risk below it. That is why the very-low row stays low even at very high impact. Each organization adapts the table to its own risk tolerance. Real multiplication is valid only when both factors are appropriately defined numerical estimates, such as a rate per year and a money amount, as in the quantitative model on the next slide.

<a id="d03-quantitative-terms"></a>
## 40. One quantitative model expresses likelihood and impact as expected annual financial loss. (`d03-quantitative-terms`)

Quantitative assessment can use many numerical estimates. The model used here, annualized loss expectancy, is a common financial example built from four linked terms.

| Determination | Term | Formula |
|---|---|---|
| Likelihood | ARO, annualized rate of occurrence | events ÷ years |
| Exposure | EF, exposure factor | loss value ÷ AV (asset value) |
| Impact | SLE, single loss expectancy | EF × AV |
| Risk | ALE, annualized loss expectancy | ARO × SLE |

The model has a long history: FIPS PUB 65, *Guideline for Automatic Data Processing Risk Analysis* (1 August 1979), computed ALE as "the product of estimated impact in dollars (I) and estimated frequency of occurrence per year (F)" and selected safeguards by comparing ALE reduction with cost. FIPS PUB 65 supports only that annual loss is impact times annual frequency. AV, EF, SLE and ARO are lecture notation, defined explicitly here and used as "a common notation" for this model; they are not terms taken from FIPS PUB 65. Multiplication is valid here because each term is a numerical estimate. Within this limited monetary model, a control's annual cost can be compared with the expected annual loss it would avoid. That avoided loss depends on the control's effectiveness, so it can be less than the full ALE. ALE is not a universal spending ceiling: wider consequences such as safety, reputation or service disruption, and mandatory legal or contractual obligations, can justify a control regardless of this comparison.

<a id="d03-laptop-example"></a>
## 41. A fleet of ten laptops with three screen failures a year expects US$1,500 of loss annually. (`d03-laptop-example`)

This is a **hypothetical** example, using the lecture notation AV, EF, SLE and ARO defined on the previous slide ("a common notation" for this model). An organization has a fleet of ten laptops, and the fleet as a whole has three screen failures a year.

- **Likelihood**: fleet ARO = 3 per year. This counts failures across the whole fleet; per laptop it would be about 0.3 per year. It does **not** mean that each laptop fails three times.
- **Exposure**: each laptop's AV is US$2,000, and a screen replacement costs US$500, so EF = 500 ÷ 2,000 = 25%.
- **Impact**: SLE = 25% × US$2,000 = US$500 per failure.
- **Risk**: ALE = 3 × US$500 = US$1,500 per year for the fleet.

Considering only these assumed screen-replacement losses, a protection plan's annual cost would be compared with the share of the US$1,500 it actually avoids, which depends on its effectiveness. A plan that prevented every failure would avoid at most US$1,500 a year. The figures are illustrative, not measured.

<a id="d03-nist-template-source"></a>
## 42. NIST’s adversarial risk template first describes the threat event, its source and its relevance. (`d03-nist-template-source`)

NIST SP 800-30 Rev. 1, Table I-5, is a 13-column template with one row per adversarial threat event; Table I-4 describes each column. Columns 1–6:

1. **Threat event**: the event being assessed.
2. **Threat sources**: who could initiate it.
3. **Capability**,
4. **Intent** and
5. **Targeting**: the threat source characteristics.
6. **Relevance**: if the event does not meet the organization's criteria, the remaining columns are not completed.

Non-adversarial events use a separate 11-column template, Table I-7.

<a id="d03-nist-template-risk"></a>
## 43. Columns 7–13 build overall likelihood, then combine it with impact. (`d03-nist-template-risk`)

Columns 7–13 build the risk level:

7. **Likelihood of attack initiation**, judged from capability, intent and targeting.
8. **Vulnerabilities and predisposing conditions**: the weaknesses a source could exploit, and features of the organization or its environment (such as a single data center location or a widely used technology) that make adverse impact more likely.
9. **Severity and pervasiveness** of those conditions.
10. **Likelihood that an initiated attack succeeds** and causes adverse impact.
11. **Overall likelihood**, combining columns 7 and 10.
12. **Level of impact**.
13. **Risk**, combining columns 11 and 12 with the matrix.

The template records each judgment separately, so the reasoning behind a risk level can be reviewed and challenged.

<a id="d03-assessment-report"></a>
## 44. The assessment report ranks risks and separates implemented from planned controls. (`d03-assessment-report`)

The report lists each identified risk with its **severity** and **priority**. Severity and priority differ: two risks of equal severity can have different priorities because of cost, timing or dependencies.

Controls are credited carefully. **Current residual risk** counts only controls that are implemented and shown to be effective. **Planned controls**, those still in development, appear separately, labelled as planned, together with a forecast of the risk once they are in place. Leaving out existing controls would overstate risk; counting planned ones as current would understate it. The slide ends by introducing the register figure.

<a id="d03-risk-register-sources"></a>
## 45. The risk register is the central repository of all known risk, fed from four sources. (`d03-risk-register-sources`)

The figure shows four sources feeding one **risk register**, the central repository of all known risk: **risk assessments**, **trouble tickets**, **audit reports** and **penetration tests**. The sources arrive at different times, so the register is a living record rather than a one-off report, and no risk is forgotten between assessments.

<a id="d03-risk-register-fields"></a>
## 46. Each register entry tracks a risk from identification to resolution. (`d03-risk-register-fields`)

Each register entry records five things:

- the **risk**, described;
- a unique **identifier**, used in tickets and reports;
- its **source**, where it was found;
- its **resolution date and milestones**, a tracked schedule for treatment;
- its **status**, for example open, in treatment or closed.

Many registers also name the **risk owner**, which links each entry to accountability. The status values given here are examples.

<a id="d03-risk-responses"></a>
## 47. Four responses treat a risk: avoid, mitigate, transfer or accept. (`d03-risk-responses`)

A risk can be treated in four ways.

- **Avoidance**: stop the activity that creates the risk, for example retire a service. The cost is the lost benefit.
- **Mitigation (reduction)**: apply controls that lower likelihood, impact or both.
- **Transference (sharing)**: move financial consequences to another party, typically through insurance or a contract. NIST SP 800-39 (§3.3) notes that transfer shifts responsibility or liability, but reduces neither the likelihood of harmful events nor the harm.
- **Acceptance**: knowingly retain a risk that is within the risk appetite. A comparison of treatment cost with expected loss can inform the decision, but acceptance also needs authorization by someone entitled to accept the risk and must respect legal and contractual obligations. Acceptance should be documented and owned.

Responses can be combined. NIST SP 800-161r1-upd1 (Appendix G) applies the same set of responses to supply-chain risk.

<a id="d03-mitigation-controls"></a>
## 48. Mitigation applies managerial, technical or physical controls. (`d03-mitigation-controls`)

Controls have a **type**, which describes how they are implemented.

- **Managerial (administrative)**: policies, procedures and decisions about people.
- **Technical (logical)**: hardware and software mechanisms.
- **Physical**: barriers and devices that protect places and equipment.

A **compensating control** is used in place of a recommended control and provides equivalent or comparable protection (NIST glossary, from CNSSI 4009). It matters when the preferred control is not feasible or not applied. Controls also have a **function**: what they do relative to an incident. The two tables that follow show the functions.

<a id="d03-controls-before"></a>
## 49. Directive, deterrent and preventive controls act before an incident. (`d03-controls-before`)

| Function | Managerial | Technical | Physical |
|---|---|---|---|
| Directive | Policy; awareness sessions | Warning banner | "Do not enter" sign |
| Deterrent | Threat of disciplinary action | Notification of monitoring | "Beware of dog" sign |
| Preventive | Separation of duties | Password | Fence; mantrap |

- **Directive** controls state expected behavior. **Security awareness** belongs here, and it also serves a preventive purpose: NIST SP 800-50, as cited in the NIST glossary, describes awareness as focusing attention on security so people recognize and respond to concerns.
- **Deterrent** controls raise an attacker's expected cost. The *threat* of disciplinary action works through consequences anticipated before any misconduct; discipline actually imposed afterwards responds to an incident, like the employee suspension listed with corrective controls.
- **Preventive** controls are intended to prevent an event or reduce its likelihood. Separation of duties splits a sensitive task so that one person should not be able to complete it alone. A preventive control reduces risk only to the extent it works as implemented; a weak password or a propped-open door achieves little.
- A **mantrap**, which NIST SP 800-53 Rev. 5 now calls an *access control vestibule* (PE-3(8)), is two interlocking doors. It is designed to *prevent* an unauthorized person from following an authorized one inside, so it is a preventive physical control, not a corrective one.

<a id="d03-controls-after"></a>
## 50. Detective, corrective and recovery controls act during and after an incident. (`d03-controls-after`)

| Function | Managerial | Technical | Physical |
|---|---|---|---|
| Detective | Audit | Logs; IDS | Smoke detector |
| Corrective | Employee suspension | System isolation | Fire extinguisher |
| Recovery | Contingency (disaster recovery) plan | Rebuild from backups | Rebuild or relocate the facility |

- **Detective** controls reveal that something has happened. An **IDS** (intrusion detection system) is software that automates detecting intrusions.
- **Corrective** controls limit damage while an incident is under way. Retraining someone after an incident can serve a corrective purpose; NIST's awareness control AT-2 includes training after defined events and lessons from incidents. Awareness itself remains directive and preventive.
- **Recovery** controls restore operation. NIST SP 800-53 Rev. 5 (CP-2, CP-10) describes recovery as executing contingency-plan activities to restore business functions.

The six-function classification is this lecture's teaching taxonomy; NIST supplies the purpose of each individual control.

<a id="d03-inherent-residual-acceptable"></a>
## 51. Effective controls lower inherent risk; residual risk should not exceed acceptable risk. (`d03-inherent-residual-acceptable`)

- **Inherent risk** is the level of risk before any controls are implemented.
- **Residual risk** is the risk that remains after the implemented controls are taken into account.

The relation *total risk − control effectiveness = residual risk* shows direction only. Rating labels and control effectiveness cannot literally be subtracted. A control lowers risk only to the extent that it is shown to work; a misconfigured or untested control may achieve little.

The goal is **residual risk ≤ acceptable risk**, where the acceptable level comes from the owner's appetite in the risk context. Reaching it may take several controls together. If residual risk is still too high, the owner chooses a different response. The case that follows applies these terms.

<a id="d03-visa-transit-context"></a>
## 52. Express Transit traded a locked-phone check for speed at transport barriers. (`d03-visa-transit-context`)

**Case: Apple Pay Express Transit and Visa.** This documented case applies risk-management and cryptographic-verification ideas. Its source is A.-I. Radu, T. Chothia, C. J. P. Newton, I. Boureanu and L. Chen, “Practical EMV Relay Protection,” *2022 IEEE Symposium on Security and Privacy*, pp. 1737–1756, DOI 10.1109/SP46214.2022.9833642.

**Express Transit** is an Apple Pay setting that lets an iPhone pay at transport barriers without the owner unlocking it. With a Visa card set up for Express Transit, the researchers made large *ordinary* contactless payments, not only transit fares, from a locked iPhone; they tested amounts up to £1,000 and used their own personal cards (I, IV-B).

These are published research observations, not a measurement of real-world fraud. The mechanics slides distinguish transport activation, relaying, in-flight field modifications and missing back-end checks (IV-A–IV-G).

<a id="d03-visa-context-end"></a>
## 53. The paper rated technical severity High, and comparisons showed a fix was feasible. (`d03-visa-context-end`)

The paper scores the issue with the **Common Vulnerability Scoring System (CVSS) v3.1** at 7.1, rated **High** (IV-B). CVSS rates the *technical severity* of a vulnerability from its characteristics. It is not an estimate of how often fraud would happen, and it does not by itself measure harm to a particular person. High technical severity and a low likelihood estimate can both be true at once.

The researchers also report that Mastercard on iPhone and Visa on Samsung Pay were not affected by the same ordinary-payment issue (I, IV-B, IV-C, IX). These comparisons show that a mitigation was technically feasible for this issue, not that those combinations are immune to every attack. The next five slides explain the attack mechanics, before the deck returns to the companies’ reported positions.

<a id="d03-visa-mech-emv-basics"></a>
## 54. The Application Cryptogram authenticates transaction data for the bank, and the reader cannot verify it. (`d03-visa-mech-emv-basics`)

In Europay, Mastercard and Visa (**EMV**) contactless payments, the **Application Cryptogram (AC)** is a **Message Authentication Code (MAC)** over transaction data. The card generates it with a session key derived from the card–bank key. The reader lacks that key; the bank verifies the AC (II-A).

Contactless payments have per-transaction and/or cumulative limits. Exceeding them normally requires cardholder verification, but **Consumer Device Cardholder Verification Method (CDCVM)**, such as a fingerprint check on the phone, lets a reader accept an amount above the normal contactless limit (II-A).

Visa’s **Terminal Transaction Qualifiers (TTQ)** describe terminal online and verification capabilities. **Card Transaction Qualifiers (CTQ)** include a ‘CDCVM performed’ signal. **Issuer Application Data (IAD)** carries antifraud data, and its **Card Verification Results (CVR)** can show whether CDCVM occurred (II-A, IV-D).

<a id="d03-visa-mech-relay"></a>
## 55. Replayed transport activation lets a locked iPhone join a relayed shop transaction. (`d03-visa-mech-relay`)

Transport for London readers emitted a static fifteen-byte sequence before the ISO 14443 Wake-Up Type A command. Replaying it let a locked iPhone begin Visa or Mastercard transactions without a PIN, Face ID or Touch ID, although this activation alone did not complete a payment. The authors withhold the sequence’s value (IV, IV-A, IV-B).

Beside the iPhone, a modified Proxmark emulated a reader and sent the activation sequence. At the genuine shop reader, an Android phone running CardEmulator emulated the card. A laptop relay server forwarded messages between the two sides and could modify them in flight. The initial activation involved only the iPhone and Proxmark; relaying followed (IV-B).

<a id="d03-visa-mech-modifications"></a>
## 56. Relayed qualifier edits let the iPhone continue its transport-mode transaction and falsely claim on-device verification. (`d03-visa-mech-modifications`)

In the reader’s Get Processing Options message, the relay set **Terminal Transaction Qualifiers (TTQ)** byte 1 bit 1, ‘Offline Data Authentication (ODA) for Online Authorizations supported’, and byte 1 bit 6, ‘EMV mode supported’. These flags satisfied the iPhone’s transport-mode conditions. The phone consequently used Dynamic Data Authentication while the online shop reader used EMV mode and ignored the unexpected Signed Dynamic Application Data (IV-B).

That sufficed below the contactless limit. Above it, the relay set ‘CDCVM performed’ in both **Card Transaction Qualifiers (CTQ)** copies: tag 9F6C in the processing-options response and tag 9F69 in the Card Authentication Related Data (CARD) record. Both had to be changed, and tests reached £1,000 without user authorisation (IV-B, IV-F). No CTQ bit position is given here because the paper’s descriptions differ (II-A, IV-B).

<a id="d03-visa-mech-checks"></a>
## 57. Visa did not cross-check merchant or verification evidence, while Mastercard authenticated it. (`d03-visa-mech-checks`)

For Visa, the **Merchant Category Code (MCC)** travels securely from reader to bank and is not sent to the card. The back end did not cross-check it against the transport or non-transport **Issuer Application Data (IAD)** format, and Visa did not authenticate the **Terminal Transaction Qualifiers (TTQ)** against this modification (II-A, IV-B, IV-G).

The **Card Verification Results (CVR)** bytes can reveal whether CDCVM occurred. Visa confirmed that these bytes were covered by the **Application Cryptogram (AC)** but were not checked (IV-D). AC coverage of the TTQ is marked **unresolved in the paper (II-B text vs Fig. 2)**; the deck does not choose between those readings.

Mastercard authenticates the MCC in Signed Dynamic Application Data and checks CDCVM evidence through the IAD in the AC. A shop-to-transit MCC change is detected, high-value payments without CDCVM fail, and locked-phone relays remain possible only to other transit readers (IV-B, IV-D, IV-G).

<a id="d03-visa-mech-fixes"></a>
## 58. A Message Authentication Code (MAC) protects only fields that the verifier actually checks. (`d03-visa-mech-fixes`)

Tamarin verification shows that either bank-side CVR checking or cross-checking the MCC against the IAD’s transport/non-transport format stops the Apple attack. It also shows that Samsung-style transport behaviour avoids the mode-abusing payment attack by allowing only zero-value payments without authentication in transport mode (IV-C, IV-G).

These results do not eliminate every relay: relaying between transport terminals that share an MCC remains possible (IV-G). The cryptographic lesson is that **a MAC protects only the fields it covers, and only if the verifier checks them** (II-B, IV-D).

<a id="d03-visa-positions-fix"></a>
## 59. As the researchers report, each company placed the fix with the other. (`d03-visa-positions-fix`)

Section IV-E of the paper reports the disclosure. **As the researchers report it**, Apple regarded the matter as a "serious security issue" and believed Visa "would be responsible" for the fix, while Visa "suggested Apple were best placed to fix the issues." These words are the paper's reported speech, quoted exactly from the paper; they are not a company transcript.

The paper proposes countermeasures that either side could deploy and evaluates them formally within its scope (I, IV-G), so the fix was not technically impossible. At the time of writing, the paper states, "neither side has implemented a fix" (I). Whether a fix was deployed later is **not verified** by the sources used here.

<a id="d03-visa-positions-fraud-checks"></a>
## 60. Visa’s fraud-check claim was conditional; the tests were never flagged. (`d03-visa-positions-fraud-checks`)

**Reported position (IV-E).** As the paper reports, Visa stated that back-end anti-fraud checks were generally applied when needed, so if such payments raised fraud alerts they would eventually be stopped. The claim is *conditional*: it depends on alerts being raised.

**Observed tests (IV-E).** The researchers report making the payments multiple times, on large values, from the same card, and that they were "never blocked and flagged for fraud." This observation covers their own tests only. It does not show how detection performs for other cards or spending patterns.

**Advice (IV-E).** Until either company implemented a fix, the paper recommended that iPhone owners disable transit mode for Visa cards. This was the paper's advice at the time; its current relevance is not verified.

<a id="d03-visa-risk-likelihood"></a>
## 61. Visa called such fraud impractical at scale; Apple cited Visa’s zero-liability policy. (`d03-visa-risk-likelihood`)

**Dated secondary quotes.** BBC News reported on 30 September 2021 that Visa said contactless fraud schemes "have proven to be impractical to execute at scale in the real world." In the same article, **Apple**, not Visa, is quoted describing Visa's policy: cardholders "are protected by Visa's zero liability policy." BBC is secondary reporting.

**Lecture interpretation.** In risk vocabulary, the first statement resembles a *low likelihood estimate*, and the second points to *financial transfer* away from the cardholder. Together they read as an argument for acceptance. This is our interpretation of public statements. It is not a disclosed internal assessment, threshold or decision, and it establishes nothing about who bears any loss or about either company's motives. Severity, from the previous slides, is separate from this likelihood argument.

<a id="d03-visa-responses"></a>
## 62. All four risk responses were available, but different parties controlled them. (`d03-visa-responses`)

| Response | In this case | Evidence status |
|---|---|---|
| Mitigate | Visa or Apple deploys a fix | Feasible: comparisons and evaluated fixes |
| Avoid | Disable Express Transit for Visa cards | The paper's advice to iPhone owners |
| Transfer | Zero liability and chargebacks as financial transfer | Conditions, payouts and payer not established |
| Accept | Retain residual risk judged tolerable after considering claimed fraud checks | Lecture interpretation of public statements; tests were not flagged |

A **chargeback** is a card payment reversed after a dispute. **Acceptance** here would mean retaining the residual risk judged tolerable after considering the claimed fraud checks; reading Visa's public statements this way is lecture interpretation, not a stated decision. Neither a likelihood estimate nor a claimed check is itself acceptance, and the sources do not show that the checks work. A likelihood estimate is not a control. The four options sit with different parties: the companies for mitigation, cardholders for avoidance, and the card scheme and issuers for transfer. That division helps explain why no single decision resolved the risk.

<a id="d03-visa-controls"></a>
## 63. Fraud detection, disputes and remote lock are candidate controls, not proven fixes. (`d03-visa-controls`)

While the weakness remained unfixed, any protection would have to come from compensating controls.

- **Fraud detection** was asserted by Visa, as the paper reports. The researchers' repeated tests were not flagged; that observation concerns their tests only.
- **Dispute handling** and **remote lock** are *analytical control candidates* named in this lecture. The case sources verify neither how they would operate for this issue nor whether they would reduce the risk.

The general point is that an asserted or proposed control is not evidence of its effect. The slide ends by introducing the stakeholder comparison.

<a id="d03-visa-stakeholders"></a>
## 64. Whether residual risk is acceptable depends on whose costs are counted. (`d03-visa-stakeholders`)

This is an **illustrative lecture analysis** for both columns. Neither column is a party's documented assessment.

| | Visa (illustrative) | Cardholder (illustrative) |
|---|---|---|
| Inherent risk (without controls) | Fraudulent payments could cause financial loss | Unauthorized charges could harm a cardholder |
| Controls relied on | Fraud checks (asserted) | Remote lock, disputes, zero liability (unverified) |
| Residual risk | Depends on whether checks work; loss size not known | Possible time, stress and disputed charges |
| Acceptable to them | Could be, if its estimate holds; no decision disclosed | Could differ by person; paper advised disabling |

The weakness itself is not the risk; the inherent risk is the possible adverse outcome. The sources quantify neither its likelihood nor how any loss would be allocated, and no payout is established. The two stakeholders' costs differ in kind. A cardholder's time, stress and dispute effort are possible costs identified by analysis, not outcomes the paper measured. Whether a given residual risk is acceptable depends on whose costs are counted.

<a id="d03-visa-lessons"></a>
## 65. Likelihood can change over time, and a risk split between two owners can stay unresolved. (`d03-visa-lessons`)

- **Likelihood can change.** As tools become cheaper and techniques better known, a risk accepted as unlikely needs periodic reassessment. The lead researcher told BBC (30 September 2021) that complex lab attacks can end up being used by criminals; that is a view, not a measurement.
- **Mitigation was feasible**, as the Mastercard and Samsung Pay comparisons show.
- **Divided responsibility.** At the paper's writing, as the researchers report, each company placed the fix with the other and neither had implemented one. The public positions do not show how either organization assigned ownership internally or recorded its decision. *Lecture lesson:* when a risk spans two organizations, responsibility for the fix needs to be coordinated explicitly, so that a feasible mitigation is not left waiting on the other. Later status is not verified.
- **Limits of transfer.** Financial transfer, as an option, would not remove the weakness and would not cover a cardholder's non-financial costs.

The slide ends by introducing the vendor lifecycle.

<a id="d03-vendor-lifecycle"></a>
## 66. Vendor risk is treated across the relationship, from assessment to offboarding. (`d03-vendor-lifecycle`)

NIST SP 800-161r1-upd1 treats vendor risk across the whole relationship, shown as a loop:

1. **Assess before onboarding**: due diligence, a supplier risk assessment, evaluation of bidders against security criteria, and assessment of the product or service before deployment (§3.1.2). The initial assessment is not exhaustive.
2. **Contract and SLA**: a *service-level agreement* (SLA) defines the provider's responsibilities and the customer's expectations. Contracts carry the security requirements and can provide for supplier audits and termination. *Right to audit* is this lecture's name for those audit provisions.
3. **Monitor**: watch for changes in the supplier, the product and the environment, and reassess when they change (*reassess on change* returns the loop to step 1).
4. **Offboard**: revoke access promptly, recover credentials and remove data.

Terms vary between organizations, and no clause, SLA value or audit frequency is a universal standard. NIST's federal acquisition duties are not general law.

<a id="d03-vendor-transfer"></a>
## 67. Contracts and insurance move cost to another party, not accountability. (`d03-vendor-transfer`)

NIST SP 800-161r1-upd1 (Appendix A.1.1.1, p. 66) states that, regardless of who performs an outsourced service, "the acquirer is ultimately responsible and accountable for the risk to the enterprise's systems and data that result from the use of these services." NIST SP 800-39 (§3.3, p. 43) says that risk transfer, such as insurance, "reduces neither the likelihood of harmful events occurring nor the consequences in terms of harm," although it can shift responsibility or liability.

A contract can make a vendor pay for a failure, and insurance can cover some losses, but the organization remains accountable for the outsourced service. The payment case showed the same limit: financial transfer, as an option, would leave the weakness and the non-financial costs in place.

**Lecture interpretation:** combining the outsourced-service statement with the transfer limit gives the rule that *transfer moves cost, not accountability*.

<a id="d03-recap"></a>
## 68. Managing risk means rating likelihood and impact and giving every response an owner. (`d03-recap`)

Three takeaways:

1. **Assets, threats and vulnerabilities define risk.** Threat modeling (sources, STRIDE, ATLAS) and the attack surface, including applications built on large language models and suppliers, make them concrete.
2. **Assessment combines likelihood and impact.** It does so qualitatively through a defined matrix, or quantitatively, as in the ARO/SLE/ALE example. Effective, sufficient controls with six functions can bring residual risk within acceptable limits.
3. **Transfer moves cost, not accountability**, as the payment case and vendor risk illustrate. Every response needs an owner.

**Next: secure system design**, which places controls on the boundaries identified here. **Revisited later: AI security**, which returns to the LLM application surfaces and the model supply chain.

<a id="d03-end"></a>
## 69. Thank you (`d03-end`)

End of the lecture.

## Sources

- NIST SP 800-30 Rev. 1, *Guide for Conducting Risk Assessments*, September 2012, https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf (checked 21 Dec 2026).
- NIST SP 800-39, *Managing Information Security Risk*, March 2011, https://csrc.nist.gov/pubs/sp/800/39/final.
- NIST SP 800-53 Rev. 5, *Security and Privacy Controls*, September 2020 (updates 10 Dec 2020), https://doi.org/10.6028/NIST.SP.800-53r5.
- NIST SP 800-161 Rev. 1 Update 1, *Cybersecurity Supply Chain Risk Management Practices*, May 2022, updated 1 Nov 2024, https://doi.org/10.6028/NIST.SP.800-161r1-upd1.
- NIST SP 800-204D, *Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines*, February 2024, https://doi.org/10.6028/NIST.SP.800-204D.
- NIST AI 100-2 E2025, *Adversarial Machine Learning*, 24 March 2025, https://doi.org/10.6028/NIST.AI.100-2e2025.
- NIST CSRC Glossary (attack surface, awareness, compensating security control, contingency plan, honeypot, IDS, penetration testing, SIEM tool, SLA), https://csrc.nist.gov/glossary (checked 21 Dec 2026).
- Canadian Centre for Cyber Security, *Harmonized TRA Methodology (TRA-1)*, page modified 15 May 2022, https://www.cyber.gc.ca/en/tools-services/harmonized-tra-methodology.
- ISO 31000:2018, *Risk management — Guidelines*, BSI public preview, https://knowledge.bsigroup.com/products/risk-management-guidelines (checked 21 Dec 2026).
- ISO/IEC 27005:2022, *Guidance on managing information security risks*, BSI public preview, https://knowledge.bsigroup.com/products/information-security-cybersecurity-and-privacy-protection-guidance-on-managing-information-security-risks (checked 21 Dec 2026).
- FIPS PUB 65, *Guideline for Automatic Data Processing Risk Analysis*, 1 August 1979, https://nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub65.pdf (historical; checked 21 Dec 2026).
- PyTorch, SECURITY.md, https://raw.githubusercontent.com/pytorch/pytorch/main/SECURITY.md (checked 21 Dec 2026).
- MITRE ATLAS data, release 2026.11, commit 1d789c03d4a76db50bad63c0cd7a1a7e79e23e0e (27 Nov 2026), https://github.com/mitre-atlas/atlas-data.
- OWASP, LLM01:2025 Prompt Injection, https://genai.owasp.org/llmrisk/llm01-prompt-injection/.
- FBI IC3, PSA I-120324-PSA, 3 December 2024, https://www.ic3.gov/PSA/2024/PSA241203.
- Microsoft, Threat Modeling Tool threats (STRIDE), updated 25 Aug 2022, https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats.
- J.D. Meier et al., *Improving Web Application Security: Threats and Countermeasures*, Ch. 3, Microsoft, June 2003 (retired content), https://learn.microsoft.com/en-us/previous-versions/msp-n-p/ff648644(v=pandp.10).
- M. Howard, J. Pincus and J. M. Wing, “Measuring Relative Attack Surfaces,” CMU-CS-03-169, Carnegie Mellon University, August 2003, https://www.cs.cmu.edu/~wing/publications/Howard-Wing03.pdf (abstract and Sec. I; also Ch. 8 in *Computer Security in the 21st Century*, Springer, 2005; checked 22 Dec 2026).
- A.-I. Radu, T. Chothia, C. J. P. Newton, I. Boureanu and L. Chen, “Practical EMV Relay Protection,” IEEE S&P 2022, pp. 1737–1756, https://doi.org/10.1109/SP46214.2022.9833642 (Sections I, IV-B, IV-C, IV-E, IV-G, IX).
- BBC News, “Researchers find Apple Pay, Visa contactless hack,” 30 September 2021, https://www.bbc.com/news/technology-58719891 (secondary; public statements only).
- [Lab 07: Penetration Testing](../labs/lab07_penetration_testing.md).
