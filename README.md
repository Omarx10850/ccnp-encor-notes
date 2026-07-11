# CCNP ENCOR 350-401 Study Notes (Official v1.2 Blueprint)

Study notes and labs for the Cisco ENCOR 350-401 exam, structured item-by-item
on the **official v1.2 exam topics** (live 19 March 2026). One note page per
topic; checkboxes below link to each page. Wireless is excluded (removed in v1.2).

**Exam:** 120 minutes | Core exam for CCNP Enterprise + written qualifier for CCIE Enterprise
**Verb depth:** *describe/explain/interpret* = concepts | *configure & verify* = lab it | *troubleshoot* = fix a broken one
**Cross-referencing warning:** the OCG 2nd Edition prints v1.1 blueprint numbers, which differ
slightly (e.g. security design was 5.5 in v1.1, is 5.4 in v1.2). Trust this README's numbering.

See [STUDY-MAP.md](./STUDY-MAP.md) for the full mapping of every item to
Jeremy's IT Lab videos and OCG 2nd Edition chapters.

---

## 1.0 Architecture — 15%

**1.1 Explain enterprise network design principles**
- [ ] 1.1.a High-level design: 2-tier, 3-tier, fabric, cloud → [notes](<./1-Architecture (15%)/Enterprise-Design.md>)
- [ ] 1.1.b High availability: redundancy, FHRP, SSO → [notes](<./1-Architecture (15%)/High-Availability.md>)

**1.2 Explain Cisco Catalyst SD-WAN working principles**
- [ ] 1.2.a SD-WAN control and data plane elements → [notes](<./1-Architecture (15%)/Catalyst-SDWAN.md>)
- [ ] 1.2.b Benefits and limitations of Catalyst SD-WAN → [notes](<./1-Architecture (15%)/Catalyst-SDWAN.md>)

**1.3 Explain Cisco SD-Access working principles**
- [ ] 1.3.a SD-Access control and data plane elements → [notes](<./1-Architecture (15%)/SD-Access.md>)
- [ ] 1.3.b Traditional campus interoperating with SD-Access → [notes](<./1-Architecture (15%)/SD-Access.md>)

**1.4 Interpret QoS configurations**
- [ ] 1.4 QoS configuration interpretation → [notes](<./1-Architecture (15%)/QoS-Interpretation.md>)

---

## 2.0 Virtualization — 10%

**2.1 Describe device virtualization technologies**
- [ ] 2.1.a Hypervisor type 1 and 2 → [notes](<./2-Virtualization (10%)/Hypervisors-VMs-Virtual-Switching.md>)
- [ ] 2.1.b Virtual machine → [notes](<./2-Virtualization (10%)/Hypervisors-VMs-Virtual-Switching.md>)
- [ ] 2.1.c Virtual switching → [notes](<./2-Virtualization (10%)/Hypervisors-VMs-Virtual-Switching.md>)

**2.2 Configure and verify data path virtualization**
- [ ] 2.2.a VRF → [notes](<./2-Virtualization (10%)/VRF.md>)
- [ ] 2.2.b GRE and IPsec tunneling → [notes](<./2-Virtualization (10%)/GRE-IPsec.md>)

**2.3 Describe network virtualization concepts**
- [ ] 2.3.a LISP → [notes](<./2-Virtualization (10%)/LISP.md>)
- [ ] 2.3.b VXLAN → [notes](<./2-Virtualization (10%)/VXLAN.md>)

---

## 3.0 Infrastructure — 30%

**3.1 Layer 2**
- [ ] 3.1.a Troubleshoot static and dynamic 802.1Q trunking → [notes](<./3-Infrastructure (30%)/3.1-Layer-2/802.1Q-Trunking.md>)
- [ ] 3.1.b Troubleshoot static and dynamic EtherChannels → [notes](<./3-Infrastructure (30%)/3.1-Layer-2/EtherChannel.md>)
- [ ] 3.1.c Configure & verify RSTP, MST → [notes](<./3-Infrastructure (30%)/3.1-Layer-2/STP-RSTP-MST.md>) | enhancements (root guard, BPDU guard) → [notes](<./3-Infrastructure (30%)/3.1-Layer-2/STP-Enhancements.md>)

**3.2 Layer 3**
- [ ] 3.2.a Compare EIGRP and OSPF routing concepts → [notes](<./3-Infrastructure (30%)/3.2-Layer-3/EIGRP-vs-OSPF.md>)
- [ ] 3.2.b Configure OSPFv2/v3: multi-area, summarization, filtering, network types, passive-interface → [notes](<./3-Infrastructure (30%)/3.2-Layer-3/OSPFv2-v3.md>)
- [ ] 3.2.c Configure & verify eBGP: neighbors, best path selection → [notes](<./3-Infrastructure (30%)/3.2-Layer-3/eBGP.md>)
- [ ] 3.2.d Describe policy-based routing → [notes](<./3-Infrastructure (30%)/3.2-Layer-3/Policy-Based-Routing.md>)

**3.3 IP Services**
- [ ] 3.3.a Interpret time protocols: NTP, PTP → [notes](<./3-Infrastructure (30%)/3.3-IP-Services/NTP-PTP.md>)
- [ ] 3.3.b Configure NAT/PAT → [notes](<./3-Infrastructure (30%)/3.3-IP-Services/NAT-PAT.md>)
- [ ] 3.3.c Configure FHRP: HSRP, VRRP → [notes](<./3-Infrastructure (30%)/3.3-IP-Services/FHRP-HSRP-VRRP.md>)
- [ ] 3.3.d Describe multicast: RPF check, PIM-SM, IGMP v2/v3, SSM, bidir, MSDP → [notes](<./3-Infrastructure (30%)/3.3-IP-Services/Multicast.md>)

---

## 4.0 Network Assurance — 10%

- [ ] 4.1 Diagnose problems: debugs, conditional debugs, traceroute, ping, SNMP, syslog → [notes](<./4-Network-Assurance (10%)/Diagnostics.md>)
- [ ] 4.2 Configure & verify Flexible NetFlow → [notes](<./4-Network-Assurance (10%)/Flexible-NetFlow.md>)
- [ ] 4.3 Configure SPAN/RSPAN/ERSPAN → [notes](<./4-Network-Assurance (10%)/SPAN-RSPAN-ERSPAN.md>)
- [ ] 4.4 Configure & verify IP SLA → [notes](<./4-Network-Assurance (10%)/IP-SLA.md>)
- [ ] 4.5 Describe Catalyst Center: traditional and AI-powered workflows → [notes](<./4-Network-Assurance (10%)/Catalyst-Center.md>)
- [ ] 4.6 Configure & verify NETCONF and RESTCONF → [notes](<./4-Network-Assurance (10%)/NETCONF-RESTCONF.md>)

---

## 5.0 Security — 20%

**5.1 Configure and verify device access control**
- [ ] 5.1.a Lines and local user authentication → [notes](<./5-Security (20%)/Device-Access-AAA.md>)
- [ ] 5.1.b Authentication and authorization using AAA → [notes](<./5-Security (20%)/Device-Access-AAA.md>)

**5.2 Configure and verify infrastructure security features**
- [ ] 5.2.a ACLs → [notes](<./5-Security (20%)/ACLs.md>)
- [ ] 5.2.b CoPP → [notes](<./5-Security (20%)/CoPP.md>)

**5.3 Describe REST API security**
- [ ] 5.3 REST API security → [notes](<./5-Security (20%)/REST-API-Security.md>)

**5.4 Describe network security design components**
- [ ] 5.4.a Threat defense → [notes](<./5-Security (20%)/Security-Design.md>)
- [ ] 5.4.b Endpoint security → [notes](<./5-Security (20%)/Security-Design.md>)
- [ ] 5.4.c Next-generation firewall → [notes](<./5-Security (20%)/Security-Design.md>)
- [ ] 5.4.d TrustSec and MACsec → [notes](<./5-Security (20%)/Security-Design.md>)

---

## 6.0 Automation and Artificial Intelligence — 15%

- [ ] 6.1 Interpret basic Python components and scripts → [notes](<./6-Automation-and-AI (15%)/Python-Basics.md>)
- [ ] 6.2 Construct valid JSON-encoded files → [notes](<./6-Automation-and-AI (15%)/JSON.md>)
- [ ] 6.3 Describe data modeling language principles (YANG) → [notes](<./6-Automation-and-AI (15%)/YANG.md>)
- [ ] 6.4 Describe APIs for Catalyst Center and SD-WAN Manager → [notes](<./6-Automation-and-AI (15%)/Controller-APIs.md>)
- [ ] 6.5 Interpret REST API response codes and payloads → [notes](<./6-Automation-and-AI (15%)/REST-Response-Codes.md>)
- [ ] 6.6 Construct an EEM applet → [notes](<./6-Automation-and-AI (15%)/EEM.md>)
- [ ] 6.7 Compare agent vs agentless orchestration tools → [notes](<./6-Automation-and-AI (15%)/Orchestration.md>)

---

## Labs
Lab topologies and configs live in [`Labs/`](<./Labs/>). Priority = every
*configure & verify* / *troubleshoot* item above. See also my
[Hybrid Network Observability Lab](https://github.com/omarx10850/nms-lab-pi).

*Source: Cisco 350-401 ENCOR v1.2 exam topics (wording condensed). Cisco notes
related topics beyond these guidelines may appear on any exam delivery.*
