# Deck 02 — Security Governance Principles: content plan

Canonical source: `02-security-governance.plan.json`. Status: content plan revision 7 (candidate-2 repair batch 3); not judge-accepted. 48 slides.

## 1. `cover` (cover) — CSCI 61

**Security Governance Principles**

- Security and Risk Management
- CSCI 61
- Ateneo de Manila University
- Miguel Zenon Nicanor Lerias Saavedra

Visual: Theme cover; one unique title; module name as subtitle. Layout: `cover`. Figure: False.

Notes: This lecture covers security governance: how an organization directs and oversees its security programme, who is accountable for which decisions, which frameworks guide the programme, and which documents put it into effect. It is the second part of the security and risk management module. Transition: the module map shows where governance sits between the earlier concepts and the later risk material.

Takeaway: This lecture is about security governance within security and risk management.
Sources: — (course teaching model); requirements: D02-04, CA-01; baseline: p01; units: D02-rebuilt-cover-titles-figures-closing, p01

## 2. `framing-module-map` (content) — Course framing

**Governance assigns responsibility for security concepts.**

- 1. Security concepts: what must be protected
- 2. Security governance: this lecture
- 3. Risk management: which risks matter most

Visual: Numbered three-item list; item 2 marked 'this lecture' in bold text, not colour alone. Layout: `title-numbered-list`. Figure: False.

Notes: The module has three topic areas. Security concepts gave the shared vocabulary of confidentiality, integrity and availability. Security governance, this lecture, decides who directs the security programme, who is accountable, and which frameworks and documents guide it. Risk management, next, decides which threats matter most. This is the course's sequence: governance sits between the two because it turns concepts into assigned responsibilities. Transition: governance starts from the business it serves.

Takeaway: Governance connects security concepts to risk decisions.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p02; units: D02-rebuilt-cover-titles-figures-closing, p02

## 3. `sec-strategy` (section) — Part 1

**Security serves business strategy**


Visual: Section divider. Layout: `section`. Figure: False.

Notes: Part one covers why security follows the business, what governance means, which committees exercise it, and how business change shifts security priorities. Transition: the purpose of security comes first.

Takeaway: Part 1 begins.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: —; units: D02-rebuilt-cover-titles-figures-closing

## 4. `strategy-purpose` (content) — Business strategy

**Security exists to support business operations.**

- Security enables the organization to operate
- It does not steer the business toward security's own goals
- So a security professional first learns the business strategy

Visual: Three short statements; the third marked as the consequence with a leading 'So'. Layout: `title-bullets`. Figure: False.

Notes: The role of information security is to support business operations; it is not to move the business toward goals the security team sets for itself. A control that unnecessarily prevents legitimate operations has failed its purpose, even if it is technically strong; a deliberate, risk-managed suspension of an operation can still be justified. NIST states this as a principle: 'Information security supports the mission of the organization' [SP800-12R1 §2.1]. For that reason a security professional first needs to understand the business strategy: what the organization offers, whom it serves and what it must keep running. Transition: governance is how leadership keeps security aligned with that strategy.

Takeaway: Security is justified by the business operations it supports.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p03; units: p03

## 5. `governance-principles` (content) — Governance

**Governance means oversight, accountability and a strategic perspective.**

- Oversight: leadership watches how security is run
- Accountability: a named person answers for outcomes
- Strategic perspective: decisions follow long-term direction
- Committees carry out this oversight; four are shown next

Visual: Three labelled rows, term in bold then definition. Layout: `title-term-rows`. Figure: False.

Notes: Governance is the set of principles by which leadership directs and controls the security programme. Oversight means leadership monitors whether security work is done and done well. Accountability means each outcome has a named person who answers for it. Strategic perspective means decisions follow the organization's long-term direction rather than one incident or one tool. NIST's CSF 2.0 describes its GOVERN function in similar terms: 'The organization's cybersecurity risk management strategy, expectations, and policy are established, communicated, and monitored', and it lists Oversight (GV.OV) as a category [NIST-CSF, GOVERN]. Management runs the controls; governance sets direction and checks results. Transition: organizations often exercise oversight through committees, and the next diagram shows four of them.

Takeaway: Governance is oversight, accountability and strategic direction.
Sources: NIST-CSF; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p04; units: p04

## 6. `governance-committees` (content) — Governance committees

**Governance committees divide oversight by subject.**

- Illustrative common pattern
- IT (information technology) strategy: aligns technology with business
- Information security: oversees security risk
- Change control board (CCB): approves system changes
- Audit committee: oversees independent review of controls

Visual: Native tree: 'Leadership' box with four child committee boxes (IT strategy, Information security, Change control board (CCB), Audit committee), each holding the committee name and its one-line oversight function; 'Illustrative common pattern' label top-right. Internal auditors are not drawn as a committee. Layout: `diagram-tree`. Figure: True.

Notes: Leadership rarely oversees everything directly; it delegates oversight to committees. An IT, or information technology, strategy committee aligns technology investment with business direction. An information security committee oversees the security programme and its risks. A change control board, abbreviated CCB, reviews and approves changes to systems before they are made, so changes do not introduce unplanned risk. An audit committee oversees independent review of controls. Independent review means checking by people who do not run the controls being checked. The committee does not do that checking itself: internal auditors, a separate audit function, test whether controls work as described and report their findings, and the committee receives those findings and follows up on them. NIST notes that auditors examine 'whether the system is meeting stated security requirements and organization policies' and 'whether security controls are appropriate' [SP800-12R1, Supporting Roles]. The auditors' own role returns with the other programme roles later. Committee names and membership differ between organizations; this set is a common pattern, not a required structure. Transition: these committees steer security in the direction the business is heading.

Takeaway: Committees give oversight a home for each subject; an audit committee oversees the independent review that auditors perform.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p05; units: p05

## 7. `alignment` (content) — Alignment

**Security aligns with the direction the business is heading.**

- Security controls are planned for where the business is going
- New technologies and business processes are supported
- Security shapes safe adoption rather than resisting change

Visual: Three bullets. Layout: `title-bullets`. Figure: False.

Notes: Alignment means the security programme looks ahead to where the business is heading, not only where it is today. A security function that resists every new technology or business process becomes something the business routes around. A security function that helps adopt new technology safely keeps influence over how it is used. This principle returns later in the lecture when AI tools appear as a new technology needing a policy. Transition: the biggest shifts in direction come from organizational change.

Takeaway: Security plans for the business's direction and supports new technology safely.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p06; units: p06

## 8. `org-change-types` (content) — Organizational change

**Four kinds of business change shift security priorities.**

- Acquisitions: another organization joins
- Divestitures: part of the organization leaves
- Reorganizations: structure and reporting lines change
- Labor disruptions: staffing is interrupted
- Next diagram: each change paired with its security work

Visual: Four term rows; introduces the next slide's change-to-effect diagram. Layout: `title-term-rows`. Figure: False.

Notes: Four kinds of organizational change come up repeatedly. In an acquisition the organization takes over another organization and inherits its systems, data and staff. In a divestiture part of the organization is sold or separated and must take only its own data and access. A reorganization changes departments and reporting lines, so owners and responsibilities move. A labor disruption, such as a strike or a large departure of staff, interrupts the people who run and watch systems. The next slide pairs each change with the security work it typically creates.

Takeaway: Acquisitions, divestitures, reorganizations and labor disruptions change security priorities.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p07; units: p07

## 9. `org-change-effects` (content) — Organizational change

**Each kind of change creates its own security work.**

- Acquisition → connect networks, review inherited accounts
- Divestiture → separate data, remove shared access
- Reorganization → reassign owners and approvals
- Labor disruption → cover critical duties, adjust access

Visual: Two-column native flow: change box → arrow → security work box; four rows, labels >=24px. Layout: `diagram-two-column-flow`. Figure: True.

Notes: These pairings are illustrative typical effects, not a complete checklist. An acquisition brings unfamiliar networks and accounts that must be reviewed before they are trusted. A divestiture requires data and access to be split so each party keeps only what belongs to it. A reorganization moves people, so ownership and approval responsibilities must be reassigned or they lapse. A labor disruption can leave critical duties uncovered and may require access to be adjusted for temporary staff. In each case governance decides priorities and assigns the work [illustrative pairings].

Takeaway: Business change creates specific security work that governance must assign.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p07; units: p07

## 10. `keypoint-business` (content) — Key point

**Security is a business function bound by business constraints.**

- Security must understand where the business is going
- Security must work within operational constraints

Visual: Two bullets, key-point styling. Layout: `title-bullets`. Figure: False.

Notes: The key point of part one is that security is a business function. It must understand the business direction and the operational constraints the business works under, such as budgets, deadlines and staff. Governance is the mechanism that keeps it aligned. Transition: alignment needs people with defined roles.

Takeaway: Security is a business function.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p08; units: p08

## 11. `sec-roles` (section) — Part 2

**Organizational roles and responsibilities**


Visual: Section divider. Layout: `section`. Figure: False.

Notes: Part two defines ownership and responsibility, the RACI model, the roles in a security programme, and where those roles sit in an organizational chart.

Takeaway: Part 2 begins.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p09; units: D02-rebuilt-cover-titles-figures-closing, p09

## 12. `ownership-responsibility` (content) — Roles

**An owner is accountable; a responsible person does the work.**

- Ownership carries accountability for an outcome
- Responsibility means performing the work
- An owner can delegate work but keeps accountability

Visual: Three bullets; ownership row bold. Layout: `title-bullets`. Figure: False.

Notes: Two ideas separate cleanly. Ownership carries accountability: the owner answers for an outcome, such as how a data set is protected. Responsibility means performing the work, such as configuring the backup. An owner can delegate responsibility for tasks to others, but the accountability stays with the owner. This distinction underlies the RACI model on the next slides. NIST CSF 2.0 expresses the same split at the top of the organization: 'Organizational leadership is responsible and accountable for cybersecurity risk' [NIST-CSF GV.RR-01].

Takeaway: Ownership is accountability; responsibility is doing the work.
Sources: NIST-CSF; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p10; units: p10

## 13. `raci-defined` (content) — RACI model

**RACI defines four role categories for each task.**

- Responsible: does the work
- Accountable: answers for the result (one per task)
- Consulted: gives input, when needed
- Informed: told of the outcome, when needed
- One party can be both Responsible and Accountable
- Next diagram: RACI applied to writing a policy

Visual: Four term rows with the letter R, A, C, I in a native square; introduces the worked example. Layout: `title-term-rows`. Figure: False.

Notes: RACI is a teaching and planning model whose name stands for Responsible, Accountable, Consulted and Informed. It defines four role categories, not four people who must be present on every task. The responsible party does the work. The accountable party answers for the result; this model calls for exactly one accountable party per task, although real organizations do not always achieve that. The same party can be both responsible and accountable, for example a manager who writes a procedure and also answers for it. Consulted parties give input before or during the work, in two-way communication, and are named only when their input is needed. Informed parties are told about progress or outcomes, in one-way communication, again only when needed. RACI is a widely used convention rather than a formal standard. Transition: the next diagram applies all four categories to writing a policy, a task where each one is needed.

Takeaway: RACI distinguishes doing, answering for, advising on and being told about a task; consulted and informed roles apply when needed.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p11; units: p11

## 14. `raci-example` (content) — RACI model

**Writing a security policy can use all four RACI roles.**

- Board of directors: Informed
- Senior manager: Accountable — asks for the policy
- Manager: Responsible — writes the policy
- Human Resources: Consulted

Visual: Native diagram: four labelled role boxes with letter badges; solid arrow senior manager→manager 'asks to write'; dashed two-way arrow manager↔HR 'consults'; dotted arrow to board 'informs'. Line style carries meaning. Layout: `diagram-raci`. Figure: True.

Notes: This illustrative assignment walks through one task, producing a policy, in which all four RACI categories happen to be needed. The senior manager asks a manager to write the policy and is accountable for it. The manager is responsible: they write the policy and consult Human Resources, because a policy that affects staff conduct must fit employment rules. Human Resources is consulted. The board of directors is informed of the result. The arrows use different line styles: solid for the assignment, dashed two-way for consultation, dotted one-way for informing. Another organization could assign the roles differently; and a simpler task might involve only a responsible and an accountable party, possibly the same person. The point is that each role used is explicit. NIST notes that human resources offices often handle security-related matters such as background investigations and exit procedures, which is why consulting HR on a staff-facing policy is plausible [SP800-12R1, Supporting Roles].

Takeaway: In the example, each RACI role used for the task is assigned to a named party.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p11; units: p11

## 15. `org-chart-intro` (content) — Organizational structure

**An organizational chart places these roles in reporting lines.**

- CEO: Chief Executive Officer
- CFO: Chief Financial Officer
- HR: Human Resources · Ops: Operations
- IT: Information Technology
- Next diagram: example chart with four business units, shared IT and Information Security reporting to the CEO

Visual: Text slide. Layout: `title-term-rows`. Figure: False.

Notes: An organizational chart shows who reports to whom. The next diagrams use a few common abbreviations. The chief executive officer, or CEO, is the highest-level executive; NIST describes the CEO as 'the highest-level senior official or executive in an organization with the overall responsibility to provide information security protections commensurate with the risk' [SP800-12R1 §3.2]. The chief financial officer, or CFO, leads finance. HR is human resources, Ops is operations, and IT is information technology. Transition: the next diagram is an illustrative chart: four business units under the CEO, a shared IT platform beneath them, and Information Security as a separate unit reporting to the CEO and coordinating with IT.

Takeaway: CEO, CFO, HR, Ops and IT name the units on the example chart.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p12; units: p12, D02-rebuilt-cover-titles-figures-closing

## 16. `org-chart` (content) — Organizational structure

**Here, Information Security reports to the CEO and works with IT.**

- Illustrative structure; real placements vary
- CEO leads Sales, Finance, HR and Ops, each with its own IT role
- Shared IT serves all four business units
- Information Security reports to the CEO and coordinates with IT

Visual: Native org chart labelled 'Illustrative': CEO box at top; four business-unit boxes (Sales, Finance, HR, Ops) beneath, each containing a small 'IT' role box; one wide 'Information Technology' box spanning beneath all four units; a separate 'Information Security' side box with a solid line to CEO (reports to) and a dashed line to Information Technology (coordinates). Line style and labels, not colour, carry meaning. Layout: `diagram-org-chart`. Figure: True.

Notes: In this illustrative structure the CEO leads four business units: Sales, Finance, HR and Ops. Each unit has its own IT role, and a shared information technology platform spans beneath all four units and serves them. Information Security is a separate unit, not part of IT: it reports directly to the CEO, shown by the solid line, and coordinates with IT, shown by the dashed line. Reporting to the CEO gives security a voice independent of the IT department whose systems it oversees. This chart is an example; organizations place these functions in different ways. Transition: the next slide defines the owner roles that will be added to this chart.

Takeaway: In the example, Information Security reports to the CEO independently of the shared IT that serves the business units.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p12; units: p12

## 17. `roles-owners` (content) — Roles

**Senior management and owners hold accountability for information.**

- Senior management: overall accountability
- Information owner: accountable for a set of information
- System owner: accountable for a system that holds it
- Data processor: handles data on an owner's behalf
- Next diagram: owner tags added to the same example chart

Visual: Four term rows. Layout: `title-term-rows`. Figure: False.

Notes: Senior management holds overall accountability for the security programme. NIST describes a risk executive function, an individual or group such as 'board members, CEO, CIO', responsible for viewing risk 'from an organization-wide perspective' [SP800-12R1 §3.1]. An information owner is accountable for a set of information; NIST's information owner/steward is 'an organizational official with statutory, management, or operational authority for specified information who is responsible for establishing the policies and procedures governing its generation, collection, processing, dissemination, and disposal' [SP800-12R1 §3.4]. A system owner is accountable for a system; NIST's system owner is 'responsible for the procurement, development, integration, modification, operation, maintenance, and disposal of a system' [SP800-12R1 §3.10]. A data processor handles data on the owner's behalf and follows the owner's instructions; this is the course's general working definition, not a legal definition. Transition: the next diagram adds owner tags to the example chart.

Takeaway: Owners are accountable for information and systems; processors act on their behalf.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p13, p14; units: p13, p14

## 18. `org-chart-info-owners` (content) — Information owner

**Business leaders own the information their units create.**

- Illustrative example on the same chart
- CFO: information owner for Finance information
- Head of Sales: information owner for Sales information
- Next: a system owner for the shared IT systems

Visual: Same native org chart (four units, shared IT beneath, Information Security side box reporting to CEO); 'Info owner (CFO)' tag on Finance and 'Info owner' tag on Sales; text labels, not colour, mark owners. Layout: `diagram-org-chart`. Figure: True.

Notes: On the same illustrative chart, the CFO is the information owner for Finance information and the head of Sales is the information owner for Sales information. Ownership follows the business unit that creates and relies on the information, not the shared IT platform that stores it, which matches NIST's description of the information owner as the official with authority for specified information [SP800-12R1 §3.4]. The information owner therefore decides who may read a finance report. Transition: the next diagram adds a system owner for the shared IT systems that hold this information.

Takeaway: Information owners sit in the business units, not in shared IT.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p15; units: p15

## 19. `org-chart-system-owner` (content) — System owner

**One system owner is accountable for shared IT systems serving two owners.**

- Illustrative example on the same chart
- System owner: accountable for operating the shared IT systems
- Those systems support both Sales and Finance
- Information owners still decide access to their information

Visual: Same native chart (four units, shared Information Technology box beneath them, Information Security side box reporting to CEO) with info-owner tags on Finance (CFO) and Sales. A distinct 'System owner' node is attached directly to the shared Information Technology box by a solid line labelled 'accountable for'. Separate labelled links: from each information-owner tag to the shared IT box, dashed, labelled 'decides data access rules'; and a label on the shared IT box, 'implements the rules'. No bracket over Sales or Finance and no merged arrowheads; the system owner is not attached to either business unit. Exact connector routing is builder work. Layout: `diagram-org-chart`. Figure: True.

Notes: Adding the system owner completes the example. The system owner is accountable for operating the shared IT systems, the platform beneath all four business units that also holds Sales and Finance information. Three relationships are distinct. The system owner is accountable for the shared system. The information owners, the CFO for Finance information and the head of Sales for Sales information, decide the access rules for their own information. The shared system implements those rules, and the system owner is accountable for ensuring that it does, consistent with NIST's description of the system owner as responsible for 'ensuring compliance with information security requirements' [SP800-12R1 §3.10]. Neither business unit becomes the system owner, and the system owner does not decide alone who may see sales or finance data. The placement is this example's choice.

Takeaway: A system owner is accountable for operating a shared system, while information owners decide access to their information.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p16; units: p16

## 20. `roles-others` (content) — Roles

**Developers, users, custodians and auditors complete the programme.**

- Developers: build systems securely
- Users: follow policy in daily work
- Custodians: operate controls such as backups
- Auditors: check controls independently

Visual: Four term rows. Layout: `title-term-rows`. Figure: False.

Notes: Four more roles complete the programme. Developers build and change systems and are responsible for building security into them. Users follow policy in their daily work and report problems. Custodians operate controls on the owners' behalf, for example running backups and maintaining access lists; this is the course's working definition. Auditors check whether controls work as described; NIST describes auditors as examining whether a system meets 'stated security requirements and organization policies' and notes that an independent auditor 'has no professional stake in the system' [SP800-12R1, Supporting Roles; §7 assessment discussion]. Independence is what makes audit findings credible to leadership.

Takeaway: Every participant in the programme has a defined role.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p17; units: p17

## 21. `keypoint-roles` (content) — Key point

**If it is nobody's job, nobody does it.**

- A security programme assigns roles and responsibilities
- In the model, each task has named responsible and accountable parties

Visual: Key-point styling. Layout: `title-bullets`. Figure: False.

Notes: The key point of part two: if it is nobody's job, nobody does it. NIST lists this as a principle: 'Information security roles and responsibilities are made explicit', warning that otherwise 'management may find it difficult to hold personnel accountable for future outcomes' [SP800-12R1 §2.4]. RACI and the owner roles make that assignment concrete. Transition: frameworks give the programme a structure to assign.

Takeaway: Unassigned security work does not get done.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p18; units: p18

## 22. `sec-frameworks` (section) — Part 3

**Security control frameworks**


Visual: Section divider. Layout: `section`. Figure: False.

Notes: Part three explains what frameworks offer, how they drive gap analysis and roadmaps, and introduces ISO/IEC, PCI, NIST, COBIT, OWASP and three AI governance instruments.

Takeaway: Part 3 begins.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p19; units: D02-rebuilt-cover-titles-figures-closing, p19

## 23. `framework-value` (content) — Framework value

**Suitable frameworks can be authoritative, auditable and holistic.**

- Authoritative: written by recognized bodies
- Auditable: practice can be checked against them
- Holistic: broad frameworks cover a whole programme
- Narrow guidance covers only its own topic

Visual: Three term rows. Layout: `title-term-rows`. Figure: False.

Notes: A security control framework is a structured set of controls or practices for running a security programme. A suitable framework offers three potential benefits. It is authoritative because recognized bodies write it, so leadership and outside parties accept it. It is auditable because practice can be checked against a written reference. A broad framework is holistic because it covers the whole programme, which makes gaps harder to miss. These benefits depend on scope: narrow guidance, such as a list of web application risks, covers only its own topic and is not a whole-programme framework. Transition: those benefits explain why organizations use frameworks.

Takeaway: Suitable frameworks give a recognized, checkable reference whose coverage depends on scope.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p20; units: p20

## 24. `framework-purpose` (content) — Framework purpose

**Frameworks test whether the right things are done the right way.**

- Gap analysis: compare current practice with the framework
- Security roadmap: plan work to close the gaps
- Marketing: show customers a recognized basis
- Next diagram: the gap analysis flow

Visual: Three term rows; introduces gap-analysis flow. Layout: `title-term-rows`. Figure: False.

Notes: Management uses a framework to check whether the organization is doing the right things the right way. Gap analysis compares current practice against the framework and lists differences. A security roadmap orders the work needed to close those gaps over time. Frameworks also have marketing value: an organization can tell customers it follows or is certified against a recognized framework. The next slide shows the gap analysis flow.

Takeaway: Frameworks support gap analysis, roadmaps and external assurance.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p21; units: p21

## 25. `gap-roadmap` (content) — Gap analysis

**Gap analysis turns a framework into a prioritized roadmap.**

- Current practice
- Framework target
- Gaps
- Prioritized roadmap

Visual: Native left-to-right flow: two input boxes (current practice, framework target) → 'compare' → Gaps → 'prioritize by risk' → Roadmap with three illustrative phases. Layout: `diagram-flow`. Figure: True.

Notes: The flow has two inputs: what the organization does today and what the framework expects. Comparing them yields a list of gaps. Prioritizing those gaps by risk and cost yields a roadmap, here shown as three illustrative phases. Risk-based prioritization is covered in the next lecture; here the point is that a framework turns a vague goal into a list of specific work [illustrative phases].

Takeaway: Comparing practice with a framework yields gaps, and prioritized gaps form a roadmap.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p21; units: p21

## 26. `bounded-assurance` (content) — Assurance limits

**A framework claim gives bounded assurance, not proof of security.**

- Certification exists only for some standards
- A certificate covers its stated scope
- Alignment claims may not be audited
- Audited controls can still fail to stop a breach

Visual: Four bullets; no figure. Layout: `title-bullets`. Figure: False.

Notes: The marketing value of frameworks has limits. Certification is available only for some standards, such as management-system standards; many frameworks and lists have no certification at all. Where a certificate exists it covers the scope stated on it, for example one data centre or one service, not necessarily the whole organization. A claim to be 'aligned with' a framework may never have been audited. Even an audited programme can suffer a breach: an audit shows that controls were designed and checked, not that every risk is gone. When reading a framework claim, its scope and who audited it matter more than the name. This is a lecture interpretation of how assurance claims work.

Takeaway: Framework claims are scoped and do not prove absence of risk.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p21; units: p21

## 27. `iso-intro` (content) — Framework terms

**ISO/IEC 27000-family standards define how organizations manage security.**

- ISO: International Organization for Standardization
- IEC: International Electrotechnical Commission
- ISMS: information security management system
- Next: five framework families, starting with ISO/IEC

Visual: Text slide. Layout: `title-term-rows`. Figure: False.

Notes: ISO is the International Organization for Standardization and IEC is the International Electrotechnical Commission; they publish joint standards under the ISO/IEC label. An information security management system, or ISMS, is the set of policies, roles and processes an organization uses to manage security on an ongoing basis. ISO/IEC 27001:2022 'specifies the requirements for establishing, implementing, maintaining and continually improving an information security management system' [ISO-27001], and ISO/IEC 27002:2022 provides controls 'designed to be used by organizations … within the context of an information security management system (ISMS) based on ISO/IEC 27001' [ISO-27002]. The 27000 family therefore centres on the ISMS idea. By analogy, ISO/IEC 42001:2023 later in this part specifies requirements for an AI management system [ISO-AIMS]. Transition: the next slide lists five framework families, beginning with the ISO/IEC 27000 family.

Takeaway: The ISO/IEC 27000 family centres on the information security management system (ISMS).
Sources: ISO-27001, ISO-27002, ISO-AIMS; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p23; units: p23, D02-rebuilt-cover-titles-figures-closing

## 28. `framework-examples` (content) — Framework examples

**Five framework families appear across security programmes.**

- ISO/IEC 27000 family: international security standards
- PCI DSS: Payment Card Industry Data Security Standard
- NIST: National Institute of Standards and Technology (US)
- COBIT: a framework for governing enterprise IT
- OWASP: Open Worldwide Application Security Project
- Next table: five ISO/IEC 27000 standards

Visual: Five labelled native tiles; each detailed on the following slides. Layout: `title-tiles`. Figure: False.

Notes: Five families recur. The ISO/IEC 27000 family is a series of international standards for information security management. PCI DSS is the Payment Card Industry Data Security Standard. NIST is the US National Institute of Standards and Technology, which publishes frameworks and control catalogues. COBIT is a framework, published by the professional association ISACA, for the governance and management of enterprise IT. OWASP is the Open Worldwide Application Security Project, which OWASP describes as 'a 501(c)(3) nonprofit foundation that works to improve the security of software' [OWASP-ABOUT; PCI-DSS; NIST-CSF; COBIT]. Transition: the next table lists five ISO/IEC 27000 standards.

Takeaway: ISO/IEC, PCI, NIST, COBIT and OWASP are the framework families covered.
Sources: OWASP-ABOUT, PCI-DSS, NIST-CSF, COBIT; requirements: DD-01, DD-02, DD-03, D02-04, CA-01; baseline: p22; units: p22

## 29. `iso-27000` (content) — ISO/IEC 27000 family

**The ISO/IEC 27000 family splits security into separate standards.**

- 27001:2022: management system requirements
- 27002:2022: information-security control guidance
- 27005:2022: guidance on managing security risks
- 27037:2012: digital evidence handling guidelines
- 27050-1:2019: electronic discovery overview

Visual: Native five-row table (standard with edition | purpose), header white on #0077A3 (5.039:1). Layout: `table`. Figure: True.

Notes: ISO/IEC 27001:2022 'specifies the requirements for establishing, implementing, maintaining and continually improving an information security management system within the context of the organization', including requirements for assessing and treating information security risks; an organization claiming conformity may not exclude the requirements in its Clauses 4 to 10 [ISO-27001]. ISO/IEC 27002:2022 'provides a reference set of generic information security controls including implementation guidance', designed for use within an ISMS based on ISO/IEC 27001 [ISO-27002]. ISO/IEC 27005:2022 gives guidance to help organizations meet the ISO/IEC 27001 requirements on information security risks and to perform risk assessment and treatment [ISO-27005]. ISO/IEC 27037:2012 'provides guidelines for specific activities in the handling of digital evidence, which are identification, collection, acquisition and preservation' [ISO-27037]. ISO/IEC 27050 is a multi-part family on electronic discovery; Part 1, 27050-1:2019, 'provides an overview of electronic discovery', the process of discovering pertinent electronically stored information in an investigation, litigation or similar proceeding [ISO-27050]. These descriptions come from the official catalogue summaries; the clause-level content of each standard is beyond this lecture. Transition: PCI standards protect one kind of data.

Takeaway: Each 27000-family standard has a distinct purpose, with 27001 stating the management-system requirements.
Sources: ISO-27001, ISO-27002, ISO-27005, ISO-27037, ISO-27050; requirements: DD-01, DD-02, DD-03, D02-04, CA-01; baseline: p23; units: p23

## 30. `pci` (content) — Payment Card Industry

**PCI DSS sets the baseline for protecting payment account data.**

- PCI DSS: for entities that store, process or transmit card data
- PA-DSS (Payment Application Data Security Standard): retired
- Secure Software and Secure Software Lifecycle: payment software standards

Visual: Three term rows; PA-DSS row labelled 'retired' in text. Layout: `title-term-rows`. Figure: False.

Notes: The PCI Security Standards Council, or PCI SSC, states that PCI DSS 'provides a baseline of technical and operational requirements designed to protect payment account data', and its intended audience is entities that store, process or transmit cardholder data [PCI-DSS]. The Payment Application Data Security Standard, PA-DSS, once covered payment applications; the council now lists it as 'Payment Application Data Security Standard (PA-DSS) – Retired' [PCI-PADSS]. For payment software the council publishes two standards. The Secure Software Standard 'is designed for software vendors and developers to facilitate the security of software products and their underlying sensitive assets within the payments ecosystem' [PCI-SECSW]. The Secure Software Lifecycle (Secure SLC) Standard 'offers security requirements for software vendors and developers to ensure security is integrated throughout the entire software lifecycle' [PCI-SLC]. Both are assessed under the council's Software Security Framework (SSF): SSF Assessor companies are 'qualified by the PCI Security Standards Council to validate a vendor's payment software and/or to evaluate a vendor's software lifecycle', and the council 'maintains an in-depth program' for qualifying them [PCI-SSFA]. No retirement or transition date is stated here. PCI standards are issued by the council; they are industry standards, not laws. Transition: NIST and COBIT approach governance more broadly.

Takeaway: PCI DSS protects payment account data; PA-DSS is retired, and payment software is covered by the Secure Software and Secure Software Lifecycle standards.
Sources: PCI-DSS, PCI-PADSS, PCI-SECSW, PCI-SLC, PCI-SSFA; requirements: DD-01, DD-02, DD-03, D02-04, CA-01; baseline: p24; units: p24

## 31. `nist-cobit` (content) — NIST and COBIT

**NIST and COBIT approach governance from different directions.**

- NIST CSF 2.0 (Cybersecurity Framework): risk outcomes
- NIST SP 800-53 (Special Publication): control catalogue
- COBIT: governance and management objectives for IT

Visual: Three term rows. Layout: `title-term-rows`. Figure: False.

Notes: NIST publishes several frameworks. The Cybersecurity Framework 2.0, published 26 February 2024, 'provides guidance to industry, government agencies, and other organizations to manage cybersecurity risks'. NIST SP 800-53 Revision 5 'provides a catalog of security and privacy controls for information systems and organizations'. COBIT, published by the professional association ISACA, organizes the governance and management of enterprise IT into objectives; ISACA's resource page describes domains and objectives that form the COBIT governance system. COBIT sits closest to the governance theme of this lecture, while SP 800-53 sits closest to individual controls [NIST-CSF; NIST-80053; COBIT].

Takeaway: NIST supplies risk outcomes and control catalogues; COBIT supplies IT governance objectives.
Sources: NIST-CSF, NIST-80053, COBIT; requirements: DD-01, DD-02, DD-03, D02-04, CA-01; baseline: p22; units: p22

## 32. `owasp` (content) — OWASP

**OWASP publishes standards for web and mobile applications.**

- Web: ASVS, Application Security Verification Standard
- Mobile: MASVS, Mobile Application Security Verification Standard
- Mobile threats: OWASP Mobile Top 10

Visual: Two-column native layout: Web | Mobile. Layout: `two-column`. Figure: False.

Notes: OWASP focuses on applications. For web applications, the Application Security Verification Standard, ASVS, 'provides a basis for testing web application technical security controls and also provides developers with a list of requirements for secure development'. For mobile, OWASP describes the Mobile Application Security Verification Standard, MASVS, as 'the industry standard for mobile app security', and the Mobile Top 10 lists mobile application security risks, with a 2024 release. Application security is taught in depth in decks 04 and 05 [OWASP-ASVS; OWASP-MASVS; OWASP-MOBILE].

Takeaway: OWASP covers web standards and mobile threats.
Sources: OWASP-ASVS, OWASP-MASVS, OWASP-MOBILE; requirements: DD-01, DD-02, DD-03, D02-04, CA-01; baseline: p25; units: p25

## 33. `ai-instrument-types` (content) — AI governance

**AI governance uses three different kinds of instrument.**

- AI: artificial intelligence
- Voluntary framework: guidance an organization may adopt
- Management-system standard: requirements for running a programme
- Law: binding rules within a defined jurisdiction and scope
- Next table: one AI example of each type

Visual: Three term rows; introduces the comparison table on the next slide. Layout: `title-term-rows`. Figure: False.

Notes: Artificial intelligence, or AI, systems add three instruments that sit beside the frameworks just covered, and they differ in kind. A voluntary framework is guidance an organization may choose to follow. A management-system standard states requirements for how an organization runs a programme, as ISO/IEC 27001 does for security; an organization can claim conformity to it. A law is made binding by a legislature within the scope and jurisdiction it defines. Transition: the next table places one AI example of each type side by side [NIST-RMF; ISO-AIMS; EU-COMM].

Takeaway: Framework, management-system standard and law are different kinds of instrument.
Sources: NIST-RMF, ISO-AIMS, EU-COMM; requirements: DD-01, DD-02, DD-03, D02-04, D02-01, CA-01; baseline: —; units: D02-AI-frameworks, approved-addition-D02-01

## 34. `ai-instrument-compare` (content) — AI governance

**NIST AI RMF, ISO/IEC 42001 and the EU AI Act differ in type and reach.**

- NIST AI RMF 1.0 (AI Risk Management Framework) · voluntary
- ISO/IEC 42001:2023 · AI management-system standard
- EU (European Union) AI Act · law: Regulation (EU) 2024/1689

Visual: Native three-row table: Instrument | Type | Issuer | Reach. Reach cells: 'voluntary, any sector'; 'organizations choosing to adopt'; 'where EU law applies, risk-based'. Header white on #0077A3. Layout: `table`. Figure: True.

Notes: NIST AI 100-1, the AI Risk Management Framework 1.0, was published on 26 January 2023; NIST states that it 'is intended to be voluntary, rights-preserving, non-sector specific, and use-case agnostic' [NIST-RMF]. It sits beside the NIST CSF as voluntary guidance. ISO/IEC 42001:2023, edition 1.0, published 18 December 2023, 'specifies the requirements and provides guidance for establishing, implementing, maintaining and continually improving an AI (artificial intelligence) management system' [ISO-AIMS, IEC catalogue record]; it plays for AI the role ISO/IEC 27001 plays for security. The EU AI Act is law. The European Commission identifies it as 'Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence' and states that it 'sets out a risk-based rules for AI developers and deployers regarding specific uses of AI' [EU-COMM]. Its articles, obligations and application dates are outside this lecture; its requirements are set by the official legal text. The Act applies within the scope its text defines, not to every organization everywhere, and the three instruments do not impose the same obligations. AI policy returns in deck 06.

Takeaway: The three AI instruments are a voluntary framework, an AI management-system standard and a law with defined scope.
Sources: NIST-RMF, ISO-AIMS, EU-COMM; requirements: DD-01, DD-02, DD-03, D02-04, D02-01, CA-01; baseline: p22; units: D02-AI-frameworks, approved-addition-D02-01, p22

## 35. `keypoint-frameworks` (content) — Key point

**Frameworks help create and audit a security programme.**

- Frameworks help an organization build its programme
- The same frameworks support auditing it
- Each instrument type answers a different question

Visual: Key-point styling. Layout: `title-bullets`. Figure: False.

Notes: The key point of part three: security frameworks are excellent tools to help create and audit an information security programme. The AI instruments show that a framework, a management-system standard and a law answer different questions, so an organization identifies which type it is using. Transition: frameworks become real through the organization's own documents.

Takeaway: Frameworks build and audit the programme.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p26; units: p26

## 36. `sec-documentation` (section) — Part 4

**Security documentation**


Visual: Section divider. Layout: `section`. Figure: False.

Notes: Part four covers why documentation matters, the five document types, policy types, an AI acceptable-use policy and how documents relate from strategic to operational.

Takeaway: Part 4 begins.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p27; units: D02-rebuilt-cover-titles-figures-closing, p27

## 37. `doc-value` (content) — Documentation

**Documentation lets people work together toward organizational goals.**

- Documents tell everyone what is expected
- Missing documents can encourage inconsistent decisions
- Coordinated security becomes harder without them

Visual: Three bullets. Layout: `title-bullets`. Figure: False.

Notes: Documentation provides a framework for people to work together in achieving organizational goals. Written expectations mean people do not each have to invent their own rules. Lack of documentation can push an organization toward chaos: inconsistent decisions, disputes about who was supposed to do what, and controls that are harder to implement consistently and harder to audit.

Takeaway: Documentation coordinates people; without it, consistent decisions, implementation and auditing become harder.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p28; units: p28

## 38. `doc-types` (content) — Document types

**Five document types carry security direction from intent to detail.**

- Policy
- Standard
- Guideline
- Procedure
- Baseline

Visual: Five labelled native tiles in a row; introduces the following definition slides. Layout: `title-tiles`. Figure: False.

Notes: Five document types recur in security programmes: policies, standards, guidelines, procedures and baselines. They differ in how general they are and whether they are mandatory. The next slides define each, then add an AI example and a summary diagram showing how they relate.

Takeaway: There are five security document types.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04; baseline: p29; units: p29

## 39. `policy-standard` (content) — Policies and standards

**A policy states intent; a standard mandates how it is implemented.**

- Policy: management's high-level intent
- Contains purpose, scope and expected compliance
- Standard: required tools or implementation

Visual: Two-column: Policy | Standard. Layout: `two-column`. Figure: False.

Notes: A policy is a high-level statement of management intentions. It contains a purpose, a scope, and the compliance expected of every employee it covers. NIST defines information security policy as 'an aggregate of directives, regulations, rules, and practices that prescribes how an organization manages, protects, and distributes information' [SP800-12R1 §5]. A standard specifies the required implementation or use of tools that put a policy into effect, for example a required encryption setting; NIST notes that organizational standards 'specify uniform use of specific technologies, parameters, or procedures' and 'are normally compulsory within an organization' [SP800-12R1 §5.1].

Takeaway: Policies state intent; standards are mandatory implementations.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p30; units: p30

## 40. `policy-types` (content) — Policy types

**One teaching taxonomy groups policies as advisory, informative or regulatory.**

- Advisory: required behaviour and its consequences
- Informative: educates on a topic, no enforcement
- Regulatory: implements a legal or industry requirement
- Illustrative taxonomy; other sources group policies differently

Visual: Three term rows. Layout: `title-term-rows`. Figure: False.

Notes: This lecture uses a teaching taxonomy with three policy types. An advisory policy states behaviour the organization requires and the consequences of not following it. An informative policy educates readers about a subject without enforcing behaviour. A regulatory policy exists to meet a legal or industry requirement, such as payment-card or privacy obligations. The taxonomy is illustrative, not exhaustive. NIST, for example, groups policy by level instead: 'Program Policy, Issue-specific Policy, and System-specific Policy' [SP800-12R1 §5]. Both schemes describe the same documents from different angles.

Takeaway: Policy types differ by whether they require, inform or implement regulation.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p31; units: p31

## 41. `guideline-procedure` (content) — Guidelines and procedures

**Guidelines recommend; procedures give step-by-step instructions.**

- Guideline: recommended action or best practice
- Procedure: step-by-step description of how to implement

Visual: Two-column: Guideline | Procedure. Layout: `two-column`. Figure: False.

Notes: A guideline is a recommended or suggested action or best practice; following it is advised but not mandatory. A procedure is a step-by-step description of how to implement a system or process, so that a task is done the same way each time. NIST: 'Procedures are yet more detailed steps to be followed to accomplish security-related tasks' [SP800-12R1 §5.1].

Takeaway: Guidelines are advisory; procedures are detailed steps.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p32; units: p32

## 42. `baseline` (content) — Baselines

**A baseline sets the minimum security a system must meet.**

- Baseline: minimum security for a system or process
- SSH: Secure Shell, a remote administration protocol
- Example: SSH must be closed to addresses outside the company network

Visual: Definition plus example in a bordered native box labelled 'Example'. Layout: `title-definition-example`. Figure: False.

Notes: A baseline is the minimum security required for a system or process; it gives consistent comparison points across systems. The example: 'The SSH port must be closed to IP addresses outside the company network.' SSH, Secure Shell, is a protocol for remote administration; restricting it to internal addresses is a minimum every server is checked against. NIST uses the same idea for control baselines, selecting 'an initial set of baseline security controls for the system' and then tailoring them [SP800-12R1 §6.2]. A system that falls below the baseline is out of compliance.

Takeaway: Baselines are minimum, comparable security settings.
Sources: SP800-12R1; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p33; units: p33

## 43. `ai-aup-intro` (content) — AI acceptable-use policy

**AI tool use needs clear policy boundaries.**

- Acceptable-use policy: which uses of a resource are allowed
- AI tools can receive data typed into them
- Boundaries may sit in a dedicated policy or an existing one
- Next card: an illustrative AI acceptable-use policy

Visual: Text slide. Layout: `title-term-rows`. Figure: False.

Notes: An acceptable-use policy states which uses of an organizational resource are allowed. AI tools, such as chat assistants that generate text or code, are a new technology of the kind the alignment principle covered: security supports their use rather than resisting it. Data typed into such a tool may leave the organization's control, so the policy's central question is which data may be used. NIST notes that 'new technologies and the discovery of new threats often require the creation of an issue-specific policy' [SP800-12R1 §5.3.1]. An organization may set these boundaries in a dedicated policy or within an existing acceptable-use policy. Transition: the next card shows an illustrative AI acceptable-use policy with four fields.

Takeaway: AI tool use needs clear policy boundaries because data entered may leave organizational control.
Sources: SP800-12R1; requirements: DD-01, DD-03, D02-02, D02-04; baseline: —; units: D02-AI-policy, approved-addition-D02-02

## 44. `ai-aup` (content) — AI acceptable-use policy

**An AI acceptable-use policy sets purpose, scope, use and escalation.**

- Illustrative policy
- Purpose: use AI tools without exposing protected data
- Scope: all staff and contractors using AI tools
- Permitted: approved tools; public data or approved non-sensitive internal data
- Escalation owner: information security manager approves data, receives reports
- Next: this policy carried into a standard and a procedure

Visual: Native policy card with four labelled fields; header 'Illustrative policy'. Layout: `policy-card`. Figure: True.

Notes: This is an illustrative AI acceptable-use policy for a fictional organization, applying the earlier policy definition. Its purpose states why it exists: to let staff use AI tools without exposing protected data. Its scope states whom it covers: all staff and contractors who use AI tools. Its permitted use and data field allows only approved tools, and only public data or internal data that has been specifically approved as non-sensitive; confidential, personal or other protected internal data is not permitted. Its escalation owner, here the information security manager, approves data for use, decides unclear cases and receives reports of misuse. Every value on the card is an illustrative choice; a real organization sets its own. In the teaching taxonomy it is an advisory policy because it states required behaviour. Transition: the next diagram carries this policy into a standard and a procedure.

Takeaway: An AI acceptable-use policy contains purpose, scope, permitted use/data and an escalation owner.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04, D02-02; baseline: p29, p30, p31; units: D02-AI-policy, approved-addition-D02-02, p29, p30, p31

## 45. `ai-policy-vs-procedure` (content) — AI acceptable-use policy

**The policy states intent; standards and procedures carry it out.**

- Illustrative
- Policy: only public or approved non-sensitive data enters approved AI tools
- Standard: only tools on the approved AI list may be used
- Procedure: the steps for requesting approval of a new tool
- Next: all document types in one illustrative model

Visual: Native three-level stack: Policy → Standard → Procedure, solid arrows labelled 'implemented by'. Layout: `diagram-stack`. Figure: True.

Notes: The same example shows the difference between policy intent and implementation. The policy states intent: only public data or approved non-sensitive internal data enters approved AI tools. A standard makes that concrete and mandatory: only tools on an approved list may be used. A procedure describes the steps for a task, for example how a team submits a new tool for approval and who reviews it. These describe an organization's documents. Changing the approved tool list changes the standard, not the policy. Deck 06 revisits AI policy constraints. Transition: the next diagram places every document type in one illustrative model.

Takeaway: Policy intent stays stable while standards and procedures implement it.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04, D02-02; baseline: p30, p32; units: D02-AI-policy, approved-addition-D02-02, p30, p32

## 46. `doc-hierarchy` (content) — Documentation summary

**Documents layer from strategic policy to operational procedures and baselines.**

- Illustrative model
- Strategic: policies, under laws, requirements and business goals
- Tactical: standards and guidelines
- Operational: procedures and baselines

Visual: Native layered diagram labelled 'Illustrative model': top 'Laws, regulations, contracts and business goals' above Policies (with types); tactical row Standards and Guidelines; operational row Procedures and Baselines side by side. Right-side brackets label Strategic / Tactical / Operational by position. Layout: `diagram-layers`. Figure: True.

Notes: This illustrative model relates every document type. At the top are organizational requirements: laws, regulations and contracts, and also the organization's own business goals; policy is not driven by legislation alone. NIST CSF 2.0 likewise bases policy on 'organizational context, cybersecurity strategy, and priorities', where context includes 'mission, stakeholder expectations, dependencies, and legal, regulatory, and contractual requirements' [NIST-CSF GV.PO-01, GV.OC]. Policies, the statement of management intentions, are strategic and come in advisory, informative and regulatory types in the teaching taxonomy. Standards (mandatory implementation) and guidelines (recommended actions) are tactical: they translate intent into specific requirements and advice. Procedures (step-by-step instructions) and baselines (consistent comparison points) are operational: they are applied to individual systems and tasks, as the SSH baseline was. The brackets on the right mark the levels by position, not colour. This is a teaching model; sources arrange these documents in different ways.

Takeaway: Policies are strategic, standards and guidelines tactical, procedures and baselines operational.
Sources: NIST-CSF; requirements: DD-01, DD-02, DD-03, D02-04; baseline: p34; units: p34

## 47. `recap` (content) — Closing

**Governance aligns security with the business through roles and documents.**

- Governance aligns security with business strategy through oversight
- Roles and RACI make every security task someone's job
- Frameworks, standards, laws and policies serve different purposes
- Next: risk and threat modeling
- Revisited later: AI policy in 06

Visual: Three takeaways, then the Next line and the revisit line in separate rows. Layout: `recap`. Figure: False.

Notes: This module covered governance, accountability, security frameworks and the alignment of the information security programme with business goals, mission, strategy and objectives. Three takeaways: governance aligns security with business strategy through oversight and accountability; roles and RACI make every security task someone's job; and frameworks, management-system standards, laws and internal policies serve different governance roles. Next: risk and threat modeling turns these organizational priorities into risk questions. AI policy is revisited in deck 06.

Takeaway: Governance, roles, frameworks and documents together align security with the business.
Sources: — (course teaching model); requirements: DD-01, DD-02, DD-03, D02-04, DD-07; baseline: p08, p18, p26, p35; units: D02-rebuilt-cover-titles-figures-closing, p08, p18, p26, p35

## 48. `end` (end) —

**Thank you**

- Thank you

Visual: Theme end slide, short sign-off only. Layout: `end`. Figure: False.

Notes: End of lecture.

Takeaway: End.
Sources: — (course teaching model); requirements: DD-07; baseline: —; units: D02-rebuilt-cover-titles-figures-closing

