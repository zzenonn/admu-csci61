# Proposal: Rebuild 09 Network Security

## Why

The old 65-slide deck repeats the networking course taken the previous semester. R18 (2026-12-20, course author) replaces that survey with a concept- and protocol-level security story: an untrusted network, authenticated channels, their limits, layered controls, zero trust, public-internet edge protection and the existing retailer case.

## What Changes

- Plan 40 visible slides in the approved eight-part order, including a brief layer-control recap, exactly one slide for each of five “network can lie” examples, and the retailer case immediately before the recap.
- Compare TLS 1.3, IPsec, WireGuard and WPA2/WPA3 with explicit protection endpoints; link back to 08's key exchange/certificates and 04's defence in depth.
- Explain firewalls/NGFW, DMZ, segmentation/microsegmentation, NAC/802.1X, VLAN hopping, zero trust/ZTNA, then edge threats before rate limiting, provider filtering/scrubbing, anycast, CDNs and WAFs. Cloud appears only as an example.
- Replace the old preservation sequence with the itemised 65-slide map and cut register in `content-pack/decks/09-coverage-map.md`. Cut networking history, separate remote access and off-outline material; complete the R09 SSO/PAM move to 04.
- Require editable diagrams, claim-level primary sources, corrected inherited claims and a complete future companion. Unknown claims remain explicitly unverified.
- Retain Lab 01 SSH and Lab 07 penetration-testing references. No AI, software demo, extra incident story or student ask appears in slides or notes.

## Capabilities

### New Capabilities

- `deck-09-network-security`: The approved security sequence, accountable source dispositions, diagrams, evidence and rebuild acceptance.

### Modified Capabilities

None; no accepted capabilities exist. This updates the existing unimplemented planning change.

## Impact

Planning updates cover this change, the 09 plan and coverage map, author decisions, outline/lab table, source records and verification assignments. Future production owns `slides/09_network_security.bento.html`, `notes/09_network_security.md` and its evidence. BASE-08 remains unchanged historical source material; the exact restructure path map still applies.

Authority: R18/Q34, 2026-12-20, course author, approved `brief-network-09.md`; supersedes the earlier 09 “preserve all 65 slides” plan while retaining CP-01 traceability. This pass is one writer's planning and local commits only. Production scheduling remains R16; all production tasks stay unchecked.
