# 01 — Foundational Information Security Concepts

Lecture companion for CSCI 61. The sections follow the slides in order, and each heading carries the slide's number and stable ID. Citations in square brackets use the source IDs listed under [Sources](#sources), with sections or pages. All examples are conceptual illustrations; none reports an observed result or a real event.

The lecture moves through five parts:
- the three security properties (confidentiality, integrity and availability), each with its losses, effects and controls, and with an example from AI systems beside the familiar ones;
- a map that places the AI examples on the triad;
- non-repudiation;
- due care, due diligence and negligence;
- a closing recap.

<a id="cover"></a>
## 01 — cover — Foundational Information Security Concepts

CSCI 61, Miguel Zenon Nicanor Lerias Saavedra, Ateneo de Manila University.

This lecture supplies the vocabulary the rest of the course uses. Each property is presented the same way: what it means, how it is lost, what a loss does, and which controls protect it. Familiar examples sit beside examples from artificial intelligence (AI) systems, because a model and its training data are information assets as well.

<a id="framing-module-map"></a>
## 02 — framing-module-map — Security concepts come first because governance and risk build on them

The security and risk management module has three topic areas:
- **Security concepts**, this lecture, give the shared vocabulary: what must be protected and what a loss of protection looks like.
- **Security governance**, the next lecture, assigns responsibility for these goals through frameworks, laws and internal policies.
- **Risk management**, the lecture after that, decides which threats matter most and how to respond to them.

The order follows dependency. A governance policy is written in terms of the properties it protects, and a risk assessment measures the impact of losing confidentiality, integrity or availability. NIST's introductory guide makes the same move: it defines information security in terms of those three properties before discussing roles, policy or risk [SP800-12R1 §§1.4, 2.1]. The list on the slide is numbered rather than drawn as a diagram, because it shows sequence, not a structural relationship.

Before any property is defined, three principles frame how the concepts are used.

<a id="framing-principles"></a>
## 03 — framing-principles — Three principles frame every security decision in this course

**Security aligns with the mission of the business it protects.** NIST states that information security supports the organization's mission. Controls protect information assets and also the organization's reputation, legal position and personnel. Poorly chosen controls harm the mission they were meant to serve [SP800-12R1 §2.1]. A control that stops the business from working is therefore a bad control, however strong it is.

**Senior management supports the security programme.** NIST places the risk executive function with senior leaders such as board members and the chief executive. The chief executive holds overall responsibility for protection commensurate with risk [SP800-12R1 §§3.1–3.2]. Without that support, a programme lacks the authority and resources to act.

**Life safety is the first priority.** This is a course principle. It is consistent with FIPS 199, which places loss of life or serious life-threatening injury at the highest impact level [FIPS-199 p. 3]. In practice, safety, business and security goals are weighed together; where people's lives are at stake, protecting them comes first.

These principles recur at the end of the lecture, where due care and accountability return to senior management. Next come four basic terms.

<a id="framing-key-terms"></a>
## 04 — framing-key-terms — Information security protects information and systems from unauthorized harm

NIST defines **information security** as protecting information and information systems from unauthorized access, use, disclosure, disruption, modification or destruction, in order to provide confidentiality, integrity and availability [SP800-12R1 §1.4]. The six verbs in the definition fall into three groups: unauthorized access and disclosure, unauthorized modification and destruction, and disruption. Those groups anticipate the triad on the next slide.

The other terms:
- An **asset** is anything the organization values: data, systems, processes and people. People appear again in the availability section.
- A **control** is a safeguard or countermeasure. NIST groups controls as management, operational or technical [SP800-12R1 §1.4].
- A **policy** is management's statement of what is protected and how. In the NIST control catalogue, policy is the first control in each family; for access control, it covers purpose, scope, roles and responsibilities [SP800-53R5 AC-1].

The slide's caption introduces the next figure: the three security properties, each beside the specific loss it prevents.

<a id="cia-triad"></a>
## 05 — cia-triad — Confidentiality, integrity and availability each prevent a different loss

**How to read the figure.** Each vertex of the triangle is one property. Beside it are its definition and, labelled "Loss:", the matching loss. The lines joining the vertices show that the properties are interrelated; position, not colour, separates them.

**The three properties** [FIPS-199 p. 2; SP800-12R1 §1.4]:
- **Confidentiality** preserves authorized restrictions on access and disclosure, including personal privacy and proprietary information. Its loss is unauthorized disclosure.
- **Integrity** guards against improper modification or destruction. Its loss is unauthorized modification or destruction.
- **Availability** ensures timely and reliable access to and use of information. Its loss is disruption of access or use.

**A correction worth stating.** Disclosure, modification and destruction are the losses the triad protects against. They are not an earlier name for the triad.

**Why the lines matter.** One control or one incident often affects several properties at once. Encrypting a disk protects confidentiality, but a lost key also destroys availability. Ransomware is mainly an availability loss; if the attacker also copies the data, confidentiality is lost as well.

The confidentiality section comes first.

<a id="conf-definition"></a>
## 06 — conf-definition — Confidentiality protects sensitive assets from improper disclosure

Confidentiality protects sensitive assets from improper disclosure [FIPS-199 p. 2]. The slide groups them into three kinds:
- **Intellectual property**, such as research results and business plans. Its value depends on others not seeing it.
- **Personal information**, which needs privacy for the individuals it describes.
- **Restricted information**, which needs secrecy: credentials, cryptographic keys and government classified data.

The third group matters because it protects the others. FIPS 199 notes that system information, such as password files and key-management data, must be protected at the level of the most sensitive user information the system processes [FIPS-199 p. 3, note 3]. If an attacker obtains the credentials, every record those credentials can reach is exposed.

Confidentiality is not only about attackers. A disclosure is improper whenever it goes beyond the authorized restrictions, whatever the cause. That is why the next slide classifies breaches by intent.

<a id="conf-breach-forms"></a>
## 07 — conf-breach-forms — Confidentiality breaches can be intentional or accidental

An **intentional** breach is deliberate:
- **Overt:** done openly, such as copying files to a personal drive or publishing them.
- **Covert:** done in hidden ways designed to escape monitoring.

An **accidental** breach has no intent: an email sent to the wrong recipient, or a report left on a printer.

All three produce the same loss, unauthorized disclosure, but they call for different controls:
- Accidental breaches are reduced mainly by procedures, awareness training and good defaults. NIST notes that users unaware of their security responsibilities cannot be held fully accountable for them [SP800-12R1 §10.2].
- Intentional breaches by people with legitimate access are the insider threat that NIST describes [SP800-12R1 §4.1.2]. They also need access restriction and monitoring.

The slide's caption introduces the next figure: covert channels, which are hidden paths that move information without any visible transfer.

<a id="conf-covert-channels"></a>
## 08 — conf-covert-channels — Covert channels move information through features not meant for communication

A **covert channel** is an unintended or unauthorized channel within a system. It lets two cooperating entities transfer information in a way that violates the security policy but does not exceed their access authorizations [NIST-GLOSSARY covert channel; CNSSI 4009-2022; SP 800-53 Rev. 5].

**How to read the figure.** Each lane runs from a sender, through a shared feature, to a receiver. A dashed outline around both lanes marks that every action stays within allowed access.
- **Timing lane:** the sender varies its own use of a shared resource, and the receiver observes changes in the system's response time [NIST-GLOSSARY covert timing channel].
- **Storage lane:** the sender writes a storage location, directly or indirectly, and the receiver later reads it [NIST-GLOSSARY covert storage channel].

**A note on the timing lane.** The shared resource is the thing both entities use, such as a processor or a disk; response time is what the receiver observes, not the resource itself.

**Why it matters.** Ordinary access control checks whether each action is permitted. Here every action is permitted, so access control alone cannot see the flow. For systems where information must not cross security domains, developers carry out covert channel analysis to identify such channels and estimate their capacity [SP800-53R5 SC-31].

The treatment stays at the level of definitions, which is all this lecture needs. Disclosure can also happen through something far simpler: what is shown on screens and paper.

<a id="conf-display-protection"></a>
## 09 — conf-display-protection — Displayed and printed data needs protection too

Technical controls protect stored data, but information is exposed again whenever it is displayed or printed. NIST's example is a system that restricts confidential reports to one printer. Unless physical measures also limit who can collect that printer's output, the confidentiality objective is not met [SP800-12R1 §5.4.3].

The four panels are complementary controls on that exposure:
- **Reports:** printing and collection are controlled. Output devices such as printers can sit in secured or monitored areas [SP800-53R5 PE-5].
- **Screens:** they are locked when unattended, and screen filters narrow the angle from which a display can be read [SP800-53R5 AC-11, PE-5].
- **Clean desk:** papers and removable media are stored away when unattended.
- **Clear screen:** windows holding sensitive data are closed when not in use, so a locked or shared screen shows nothing sensitive.

Each control is simple, and each closes a path that encryption and access control do not cover. When a disclosure does happen, through any path, it has consequences. The next slide groups them.

<a id="conf-breach-effects"></a>
## 10 — conf-breach-effects — Confidentiality breaches can cause legal, financial and reputational harm

The slide groups the consequences of disclosure into three kinds:
- **Legal.** Penalties under privacy laws are possible. So is liability where the organization did not take the care a reasonable organization would have taken to protect the data. Whether liability actually follows depends on the applicable law and the facts. Under the Civil Code of the Philippines, for example, liability for damage arises from fault or negligence, and negligence is measured against the diligence the circumstances require [PH-CIVIL-CODE Arts. 1173, 2176]. The final section of this lecture names this standard of reasonable care and explains it.
- **Financial.** Lost revenue, and missed opportunities such as a competitor acting on leaked plans.
- **Reputational.** Customers and partners trust the organization less. NIST notes that disclosure of sensitive information by employees can destroy an organization's reputation or cripple it financially [SP800-12R1 §10.16].

The wording is "can cause": the size of each effect depends on what was disclosed, to whom, and on the jurisdiction. These effects explain why confidentiality needs deliberate controls, and those controls begin with policy and access control.

The slide's caption previews the next figure: policy above two access principles, need-to-know and least privilege, that put it into effect.

<a id="conf-policy-access"></a>
## 11 — conf-policy-access — Confidentiality starts with policy and access control

**How to read the layout.** Policy sits as a banner on top, with two access-control principles beneath it, joined to the banner to show that both put the policy into effect.

**Policy** records management's decision about who may see which information [SP800-53R5 AC-1]. **Access control** enforces that decision for each request [SP800-53R5 AC-3]. Two principles shape the access rules:
- **Need-to-know** is a decision that a recipient requires specific information to carry out official duties [NIST-GLOSSARY need-to-know]. It answers which information.
- **Least privilege** grants only the accesses necessary to accomplish assigned tasks [SP800-53R5 AC-6]. It answers which permissions, such as read but not write.

**An example.** A payroll clerk may need to read salary records for one department, but not to change them, and not to see another department's records. Need-to-know limits the clerk to their own department's records. Least privilege limits what the clerk can do with them.

Both principles reduce how much one account can disclose. Restricting access is one layer of protection. The next slide adds methods that hide the data itself.

<a id="conf-hiding-methods"></a>
## 12 — conf-hiding-methods — Encryption, masking, obfuscation and tokenization hide data differently

The four methods share a goal but give different protection:
- **Encryption** transforms data into ciphertext [SP800-12R1 glossary]. A key, which is a secret value, controls who can reverse the transformation. Without the key, the data is unreadable.
- **Masking** replaces part of a value with a repeating character such as XXXX. A screen or receipt then shows only what is needed, for example the last four digits of a card number [SP800-53R5 SI-19(4)].
- **Obfuscation** makes data or code harder to interpret and reverse engineer. It adds effort, time and cost for an adversary [SP800-53R5 SR-9(1)], but it is not a substitute for encryption, because anyone who works out the transformation can undo it.
- **Tokenization** replaces a sensitive value, classically a card's primary account number, with a surrogate value called a token. Its security relies on the token revealing nothing about the original [PCI-TOKEN §1.3].

The differences matter when choosing a method. Masking suits display. Encryption suits storage and transmission when authorized parties need the original back. Tokenization suits systems that only need a stand-in for the value.

The slide's caption introduces the next figure: tokenization during a card payment at a fuel station.

<a id="conf-tokenization-flow"></a>
## 13 — conf-tokenization-flow — Tokenization lets a merchant keep a token instead of the card number

**How to read the figure.** Five boxes run left to right: driver, payment card, fuel pump, bank or payment processor, fuel merchant. The driver-to-card link is a plain connector: presenting the card is an action, not a data transfer. Data arrows start at the pump. A solid arrow carries the card number from the pump to the processor, and a dashed arrow carries the token from the processor to the merchant. The legend states all three line meanings.

The flow is a hypothetical illustration. It is based on the example process in the PCI Security Standards Council's 2011 tokenization guidance [PCI-TOKEN §2.2]:
1. The driver presents a card, and the pump reads the card number for authorization.
2. The bank or payment processor runs the tokenization system. It stores the card number in a protected card data vault and returns a token.
3. The merchant keeps only the token for receipts, refunds and reporting.

Because a token on its own cannot feasibly be turned back into the card number, a breach of the merchant's records exposes tokens, not card numbers [PCI-TOKEN §1.3].

**Limits.** Tokenization moves the protection problem to the vault and the tokenization system, which still need strong controls. It reduces, but does not remove, the merchant's other compliance duties [PCI-TOKEN §1.3]. The guidance dates from 2011 and is cited here for the concept, not for current compliance rules.

The same confidentiality question, where a sensitive value ends up, also arises in AI systems.

<a id="conf-ai-leakage-intro"></a>
## 14 — conf-ai-leakage-intro — AI models can expose sensitive data from their training

**AI model.** An artificial intelligence (AI) model, in this lecture, means a machine-learning model: software whose behaviour is learned from examples, called training data, rather than written as explicit rules. Training data can include personal or confidential records.

**What NIST reports.** The research NIST reviews shows that some generative language models memorize parts of their training data and can reproduce sensitive strings such as email addresses or phone numbers. NIST also notes that such outputs can wrongly attribute the information to the wrong person [NIST-AML §3.3.2]. Generative systems may be exposed to sensitive data during training or during use [NIST-AML §3.1.2], and OWASP lists sensitive information disclosure among the main risks for applications built on large language models [OWASP-2025 LLM02].

**The conditions.** The slide states them carefully because they define when the risk exists. Leakage depends on three things:
- the sensitive data was present in the training data;
- the model retained it in a reproducible form;
- it is exposed through output to someone not authorized to see it.

Not every model memorizes or leaks every record. The point is a confidentiality risk, not a certainty.

The slide's caption introduces the next figure, which traces those three conditions step by step.

<a id="conf-ai-leakage-flow"></a>
## 15 — conf-ai-leakage-flow — Training-data leakage is a confidentiality loss through model output

**How to read the figure.** Four boxes run left to right:
1. a sensitive record, which is the asset;
2. the training data, labelled "assumption 1: record included";
3. the model, labelled "assumption 2: fragment memorized";
4. output reaching an unauthorized user, which is the exposure.

Dashed arrows mark the conditional steps. Beneath the flow, a control bar links back to the training data and its sources.

**Why it is a confidentiality loss.** If all the steps occur, information has been disclosed without authorization, which is exactly the FIPS 199 definition [FIPS-199 p. 2]. NIST observes that the adversarial machine learning field often calls this a "privacy compromise". It is explicit that the term covers attacks against the confidentiality of training data and of the model [NIST-AML §2.1.2].

**The controls are ones already introduced.** Sensitive content is sanitized, masked or tokenized before it is used in training, and the data sources a model can reach follow least privilege [OWASP-2025 LLM02]. Removing the record at step 2 breaks the chain before memorization can occur.

The example adds no new vocabulary: a new kind of asset, the same property, the same family of controls. A summary of confidentiality follows.

<a id="conf-key-points"></a>
## 16 — conf-key-points — Confidentiality is one part of an interrelated triad and begins with policy

All three properties matter, but their relative weight depends on the organization's operating environment. FIPS 199 shows this with categorization examples [FIPS-199 p. 3]:
- Public information on a web server has no confidentiality impact, but moderate integrity and availability impact.
- Sensitive investigative information has high confidentiality impact.
- Routine administrative data may be low on all three.

The slide qualifies the public-web example. The example concerns the published content only. The server's administrator credentials and any unreleased records are different information types, and they still need confidentiality [FIPS-199 p. 3, note 3]. Publicly released content therefore normally prioritizes integrity and availability, while the system behind it still protects secrets.

Whatever the weighting, controls follow from policy, which records management's decisions about what is protected [SP800-53R5 AC-1]. That ordering, policy first and controls after, holds for the other two properties as well.

The next property is integrity: whether information is accurate and can be trusted.

The slide's caption previews the next figure: integrity covers both information and the system processing that uses it.

<a id="int-definition"></a>
## 17 — int-definition — Integrity keeps information and its processing accurate and trustworthy

Integrity ensures the accuracy, precision and trustworthiness of information and of the processing that produces it:
- **Accuracy:** the value is correct.
- **Precision:** the value keeps the exactness required. A dosage stored as 2.5 mg must not become 2 or 3, even though both are close.
- **Trustworthiness:** people and systems can rely on the result.

The statement at the bottom of the slide shows information and system processing side by side, because NIST distinguishes them [SP800-12R1 §1.4]:
- **Data integrity** is the property that data has not been altered in an unauthorized manner, covering data in storage, during processing and in transit.
- **System integrity** is the quality of a system that performs its intended function unimpaired, free from unauthorized manipulation, whether intentional or accidental.

A correct record processed by a manipulated program still produces a wrong result, so both kinds matter. FIPS 199 defines integrity as guarding against improper modification or destruction [FIPS-199 p. 2].

The next slide shows what integrity makes possible: records that are authentic and reliable.

The slide's caption previews the next figure: authenticity and reliability side by side, linked by integrity working with authentication.

<a id="int-authenticity-reliability"></a>
## 18 — int-authenticity-reliability — Integrity supports authentic and reliable records

**Authenticity** is assurance that a file, a piece of evidence or a log is genuine and comes from its claimed source. A **log** is a time-stamped record of events on a system, such as logins and changes.

The bridging line on the slide carries the key relationship. Integrity protects against unauthorized changes; authorized updates, made under policy, preserve it. Compared with a specified trusted reference, a record can be shown to be unaltered relative to that reference. Integrity cannot show where the record came from, or that its content is true. A forged document that receives no unauthorized change after forgery still passes every integrity check. Integrity controls therefore work together with **authentication** controls, which establish the source. Digital signatures, later in this section, provide both [SP800-12R1 §9.1.3.2]. FIPS 199's definition of integrity includes ensuring authenticity for this reason [FIPS-199 p. 2].

**Reliability** means the information remains useful for its purpose. A report built on altered data can look correct and still mislead a decision. Reliability is the practical value that integrity protects.

These uses explain why integrity losses are serious. The next slide shows how they happen.

<a id="int-breach-types"></a>
## 19 — int-breach-types — Unauthorized changes come from intent, accident or transmission errors

A breach of integrity is an unauthorized modification. The three columns separate its causes:
- **Intentional:** fraud, tampering, or malicious software, meaning software written to cause harm.
- **Accidental:** a mistyped value, or the right file saved over by the wrong one.
- **Transmission errors:** noise on a communication link alters bits in transit, with no person involved.

The example line, "A small change can matter", shows why. NIST notes that a person scanning data may not notice that "do" became "do not", or that $1,000 became $10,000, and may not know what the correct value should be [SP800-12R1 §9.1.2]. One added word or one added zero reverses the meaning or multiplies the value. Automated means of detecting change are therefore needed for both intentional and unintentional modification [SP800-12R1 §9.1.2]. NIST's integrity controls likewise note that unauthorized changes can come from errors or from malicious activity [SP800-53R5 SI-7].

The three causes call for different controls. Before the controls, the next slide shows what is at stake.

<a id="int-breach-effects"></a>
## 20 — int-breach-effects — Integrity breaches can endanger lives, equipment and contracts

The examples are hypothetical and show the range of effects:
- **Life safety.** In pharmaceutical production or patient care, a changed quantity in a formulation or dosage record can harm people. This is the most serious effect, consistent with the course's life-safety principle.
- **Equipment and processes.** In industrial settings, an altered control setting can damage machinery or disrupt a process.
- **Contracts.** Incorrect deliveries or billing can breach contracts, bringing penalties and lost customers.
- **Reputation.** Trust in the organization's records falls.

These effects follow the FIPS 199 impact scale. It runs from limited adverse effects, through serious ones, to severe or catastrophic effects that include loss of life [FIPS-199 p. 3]. The same integrity failure can sit at different points on that scale depending on what the data controls. A rounding error in a newsletter is minor; the same error in a dosage table is not.

The first group of controls targets a specific risk: one person able to make an unauthorized change alone.

The slide's caption previews the next figure: three ways to divide duties: split tasks, exclusive roles and dual control.

<a id="int-separation-of-duties"></a>
## 21 — int-separation-of-duties — Separation of duties prevents one person completing a sensitive task alone

**How to read the panels.** The three panels show related controls. Their connector styles carry the meaning: a split task, a crossed connector meaning "not the same person", and two people joined to one action.

- **Separation of duties** addresses the abuse of authorized privileges. It divides functions among different people, so that misuse would require collusion, meaning secret cooperation between two or more people [SP800-53R5 AC-5]. NIST's example is that the person who authorizes a paycheck should not also prepare it [NIST-GLOSSARY separation of duty].
- **Mutually exclusive duties** are the static form. Conflicting roles, such as preparing and approving a payment, are defined so that one person never holds both [NIST-GLOSSARY separation of duty].
- **Dual control**, also called dual authorization or two-person control, requires two authorized people to complete one action. An example is two keys for one vault [SP800-53R5 AC-3(2)].

These controls both prevent and detect fraud and errors, because the second person sees the first person's work.

**Limit.** These controls cannot stop collusion, so NIST suggests organizations consider rotating dual-authorization duties [SP800-53R5 AC-3(2)].

The next controls are computations rather than people: values that reveal change.

The slide's caption previews the next figure: the three steps integrity checks share: compute, attach, then recompute and compare.

<a id="int-check-values"></a>
## 22 — int-check-values — Integrity checks add a computed value that reveals change

Many integrity controls share one three-step pattern, shown as a row of steps on the slide:
1. A function computes a value that depends on the contents of the data.
2. The value is stored or transmitted together with the data.
3. Verification recomputes the value and compares it with the one kept. A mismatch reveals that something changed. A match means only that this check detected no change; it is not proof that the data is unchanged, because a check can miss some changes.

NIST's definition of a checksum describes exactly this: a value computed by a function that depends on the content of a data object, stored or transmitted with it, for detecting changes [SP800-12R1 glossary]. NIST's description of automated integrity tools follows the same steps [SP800-12R1 §7.3.3.2].

The checks differ in two ways: which changes they can detect, and whether someone who changes the data could also recompute the value. Those two questions organize the next table, and later separate simple checks from cryptographic ones.

The slide's caption introduces the next table: four simple checks and what each one catches.

<a id="int-error-checks-table"></a>
## 23 — int-error-checks-table — Four simple checks detect accidental changes to data

**How to read the table.** Each row is one check. The columns give how it works and where it is typically used.

- **Parity bit:** one extra bit chosen so that the number of 1-bits is even (or odd). A single flipped bit then breaks the rule. Parity is used in memory and serial links.
- **Checksum:** a value computed from the contents and kept with the data for detecting changes [SP800-12R1 glossary]. It is used for files and network messages.
- **Check digit:** a final digit calculated from the other digits of an identifier such as a barcode number. The barcode standards body describes it as helping to confirm the integrity of the number [GS1-CHECK], so it helps detect typing errors.
- **Header and trailer records:** records that mark the start and end of a batch file and carry counts and totals, which must match the records in between. Electronic tax-filing formats, for example, compare summary totals with the detail records and reject files where they disagree [IRS-P1220 Part B §7].

**The limit, stated below the table.** All four detect many unintentional changes, and a matching value means only that the check found no change. Moreover, anyone who modifies the data can also recompute the check. NIST makes the point for error-detection codes in communications: an attacker who intercepts and modifies a message can also replace its code [SP800-12R1 §9.1.2]. NIST's integrity controls list parity checks beside cryptographic hashes as mechanisms for monitoring integrity [SP800-53R5 SI-7].

The slide's caption introduces the next figure: a cryptographic hash function, which computes a fixed-length digest designed for integrity checking.

<a id="int-hash-function"></a>
## 24 — int-hash-function — A cryptographic hash function turns any input into a fixed-length digest

**What the function does.** A cryptographic hash function maps a message of any length to a fixed-length output called a message digest. Approved functions are designed so that two things are computationally infeasible: finding an input that produces a given digest, and finding two inputs with the same digest. A changed input is expected to produce a different digest [FIPS-180-4 Explanation; NIST-GLOSSARY hash function].

**How to read the figure.** The two parallel flows are illustrative, and their digests are labels rather than real values. The top flow takes a document to Digest A. The bottom flow takes the same document with one character changed to a different Digest B. The third element shows how the function is used: a recomputed digest goes into a compare box together with a trusted reference digest.

**The integrity check.** A digest is recorded when the data is known to be good and kept as a trusted reference. Later the digest is recomputed and compared with that reference. A match is evidence that the data is unchanged relative to the reference.

**Two limits** keep the claim exact:
- A reference digest stored beside the file can be replaced along with it. References are therefore kept separately, or signed.
- A match does not show who produced the data.

Signatures address both limits shortly. First, the next slide applies hashing for a different purpose: protecting stored passwords.

<a id="int-password-storage"></a>
## 25 — int-password-storage — Salted password hashing protects stored passwords against disclosure

The slide presents a recommended protective practice. It does not describe every system in use. A system that checks passwords does not need to keep the passwords themselves.

**A different purpose.** The slide's first line states it. This application of hashing supports password verification, checking a claimed password without storing it, and protection against disclosure, so that a stolen password file does not readily reveal the passwords. That differs from the integrity checks on the previous slides, which reveal unauthorized changes to records. Salted password hashing is not used here to detect whether a record was modified. It sits in the integrity section because it uses the same kind of function.

**The practice.** NIST requires verifiers, meaning the systems that check a claimed password, to store passwords in a form resistant to offline attack. Each password is salted and hashed using a password hashing scheme that takes three inputs: the password, a salt and a cost factor [SP800-63B4 §3.1.1.2].
- **Salt:** a non-secret random value of at least 32 bits, generated independently for each password and stored with its hash. Because the salts are independent, two accounts with the same password are expected to have different stored values [SP800-63B4 §3.1.1.2; NIST-GLOSSARY salt].
- **Cost factor:** a setting that makes each computation deliberately slower. Anyone who obtains the stored hashes must then spend far more effort per guess. NIST says the cost factor should be as high as practical without hurting the verifier's performance, and increased over time [SP800-63B4 §3.1.1.2].

**Why it matters.** Together, salt and cost factor change what a stolen password file reveals: not the passwords, and, as expected with independent salts, not which accounts share one.

The slide's caption introduces the next figure: the two moments when the scheme runs, enrolment and login.

<a id="int-password-flow"></a>
## 26 — int-password-flow — Login recomputes the salted hash and compares it with the stored value

**How to read the figure.** The two lanes are labelled Enrolment and Login.
- **Enrolment** ends in a stored record. The system generates a new random salt and runs the password, salt and cost factor through the hashing scheme. It stores the salt, a reference to the scheme and cost, and the resulting hash [SP800-63B4 §3.1.1.2]. The password itself is discarded.
- **Login:** the input box names the entered password together with the stored salt and cost. The same scheme runs. A dashed arrow from the stored record supplies the stored hash to the compare box, which checks the new result against it. Equal values mean the password is verified and lead to accept (solid line); otherwise the login is rejected (dotted line).

**What the figure shows.** The figure shows verification: the comparison is between two hashes, never between two passwords, and its result is whether the entered password is correct, not whether a record has changed. Because each account's salt is generated independently, identical passwords are expected to produce different stored hashes. That is why storing the salt and cost is part of the record.

**Related lab.** Lab 02, in `labs/lab02_hashes_and_passwords.md`, covers this verification process using salted password entries in the Linux shadow-file format.

Returning to protection against unauthorized change: a hash compared with a trusted reference shows that data is unchanged, and the next control adds evidence of who produced it.

The slide's caption previews the next figure: a key pair, a private key kept secret and a matching public key shared openly.

<a id="int-signature-concept"></a>
## 27 — int-signature-concept — A digital signature binds a document to the signer's private key

**The key pair.** The panel shows two linked keys:
- a **private key**, which only the signer holds;
- a matching **public key**, which can be shared openly.

**Signing and verifying.** Data is signed by applying the signer's private key. For efficiency, the private key is applied to the shorter digest of the data rather than to the whole document [SP800-12R1 §9.1.3.2]. Anyone holding the public key can then verify the signature [SP800-12R1 §9.1.3.2]. FIPS 186-5 describes signatures as detecting unauthorized modifications to data and authenticating the identity of the signatory [FIPS-186-5 Abstract]. Signature generation uses the private key; verification uses the corresponding public key.

**A precise point.** Signing is not, in general, "encrypting the digest with the private key". That description fits the arithmetic of only one family of signature algorithms. The other algorithms in the standard encrypt nothing. A signature is its own operation, with its own verification.

**What a signature adds to a hash.** A hash shows the data is unchanged. A signature also shows which private key signed, and it cannot be recomputed by someone who lacks that key.

The slide's caption introduces the next figure: signing a document, then verifying it.

<a id="int-signature-flow"></a>
## 28 — int-signature-flow — Verification checks a document against the signer's public key

**How to read the figure.** A dashed "transfer" line divides the sender's lane from the recipient's lane.
- **Sender's lane:** the document is hashed, and the signing algorithm combines the digest with the sender's private key to produce the signature. The document and signature cross the line together.
- **Recipient's lane:** the verification algorithm takes three inputs: the document, the signature and the sender's public key. The output is either Valid (solid border) or Invalid (dashed border).

**What a valid result shows.** The data has not been modified since signing, and it was signed with the private key matching that public key [SP800-12R1 §9.1.3.2; FIPS-186-5 Abstract]. A changed document is expected to fail verification. A digital signature therefore provides origin authentication, data integrity and support for signer non-repudiation [NIST-GLOSSARY digital signature, FIPS 186-5]. Non-repudiation here means evidence that makes it hard for the signer to falsely deny having signed; the lecture gives it its own section later.

**Limit.** A signature does not provide confidentiality. The document is still readable by anyone who receives it [NIST-GLOSSARY digital signature, SP 800-63-4].

**Why the verification half matters.** Without it, the signature is only an attachment. The verification step is what gives the recipient, or any third party, the evidence.

One everyday use of signatures is signing software.

The slide's caption previews the next figure: a vendor signs a patch and the system verifies it before installing.

<a id="int-code-signing"></a>
## 29 — int-code-signing — Code signing lets a system verify a patch before installing it

**The process.** The short row on the slide shows three steps: the vendor signs, the patch travels with its signature, and the system verifies before installing. Organizations can refuse to install updates, patches, drivers or firmware unless they are signed with a certificate the organization recognizes and approves [SP800-53R5 CM-14].

**Certificates.** A certificate is a signed record that binds a public key to its owner. A certificate authority issues it.

**Two separate pieces of evidence.**
- The **signature** shows that the code was signed with a particular private key and has not changed since.
- The **trusted certificate** is what associates that key with the publisher.

A signature without a trusted certificate shows only that some key signed. Verifying both before installation authenticates the code and protects against tampered or substituted updates. NIST calls code signing an effective method of protecting against malicious code [SP800-53R5 SI-7(15)].

**Limits.** A valid signature is not evidence that the code is free of flaws. A signed patch can still contain a defect. The signature's meaning also depends on the publisher having kept its private key protected [FIPS-186-5 Abstract].

Integrity also applies to the data an AI model learns from, which is the next example.

<a id="int-ai-poisoning-intro"></a>
## 30 — int-ai-poisoning-intro — Poisoned training data can corrupt what a model learns

**Training data as an asset.** A model learns its behaviour from its training data, so the integrity of that data affects the integrity of the model. Training data is therefore an integrity asset in its own right.

**What poisoning is.** In a data poisoning attack, an adversary controls part of the training data by inserting or modifying training samples without authorization [NIST-AML §2.1.1]. Models trained on data collected from many sources offer more places where altered records can enter [NIST-AML §3.2.1].

**What it can do.** Altered records can degrade performance or bias output. Some poisoning hides a behaviour that appears only when a particular trigger phrase is present, while the model behaves normally otherwise [OWASP-2025 LLM04; NIST-AML §3.2.1].

**The hedge.** The verbs are deliberate: altered records *can* corrupt learned behaviour. Not every bad record changes what a model does. The risk is that some can, and that the change may be hard to notice.

OWASP classifies data poisoning as an integrity attack, because tampering with training data affects the model's ability to make accurate predictions [OWASP-2025 LLM04]. That places the example squarely under the integrity definition.

The slide's caption introduces the next figure: where poisoning enters, and which assets it can corrupt.

<a id="int-ai-poisoning-flow"></a>
## 31 — int-ai-poisoning-flow — Data poisoning is an integrity loss in the training data and the model

**How to read the figure.** A horizontal pipeline runs: data sources, training data, training, model, outputs. A separate "Altered records" box joins the training data through a dashed arrow. Both the training data and the model carry an "Integrity" label. Two control boxes sit beneath the flow, each joined by one dotted connector to the asset it protects: the training-data controls box connects to the training data, and the model and output controls box connects to the model. The legend fixes the line meanings: a dashed arrow means an unauthorized change, and a dotted connector means a control applied. A control box drawn with a dashed border is still a legitimate safeguard.

**What the figure shows.** It applies the integrity definition, unauthorized modification, at two points:
- the training data, where altered records enter;
- the model, whose learned behaviour can be altered as a result.

If the altered records take effect, outputs are wrong for some inputs. Users or downstream systems that trust those outputs inherit the error [NIST-AML §§2.1.1, 3.2.1].

**The controls** echo the familiar integrity controls, grouped by the asset they protect.

Training-data controls, connected to the training data:
- records of where each dataset came from and how it was changed [OWASP-2025 LLM04];
- versioned datasets, so that manipulation can be detected [OWASP-2025 LLM04];
- validation, verifying data before it is used [OWASP-2025 LLM04];
- restricted write access, so that only authorized changes occur. This is the access control introduced for records [SP800-53R5 AC-3].

Model and output controls, connected to the model:
- validation of model outputs against trusted sources;
- monitoring of model behaviour for signs of poisoning [OWASP-2025 LLM04].

**Limit.** Poisoning can also be used to degrade availability [NIST-AML §2.1.2]. This example deliberately shows the integrity effect.

The general controls that enforce integrity come next.

<a id="int-enforcement-controls"></a>
## 32 — int-enforcement-controls — Policy, access control, validation, audit and WORM storage enforce integrity

The five controls surround the specific mechanisms already covered:
- **Policy** states who may change which information.
- **Access control** enforces that statement, so only authorized changes occur [SP800-53R5 AC-3].
- **Input validation** checks the syntax and meaning of inputs, such as character set, length, numerical range and acceptable values. If a field accepts 1 to 100, inputs such as 387 or abc are rejected [SP800-53R5 SI-10].
- **Audit** is an independent review and examination of records and activities. An audit trail records who accessed a system and what operations they performed [SP800-12R1 §10.3].
- **WORM** (write-once, read-many) storage can be written once and then only read. NIST lists recordable optical discs as examples. It also distinguishes switchable write-protection, such as a tape cartridge with a write-protect tab, which is write-protected but not write-once [SP800-53R5 AU-9(1)].

**How the layers fit.** Policy and access control prevent unauthorized changes. Validation stops bad values at the boundary. Audit makes changes visible afterwards. WORM storage keeps the records that matter, such as audit trails, from being changed at all.

A summary of integrity follows.

<a id="int-key-points"></a>
## 33 — int-key-points — Integrity protects information and processing in storage and in transit

Integrity is essential to protect both information and the processing that uses it. It is enforced through many controls working together, rather than one mechanism:
- separation of duties and dual control for people;
- parity bits, checksums, check digits and header and trailer records for accidental change;
- cryptographic hashes, compared against trusted reference digests, for detecting change;
- salted password hashing, a related use of hashing whose purpose is password verification and protection against disclosure rather than detecting changes to records;
- digital signatures and code signing for change and origin;
- policy, access control, validation, audit and write-once storage around all of them.

NIST's definition of data integrity covers data in storage, during processing and in transit [SP800-12R1 §1.4]. The controls map onto those states: signatures travel with data in transit, hashes and WORM storage protect data at rest, and validation and system integrity protect processing.

The training-data example belongs to the same picture: altered records are an unauthorized modification, met with records of origin, versioning and validation.

The third property, availability, asks whether resources are there when needed.

The slide's caption previews the next figure: five kinds of resource that availability covers: data, network, system, process and people.

<a id="avail-definition"></a>
## 34 — avail-definition — Availability means resources are accessible when they are needed

**Definition.** Availability ensures timely and reliable access to and use of information [FIPS-199 p. 2].

**How to read the tiles.** The five tiles name the kinds of resource that must be available: data, network, system, process and people. They are equal and labelled, because each can be the weak point:
- A database may be intact but unreachable if the network is down.
- A system may run, but a payroll process may be unable to complete.
- The only administrator who knows a system may be away.

Including people matters later, when cross-training appears as an availability control.

**What "timely" means.** It depends on the service. NIST's definition of denial of service notes that time-critical can mean milliseconds or hours, depending on the service provided [NIST-GLOSSARY denial of service; SP800-12R1 glossary]. A trading system and a monthly report have very different availability needs.

The next two slides list how availability is lost, starting with deliberate attacks.

<a id="avail-intentional-causes"></a>
## 35 — avail-intentional-causes — Deliberate attacks and sabotage interrupt availability

The four intentional causes are each defined on the slide:
- **Denial of service (DoS)** is the prevention of authorized access to resources, or the delaying of time-critical operations [NIST-GLOSSARY denial of service].
- **Distributed denial of service (DDoS)** is a denial of service carried out from many sources at once, so blocking one source does not stop it.
- **Malware** is malicious software. **Ransomware** is malware that locks or encrypts data and demands payment, which makes the data unavailable to its owner.
- **Sabotage** is deliberate damage to systems or equipment, for example by an insider who has legitimate access.

**A qualification.** Not every denial of service is an attack. NIST notes that denial-of-service events can arise from internal or external causes, including a lack of planning for capacity and bandwidth [SP800-53R5 SC-5]. The effect on users is the same, whatever the cause. That is why capacity and redundancy appear among the availability controls later.

These causes involve intent. The next slide covers causes that need no attacker at all.

<a id="avail-other-causes"></a>
## 36 — avail-other-causes — Mistakes, failures and natural events also interrupt availability

The three columns cover causes without an attacker:
- **Accidental:** deleting the wrong file, a misconfiguration that stops a service, or switching off a server or its power.
- **Failures:** hardware and software failures, and the loss of utilities such as electrical power or network connectivity. Any of these interrupts service even when everything else is sound.
- **Natural events:** storms, floods, fires and earthquakes, which can disable a whole site.

NIST lists power outages, hardware failure, fire and storms as contingencies with the potential to disrupt system operations and, through them, critical mission and business functions [SP800-12R1 §10.6].

**Why the slide matters.** Accidental and natural causes shape the controls as much as attacks do:
- A site-wide flood is why backups and alternate sites are geographically separate.
- A mistaken deletion is why replication alone is not enough, as a later figure shows.

The next slide shows the effects of losing availability, which range from inconvenience to danger.

<a id="avail-loss-effects"></a>
## 37 — avail-loss-effects — Lost availability can threaten lives, operations and contracts

The examples are hypothetical:
- **Life safety.** If clinical or emergency systems cannot respond, people can be harmed. Life safety again comes first.
- **Business interruption.** An outage can also stop work and sales: staff cannot work and customers cannot buy.
- **Regulatory violations.** Regulated organizations may miss required services or reports while systems are down.
- **Breach of contract.** Cloud and network providers commit to availability levels in their contracts, so an outage can be a breach of contract.

FIPS 199 frames these effects as degradation or loss of mission capability, damage to assets, financial loss and harm to individuals, at increasing levels of severity [FIPS-199 p. 3].

**What sets the severity.** The same outage can be minor or severe depending on the resource's criticality and how long the outage lasts. That dependence on criticality returns in the availability summary.

AI services add two availability examples of their own, both rooted in the resources a model consumes.

<a id="avail-ai-consumption-intro"></a>
## 38 — avail-ai-consumption-intro — AI services run on finite compute that every request consumes

**Inference.** When a model computes a response to a request, the process is called inference. Each request uses processors, memory and time. Large language models are computationally demanding, so the capacity serving them is finite [OWASP-2025 LLM10].

**Cost.** Many AI services are also billed per use, so every request has a price.

**Two separate risks.** These two facts produce two separate availability risks:
- **Capacity:** requests can consume more compute than the service has.
- **Cost:** requests can consume more money than the owner can sustain.

OWASP's "unbounded consumption" entry describes applications that allow excessive and uncontrolled inference. Its listed risks include denial of service, economic losses and service degradation [OWASP-2025 LLM10]. NIST's taxonomy includes availability breakdown for AI systems, and energy-latency attacks that work through query access [NIST-AML §2.1.2].

The slide's caption introduces the next figure: two separate threats to service, exhausted capacity and unaffordable cost. They are drawn as two lanes that end in the same place.

<a id="avail-ai-consumption-flows"></a>
## 39 — avail-ai-consumption-flows — Resource exhaustion and runaway cost each threaten service continuity

**How to read the figure.** Two labelled lanes run left to right and meet at one shared box: "Service unavailable to legitimate users", marked "Availability lost".

**Top lane: resource exhaustion.** Excessive or oversized requests deplete compute and memory until responses slow or fail, and other users cannot obtain service [OWASP-2025 LLM10]. The asset is the model's serving capacity. NIST describes availability breakdown as interference that disrupts other users' or processes' timely and reliable access to a model's services [NIST-AML §2.1.2].

**Bottom lane: runaway cost.** On a pay-per-use service, heavy use can create charges beyond the owner's budget. OWASP calls this "denial of wallet": exploiting the cost-per-use model to create unsustainable financial burdens [OWASP-2025 LLM10]. The asset is the operating budget. The service may then be slowed or suspended, so a financial problem becomes an availability loss.

**Controls for both lanes** [OWASP-2025 LLM10]:
- input size limits;
- rate limits and quotas, which cap requests per user or per period;
- timeouts;
- monitoring of resource use.

The figure shows no attack technique. Its point is the outcome both lanes share. General methods for keeping services available follow.

<a id="avail-resilience-methods"></a>
## 40 — avail-resilience-methods — Redundancy, clustering, scaling and failover keep services running

The four methods give spare capacity or automatic switching:
- **Redundancy** provides spare components and alternate or diverse network paths, so one failure does not stop the service. NIST recommends alternate telecommunications services that do not share a single point of failure with the primary service [SP800-53R5 CP-8(2)].
- **Clustering** runs one service on several servers, so the loss of one leaves the others serving.
- **Scalability** lets capacity grow with demand. NIST notes that increased capacity, combined with service redundancy, reduces susceptibility to denial-of-service events [SP800-53R5 SC-5].
- **Resiliency** covers two related terms:
  - **fault tolerance**, the ability of a system to continue running when one or more components fail [NIST-GLOSSARY fault tolerance];
  - **failover**, the capability to switch over automatically to a redundant or standby system when the active system fails [NIST-GLOSSARY failover].

**How the two relate.** They are not alternatives. Fault tolerance is a capability: continued operation despite component failure. Failover is one mechanism that can contribute to it, by switching to a standby when the active system fails. Redundant components are another.

The slide's caption introduces the next figure: replication compared with backups, two ways of keeping copies of data that behave very differently.

<a id="avail-replication-vs-backups"></a>
## 41 — avail-replication-vs-backups — Replication supports continuity; backups support recovery

**Top lane, live replication.** This lane is labelled as an illustration. A solid arrow from the primary to the replica carries the label "updates copied". A dashed arrow labelled "may be copied" carries a deleted file from the primary to the replica. Replication maintains a secondary system that mirrors the primary, including the replication of information. With enough geographic separation, it can also serve as an alternate processing site [SP800-53R5 CP-9(6)]. This protects against hardware or site failure. Depending on configuration, though, a deletion, corruption or encryption on the primary may be copied as well.

**Bottom lane, backups.** Three dated copies sit inside a dashed "separate storage" outline, with a return arrow to restore Day 2. Backups are copies taken at chosen points in time and kept separately, at an alternate storage site where needed [SP800-53R5 CP-6, CP-9]. They keep recovery points from before a problem occurred. NIST stresses three conditions [SP800-12R1 §8.4]:
- backup frequency follows how often the data changes;
- backup copies must be tested to show they are actually usable;
- backups must be stored securely.

**The conclusion.** The two mechanisms are complementary, and neither guarantees recovery without correct configuration and restore tests. The availability-enforcement controls follow.

<a id="avail-enforcement"></a>
## 42 — avail-enforcement — Policy, architecture, access control and cross-training enforce availability

The four controls work at different levels:
- **Policy.** A contingency plan identifies essential functions, recovery objectives and restoration priorities [SP800-53R5 CP-2]. That is how criticality is decided.
- **Architecture.** Design avoids single points of failure, components whose loss stops the whole service [SP800-53R5 CP-8(2)]. NIST notes that some architectures are intrinsically more reliable, using fault tolerance, redundancy, shadowing or RAID disk arrays [SP800-12R1 §7.2.2.2].
- **Access control.** Least privilege protects availability too. A user with read-only access cannot delete or misconfigure the resource [SP800-53R5 AC-6].
- **Cross-training.** People are a resource as well, so cross-training prepares more than one person to perform each critical task, and an absence does not stop operations.

NIST's contingency planning guide applies the same idea to recovery teams [SP800-34R1 §3.4.6]:
- teams should be large enough to remain viable if some members are unavailable, or have alternate members;
- members should know the goals and procedures of other teams;
- other personnel can be coordinated and trained as an alternate team.

"Cross-training" is the lecture's label for this preparation. A summary of availability follows.

<a id="avail-key-points"></a>
## 43 — avail-key-points — Availability protection matches how critical each resource is

**Protection follows criticality.** Not every system needs the same protection. Contingency plans reflect the degree of restoration each system requires, because not every system must fully recover to keep essential operations going [SP800-53R5 CP-2]. The most critical resources are designed to be resilient from the start rather than repaired afterwards.

**Two kinds of planning.** Availability underpins:
- **continuity planning**, which keeps essential work running during a disruption;
- **recovery planning**, which restores systems after a disaster.

NIST's contingency planning overview links a system's contingency plan to the continuity of operations plan and the disaster recovery plan for major disruptions [SP800-12R1 §10.6].

**How the section's ideas fit.** Redundancy and replication serve continuity; tested backups serve recovery; policy decides which resources get which.

The slide's caption introduces the next figure. Before leaving the triad, it gathers the three properties, each with one familiar example and one AI example from this lecture.

<a id="cia-ai-map"></a>
## 44 — cia-ai-map — Each AI example maps to the same property as a familiar one

**How to read the figure.** The triad returns as three vertex nodes. Each node has a "Familiar:" label on one side and an "AI:" label on the other. Position and label carry the pairing.

**The pairs:**
- **Confidentiality:** a misdirected report and training-data leakage are both unauthorized disclosure.
- **Integrity:** an altered payment amount and poisoned training data are both unauthorized modification.
- **Availability:** a DDoS or ransomware outage, and a model exhausted by requests or suspended by runaway cost, are all disruptions of access.

[FIPS-199 p. 2; NIST-AML §§2.1.2, 3.1.2; OWASP-2025 LLM02, LLM04, LLM10]

**The conclusion of the map.** AI systems need no new security vocabulary at this level. The assets are new: training data, model behaviour, serving capacity and budget. The properties, the losses and much of the control reasoning are the same. Each AI example also carries its stated conditions:
- leakage depends on data being present, memorized and exposed;
- poisoning can, but does not always, change behaviour;
- runaway cost is an availability loss through budget.

The 06 lecture on AI security develops these examples further. A closer look at attribution evidence, which supports integrity and accountability by showing who performed an action, leads to non-repudiation.

<a id="nr-definition"></a>
## 45 — nr-definition — Non-repudiation links an action to a specific identity with proof

**Definitions.** To repudiate is to deny having done something. Non-repudiation protects against an individual falsely denying having performed an action, such as creating information, sending or receiving a message, or approving something [SP800-53R5 AU-10]. It provides evidence that links the action to a specific identity: a person, or a process acting for one.

**Examples.**
- An electronic contract depends on it, because each party must be able to show what the other agreed to.
- A signed approval shows who authorized a payment.
- Logs record who did what.

NIST obtains non-repudiation through techniques that include digital signatures and digital message receipts [SP800-53R5 AU-10].

**Relation to integrity.** The legal definition behind FIPS 199 includes non-repudiation within integrity [FIPS-199 p. 2]. The lecture treats it separately because the identity link needs its own controls. Integrity shows a record is unchanged; non-repudiation shows who is answerable for it.

The link can fail in two ways, covered next.

<a id="nr-breaches-effects"></a>
## 46 — nr-breaches-effects — Non-repudiation fails when the identity link is missing or false

A breach of non-repudiation is an inability to link an activity to an identified entity, a person or a process. The slide distinguishes two failures.

**Missing link: shared IDs.** When many people use one account, the log shows what happened but not who did it. NIST warns of the lack of accountability with shared and group accounts [SP800-53R5 AC-2(9)].

**Invalid link: fake certificates.** A fake or wrongly issued certificate binds a public key to the wrong identity. A perfectly valid signature then points at the wrong party.

The two failures differ in kind. A missing link leaves evidence absent. A false link can be misleading, because it attributes the action to the wrong identity while appearing to be valid evidence.

**Effects.** Both failures lead to the same three effects:
- a loss of trust between parties;
- agreements that can be harder to prove or enforce, depending on the applicable law and the other evidence available;
- a lack of evidence when a dispute or investigation needs it.

The slide's caption introduces the next figure: a certificate-based example of the chain of links from identity to protected evidence, with what breaks each one.

<a id="nr-evidence-chain"></a>
## 47 — nr-evidence-chain — Certificate-based non-repudiation needs an unbroken evidence chain

**Scope.** The figure shows one implementation, a certificate-based approach in which certificates are issued through a public key infrastructure. Certificates and signatures are not prerequisites for every form of non-repudiation; other approaches, such as protected logs of uniquely identified actions, rely on different evidence.

**How to read the figure.** Five solid-bordered boxes form a chain. Under the first four sit dashed "break" boxes naming what breaks each link. In this approach, each link must hold for the chain to provide evidence:
1. **Unique identity.** Users are uniquely identified and authenticated [SP800-53R5 IA-2]. A shared ID breaks this link.
2. **Key bound by certificate.** The user's public key is bound to that identity by a certificate. Public key infrastructure, the framework that issues, maintains and revokes certificates, supports that binding [NIST-GLOSSARY public key infrastructure]. A fake certificate breaks this link.
3. **Signed action.** The action is signed with the private key. If the key is stolen, the signature no longer shows who acted.
4. **Protected record.** The record of the action is protected from unauthorized access, modification and deletion [SP800-53R5 AU-9]. An altered or deleted log breaks this link.
5. **Third-party verification.** A third party can confirm that the claimed signatory generated the signature. That is why the signatory "cannot easily repudiate" it [FIPS-186-5 Applications].

**The structure is the lesson.** In this certificate-based approach, non-repudiation is a property of the whole chain, not of any single control. The controls that build each link come next.

<a id="nr-ensuring-controls"></a>
## 48 — nr-ensuring-controls — Unique IDs, signatures, protected logs and PKI provide the evidence

The four controls map onto the chain's links:
- **Access control** supplies unique identities and avoids shared accounts [SP800-53R5 IA-2, AC-2(9)].
- **Digital signatures** tie a record to the private key that signed it [FIPS-186-5 Abstract].
- **Protected logs** keep the record intact, for example by writing audit trails to hardware-enforced write-once (WORM) media [SP800-53R5 AU-9(1)].
- **Public key infrastructure (PKI)** is the framework that issues, maintains and revokes certificates [NIST-GLOSSARY public key infrastructure]. A trustworthy certification process issues certificates only to verified owners and revokes them when keys are compromised. Organizations also limit which trust anchors, such as root certificate authorities, their systems accept [SP800-53R5 SC-17].

**Enforcement.** The line beneath the controls says how they are enforced:
- policies that require individual accounts and signed approvals;
- certificate management;
- logging.

Each mechanism has limits that must be stated precisely, including those of a related technology, blockchain, which the next slide introduces.

<a id="nr-limits"></a>
## 49 — nr-limits — Signatures and blockchains prove which key acted, not who held it

**Signatures.** A signature verifies against a public key, so it proves that the matching private key was used. Binding that key to a person depends on two things: a trustworthy identity-binding process, of which a certificate is one method, and how well the key is protected. If a private key is stolen, the thief has full use of it [NISTIR-8202 §3.4.1]. A signature therefore shows which key acted, not who held it at the time [FIPS-186-5 Applications].

**Blockchains.** A blockchain is a shared digital ledger of linked records. Many participants keep it, usually without a central authority [NISTIR-8202 Executive Summary]. In the example considered here, transactions are signed by their submitters. Two limits apply:
- **Immutability.** Blockchains are tamper-evident, meaning changes show, and tamper-resistant, meaning changes are hard to make. NIST notes that they are often described as immutable but that this is not strictly true, because there are situations in which a blockchain can be modified [NISTIR-8202 §7.1].
- **Identity.** Where a blockchain checks transaction signatures, those checks link transactions to the owners of private keys, but provide no facility for associating real-world identities with those owners. That association needs processes outside the blockchain [NISTIR-8202 §7.10].

**Summary of limits.** Cryptographic evidence binds actions to keys. Binding keys to people depends on trustworthy identity processes, such as certificates, and on key protection.

<a id="nr-key-points"></a>
## 50 — nr-key-points — Non-repudiation protects every party to an electronic transaction

In electronic commerce, non-repudiation protects the interests of all parties to a transaction. A signed and logged transaction lets the buyer show what was ordered and the seller show what was accepted. Both parties can show what was agreed and by whom.

**Detection, not prevention.** Changes to signed transaction details can be detected: the signature would no longer verify, and the protected record would disagree [FIPS-186-5 Applications; SP800-53R5 AU-10]. The cryptography does not physically prevent someone from editing a copy. It makes the edit evident. This is why the protected record matters as much as the signature: the protected original is what the edited copy is compared against.

**Summary of the section.** The section's reasoning comes down to two points:
- non-repudiation needs every link from a unique identity to protected evidence;
- even the strongest link, a valid signature, proves which key acted, not who held it.

The remaining concepts concern the responsibility of the people who run the organization: due care and due diligence.

<a id="care-due-care"></a>
## 51 — care-due-care — Due care means taking the precautions a reasonable person would take

**Definition.** Due care, also called reasonable care or ordinary care, is the standard of care that a reasonable person would exercise in the same or similar circumstances [LII-WEX due care]. The slide states it as the precautions a prudent, reasonable person would take to protect others from unreasonable harm.

**In security terms.** Due care means the precautions a prudent organization takes to protect customers, employees and partners: patching known weaknesses, controlling access and keeping backups, each in proportion to the risk. The proportion matters. Due care does not demand every possible control, only those a reasonable organization would adopt in the same circumstances.

**An objective standard.** The test asks what a reasonable person would have done, not what this person intended or believed [LII-WEX reasonable person]. An organization cannot meet it by meaning well.

**A caveat.** These terms come from law, and their exact legal meaning varies by jurisdiction and context. In this lecture they describe responsibility in managing security. The legal consequences appear two slides later.

Taking precautions once is not enough; they must also be kept in force, which is due diligence.

<a id="care-due-diligence"></a>
## 52 — care-due-diligence — Due diligence keeps due care in force by checking that it works

**What due diligence is.** Due diligence enforces the principles of due care by verifying them. NIST describes sound security management as due diligence in taking all practical steps, so that security decisions protect the organization's information and the systems in its care [SP800-12R1 §2.1, note 4].

**In practice**, it means ongoing verification:
- **audits**, which independently review records and activities [SP800-12R1 §10.3];
- **control tests**, which show that safeguards work as intended;
- **backup restore tests**, which show that backup copies are actually usable [SP800-12R1 §8.4].

**The relationship.** Each check answers one question: whether a precaution taken under due care is still in place and still effective. Due care without due diligence decays unnoticed. An access rule may be bypassed, or a backup job may have failed for months.

**The legal sense.** The term also has a legal meaning, which the legal dictionary summarizes as the reasonable care or attention expected to avoid liability. A common example is reviewing records before an acquisition [LII-WEX due diligence]. The lecture's security-management meaning rests on the NIST anchor above.

The slide's caption introduces the next figure, which relates due care, due diligence and negligence.

<a id="care-negligence-relationship"></a>
## 53 — care-negligence-relationship — Failing due care or due diligence can amount to negligence

**How to read the figure.** Due care sits in a box above due diligence. One solid arrow points upward from due diligence to due care, labelled "diligence keeps care in force": diligence verifies and maintains the precautions taken under due care. Two dashed arrows labelled "failure", one from each box, lead to a box labelled "Possible negligence claim". Beneath it, the liability line is followed by four small boxes inside one dashed outline: applicable law, duty owed, harm and causation.

**What negligence is.** Negligence names a failure of care. The Civil Code of the Philippines defines it as the omission of the diligence required by the nature of the obligation, corresponding with the circumstances of the persons, the time and the place [PH-CIVIL-CODE Art. 1173]. The Code makes whoever causes damage to another through fault or negligence obliged to pay for the damage [PH-CIVIL-CODE Art. 2176].

**Why the figure separates failure from liability.** Whether liability follows depends on the applicable law, the duty owed, the harm and whether the failure caused it. Other legal systems use similar terms, which the Wex legal dictionary summarizes [LII-WEX negligence]. The tests are not universal.

**A caveat.** A security failure is not automatically negligence. Courts and regulators decide on the facts. The statutory text cited here is the Lawphil reproduction.

The last question is who is accountable for due care and due diligence.

<a id="care-leadership-accountability"></a>
## 54 — care-leadership-accountability — Senior managers and the board are accountable for due care and diligence

**Who is accountable.** Due care and due diligence are concepts of accountability and responsibility in the conduct of senior managers and the board of directors:
- NIST places the risk executive function with senior leaders, such as board members and the chief executive. They view risk across the whole organization and set its risk direction [SP800-12R1 §3.1].
- The chief executive has the overall responsibility to provide protections commensurate with the risk and magnitude of harm [SP800-12R1 §3.2].

**Delegation.** Staff carry out the controls, and many tasks are delegated. Leaders still remain accountable for oversight: for whether reasonable care was taken, and whether it was verified. Accountability for oversight stays with them; the tasks themselves can be delegated.

**Connection to the opening.** This returns to the second framing principle, senior-management support. It is also where governance begins. The next lecture explains how responsibility for these goals is assigned through frameworks, laws and internal policies.

The closing summary follows.

<a id="closing-recap"></a>
## 55 — closing-recap — These concepts underpin designing, implementing and managing a security programme

The concepts in this lecture run through the rest of the course. Each has a role in designing, implementing and managing an effective information security programme. Three takeaways summarize them:
1. **Confidentiality, integrity and availability each prevent a distinct loss**: unauthorized disclosure; unauthorized modification or destruction; and disruption of access [FIPS-199 p. 2]. AI systems fit the same properties: training-data leakage, data poisoning, model resource exhaustion and runaway cost.
2. **Non-repudiation needs an unbroken chain from identity to protected evidence.** An action must be tied to a unique identity, and the record of it must be protected. The certificate-based example showed one way to build that chain, with certificates and signatures; other approaches use different evidence. Its limits are stated precisely: a signature shows which key acted, not who held it.
3. **Due care and due diligence define the accountability leaders carry.** Reasonable precautions must be taken and verified, and liability depends on the applicable law [SP800-12R1 §§2.1, 3.1–3.2].

**Next: security governance principles.** Governance assigns responsibility for these goals.

**Revisited later: AI security (06).** The AI examples are developed further in 06 AI Security.

<a id="end"></a>
## 56 — end — Thank you

End of lecture.

<a id="sources"></a>
## Sources

Each source is listed by edition or date, with the locations cited above. Pages are printed page numbers unless stated otherwise.

| ID | Source |
|---|---|
| FIPS-199 | NIST, FIPS PUB 199, *Standards for Security Categorization of Federal Information and Information Systems*, February 2004. Security Objectives, p. 2; Potential Impact, p. 3 and note 3. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.199.pdf |
| SP800-12R1 | NIST SP 800-12 Rev. 1, *An Introduction to Information Security*, June 2017. §§1.4, 2.1 (with note 4), 3.1–3.2, 4.1.2, 5.4.3, 7.2.2.2, 7.3.3.2, 8.4, 9.1.2, 9.1.3.2, 10.2, 10.3, 10.6, 10.16; glossary. https://doi.org/10.6028/NIST.SP.800-12r1 |
| SP800-53R5 | NIST SP 800-53 Rev. 5, *Security and Privacy Controls for Information Systems and Organizations*, read from the OSCAL catalog release 5.2.0. Controls AC-1, AC-2(9), AC-3, AC-3(2), AC-5, AC-6, AC-11, AU-9, AU-9(1), AU-10, CM-14, CP-2, CP-6, CP-8(2), CP-9, CP-9(6), IA-2, PE-5, SC-5, SC-17, SC-31, SI-7, SI-7(15), SI-10, SI-19(4), SR-9(1). https://raw.githubusercontent.com/usnistgov/oscal-content/main/nist.gov/SP800-53/rev5/json/NIST_SP-800-53_rev5_catalog.json |
| SP800-34R1 | NIST SP 800-34 Rev. 1, *Contingency Planning Guide for Federal Information Systems*, May 2010. §3.4.6 Roles and Responsibilities. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-34r1.pdf |
| SP800-63B4 | NIST SP 800-63B-4, *Digital Identity Guidelines: Authentication and Authenticator Management*, July 2025. §3.1.1.2 Password Verifiers. https://csrc.nist.gov/pubs/sp/800/63/b/4/final |
| FIPS-180-4 | NIST, FIPS PUB 180-4, *Secure Hash Standard (SHS)*, August 2015. Explanation. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf |
| FIPS-186-5 | NIST, FIPS 186-5, *Digital Signature Standard (DSS)*, February 2023. Abstract; Applications (item 7). https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf |
| NIST-GLOSSARY | NIST Computer Security Resource Center Glossary, accessed 20 December 2026. Entries: covert channel, covert timing channel, covert storage channel (CNSSI 4009-2022; SP 800-53 Rev. 5); need-to-know (CNSSI 4009-2022); separation of duty (SP 800-192); salt (SP 800-63-4); hash function (FIPS 186-5); digital signature (FIPS 186-5; SP 800-63-4); public key infrastructure; denial of service (CNSSI 4009-2022; SP 800-12 Rev. 1); failover (SP 800-53 Rev. 5); fault tolerance (CNSSI 4009-2022). https://csrc.nist.gov/glossary |
| NIST-AML | A. Vassilev et al., NIST AI 100-2 E2025, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*, March 2025. §§2.1.1, 2.1.2, 3.1.2, 3.2.1, 3.3.2. https://doi.org/10.6028/NIST.AI.100-2e2025 |
| OWASP-2025 | OWASP Top 10 for LLM Applications, 2025 edition: LLM02:2025 Sensitive Information Disclosure; LLM04:2025 Data and Model Poisoning; LLM10:2025 Unbounded Consumption. https://genai.owasp.org/llm-top-10/ |
| PCI-TOKEN | PCI Security Standards Council, *Information Supplement: PCI DSS Tokenization Guidelines*, August 2011 (PCI DSS v2.0). §§1.3, 2.2. Cited for the concept, not current compliance rules. https://www.pcisecuritystandards.org/documents/Tokenization_Guidelines_Info_Supplement.pdf |
| GS1-CHECK | GS1 US, *Check Digit Calculator* (web page), accessed 20 December 2026. https://www.gs1us.org/tools/check-digit-calculator |
| IRS-P1220 | U.S. Internal Revenue Service, Publication 1220 (Rev. 5-2026), electronic filing specifications for Tax Year 2025. Part B §7; Part C. Used only as an example of header and trailer records with control totals. https://www.irs.gov/pub/irs-pdf/p1220.pdf |
| NISTIR-8202 | D. Yaga, P. Mell, N. Roby and K. Scarfone, NISTIR 8202, *Blockchain Technology Overview*, October 2018. Executive Summary; §§3.4.1, 7.1, 7.10. https://doi.org/10.6028/NIST.IR.8202 |
| PH-CIVIL-CODE | Republic Act No. 386, *Civil Code of the Philippines* (1949), Articles 1173 and 2176, as reproduced by the Lawphil Project. https://lawphil.net/statutes/repacts/ra1949/ra_386_1949.html |
| LII-WEX | Legal Information Institute, Cornell Law School, *Wex* entries "due care" and "due diligence" (reviewed July 2025), "reasonable person" (reviewed May 2025) and "negligence". Used for terminology. https://www.law.cornell.edu/wex/ |

Related course material: Lab 02, `labs/lab02_hashes_and_passwords.md`, covers salted password verification.
