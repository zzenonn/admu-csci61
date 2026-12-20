# 09 — source coverage and cut-slide sign-off

Source: BASE-08, `slides/08_network_security.bento.html`, 65 slides `p01`–`p65`; SHA-256 `5f9b2a1f9a9b0f5813a0e34be3262d6d1263cc429923f56d5eeceff5caf17ea8`, matched to `baseline-inventory.csv` by static JSON reading on 2026-12-20. Source text and element relationships are planning evidence, not a render review.

Authority: R18/Q34, 2026-12-20, course author, supersedes the old all-content plan. **Kept** means its teaching purpose survives at the named destination; **rewritten** means selected meaning survives with the stated corrections/cuts; **cut** means no explanatory slide is retained. All source images are not reused under R16/Q18; retained diagram meanings are redrawn as specified in `09-network-security.md`. Destination `Uxx` means `D09-Uxx` and its future companion heading.

Decision keys: **R18-recap** = brief control-layer recap assuming the prior networking course; **R18-order** = the approved eight-part security story; **R18-history** = remove networking history; **R18-remote** = remove the separate remote-access section; **R18-mail** = exclude mail-security content from the approved sequence, explicitly including SPF/DKIM/DMARC; **R18-case** = retain the existing retailer case with verified corrections; **R18-exclusions** = no BGP/RPKI, AI, demos or additional specific incidents. R09 moves SSO/PAM to 04; R13 places vendor risk management in 03. R18-order's incidental-topic cuts are exposed separately for author sign-off in Q36.

## One disposition for every source slide

| Source | Original title / content | Disposition | Destination and precise scope / authority |
|---|---|---|---|
| p01 | Communication and Network Security / Secure Networking Models | rewritten | U01 Network Security cover; R18-order, shared title contract. |
| p02 | Agenda | rewritten | U02 compact orientation through layer controls; old two-half agenda replaced by eight-part order; R18-order. |
| p03 | ISO 7498 | rewritten | U02 OSI as brief reference; omit standard-history exposition; R18-recap. |
| p04 | OSI Layers | rewritten | U02 compact layer/control map; R18-recap. |
| p05 | OSI Application Layer / email headers | cut | Detailed encapsulation/email walkthrough omitted; R18-recap/R18-order. |
| p06 | Use of Header | cut | Detailed header traversal omitted; R18-recap. |
| p07 | Email Encryption / PGP, S/MIME | cut | Separate email-security example omitted from approved channel set; R18-mail/R18-order; explicit incidental cut for Q36 sign-off. |
| p08 | Continuing Down the Stack — Presentation | cut | Divider unnecessary in brief recap; R18-recap. |
| p09 | Presentation Layer / formatting, compression | cut | Prior networking-course detail omitted; R18-recap. |
| p10 | Session Layer / login, PPTP, L2TP | cut | Layer traversal and tunnel catalogue omitted; R18-recap/R18-remote. |
| p11 | Session Layer Encryption / SSH | rewritten | U13 retains only the Lab 01 SSH resource link; omit OSI placement and remote-access lesson; R18-remote, R15. |
| p12 | High Layer Attacks | rewritten | U14/U28 retain endpoint/software/session limitations and application abuse; omit spam catalogue and PPTP/L2TP aside; R18-order/R18-remote. |
| p13 | Continuing Down the Stack — Transport | cut | Divider omitted; R18-recap. |
| p14 | Transport Layer / TCP, UDP | rewritten | U02 compact layer reference and U25 edge context; omit encapsulation walkthrough; R18-recap. |
| p15 | TCP Handshake | cut | Networking-course handshake/sequence numbers omitted; R18-recap. |
| p16 | TLS Encryption | rewritten | U09 TLS 1.3 with 08 certificate/key-exchange link. Replace HTTP-bank/transported-session-key cartoon with authenticated key establishment; NET-09, R18-order. |
| p17 | Transport Layer Attacks | rewritten | U25–U28 availability/flooding concepts; omit legacy Fraggle/TCP-sequence catalogue and setup-attack bullet; R18-order. |
| p18 | Continuing Down the Stack — Network | cut | Divider omitted; R18-recap. |
| p19 | Network Layer / IP, ICMP, IGMP | rewritten | U02 IP-control scope; omit protocol/header catalogue; R18-recap. |
| p20 | Network Layer Protection IPsec AH Mode | rewritten | U10/U13 concise comparison, AH authenticates but supplies no confidentiality; NET-10, R18-order. |
| p21 | IPsec ESP Transport Mode | kept | U10/U13 protected transport scope in editable comparison; NET-10, R18-order. |
| p22 | IPsec ESP Tunnel Mode | kept | U10/U13 inner-packet versus outer-path boundary; NET-10, R18-order. |
| p23 | Network Layer Attacks | rewritten | U26 source spoofing/reflection; omit Ping of Death and SMURF historical catalogue; R18-order. |
| p24 | Continuing Down the Stack — Data Link | cut | Divider omitted; R18-recap. |
| p25 | Data Link Layer / PPP | rewritten | U02 link-control scope only; omit PPP/header traversal; R18-recap. |
| p26 | Data Link Layer Encryption / WEP, WPA, WPA2 | rewritten | U12 WPA2/WPA3 link boundary; old WEP/WPA list replaced by approved comparison; NET-12, R18-order. |
| p27 | Physical Layer / cable and radio media | rewritten | U02 physical access/availability controls; omit CAT/coax/fibre/RFID/satellite/microwave catalogue; R18-recap. |
| p28 | Data Link and Physical Layer Attacks | rewritten | U02 physical interruption and observation risks in brief recap; U03 local-path trust and U12 link protection; no separate medium-attack survey; R18-recap/order. |
| p29 | OSI and TCP/IP | cut | Divider consolidated into U02; R18-recap. |
| p30 | OSI Compared to TCP/IP | rewritten | U02 single control-layer reference, not a second model lesson; R18-recap. |
| p31 | Botnets / victim | rewritten | U27 distributed traffic from compromised devices; distinguish from reflection; NET-22, R18-order. |
| p32 | Botnets / DNS or NTP | rewritten | U26 reflection/amplification diagram; reflectors need not be compromised bots; NET-21, R18-order. |
| p33 | Botnets / DNS or NTP | rewritten | U26 same consolidated explanation; retain both source IDs, no repeated state slide; NET-21, R18-order. |
| p34 | Key Points Review / OSI and TCP/IP | rewritten | U08 endpoint-trust payoff, U39 security recap; replace model-description recap; R18-order. |
| p35 | Second Communication and Network Security cover | cut | Duplicate part cover omitted; R18-order. |
| p36 | Repeated Agenda | cut | Duplicate agenda omitted; R18-order. |
| p37 | Evolution of Networking / hubs, crossover | cut | R18-history. |
| p38 | Evolution of Networking / switches | cut | R18-history; modern enforcement still appears in U20/U21. |
| p39 | Modems / leased lines / PPP | cut | R18-history. |
| p40 | Packet Switched Networks | cut | R18-history. |
| p41 | Communications Protocols / X.25, Frame Relay, ATM, MPLS | cut | R18-history; no legacy transport survey. |
| p42 | Multilayer Protocols / MPLS, ICMP, TLS, DNP3, Modbus, SS7 | rewritten | TLS moves to U09; remaining protocol catalogue omitted under R18-order. |
| p43 | Multilayer Protocols Risks | rewritten | VLAN hopping to U21; visibility/control limits to U25/U28. Omit FTP/HTTP and DNS tunnelling recipes, covert-channel and SCADA catalogue; R18-order/exclusions. |
| p44 | Fiber Channel over Ethernet (FCoE) | cut | R18-history. |
| p45 | iCSI / iSCSI storage | cut | R18-history. Correct spelling in the disposition record to **iSCSI**; no surviving storage content or teaching-file edit. |
| p46 | VoIP / RTP / SRTP | cut | Outside the approved secure-channel set; R18-order; explicit incidental cut for Q36 sign-off. |
| p47 | Network Access | cut | Standalone divider omitted; NAC retained at U20; R18-order. |
| p48 | Network Access Control | rewritten | U20 NAC/802.1X admission, user/device context and policy; U22–U24 remove the implication that perimeter admission grants trust; NET-17/19, R18-order. |
| p49 | Secure Remote Access / MFA, SSO, endpoint patching, firewalls, RDP | rewritten | SSO moves to 04 under R09. Endpoint/patching principle at U14; firewall at U16; user authentication referenced at U20/U22. Cut remote-access checklist and RDP advice under R18-remote; no duplicated “Secure Remote Access” title. |
| p50 | Secure Remote Access / TLS, IPsec VPN, PAM | rewritten | TLS/IPsec at U09/U10/U13; PAM moves to 04 under R09. Cut remote-access framing under R18-remote; no duplicated title. |
| p51 | Third Party Connectivity | rewritten | U24 resource-specific access and U36–U37 retailer vendor boundary only; vendor assessment/contracts/monitoring belong to 03 under R13. No standalone connectivity section under R18-order. |
| p52 | Secure Voice Communications / phones, rooms | cut | Outside approved channel set; R18-order; explicit incidental cut for Q36 sign-off. |
| p53 | Secure Remote Access / encryption at every OSI layer | rewritten | U13 actual termination/protection comparison; remove unsupported universal efficiency/device-to-device claims. Correct inherited misleading title to the assertion about channel endpoints; NET-09–12, R18-order. |
| p54 | Example of an Attack | rewritten | U35 case introduction within final part; R18-case. |
| p55 | Large retail organisation / millions of cards | kept | U35 Target 2013 context, attributed to Senate report; NET-29, R18-case. |
| p56 | The Way It Happened / enterprise departments and firewall | rewritten | U35/U37 illustrative enterprise/payment zones; departments are not a verified topology; R18-case. |
| p57 | The Way It Happened / BMS, vendor | rewritten | U36 vendor-access boundary; replace asserted BMS ingress with reported business-portal access, qualified as reported; NET-30, R18-case. |
| p58 | The Way It Happened / progression | rewritten | U36/U37 consolidated vendor-to-payment illustration with uncertain exact route; NET-30, R18-case. |
| p59 | The Way It Happened / progression | rewritten | U37 isolation/control lesson; no unverified packet route; NET-30, R18-case. |
| p60 | The Way It Happened / POS | rewritten | U37 payment endpoint exposure, tied to segmentation and endpoint controls; NET-30, R18-case. |
| p61 | The Way It Happened / “Vendor default passwords” | rewritten | U36 reported stolen vendor credentials; default-password claim unsupported. Report's possible internal default account is a different, uncertain claim and is not asserted; NET-30, R18-case. |
| p62 | The Way It Happened / “PCI Compliant!” | rewritten | U38 date and limit the compliance claim to the report's account of Target's statement; avoid a blanket assurance; NET-31, R18-case. |
| p63 | The Way It Happened / SIEM | rewritten | U38 reported warnings and response lesson; no claim the old SIEM icon identifies the documented product or full architecture; NET-31, R18-case. |
| p64 | Key Points Review / breach lessons | rewritten | U38 case synthesis before U39 recap; R18-case/order. |
| p65 | Summary | rewritten | U39 three takeaways and handoff to 10, followed by new U40 sign-off; R18-order, DD-07/DD-09. |

## Cut-slide list for author sign-off (Q36)

**23 whole-slide cuts**, each with its own row above: **p05, p06, p07, p08, p09, p10, p13, p15, p18, p24, p29, p35, p36, p37, p38, p39, p40, p41, p44, p45, p46, p47, p52**.

Partial-topic removals also need visibility: p11 remote-access explanation; p12 spam/PPTP/L2TP aside; p17 legacy attack catalogue; p19 protocol catalogue; p23 old ICMP attack examples; p25 PPP detail; p26 WEP/WPA catalogue; p27 media catalogue; p42 non-TLS protocols; p43 tunnelling/covert-channel/SCADA examples; p49 remote checklist/RDP plus SSO move; p50 remote framing plus PAM move; p51 standalone connectivity/vendor-management material; p53 unsupported generalisations; p57/p61–p63 unverified case assertions.

BGP/RPKI, SPF/DKIM/DMARC, café/other incident stories and executable software demos have no corresponding named content in the extracted BASE-08 text; they are explicit exclusions, not invented source-slide cuts. Embedded artwork is not treated as proof of an incident. No additional incident or software demo is permitted in production.

SSO and PAM are **moved**, not deleted from the course: the 04 change owns them under D04-07. The 04 p14–p21 defence-in-depth source is recalled at U15. New material (the five local trust examples, WireGuard/WPA3, layered controls, zero trust/ZTNA and the expanded edge solutions) is approved by R18 and mapped in the plan.

Q34 records approval of the outline; Q36 records the requested itemised sign-off. This planning pass neither invents an item-by-item author response nor deletes source teaching files.
