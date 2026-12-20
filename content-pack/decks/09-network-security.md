# 09 — Network Security: planning contract

Authority: R18 / Q34, 2026-12-20, course author, approved `brief-network-09.md`. This supersedes the earlier “preserve all 65 slides” teaching sequence. BASE-08 remains a 65-slide source inventory; every slide is accounted for in `09-coverage-map.md`. This is a specification of future teaching, not a constructed deck or a lecture companion.

Audience: undergraduates who took networking in the previous semester. Depth is conceptual and protocol-level. No AI, software demonstrations, student asks, separate remote-access section, cloud section or additional incident stories. General illustrations are original editable diagrams. The selected retailer case is the sole incident exception.

## Sequence and slide budget

Plan **40 slides total**, all visible: one cover, 37 explanatory/case slides, one recap and one End. The eight parts use 1 + 6 + 5 + 2 + 6 + 3 + 10 + 5 = 38 slides, including the recap; cover and End add two. No extra divider slides are budgeted. Classroom time remains Q15b; the count is not a contact-hour promise. A production split must retain all five one-slide attack explanations and the approved order, and update this budget and the scope manifest.

Each `D09-Uxx` is a stable planned slide and matching future companion heading. Production adds the canonical plan's visible prose, speaker notes, takeaway, sources and requirement bindings without changing this content contract.

| Unit | Part | Planned assertion / explanation | Evidence / requirements |
|---|---|---|---|
| D09-U01 | Cover | Network Security | R18; D09-02 |
| D09-U02 | 1. Brief recap | Controls at different layers protect different boundaries: physical access/availability, link admission and Wi-Fi, IP policy/tunnels, TLS and application policy. OSI/TCP-IP names are a compact reference, not a networking lesson. | NET-01; D09-03 |
| D09-U03 | 2. The network can lie | A familiar network name does not establish an access point's identity; a rogue AP can place an untrusted intermediary on the path. | NET-02; D09-04 |
| D09-U04 | 2 | Network configuration needs a trusted source: rogue DHCP can supply false gateway or resolver information. | NET-03; D09-04 |
| D09-U05 | 2 | An ARP cache can contain an untrusted address-to-link mapping; inspection can enforce locally trusted bindings. | NET-04; D09-04 |
| D09-U06 | 2 | DNSSEC authenticates signed records; DoH/DoT protect the resolver channel. Explain cache poisoning as acceptance of false DNS data, validation/trust anchors, and the resolver's continuing visibility. | NET-05–07; D09-04 |
| D09-U07 | 2 | HTTPS-only policy matters before sensitive traffic begins: explain SSL stripping as the failure to establish HTTPS and HSTS as browser-enforced HTTPS policy. State first-contact/preload limits without an attack procedure. | NET-08; D09-04 |
| D09-U08 | 2 | Trust comes from cryptography checked at the intended endpoints, not from the network path or its addresses. Validation and key trust are essential. | NET-05–09; D09-04 |
| D09-U09 | 3. Secure channels | TLS 1.3 authenticates the intended peer and protects application traffic. Use the ordinary certificate-authenticated handshake at concept level; certificates and key exchange refer back to 08. | NET-09; D09-05 |
| D09-U10 | 3 | IPsec protects selected IP traffic between hosts or gateways. Distinguish ESP transport/tunnel scope and AH's lack of confidentiality. | NET-10; D09-05 |
| D09-U11 | 3 | WireGuard associates peer public keys with allowed tunnel addresses. Explain a layer-3 tunnel over UDP and provisioned peer identity without setup commands. | NET-11; D09-05 |
| D09-U12 | 3 | WPA2/WPA3 protect the Wi-Fi link; WPA3-Personal uses SAE and WPA3 requires protected management frames. Link protection ends at the AP. | NET-12; D09-05 |
| D09-U13 | 3 | The endpoints determine each channel's protection boundary: compare TLS, IPsec, WireGuard and WPA2/WPA3 by protected traffic, peer identity and termination. | NET-09–12; D09-05; Lab 01 reference |
| D09-U14 | 4. Channel versus system | A compromised endpoint can misuse data after channel protection ends. | NET-13; D09-06 |
| D09-U15 | 4 | An authorised insider can misuse permitted access; 04's defence in depth still applies. Recall BASE-04 p14–p21's layered controls, secure defaults and resilience without reteaching IAM. | NET-13; D09-06 |
| D09-U16 | 5. Layered defences | Firewalls enforce traffic policy; NGFW products add application-aware inspection and threat controls with deployment-dependent visibility. | NET-14; D09-07 |
| D09-U17 | 5 | A DMZ separates public services from internal resources through explicit permitted flows. | NET-15; D09-07 |
| D09-U18 | 5 | Segmentation limits which zones can communicate and bounds lateral access. | NET-15; D09-07 |
| D09-U19 | 5 | Microsegmentation moves policy closer to workloads. A cloud workload is one example of the same boundary. | NET-16; D09-07 |
| D09-U20 | 5 | NAC evaluates admission; 802.1X provides port-based access control with supplicant, authenticator and authentication-server roles. Admission does not grant every application permission. | NET-17; D09-07 |
| D09-U21 | 5 | VLAN separation needs correctly enforced boundaries: explain VLAN hopping as unintended cross-VLAN access. Detailed switch behaviours and mitigations require the outstanding source check. | NET-18 (UNKNOWN); D09-07; Lab 07 reference |
| D09-U22 | 6. Zero trust | Network location alone grants no implicit trust; access is resource-specific and evaluated dynamically. Cite NIST SP 800-207. | NET-19; D09-08 |
| D09-U23 | 6 | Policy decisions and enforcement are distinct: policy engine, policy administrator and policy enforcement point use subject/device/resource context. | NET-19; D09-08 |
| D09-U24 | 6 | ZTNA applies these principles to access to an application; a tunnel alone does not implement zero trust. A cloud-hosted service is an example, not a new section. | NET-19; D09-08 |
| D09-U25 | 7. Edge problems first | The organisation cannot inspect or control the whole public internet. Upstream congestion and encrypted traffic constrain local controls. | NET-20; D09-09 |
| D09-U26 | 7 | Reflection sends replies toward a spoofed source; amplification makes replies larger than requests. Show the two properties separately without packet recipes or amplification ratios. | NET-21; D09-09 |
| D09-U27 | 7 | Distributed botnet requests can resemble legitimate use and need not use spoofed sources. No claim that this is “most DDoS” until NET-22's prevalence gap is resolved. | NET-22; D09-09 |
| D09-U28 | 7 | Valid TLS can carry application abuse: confidentiality and peer authentication do not validate request intent or resource cost. | NET-23; D09-09 |
| D09-U29 | 7. Then solutions | Rate limits constrain demand but must preserve legitimate access; a local limit cannot restore an already saturated upstream link. | NET-24; D09-10 |
| D09-U30 | 7 | Provider filtering acts upstream; source-address validation reduces spoofing but does not stop all botnet or application floods. | NET-24–25; D09-10 |
| D09-U31 | 7 | Scrubbing filters diverted traffic before forwarding accepted traffic to the origin. Capacity, placement and false positives still matter. | NET-24; D09-10 |
| D09-U32 | 7 | Anycast distributes a service across locations; it adds resilience but does not guarantee attack absorption or application safety. No BGP/RPKI lesson. | NET-26; D09-10 |
| D09-U33 | 7 | CDNs distribute content and can reduce origin load; dynamic requests and exposed origins still need policy and capacity. | NET-27; D09-10 |
| D09-U34 | 7 | A WAF evaluates web requests where plaintext is available; its rules supplement secure application design. Mark TLS termination and separately protected origin traffic. | NET-28; D09-10 |
| D09-U35 | 8. Closing retailer case | The 2013 Target breach illustrates why several boundaries matter. Retain the chosen source case, citing the 26 March 2014 Senate staff report and its reporting limits. | NET-29; D09-11 |
| D09-U36 | 8 | Reported stolen vendor credentials provided an initial foothold. Do not call these “vendor default passwords” or assert a proven building-management-system entry path. | NET-30; D09-11 |
| D09-U37 | 8 | Reported movement toward payment systems illustrates isolation failures. The zone picture is an illustrative control model, not a verified topology or exact route. | NET-30; D09-11 |
| D09-U38 | 8 | Reported warnings and the scope of a compliance assessment show why controls need operation. Map access, segmentation, endpoint protection and alert handling back to the lecture. | NET-31; D09-11 |
| D09-U39 | 8. Recap | Three takeaways: authenticate channels at their intended endpoints; layer resource-specific controls beyond encryption; defend availability upstream and operate the controls. Next: 10 monitoring, triage and incident response. Revisited later: 11 network evidence. | D09-12; DD-07/DD-09 |
| D09-U40 | End | Sign-off only, with no audience question. | D09-02; DD-07/DD-09 |

## Editable diagram contracts

All diagrams use native shapes, arrows and text under Q18/R16; no old images or source artwork is reused. Introduce each picture with the assertion it explains. Direction, termination and trust boundaries must be readable without colour. “Protected” labels apply only between identified endpoints. These descriptions do not authorize construction.

| Figure | Units | Required editable relationships and acceptance evidence |
|---|---|---|
| D09-F01 Rogue AP | U03 | Client, intended AP, untrusted AP and service; distinguish the claimed network name from verified peer identity. Show the service authentication boundary. General setting only. |
| D09-F02 Rogue DHCP | U04 | Client, authorised configuration source and untrusted configuration source; label supplied gateway/resolver information as untrusted. Show where trusted admission/configuration policy belongs. No commands or packet sequence. |
| D09-F03 ARP | U05 | Client, gateway and local address-binding table; a separate false binding and affected traffic path; mark the trusted-binding check used by dynamic ARP inspection. |
| D09-F04 DNS | U06 | Client, recursive resolver and authoritative data; one bracket for DoH/DoT's resolver channel, another for DNSSEC's signed-data validation/trust chain. Resolver sees queries; encryption alone does not authenticate a record's origin. |
| D09-F05 HTTPS policy | U07 | Two browser-policy states: HTTPS not yet assured and HTTPS required by known HSTS/preload policy. Mark the intended HTTPS server, browser enforcement and first-contact limitation. No operational downgrade sequence. |
| D09-F06 Secure channels | U09–U13 | One shared path with labelled termination pairs for application TLS, host/gateway IPsec, WireGuard peers and station/AP WPA. Annotate certificates/provisioned keys/link authentication separately. ESP transport/tunnel boundaries and AH's authentication-only role stay distinguishable. |
| D09-F07 Layered defence | U14–U21 | Internet → edge firewall → DMZ service → explicitly permitted internal application/data flows; separately show user/device admission and workload enforcement. Mark compromised endpoint and authorised insider as risks inside a channel. A cloud workload uses the same symbols. |
| D09-F08 Zero trust | U22–U24 | Subject/device → policy enforcement point → resource; policy engine/administrator above with labelled decision/control links and contextual inputs. Data and control paths differ. No implicit “trusted LAN” zone. |
| D09-F09 Reflection/amplification | U26 | Traffic source, reflector and affected service; distinguish claimed source from actual sender and reflected response destination. Use relative arrow widths without invented rates; explain reflection and amplification independently. |
| D09-F10 Edge controls and scrubbing | U25, U29–U34 | Public internet → provider filtering/scrubbing → edge/CDN/WAF → origin. Show local bottleneck, diverted versus forwarded traffic, distributed anycast sites and each TLS termination. The WAF sees HTTP only where authorised processing exposes it; separate TLS protects the origin leg. |
| D09-F11 Retailer control model | U35–U38 | Redraw vendor-access, enterprise and payment-resource zones with explicit allowed-flow boundaries and alert handoff. Label “illustrative control model”; do not reproduce the unsupported BMS/default-password route or call an icon a documented SIEM product. |

## Handoffs, references and production limits

08 supplies key exchange, certificates and certificate validation; 09 applies those foundations to TLS 1.3 and the other channel boundaries without repeating 08's demonstrations. 04 supplies general defence in depth (BASE-04 p14–p21) and owns SSO/PAM under R09. 03 owns vendor assessment, contracts and ongoing monitoring under R13; 09 uses vendor access only as a network boundary in its closing case.

09 hands 10 the need to monitor, maintain, triage and respond to these controls and alerts. 09's recap contains no AI pointer. The 10 owner retains its separately approved scope. 11 later examines relevant network records with evidence limitations.

Retain references to [Lab 01 Python SSH](../../labs/lab01_python_ssh_assignment.md) at U13 and [Lab 07 Penetration Testing](../../labs/lab07_penetration_testing.md) at U21 and their corresponding future companion entries. They are existing resources, not assignments or demos in 09. Q10's broken lab-index link remains a separate production decision.

Source claims NET-01–NET-31 and their qualifications live in `content-pack/source-verification.md`; scenario assignments live in `orchestration/verification-map.csv`. NET-18 (VLAN hopping detail) and the prevalence part of NET-22 remain UNKNOWN. Record their production resolution in Q35. The retailer report's hypotheses stay attributed; direct forensic proof and the precise old topology are not established. The 65-slide disposition/sign-off register is Q36.

No production candidate, rendered evidence, executed practical, independent review or author acceptance is claimed. Production remains a separate authorization with the existing frozen profile, bounded repair, final P2 and report-only goldfish contracts.
