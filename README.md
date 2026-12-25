# CCNP ENCOR 350-401 Study Notes (Official v1.2 Blueprint)

Study notes and labs for the Cisco ENCOR 350-401 exam, one note page per official
v1.2 blueprint item. Wireless is excluded (removed in v1.2).

**Exam:** 120 minutes | Core exam for CCNP Enterprise + written qualifier for CCIE Enterprise

**Note:** the OCG 2nd Edition prints v1.1 numbering internally (e.g. security design shows as 5.5 there; it is 5.4 in v1.2).

Full source mapping: [STUDY-MAP.md](STUDY-MAP.md)

## Status

🚧 **Work in progress.** I'm studying for ENCOR (exam booked for **11 Feb 2027**) and filling in each note page as I cover the topic.
Pages still marked *Not started* are the template only. Ticked items below have finished notes and, where the blueprint says
"configure", "verify" or "troubleshoot", a matching lab in [Labs/](Labs/README.md).

**How each topic is written up:** a summary in my own words, key IOS commands, verification and troubleshooting output,
gotchas, and flashcard facts (see [the note template](Resources/NOTE-TEMPLATE.md)).

---

## 1.0 Architecture — 15%

**1.1 Explain enterprise network design principles**
- [ ] 1.1.a High-level design: 2-tier, 3-tier, fabric, cloud → [notes](1-Architecture%20%2815%25%29/1.1.a-Enterprise-Design.md)
- [ ] 1.1.b High availability: redundancy, FHRP, SSO → [notes](1-Architecture%20%2815%25%29/1.1.b-High-Availability.md)

**1.2 Explain Cisco Catalyst SD-WAN working principles**
- [ ] 1.2.a SD-WAN control and data plane elements → [notes](1-Architecture%20%2815%25%29/1.2.a-SDWAN-Planes.md)
- [ ] 1.2.b Benefits and limitations of Catalyst SD-WAN → [notes](1-Architecture%20%2815%25%29/1.2.b-SDWAN-Benefits.md)

**1.3 Explain Cisco SD-Access working principles**
- [ ] 1.3.a SD-Access control and data plane elements → [notes](1-Architecture%20%2815%25%29/1.3.a-SDAccess-Planes.md)
- [ ] 1.3.b Traditional campus interoperating with SD-Access → [notes](1-Architecture%20%2815%25%29/1.3.b-SDAccess-Interop.md)

**1.4 Interpret QoS configurations**
- [ ] 1.4 QoS configuration interpretation → [notes](1-Architecture%20%2815%25%29/1.4-QoS-Interpretation.md)

---

## 2.0 Virtualization — 10%

**2.1 Describe device virtualization technologies**
- [ ] 2.1.a Hypervisor type 1 and 2 → [notes](2-Virtualization%20%2810%25%29/2.1.a-Hypervisors.md)
- [ ] 2.1.b Virtual machine → [notes](2-Virtualization%20%2810%25%29/2.1.b-Virtual-Machines.md)
- [ ] 2.1.c Virtual switching → [notes](2-Virtualization%20%2810%25%29/2.1.c-Virtual-Switching.md)

**2.2 Configure and verify data path virtualization**
- [ ] 2.2.a VRF → [notes](2-Virtualization%20%2810%25%29/2.2.a-VRF.md)
- [ ] 2.2.b GRE and IPsec tunneling → [notes](2-Virtualization%20%2810%25%29/2.2.b-GRE-IPsec.md)

**2.3 Describe network virtualization concepts**
- [ ] 2.3.a LISP → [notes](2-Virtualization%20%2810%25%29/2.3.a-LISP.md)
- [ ] 2.3.b VXLAN → [notes](2-Virtualization%20%2810%25%29/2.3.b-VXLAN.md)

---

## 3.0 Infrastructure — 30%

**3.1 Layer 2**
- [ ] 3.1.a Troubleshoot static and dynamic 802.1Q trunking → [notes](3-Infrastructure%20%2830%25%29/3.1-Layer-2/3.1.a-802.1Q-Trunking.md)
- [ ] 3.1.b Troubleshoot static and dynamic EtherChannels → [notes](3-Infrastructure%20%2830%25%29/3.1-Layer-2/3.1.b-EtherChannel.md)
- [ ] 3.1.c Configure & verify RSTP and MST → [notes](3-Infrastructure%20%2830%25%29/3.1-Layer-2/3.1.c-STP-RSTP-MST.md)
- [ ] 3.1.c STP enhancements: root guard, BPDU guard → [notes](3-Infrastructure%20%2830%25%29/3.1-Layer-2/3.1.c-STP-Enhancements.md)

**3.2 Layer 3**
- [ ] 3.2.a Compare EIGRP and OSPF routing concepts → [notes](3-Infrastructure%20%2830%25%29/3.2-Layer-3/3.2.a-EIGRP-vs-OSPF.md)
- [ ] 3.2.b Configure OSPFv2/v3: multi-area, summarization, filtering → [notes](3-Infrastructure%20%2830%25%29/3.2-Layer-3/3.2.b-OSPFv2-v3.md)
- [ ] 3.2.c Configure & verify eBGP → [notes](3-Infrastructure%20%2830%25%29/3.2-Layer-3/3.2.c-eBGP.md)
- [ ] 3.2.d Describe policy-based routing → [notes](3-Infrastructure%20%2830%25%29/3.2-Layer-3/3.2.d-Policy-Based-Routing.md)

**3.3 IP Services**
- [ ] 3.3.a Interpret time protocols: NTP, PTP → [notes](3-Infrastructure%20%2830%25%29/3.3-IP-Services/3.3.a-NTP-PTP.md)
- [ ] 3.3.b Configure NAT/PAT → [notes](3-Infrastructure%20%2830%25%29/3.3-IP-Services/3.3.b-NAT-PAT.md)
- [ ] 3.3.c Configure FHRP: HSRP, VRRP → [notes](3-Infrastructure%20%2830%25%29/3.3-IP-Services/3.3.c-FHRP-HSRP-VRRP.md)
- [ ] 3.3.d Describe multicast protocols → [notes](3-Infrastructure%20%2830%25%29/3.3-IP-Services/3.3.d-Multicast.md)

---

## 4.0 Network Assurance — 10%

- [ ] 4.1 Diagnose: debugs, traceroute, ping, SNMP, syslog → [notes](4-Network-Assurance%20%2810%25%29/4.1-Diagnostics.md)
- [ ] 4.2 Configure & verify Flexible NetFlow → [notes](4-Network-Assurance%20%2810%25%29/4.2-Flexible-NetFlow.md)
- [ ] 4.3 Configure SPAN/RSPAN/ERSPAN → [notes](4-Network-Assurance%20%2810%25%29/4.3-SPAN-RSPAN-ERSPAN.md)
- [ ] 4.4 Configure & verify IP SLA → [notes](4-Network-Assurance%20%2810%25%29/4.4-IP-SLA.md)
- [ ] 4.5 Describe Catalyst Center workflows (incl. AI-powered) → [notes](4-Network-Assurance%20%2810%25%29/4.5-Catalyst-Center.md)
- [ ] 4.6 Configure & verify NETCONF and RESTCONF → [notes](4-Network-Assurance%20%2810%25%29/4.6-NETCONF-RESTCONF.md)

---

## 5.0 Security — 20%

**5.1 Configure and verify device access control**
- [ ] 5.1.a Lines and local user authentication → [notes](5-Security%20%2820%25%29/5.1.a-Lines-Local-Auth.md)
- [ ] 5.1.b Authentication and authorization using AAA → [notes](5-Security%20%2820%25%29/5.1.b-AAA.md)

**5.2 Configure and verify infrastructure security features**
- [ ] 5.2.a ACLs → [notes](5-Security%20%2820%25%29/5.2.a-ACLs.md)
- [ ] 5.2.b CoPP → [notes](5-Security%20%2820%25%29/5.2.b-CoPP.md)

**5.3 Describe REST API security**
- [ ] 5.3 REST API security → [notes](5-Security%20%2820%25%29/5.3-REST-API-Security.md)

**5.4 Describe network security design components**
- [ ] 5.4.a Threat defense → [notes](5-Security%20%2820%25%29/5.4.a-Threat-Defense.md)
- [ ] 5.4.b Endpoint security → [notes](5-Security%20%2820%25%29/5.4.b-Endpoint-Security.md)
- [ ] 5.4.c Next-generation firewall → [notes](5-Security%20%2820%25%29/5.4.c-NGFW.md)
- [ ] 5.4.d TrustSec and MACsec → [notes](5-Security%20%2820%25%29/5.4.d-TrustSec-MACsec.md)

---

## 6.0 Automation and Artificial Intelligence — 15%

- [ ] 6.1 Interpret basic Python components and scripts → [notes](6-Automation-and-AI%20%2815%25%29/6.1-Python-Basics.md)
- [ ] 6.2 Construct valid JSON-encoded files → [notes](6-Automation-and-AI%20%2815%25%29/6.2-JSON.md)
- [ ] 6.3 Describe YANG data modeling principles → [notes](6-Automation-and-AI%20%2815%25%29/6.3-YANG.md)
- [ ] 6.4 Describe Catalyst Center & SD-WAN Manager APIs → [notes](6-Automation-and-AI%20%2815%25%29/6.4-Controller-APIs.md)
- [ ] 6.5 Interpret REST response codes and payloads → [notes](6-Automation-and-AI%20%2815%25%29/6.5-REST-Response-Codes.md)
- [ ] 6.6 Construct an EEM applet → [notes](6-Automation-and-AI%20%2815%25%29/6.6-EEM.md)
- [ ] 6.7 Compare agent vs agentless orchestration → [notes](6-Automation-and-AI%20%2815%25%29/6.7-Orchestration.md)
- [ ] (v1.2 emphasis) AI-assisted network operations → [notes](6-Automation-and-AI%20%2815%25%29/6.8-AI-Operations.md)

---

## Labs
Lab topologies and configs live in [Labs/](Labs/). Priority = every
*configure & verify* / *troubleshoot* item above. See also my
[Hybrid Network Observability Lab](https://github.com/omarx10850/nms-lab-pi).

*Source: Cisco 350-401 ENCOR v1.2 exam topics (wording condensed). Related topics
beyond these guidelines may appear on any exam delivery.*
