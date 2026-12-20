# Network Security

## Purpose

Explain network security through untrusted paths, authenticated channels, layered controls and edge protection, ending with the retained retailer case. R18/Q34 (2026-12-20, course author) supersedes the old all-content sequence; the 65-slide BASE-08 inventory remains traceable under CP-01.

## ADDED Requirements

### Requirement: Baseline concepts accounted for in the rebuild [D09-01]

The rebuild SHALL account for every BASE-08 slide p01–p65 in the coverage map, with retained destinations or explicit dated cut/rewrite authority. R18 SHALL replace the earlier requirement to retain all network-history and remote-access topics. SSO/PAM SHALL be mapped to 04 under R09.

#### Scenario: Compare the rebuilt deck with its source

- **WHEN** the plan and future companion are compared with BASE-08
- **THEN** all 65 identities appear exactly once in `content-pack/decks/09-coverage-map.md`, with kept/rewritten/cut disposition, reason, authority and destination unit plus companion heading where retained.
- **AND** the 23 whole-slide cuts and partial cuts/moves are listed for Q36 author sign-off; p49 SSO and p50 PAM point to D04-07; p45's inherited “iCSI” is correctly identified as iSCSI without retaining the cut storage lesson.
- **AND** p49/p50/p53's repeated or misleading remote-access titles are replaced at their surviving destinations; no original image is reused under Q18.

### Requirement: Rebuilt deck and complete companion meet shared standards [D09-02]

The deck SHALL be rebuilt to all applicable shared standards with a complete slide-order companion. All required diagrams SHALL be editable native elements with labelled direction, protection endpoints and boundaries. Planning validation SHALL NOT be represented as production acceptance.

#### Scenario: Review the complete rebuilt deliverable

- **WHEN** a future candidate is evaluated
- **THEN** its cover, assertion titles, kickers, typography, contrast, footer and recap–End pair meet the shared standards, and every slide's explanation, qualifications and sources agree across the plan, speaker notes and companion.
- **AND** F01–F11 from the 09 plan are editable and match the rendered evidence; symbols and line labels preserve meaning without colour; protected spans stop at their labelled endpoints.
- **AND** fresh checks and separate visual/academic reports cover every required scope; clear findings receive paired content/notes repair and neighbour review within the frozen policy, with final P2 and goldfish obligations recorded separately at run close.

### Requirement: Approved eight-part order and brief recap [D09-03]

The teaching sequence SHALL follow R18's eight parts and assume the previous networking course. The planning budget SHALL be 40 visible slides including cover, recap and End. Layer controls SHALL receive a brief recap without a networking-history or encapsulation lesson.

#### Scenario: Inspect the ordered plan

- **WHEN** the titles and unit manifest are read in order
- **THEN** they show layer-control recap → the network can lie → secure channels → channel versus system → layered defences → zero trust/ZTNA → edge problems then solutions → retailer case then recap, followed by End.
- **AND** U02 is the single layer-control recap, U01–U40 account for the budget, and any production split has an updated count and preserves the approved content/order rather than adding a section.

### Requirement: Five network trust examples and endpoint payoff [D09-04]

The deck SHALL dedicate one slide each to rogue AP, rogue DHCP, ARP spoofing, DNS cache poisoning and SSL stripping/HSTS, followed by the endpoint-trust payoff. These SHALL be conceptual defensive explanations with general editable illustrations and stated protection limits.

#### Scenario: Review the five examples

- **WHEN** U03–U08 and their notes are reviewed
- **THEN** U03–U07 each explain one named example, the misplaced trust and a relevant defence/boundary; there are no software demonstrations, operational attack instructions or specific incident stories.
- **AND** U06 distinguishes DNSSEC's signed-record origin/integrity validation from DoH/DoT channel privacy, identifies the trusted resolver/validation boundary, and does not imply that encrypted DNS authenticates every record or hides queries from the resolver.
- **AND** U07 explains HSTS browser enforcement with first-contact/preload limits; U08 concludes that cryptography validated at the intended endpoints supplies trust rather than network location or addresses.

### Requirement: Secure-channel comparison with 08 prerequisites [D09-05]

The deck SHALL explain TLS 1.3, IPsec, WireGuard and WPA2/WPA3 at concept/protocol level and compare their protected traffic, peer identity and termination points. It SHALL refer back to 08's key exchange, certificates and validation without importing demonstrations.

#### Scenario: Compare protection boundaries

- **WHEN** U09–U13 and F06 are reviewed
- **THEN** TLS 1.3 uses the certificate-authenticated handshake as its stated example; IPsec distinguishes ESP transport/tunnel and AH without confidentiality; WireGuard identifies provisioned peer keys and allowed addresses; WPA2/WPA3 are link protection with WPA3-Personal SAE and PMF qualifications.
- **AND** application, host/gateway, tunnel-peer and station/AP endpoints are distinguished; no channel is labelled as securing every system component, and TLS is not described as transporting an encrypted session key in the old p16 cartoon.

### Requirement: Secure channels do not secure endpoints or intent [D09-06]

The deck SHALL explain compromised endpoints and authorised insiders after secure channels and before layered defences. It SHALL explicitly recall defence in depth from 04, including BASE-04 p14–p21, without repeating SSO/PAM or adding AI content.

#### Scenario: Review the channel-to-system transition

- **WHEN** U14–U15 follows the comparison
- **THEN** it explains that endpoints can misuse data after channel termination and authorised users can misuse allowed access; authentication/encryption alone do not establish benign intent.
- **AND** the 04 link identifies layered controls, secure defaults and resilience, providing the reason for the following network controls rather than a remote-access section.

### Requirement: Layered network controls [D09-07]

The deck SHALL explain firewalls/NGFW, DMZ, segmentation, microsegmentation, NAC/802.1X and VLAN hopping. Cloud SHALL appear only as an example of these principles. Required source gaps SHALL remain UNKNOWN until resolved.

#### Scenario: Follow enforcement through the network

- **WHEN** U16–U21 and F07 are reviewed
- **THEN** each control has a labelled enforcement boundary and limited purpose; DMZ and workload flows are explicit, NAC admission differs from application permission, and 802.1X roles are identified.
- **AND** VLAN hopping is explained at concept level with verified switch-policy guidance; NET-18 remains blocking until evidence supports the exact claims; no configuration or exploitation demo is added.
- **AND** NGFW capabilities and encrypted-traffic visibility are qualified by deployment; the cloud workload is inside the same control picture with no cloud section.

### Requirement: Zero trust and resource-specific access [D09-08]

The deck SHALL cite NIST SP 800-207 for zero trust and explain ZTNA as an application-access pattern using resource-specific policy. A tunnel or network location SHALL NOT be represented as sufficient to establish trust.

#### Scenario: Inspect the policy and access model

- **WHEN** U22–U24 and F08 are reviewed
- **THEN** subject/device/resource context informs policy engine and administrator decisions enforced by a policy enforcement point; no implicit LAN trust is granted.
- **AND** the ZTNA example scopes access to a resource, distinguishes it from broad network reachability, and states that SP 800-207 describes an architecture rather than certifying a product labelled ZTNA.

### Requirement: Edge threat explanation precedes solutions [D09-09]

The edge section SHALL first explain public-internet visibility/control limits, reflection/amplification with spoofed sources, distributed botnet floods resembling legitimate traffic, and application abuse over valid TLS. It SHALL distinguish these mechanisms and qualify prevalence claims.

#### Scenario: Review the edge problem sequence

- **WHEN** U25–U28 and F09 are reviewed before U29
- **THEN** all four problems appear before the solution sequence; reflection and response-size amplification are distinct, a reflector need not be a bot, and direct botnet requests need not spoof sources.
- **AND** valid TLS is compatible with malicious application requests; neither encryption nor a local firewall guarantees availability.
- **AND** “most DDoS” is omitted or explicitly withheld pending a dated, population-defined prevalence source; CISA's “often” does not verify a majority claim (NET-22/Q35).

### Requirement: Edge solutions have explicit placement and limits [D09-10]

The deck SHALL connect rate limiting, provider filtering/scrubbing, anycast, CDNs and WAFs to the preceding edge problems. It SHALL identify each control's placement, protected resource and limits, including where TLS terminates for request inspection.

#### Scenario: Match controls to the edge problems

- **WHEN** U29–U34 and F10 are reviewed
- **THEN** rate limiting constrains demand, upstream filtering/scrubbing protects capacity before the origin, anycast distributes a service, CDNs distribute content, and WAFs evaluate web requests at a point with authorised plaintext visibility.
- **AND** source validation addresses spoofing without claiming to stop all botnets; local filtering cannot restore saturated upstream capacity; anycast/CDN/WAF are not universal protection, and the WAF's origin leg is separately protected.
- **AND** the sequence adds no BGP/RPKI, cloud product tutorial or software demo.

### Requirement: Retained retailer case with corrected attribution [D09-11]

The existing retailer case SHALL close the substantive lecture immediately before the recap. Its factual claims SHALL be sourced and qualified, and its editable topology SHALL be labelled illustrative. No other specific incident story SHALL be introduced.

#### Scenario: Review case facts and synthesis

- **WHEN** U35–U38 is compared with BASE-08 p54–p64 and the Senate staff report of 26 March 2014
- **THEN** the Target 2013 context, reported vendor-credential foothold, reported isolation failures and warnings support a synthesis of the lecture's controls.
- **AND** the report is identified as an account based on contemporary reporting and analysis, not a final forensic report; “vendor default passwords”, an exact BMS ingress path and the old SIEM topology are not asserted as established facts.
- **AND** compliance is dated and limited to the reported assessment scope; general control recommendations are distinguished from documented incident events.

### Requirement: Content-only closing and lab continuity [D09-12]

Slides, speaker notes and the companion SHALL present content only under DD-09. They SHALL retain Lab 01 SSH and Lab 07 penetration-testing references, an 08-to-09 prerequisite link and a 09-to-10 operational handoff. They SHALL contain no AI content or AI recap pointer.

#### Scenario: Audit exclusions and handoffs

- **WHEN** the full plan, slides and notes are audited
- **THEN** no seatwork, quiz, exercise, discussion prompt, student task, software demo, separate remote-access section, cloud section, BGP/RPKI, SPF/DKIM/DMARC or extra incident story appears.
- **AND** U13 names `labs/lab01_python_ssh_assignment.md`, U21 names `labs/lab07_penetration_testing.md`, and their companion entries retain the links without restating lab instructions or assigning work.
- **AND** the recap has three takeaways, Next: 10 monitoring/triage/incident response, and Revisited later: 11 network evidence; End is sign-off only, and 08 key exchange/certificates remains the incoming prerequisite.

### Requirement: Traceable claim verification and unresolved evidence [D09-13]

Every factual claim SHALL map to an authoritative passage, edition/date, source identity and planned unit in the source and verification records. Unsupported details SHALL remain UNKNOWN and SHALL NOT become teaching facts. Required missing content SHALL remain applicable to production review.

#### Scenario: Trace the network claim ledger

- **WHEN** the NET-01–NET-31 ledger and future teaching claims are audited
- **THEN** every cited claim has a verified passage and qualifications or an explicit unverified status, with a corresponding scenario/evidence assignment in `orchestration/verification-map.csv`.
- **AND** NET-18 and the majority assertion in NET-22 are tracked in Q35, failed source reads are distinguished from verified documents, and future render/judge evidence is not inferred from successful HTTP reads or OpenSpec validation.
