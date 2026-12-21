# 02 — Security Governance Principles: lecture companion

This companion follows the slides in order. Each entry explains the slide's assertion, its figure where there is one, the main caveat and the link to the next idea. Citations in square brackets use the source keys listed under References at the end. Examples marked illustrative are invented teaching examples, not descriptions of a real organization or a required structure.

<a id="cover"></a>
## 1. Security Governance Principles

*CSCI 61*

Security Governance Principles is the second lecture of the security and risk management module in CSCI 61. This lecture covers security governance: how an organization directs and oversees its security programme, who is accountable for which decisions, which frameworks guide the programme, and which documents put it into effect. It is the second part of the security and risk management module. The module map shows where governance sits between the earlier concepts and the later risk material.

<a id="framing-module-map"></a>
## 2. Governance assigns responsibility for security concepts.

*Course framing*

The module has three topic areas. Security concepts gave the shared vocabulary of confidentiality, integrity and availability. Security governance, this lecture, decides who directs the security programme, who is accountable, and which frameworks and documents guide it. Risk management, next, decides which threats matter most. This is the course's sequence: governance sits between the two because it turns concepts into assigned responsibilities. Governance starts from the business it serves.

**Takeaway.** Governance connects security concepts to risk decisions.

Sources: course teaching model; no external source is cited for this slide.

<a id="sec-strategy"></a>
## 3. Security serves business strategy

*Part 1*

Part one covers why security follows the business, what governance means, which committees exercise it, and how business change shifts security priorities. The purpose of security comes first.

<a id="strategy-purpose"></a>
## 4. Security exists to support business operations.

*Business strategy*

The role of information security is to support business operations; it is not to move the business toward goals the security team sets for itself. A control that unnecessarily prevents legitimate operations has failed its purpose, even if it is technically strong; a deliberate, risk-managed suspension of an operation can still be justified. NIST states this as a principle: 'Information security supports the mission of the organization' [SP800-12R1 §2.1]. For that reason a security professional first needs to understand the business strategy: what the organization offers, whom it serves and what it must keep running. Governance is how leadership keeps security aligned with that strategy.

**Takeaway.** Security is justified by the business operations it supports.

Sources: SP800-12R1.

<a id="governance-principles"></a>
## 5. Governance means oversight, accountability and a strategic perspective.

*Governance*

Governance is the set of principles by which leadership directs and controls the security programme. Oversight means leadership monitors whether security work is done and done well. Accountability means each outcome has a named person who answers for it. Strategic perspective means decisions follow the organization's long-term direction rather than one incident or one tool. NIST's CSF 2.0 describes its GOVERN function in similar terms: 'The organization's cybersecurity risk management strategy, expectations, and policy are established, communicated, and monitored', and it lists Oversight (GV.OV) as a category [NIST-CSF, GOVERN]. Management runs the controls; governance sets direction and checks results. Organizations often exercise oversight through committees, and the next diagram shows four of them.

**Takeaway.** Governance is oversight, accountability and strategic direction.

Sources: NIST-CSF.

<a id="governance-committees"></a>
## 6. Governance committees divide oversight by subject.

*Governance committees*

Leadership rarely oversees everything directly; it delegates oversight to committees. An IT, or information technology, strategy committee aligns technology investment with business direction. An information security committee oversees the security programme and its risks. A change control board, abbreviated CCB, reviews and approves changes to systems before they are made, so changes do not introduce unplanned risk. An audit committee oversees independent review of controls. Independent review means checking by people who do not run the controls being checked. The committee does not do that checking itself: internal auditors, a separate audit function, test whether controls work as described and report their findings, and the committee receives those findings and follows up on them. NIST notes that auditors examine 'whether the system is meeting stated security requirements and organization policies' and 'whether security controls are appropriate' [SP800-12R1, Supporting Roles]. The auditors' own role returns with the other programme roles later. Committee names and membership differ between organizations; this set is a common pattern, not a required structure. These committees steer security in the direction the business is heading.

**The figure.** The figure places a Leadership box at the top with four committee boxes beneath it. Each box names a committee and states its oversight function in one line, so the diagram reads as delegation: leadership hands one subject of oversight to each committee. The fourth box is the audit committee, which oversees independent review; the internal auditors who carry out that review are a separate function and are not drawn as a committee. The label marks the set as an illustrative common pattern rather than a required structure.

**Takeaway.** Committees give oversight a home for each subject; an audit committee oversees the independent review that auditors perform.

Sources: SP800-12R1.

<a id="alignment"></a>
## 7. Security aligns with the direction the business is heading.

*Alignment*

Alignment means the security programme looks ahead to where the business is heading, not only where it is today. A security function that resists every new technology or business process becomes something the business routes around. A security function that helps adopt new technology safely keeps influence over how it is used. This principle returns later in the lecture when AI tools appear as a new technology needing a policy. The biggest shifts in direction come from organizational change.

**Takeaway.** Security plans for the business's direction and supports new technology safely.

Sources: course teaching model; no external source is cited for this slide.

<a id="org-change-types"></a>
## 8. Four kinds of business change shift security priorities.

*Organizational change*

Four kinds of organizational change come up repeatedly. In an acquisition the organization takes over another organization and inherits its systems, data and staff. In a divestiture part of the organization is sold or separated and must take only its own data and access. A reorganization changes departments and reporting lines, so owners and responsibilities move. A labor disruption, such as a strike or a large departure of staff, interrupts the people who run and watch systems. The next slide pairs each change with the security work it typically creates.

**Takeaway.** Acquisitions, divestitures, reorganizations and labor disruptions change security priorities.

Sources: course teaching model; no external source is cited for this slide.

<a id="org-change-effects"></a>
## 9. Each kind of change creates its own security work.

*Organizational change*

These pairings are illustrative typical effects, not a complete checklist. An acquisition brings unfamiliar networks and accounts that must be reviewed before they are trusted. A divestiture requires data and access to be split so each party keeps only what belongs to it. A reorganization moves people, so ownership and approval responsibilities must be reassigned or they lapse. A labor disruption can leave critical duties uncovered and may require access to be adjusted for temporary staff. In each case governance decides priorities and assigns the work [illustrative pairings].

**The figure.** The figure is a two-column flow. Each kind of change on the left points to the security work it typically creates on the right, so the four rows can be read across: acquisition to network and account review, divestiture to separation of data and access, reorganization to reassignment of owners, labor disruption to cover for critical duties. The pairings are labelled illustrative.

**Takeaway.** Business change creates specific security work that governance must assign.

Sources: course teaching model; no external source is cited for this slide.

<a id="keypoint-business"></a>
## 10. Security is a business function bound by business constraints.

*Key point*

The key point of part one is that security is a business function. It must understand the business direction and the operational constraints the business works under, such as budgets, deadlines and staff. Governance is the mechanism that keeps it aligned. Alignment needs people with defined roles.

**Takeaway.** Security is a business function.

Sources: course teaching model; no external source is cited for this slide.

<a id="sec-roles"></a>
## 11. Organizational roles and responsibilities

*Part 2*

Part two defines ownership and responsibility, the RACI model, the roles in a security programme, and where those roles sit in an organizational chart.

<a id="ownership-responsibility"></a>
## 12. An owner is accountable; a responsible person does the work.

*Roles*

Two ideas separate cleanly. Ownership carries accountability: the owner answers for an outcome, such as how a data set is protected. Responsibility means performing the work, such as configuring the backup. An owner can delegate responsibility for tasks to others, but the accountability stays with the owner. This distinction underlies the RACI model on the next slides. NIST CSF 2.0 expresses the same split at the top of the organization: 'Organizational leadership is responsible and accountable for cybersecurity risk' [NIST-CSF GV.RR-01].

**Takeaway.** Ownership is accountability; responsibility is doing the work.

Sources: NIST-CSF.

<a id="raci-defined"></a>
## 13. RACI defines four role categories for each task.

*RACI model*

RACI is a teaching and planning model whose name stands for Responsible, Accountable, Consulted and Informed. It defines four role categories, not four people who must be present on every task. The responsible party does the work. The accountable party answers for the result; this model calls for exactly one accountable party per task, although real organizations do not always achieve that. The same party can be both responsible and accountable, for example a manager who writes a procedure and also answers for it. Consulted parties give input before or during the work, in two-way communication, and are named only when their input is needed. Informed parties are told about progress or outcomes, in one-way communication, again only when needed. RACI is a widely used convention rather than a formal standard. The next diagram applies all four categories to writing a policy, a task where each one is needed.

**Takeaway.** RACI distinguishes doing, answering for, advising on and being told about a task; consulted and informed roles apply when needed.

Sources: course teaching model; no external source is cited for this slide.

<a id="raci-example"></a>
## 14. Writing a security policy can use all four RACI roles.

*RACI model*

This illustrative assignment walks through one task, producing a policy, in which all four RACI categories happen to be needed. The senior manager asks a manager to write the policy and is accountable for it. The manager is responsible: they write the policy and consult Human Resources, because a policy that affects staff conduct must fit employment rules. Human Resources is consulted. The board of directors is informed of the result. The arrows use different line styles: solid for the assignment, dashed two-way for consultation, dotted one-way for informing. Another organization could assign the roles differently; and a simpler task might involve only a responsible and an accountable party, possibly the same person. The point is that each role used is explicit. NIST notes that human resources offices often handle security-related matters such as background investigations and exit procedures, which is why consulting HR on a staff-facing policy is plausible [SP800-12R1, Supporting Roles].

**The figure.** The figure shows four role boxes, each with its RACI letter; all four categories are used in this task. Line style carries the relationship: a solid arrow from the senior manager to the manager is the assignment ('asks to write'), a dashed two-way arrow between the manager and Human Resources is consultation, and a dotted one-way arrow to the board of directors is informing. The assignment is labelled illustrative.

**Takeaway.** In the example, each RACI role used for the task is assigned to a named party.

Sources: SP800-12R1.

<a id="org-chart-intro"></a>
## 15. An organizational chart places these roles in reporting lines.

*Organizational structure*

An organizational chart shows who reports to whom. The next diagrams use a few common abbreviations. The chief executive officer, or CEO, is the highest-level executive; NIST describes the CEO as 'the highest-level senior official or executive in an organization with the overall responsibility to provide information security protections commensurate with the risk' [SP800-12R1 §3.2]. The chief financial officer, or CFO, leads finance. HR is human resources, Ops is operations, and IT is information technology. The next diagram is an illustrative chart: four business units under the CEO, a shared IT platform beneath them, and Information Security as a separate unit reporting to the CEO and coordinating with IT.

**Takeaway.** CEO, CFO, HR, Ops and IT name the units on the example chart.

Sources: SP800-12R1.

<a id="org-chart"></a>
## 16. Here, Information Security reports to the CEO and works with IT.

*Organizational structure*

In this illustrative structure the CEO leads four business units: Sales, Finance, HR and Ops. Each unit has its own IT role, and a shared information technology platform spans beneath all four units and serves them. Information Security is a separate unit, not part of IT: it reports directly to the CEO, shown by the solid line, and coordinates with IT, shown by the dashed line. Reporting to the CEO gives security a voice independent of the IT department whose systems it oversees. This chart is an example; organizations place these functions in different ways. The next slide defines the owner roles that will be added to this chart.

**The figure.** The figure is an illustrative organizational chart. The CEO sits at the top above four business units, Sales, Finance, HR and Ops, and each unit contains its own small IT role. A single wide Information Technology box spans beneath all four units, showing one shared IT platform serving them. Information Security is a separate side box, not inside IT: a solid line to the CEO means it reports to the CEO, and a dashed line to Information Technology means it coordinates with IT.

**Takeaway.** In the example, Information Security reports to the CEO independently of the shared IT that serves the business units.

Sources: course teaching model; no external source is cited for this slide.

<a id="roles-owners"></a>
## 17. Senior management and owners hold accountability for information.

*Roles*

Senior management holds overall accountability for the security programme. NIST describes a risk executive function, an individual or group such as 'board members, CEO, CIO', responsible for viewing risk 'from an organization-wide perspective' [SP800-12R1 §3.1]. An information owner is accountable for a set of information; NIST's information owner/steward is 'an organizational official with statutory, management, or operational authority for specified information who is responsible for establishing the policies and procedures governing its generation, collection, processing, dissemination, and disposal' [SP800-12R1 §3.4]. A system owner is accountable for a system; NIST's system owner is 'responsible for the procurement, development, integration, modification, operation, maintenance, and disposal of a system' [SP800-12R1 §3.10]. A data processor handles data on the owner's behalf and follows the owner's instructions; this is the course's general working definition, not a legal definition. The next diagram adds owner tags to the example chart.

**Takeaway.** Owners are accountable for information and systems; processors act on their behalf.

Sources: SP800-12R1.

<a id="org-chart-info-owners"></a>
## 18. Business leaders own the information their units create.

*Information owner*

On the same illustrative chart, the CFO is the information owner for Finance information and the head of Sales is the information owner for Sales information. Ownership follows the business unit that creates and relies on the information, not the shared IT platform that stores it, which matches NIST's description of the information owner as the official with authority for specified information [SP800-12R1 §3.4]. The information owner therefore decides who may read a finance report. The next diagram adds a system owner for the shared IT systems that hold this information.

**The figure.** The figure reuses the same chart. Text tags mark the CFO as information owner for Finance information and the head of Sales as information owner for Sales information. The tags sit on the business units, not on the shared IT box beneath them, which is the point of the slide.

**Takeaway.** Information owners sit in the business units, not in shared IT.

Sources: SP800-12R1.

<a id="org-chart-system-owner"></a>
## 19. One system owner is accountable for shared IT systems serving two owners.

*System owner*

Adding the system owner completes the example. The system owner is accountable for operating the shared IT systems, the platform beneath all four business units that also holds Sales and Finance information. Three relationships are distinct. The system owner is accountable for the shared system. The information owners, the CFO for Finance information and the head of Sales for Sales information, decide the access rules for their own information. The shared system implements those rules, and the system owner is accountable for ensuring that it does, consistent with NIST's description of the system owner as responsible for 'ensuring compliance with information security requirements' [SP800-12R1 §3.10]. Neither business unit becomes the system owner, and the system owner does not decide alone who may see sales or finance data. The placement is this example's choice.

**The figure.** The figure reuses the chart with both information-owner tags. A separate System owner node is attached directly to the shared Information Technology box by a solid line labelled 'accountable for'. Dashed links labelled 'decides data access rules' run from each information-owner tag to the shared IT box, and the shared IT box carries the label 'implements the rules'. The system owner is not attached to either business unit, so the figure separates accountability for the shared system from ownership of the information it holds.

**Takeaway.** A system owner is accountable for operating a shared system, while information owners decide access to their information.

Sources: SP800-12R1.

<a id="roles-others"></a>
## 20. Developers, users, custodians and auditors complete the programme.

*Roles*

Four more roles complete the programme. Developers build and change systems and are responsible for building security into them. Users follow policy in their daily work and report problems. Custodians operate controls on the owners' behalf, for example running backups and maintaining access lists; this is the course's working definition. Auditors check whether controls work as described; NIST describes auditors as examining whether a system meets 'stated security requirements and organization policies' and notes that an independent auditor 'has no professional stake in the system' [SP800-12R1, Supporting Roles; §7 assessment discussion]. Independence is what makes audit findings credible to leadership.

**Takeaway.** Every participant in the programme has a defined role.

Sources: SP800-12R1.

<a id="keypoint-roles"></a>
## 21. If it is nobody's job, nobody does it.

*Key point*

The key point of part two: if it is nobody's job, nobody does it. NIST lists this as a principle: 'Information security roles and responsibilities are made explicit', warning that otherwise 'management may find it difficult to hold personnel accountable for future outcomes' [SP800-12R1 §2.4]. RACI and the owner roles make that assignment concrete. Frameworks give the programme a structure to assign.

**Takeaway.** Unassigned security work does not get done.

Sources: SP800-12R1.

<a id="sec-frameworks"></a>
## 22. Security control frameworks

*Part 3*

Part three explains what frameworks offer, how they drive gap analysis and roadmaps, and introduces ISO/IEC, PCI, NIST, COBIT, OWASP and three AI governance instruments.

<a id="framework-value"></a>
## 23. Suitable frameworks can be authoritative, auditable and holistic.

*Framework value*

A security control framework is a structured set of controls or practices for running a security programme. A suitable framework offers three potential benefits. It is authoritative because recognized bodies write it, so leadership and outside parties accept it. It is auditable because practice can be checked against a written reference. A broad framework is holistic because it covers the whole programme, which makes gaps harder to miss. These benefits depend on scope: narrow guidance, such as a list of web application risks, covers only its own topic and is not a whole-programme framework. Those benefits explain why organizations use frameworks.

**Takeaway.** Suitable frameworks give a recognized, checkable reference whose coverage depends on scope.

Sources: course teaching model; no external source is cited for this slide.

<a id="framework-purpose"></a>
## 24. Frameworks test whether the right things are done the right way.

*Framework purpose*

Management uses a framework to check whether the organization is doing the right things the right way. Gap analysis compares current practice against the framework and lists differences. A security roadmap orders the work needed to close those gaps over time. Frameworks also have marketing value: an organization can tell customers it follows or is certified against a recognized framework. The next slide shows the gap analysis flow.

**Takeaway.** Frameworks support gap analysis, roadmaps and external assurance.

Sources: course teaching model; no external source is cited for this slide.

<a id="gap-roadmap"></a>
## 25. Gap analysis turns a framework into a prioritized roadmap.

*Gap analysis*

The flow has two inputs: what the organization does today and what the framework expects. Comparing them yields a list of gaps. Prioritizing those gaps by risk and cost yields a roadmap, here shown as three illustrative phases. Risk-based prioritization is covered in the next lecture; here the point is that a framework turns a vague goal into a list of specific work [illustrative phases].

**The figure.** The figure is a left-to-right flow. Two inputs, current practice and the framework target, feed a 'compare' step that produces a list of gaps. A 'prioritize by risk' step turns the gaps into a roadmap, shown as three illustrative phases.

**Takeaway.** Comparing practice with a framework yields gaps, and prioritized gaps form a roadmap.

Sources: course teaching model; no external source is cited for this slide.

<a id="bounded-assurance"></a>
## 26. A framework claim gives bounded assurance, not proof of security.

*Assurance limits*

The marketing value of frameworks has limits. Certification is available only for some standards, such as management-system standards; many frameworks and lists have no certification at all. Where a certificate exists it covers the scope stated on it, for example one data centre or one service, not necessarily the whole organization. A claim to be 'aligned with' a framework may never have been audited. Even an audited programme can suffer a breach: an audit shows that controls were designed and checked, not that every risk is gone. When reading a framework claim, its scope and who audited it matter more than the name. This is a lecture interpretation of how assurance claims work.

**Takeaway.** Framework claims are scoped and do not prove absence of risk.

Sources: course teaching model; no external source is cited for this slide.

<a id="iso-intro"></a>
## 27. ISO/IEC 27000-family standards define how organizations manage security.

*Framework terms*

ISO is the International Organization for Standardization and IEC is the International Electrotechnical Commission; they publish joint standards under the ISO/IEC label. An information security management system, or ISMS, is the set of policies, roles and processes an organization uses to manage security on an ongoing basis. ISO/IEC 27001:2022 'specifies the requirements for establishing, implementing, maintaining and continually improving an information security management system' [ISO-27001], and ISO/IEC 27002:2022 provides controls 'designed to be used by organizations … within the context of an information security management system (ISMS) based on ISO/IEC 27001' [ISO-27002]. The 27000 family therefore centres on the ISMS idea. By analogy, ISO/IEC 42001:2023 later in this part specifies requirements for an AI management system [ISO-AIMS]. The next slide lists five framework families, beginning with the ISO/IEC 27000 family.

**Takeaway.** The ISO/IEC 27000 family centres on the information security management system (ISMS).

Sources: ISO-27001; ISO-27002; ISO-AIMS.

<a id="framework-examples"></a>
## 28. Five framework families appear across security programmes.

*Framework examples*

Five families recur. The ISO/IEC 27000 family is a series of international standards for information security management. PCI DSS is the Payment Card Industry Data Security Standard. NIST is the US National Institute of Standards and Technology, which publishes frameworks and control catalogues. COBIT is a framework, published by the professional association ISACA, for the governance and management of enterprise IT. OWASP is the Open Worldwide Application Security Project, which OWASP describes as 'a 501(c)(3) nonprofit foundation that works to improve the security of software' [OWASP-ABOUT; PCI-DSS; NIST-CSF; COBIT]. The next table lists five ISO/IEC 27000 standards.

**Takeaway.** ISO/IEC, PCI, NIST, COBIT and OWASP are the framework families covered.

Sources: OWASP-ABOUT; PCI-DSS; NIST-CSF; COBIT.

<a id="iso-27000"></a>
## 29. The ISO/IEC 27000 family splits security into separate standards.

*ISO/IEC 27000 family*

ISO/IEC 27001:2022 'specifies the requirements for establishing, implementing, maintaining and continually improving an information security management system within the context of the organization', including requirements for assessing and treating information security risks; an organization claiming conformity may not exclude the requirements in its Clauses 4 to 10 [ISO-27001]. ISO/IEC 27002:2022 'provides a reference set of generic information security controls including implementation guidance', designed for use within an ISMS based on ISO/IEC 27001 [ISO-27002]. ISO/IEC 27005:2022 gives guidance to help organizations meet the ISO/IEC 27001 requirements on information security risks and to perform risk assessment and treatment [ISO-27005]. ISO/IEC 27037:2012 'provides guidelines for specific activities in the handling of digital evidence, which are identification, collection, acquisition and preservation' [ISO-27037]. ISO/IEC 27050 is a multi-part family on electronic discovery; Part 1, 27050-1:2019, 'provides an overview of electronic discovery', the process of discovering pertinent electronically stored information in an investigation, litigation or similar proceeding [ISO-27050]. These descriptions come from the official catalogue summaries; the clause-level content of each standard is beyond this lecture. PCI standards protect one kind of data.

**The figure.** The figure is a five-row table: each row gives a standard with its edition and a short statement of its purpose, so the family can be read as a set of separate documents with distinct roles.

**Takeaway.** Each 27000-family standard has a distinct purpose, with 27001 stating the management-system requirements.

Sources: ISO-27001; ISO-27002; ISO-27005; ISO-27037; ISO-27050.

<a id="pci"></a>
## 30. PCI DSS sets the baseline for protecting payment account data.

*Payment Card Industry*

The PCI Security Standards Council, or PCI SSC, states that PCI DSS 'provides a baseline of technical and operational requirements designed to protect payment account data', and its intended audience is entities that store, process or transmit cardholder data [PCI-DSS]. The Payment Application Data Security Standard, PA-DSS, once covered payment applications; the council now lists it as 'Payment Application Data Security Standard (PA-DSS) – Retired' [PCI-PADSS]. For payment software the council publishes two standards. The Secure Software Standard 'is designed for software vendors and developers to facilitate the security of software products and their underlying sensitive assets within the payments ecosystem' [PCI-SECSW]. The Secure Software Lifecycle (Secure SLC) Standard 'offers security requirements for software vendors and developers to ensure security is integrated throughout the entire software lifecycle' [PCI-SLC]. Both are assessed under the council's Software Security Framework (SSF): SSF Assessor companies are 'qualified by the PCI Security Standards Council to validate a vendor's payment software and/or to evaluate a vendor's software lifecycle', and the council 'maintains an in-depth program' for qualifying them [PCI-SSFA]. No retirement or transition date is stated here. PCI standards are issued by the council; they are industry standards, not laws. NIST and COBIT approach governance more broadly.

**Takeaway.** PCI DSS protects payment account data; PA-DSS is retired, and payment software is covered by the Secure Software and Secure Software Lifecycle standards.

Sources: PCI-DSS; PCI-PADSS; PCI-SECSW; PCI-SLC; PCI-SSFA.

<a id="nist-cobit"></a>
## 31. NIST and COBIT approach governance from different directions.

*NIST and COBIT*

NIST publishes several frameworks. The Cybersecurity Framework 2.0, published 26 February 2024, 'provides guidance to industry, government agencies, and other organizations to manage cybersecurity risks'. NIST SP 800-53 Revision 5 'provides a catalog of security and privacy controls for information systems and organizations'. COBIT, published by the professional association ISACA, organizes the governance and management of enterprise IT into objectives; ISACA's resource page describes domains and objectives that form the COBIT governance system. COBIT sits closest to the governance theme of this lecture, while SP 800-53 sits closest to individual controls [NIST-CSF; NIST-80053; COBIT].

**Takeaway.** NIST supplies risk outcomes and control catalogues; COBIT supplies IT governance objectives.

Sources: NIST-CSF; NIST-80053; COBIT.

<a id="owasp"></a>
## 32. OWASP publishes standards for web and mobile applications.

*OWASP*

OWASP focuses on applications. For web applications, the Application Security Verification Standard, ASVS, 'provides a basis for testing web application technical security controls and also provides developers with a list of requirements for secure development'. For mobile, OWASP describes the Mobile Application Security Verification Standard, MASVS, as 'the industry standard for mobile app security', and the Mobile Top 10 lists mobile application security risks, with a 2024 release. Application security is taught in depth in decks 04 and 05 [OWASP-ASVS; OWASP-MASVS; OWASP-MOBILE].

**Takeaway.** OWASP covers web standards and mobile threats.

Sources: OWASP-ASVS; OWASP-MASVS; OWASP-MOBILE.

<a id="ai-instrument-types"></a>
## 33. AI governance uses three different kinds of instrument.

*AI governance*

Artificial intelligence, or AI, systems add three instruments that sit beside the frameworks just covered, and they differ in kind. A voluntary framework is guidance an organization may choose to follow. A management-system standard states requirements for how an organization runs a programme, as ISO/IEC 27001 does for security; an organization can claim conformity to it. A law is made binding by a legislature within the scope and jurisdiction it defines. The next table places one AI example of each type side by side [NIST-RMF; ISO-AIMS; EU-COMM].

**Takeaway.** Framework, management-system standard and law are different kinds of instrument.

Sources: NIST-RMF; ISO-AIMS; EU-COMM.

<a id="ai-instrument-compare"></a>
## 34. NIST AI RMF, ISO/IEC 42001 and the EU AI Act differ in type and reach.

*AI governance*

NIST AI 100-1, the AI Risk Management Framework 1.0, was published on 26 January 2023; NIST states that it 'is intended to be voluntary, rights-preserving, non-sector specific, and use-case agnostic' [NIST-RMF]. It sits beside the NIST CSF as voluntary guidance. ISO/IEC 42001:2023, edition 1.0, published 18 December 2023, 'specifies the requirements and provides guidance for establishing, implementing, maintaining and continually improving an AI (artificial intelligence) management system' [ISO-AIMS, IEC catalogue record]; it plays for AI the role ISO/IEC 27001 plays for security. The EU AI Act is law. The European Commission identifies it as 'Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence' and states that it 'sets out a risk-based rules for AI developers and deployers regarding specific uses of AI' [EU-COMM]. Its articles, obligations and application dates are outside this lecture; its requirements are set by the official legal text. The Act applies within the scope its text defines, not to every organization everywhere, and the three instruments do not impose the same obligations. AI policy returns in deck 06.

**The figure.** The figure is a comparison table with one row per instrument and columns for type, issuer and reach. Reading down the Type column shows the key contrast: voluntary framework, management-system standard, law.

**Takeaway.** The three AI instruments are a voluntary framework, an AI management-system standard and a law with defined scope.

Sources: NIST-RMF; ISO-AIMS; EU-COMM.

<a id="keypoint-frameworks"></a>
## 35. Frameworks help create and audit a security programme.

*Key point*

The key point of part three: security frameworks are excellent tools to help create and audit an information security programme. The AI instruments show that a framework, a management-system standard and a law answer different questions, so an organization identifies which type it is using. Frameworks become real through the organization's own documents.

**Takeaway.** Frameworks build and audit the programme.

Sources: course teaching model; no external source is cited for this slide.

<a id="sec-documentation"></a>
## 36. Security documentation

*Part 4*

Part four covers why documentation matters, the five document types, policy types, an AI acceptable-use policy and how documents relate from strategic to operational.

<a id="doc-value"></a>
## 37. Documentation lets people work together toward organizational goals.

*Documentation*

Documentation provides a framework for people to work together in achieving organizational goals. Written expectations mean people do not each have to invent their own rules. Lack of documentation can push an organization toward chaos: inconsistent decisions, disputes about who was supposed to do what, and controls that are harder to implement consistently and harder to audit.

**Takeaway.** Documentation coordinates people; without it, consistent decisions, implementation and auditing become harder.

Sources: course teaching model; no external source is cited for this slide.

<a id="doc-types"></a>
## 38. Five document types carry security direction from intent to detail.

*Document types*

Five document types recur in security programmes: policies, standards, guidelines, procedures and baselines. They differ in how general they are and whether they are mandatory. The next slides define each, then add an AI example and a summary diagram showing how they relate.

**Takeaway.** There are five security document types.

Sources: course teaching model; no external source is cited for this slide.

<a id="policy-standard"></a>
## 39. A policy states intent; a standard mandates how it is implemented.

*Policies and standards*

A policy is a high-level statement of management intentions. It contains a purpose, a scope, and the compliance expected of every employee it covers. NIST defines information security policy as 'an aggregate of directives, regulations, rules, and practices that prescribes how an organization manages, protects, and distributes information' [SP800-12R1 §5]. A standard specifies the required implementation or use of tools that put a policy into effect, for example a required encryption setting; NIST notes that organizational standards 'specify uniform use of specific technologies, parameters, or procedures' and 'are normally compulsory within an organization' [SP800-12R1 §5.1].

**Takeaway.** Policies state intent; standards are mandatory implementations.

Sources: SP800-12R1.

<a id="policy-types"></a>
## 40. One teaching taxonomy groups policies as advisory, informative or regulatory.

*Policy types*

This lecture uses a teaching taxonomy with three policy types. An advisory policy states behaviour the organization requires and the consequences of not following it. An informative policy educates readers about a subject without enforcing behaviour. A regulatory policy exists to meet a legal or industry requirement, such as payment-card or privacy obligations. The taxonomy is illustrative, not exhaustive. NIST, for example, groups policy by level instead: 'Program Policy, Issue-specific Policy, and System-specific Policy' [SP800-12R1 §5]. Both schemes describe the same documents from different angles.

**Takeaway.** Policy types differ by whether they require, inform or implement regulation.

Sources: SP800-12R1.

<a id="guideline-procedure"></a>
## 41. Guidelines recommend; procedures give step-by-step instructions.

*Guidelines and procedures*

A guideline is a recommended or suggested action or best practice; following it is advised but not mandatory. A procedure is a step-by-step description of how to implement a system or process, so that a task is done the same way each time. NIST: 'Procedures are yet more detailed steps to be followed to accomplish security-related tasks' [SP800-12R1 §5.1].

**Takeaway.** Guidelines are advisory; procedures are detailed steps.

Sources: SP800-12R1.

<a id="baseline"></a>
## 42. A baseline sets the minimum security a system must meet.

*Baselines*

A baseline is the minimum security required for a system or process; it gives consistent comparison points across systems. The example: 'The SSH port must be closed to IP addresses outside the company network.' SSH, Secure Shell, is a protocol for remote administration; restricting it to internal addresses is a minimum every server is checked against. NIST uses the same idea for control baselines, selecting 'an initial set of baseline security controls for the system' and then tailoring them [SP800-12R1 §6.2]. A system that falls below the baseline is out of compliance.

**Takeaway.** Baselines are minimum, comparable security settings.

Sources: SP800-12R1.

<a id="ai-aup-intro"></a>
## 43. AI tool use needs clear policy boundaries.

*AI acceptable-use policy*

An acceptable-use policy states which uses of an organizational resource are allowed. AI tools, such as chat assistants that generate text or code, are a new technology of the kind the alignment principle covered: security supports their use rather than resisting it. Data typed into such a tool may leave the organization's control, so the policy's central question is which data may be used. NIST notes that 'new technologies and the discovery of new threats often require the creation of an issue-specific policy' [SP800-12R1 §5.3.1]. An organization may set these boundaries in a dedicated policy or within an existing acceptable-use policy. The next card shows an illustrative AI acceptable-use policy with four fields.

**Takeaway.** AI tool use needs clear policy boundaries because data entered may leave organizational control.

Sources: SP800-12R1.

<a id="ai-aup"></a>
## 44. An AI acceptable-use policy sets purpose, scope, use and escalation.

*AI acceptable-use policy*

This is an illustrative AI acceptable-use policy for a fictional organization, applying the earlier policy definition. Its purpose states why it exists: to let staff use AI tools without exposing protected data. Its scope states whom it covers: all staff and contractors who use AI tools. Its permitted use and data field allows only approved tools, and only public data or internal data that has been specifically approved as non-sensitive; confidential, personal or other protected internal data is not permitted. Its escalation owner, here the information security manager, approves data for use, decides unclear cases and receives reports of misuse. Every value on the card is an illustrative choice; a real organization sets its own. In the teaching taxonomy it is an advisory policy because it states required behaviour. The next diagram carries this policy into a standard and a procedure.

**The figure.** The figure is a single policy card labelled 'Illustrative policy' with four fields: purpose, scope, permitted use and data, and escalation owner. Each field holds one illustrative value.

**Takeaway.** An AI acceptable-use policy contains purpose, scope, permitted use/data and an escalation owner.

Sources: course teaching model; no external source is cited for this slide.

<a id="ai-policy-vs-procedure"></a>
## 45. The policy states intent; standards and procedures carry it out.

*AI acceptable-use policy*

The same example shows the difference between policy intent and implementation. The policy states intent: only public data or approved non-sensitive internal data enters approved AI tools. A standard makes that concrete and mandatory: only tools on an approved list may be used. A procedure describes the steps for a task, for example how a team submits a new tool for approval and who reviews it. These describe an organization's documents. Changing the approved tool list changes the standard, not the policy. Deck 06 revisits AI policy constraints. The next diagram places every document type in one illustrative model.

**The figure.** The figure is a three-level stack, Policy above Standard above Procedure, joined by arrows labelled 'implemented by'. Each level holds the illustrative AI example at that level of detail.

**Takeaway.** Policy intent stays stable while standards and procedures implement it.

Sources: course teaching model; no external source is cited for this slide.

<a id="doc-hierarchy"></a>
## 46. Documents layer from strategic policy to operational procedures and baselines.

*Documentation summary*

This illustrative model relates every document type. At the top are organizational requirements: laws, regulations and contracts, and also the organization's own business goals; policy is not driven by legislation alone. NIST CSF 2.0 likewise bases policy on 'organizational context, cybersecurity strategy, and priorities', where context includes 'mission, stakeholder expectations, dependencies, and legal, regulatory, and contractual requirements' [NIST-CSF GV.PO-01, GV.OC]. Policies, the statement of management intentions, are strategic and come in advisory, informative and regulatory types in the teaching taxonomy. Standards (mandatory implementation) and guidelines (recommended actions) are tactical: they translate intent into specific requirements and advice. Procedures (step-by-step instructions) and baselines (consistent comparison points) are operational: they are applied to individual systems and tasks, as the SSH baseline was. The brackets on the right mark the levels by position, not colour. This is a teaching model; sources arrange these documents in different ways.

**The figure.** The figure is a layered model labelled 'Illustrative model'. Organizational requirements (laws, regulations, contracts and business goals) sit at the top, above Policies with their three types. Beneath them, Standards and Guidelines form the tactical row, and Procedures and Baselines sit side by side in the operational row. Brackets on the right name the Strategic, Tactical and Operational levels by position, not by colour.

**Takeaway.** Policies are strategic, standards and guidelines tactical, procedures and baselines operational.

Sources: NIST-CSF.

<a id="recap"></a>
## 47. Governance aligns security with the business through roles and documents.

*Closing*

This module covered governance, accountability, security frameworks and the alignment of the information security programme with business goals, mission, strategy and objectives. Three takeaways: governance aligns security with business strategy through oversight and accountability; roles and RACI make every security task someone's job; and frameworks, management-system standards, laws and internal policies serve different governance roles. Next: risk and threat modeling turns these organizational priorities into risk questions. AI policy is revisited in deck 06.

The three takeaways on the slide:

1. Governance aligns security with business strategy through oversight.
2. Roles and RACI make every security task someone's job.
3. Frameworks, standards, laws and policies serve different purposes.

Next: risk and threat modeling

Revisited later: AI policy in 06

**Takeaway.** Governance, roles, frameworks and documents together align security with the business.

Sources: course teaching model; no external source is cited for this slide.

<a id="end"></a>
## 48. Thank you

Thank you. The lecture ends here.

## References

Each entry gives the edition and the URL consulted on 2026-12-21. Where only a catalogue record or public summary was available, the entry says so; such records support a document's title, edition and stated purpose, not the content of its clauses.

- **SP800-12R1**: NIST SP 800-12 Rev. 1, An Introduction to Information Security, June 2017, doi:10.6028/NIST.SP.800-12r1 (official PDF). Https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-12r1.pdf (quoted passages from the source).
- **NIST-CSF**: NIST CSWP 29, The NIST Cybersecurity Framework (CSF) 2.0, 26 February 2024 (official PDF). Https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf (quoted passages from the source).
- **NIST-80053**: NIST SP 800-53 Rev. 5 (update 1), Security and Privacy Controls. Https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final (quoted passages from the source).
- **COBIT**: ISACA COBIT resource page (lists COBIT 7 framework components). Https://www.isaca.org/resources/cobit (quoted passages from the source).
- **ISO-27001**: ISO/IEC 27001:2022, Information security, cybersecurity and privacy protection - Information security management systems - Requirements, Edition 3, published 2022-10-25 (IEC webstore catalogue record). Https://webstore.iec.ch/en/publication/79694 (official catalogue record and scope abstract; clauses not examined).
- **ISO-27002**: ISO/IEC 27002:2022, Information security, cybersecurity and privacy protection - Information security controls, Edition 3, published 2022-02-15 (IEC webstore catalogue record). Https://webstore.iec.ch/en/publication/74287 (official catalogue record and scope abstract; clauses not examined).
- **ISO-27005**: ISO/IEC 27005:2022, Information security, cybersecurity and privacy protection - Guidance on managing information security risks, Edition 4, published 2022-10-25 (IEC webstore catalogue record). Https://webstore.iec.ch/en/publication/79713 (official catalogue record and scope abstract; clauses not examined).
- **ISO-27037**: ISO/IEC 27037:2012, Information technology - Security techniques - Guidelines for identification, collection, acquisition and preservation of digital evidence, Edition 1, published 2012-10-15 (IEC webstore catalogue record). Https://webstore.iec.ch/en/publication/11317 (official catalogue record and scope abstract; clauses not examined).
- **ISO-27050**: ISO/IEC 27050-1:2019, Information technology - Electronic discovery - Part 1: Overview and concepts, Edition 2, published 2019-11-14 (IEC webstore catalogue record). Https://webstore.iec.ch/en/publication/66113 (official catalogue record and scope abstract; clauses not examined).
- **PCI-DSS**: PCI Security Standards Council, PCI DSS standard page. Https://www.pcisecuritystandards.org/standards/pci-dss/ (quoted passages from the source).
- **PCI-PADSS**: PCI SSC payment applications listing page labelling PA-DSS as retired. Https://www.pcisecuritystandards.org/assessors_and_solutions/payment_applications/ (quoted passages from the source).
- **OWASP-ASVS**: OWASP Application Security Verification Standard project. Https://owasp.org/www-project-application-security-verification-standard/ (quoted passages from the source).
- **OWASP-MASVS**: OWASP Mobile Application Security Verification Standard. Https://mas.owasp.org/MASVS/ (quoted passages from the source).
- **OWASP-MOBILE**: OWASP Mobile Top 10 (2024 final release). Https://owasp.org/www-project-mobile-top-10/ (quoted passages from the source).
- **NIST-RMF**: NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), published 2023-01-26, doi:10.6028/NIST.AI.100-1. Https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10 (quoted passages from the source).
- **ISO-AIMS**: ISO/IEC 42001:2023, Information technology — Artificial intelligence — Management system, Edition 1.0, published 2023-12-18 (IEC webstore catalogue record). Https://webstore.iec.ch/en/publication/90574 (official catalogue record and scope abstract; clauses not examined).
- **EU-ACT**: Regulation (EU) 2024/1689 (EU AI Act), EUR-Lex official text (HTTP 202 empty response). Https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng (legal text not retrieved; nothing from it is taught).
- **EU-COMM**: European Commission, AI Act policy page (digital-strategy.ec.europa.eu). Https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai (quoted passages from the source).
- **OWASP-ABOUT**: OWASP Foundation, About the OWASP Foundation. Https://owasp.org/about/ (quoted passages from the source).
- **PCI-SECSW**: PCI SSC, Secure Software Standard page. https://www.pcisecuritystandards.org/standards/secure-software/ (quoted passages from the source; retrieved 2026-12-21, HTTP 200).
- **PCI-SLC**: PCI SSC, Secure Software Lifecycle (Secure SLC) page. https://www.pcisecuritystandards.org/standards/secure-software-lifecycle-secure-slc/ (quoted passages from the source; retrieved 2026-12-21, HTTP 200).
- **PCI-SSFA**: PCI SSC, Software Security Framework Assessors page. https://www.pcisecuritystandards.org/assessors_and_solutions/software_security_framework_assessors/ (quoted passages from the source; retrieved 2026-12-21, HTTP 200).

Limits of the evidence:

- The EU AI Act is taught only as law, identified as Regulation (EU) 2024/1689 with a risk-based approach, as the European Commission describes it. Its articles, obligations and application dates are not covered, because the official legal text was not consulted.
- No PA-DSS retirement or transition date is stated because no official source for a date was consulted.
- RACI, the committee set, the working definitions of custodian, developer, user and data processor, the advisory/informative/regulatory policy taxonomy, the charts, the AI policy example and the assurance-limits discussion are course teaching models or lecture interpretation, labelled as such where they appear.
