# ENCOR v1.2 Study Map: Official blueprint item → Jeremy's IT Lab videos → OCG 2nd Edition chapters

Jeremy's playlist: 71 videos published (July 2026, course in progress).
Book: *CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide, 2nd Ed.*
Numbering below follows the **official v1.2 exam topics**. Note: the book prints
v1.1 numbers internally (e.g. security design appears as 5.5 there; it is 5.4 in v1.2).
OCG wireless chapters 17-21 are skipped entirely (wireless removed in v1.2).

## Foundations (support all of Domain 3)
| Source | Coverage |
|---|---|
| Jeremy 1-4 | Intro, CML setup, Boson NetSim (2-4 optional) |
| Jeremy 5-8 | Layer 2 & Layer 3 forwarding + labs |
| Jeremy 9-10 | ARP + lab |
| Jeremy 11-14 | MTU, TCP MSS + labs |
| Jeremy 15-17 | CEF, dCEF + lab |
| Jeremy 20 | SDM templates |
| OCG Ch 1 | Packet Forwarding |

## 1.0 Architecture (15%)
| Item | Topic | Jeremy videos | OCG chapters |
|---|---|---|---|
| 1.1.a | Enterprise design: 2/3-tier, fabric, cloud | none yet | Ch 22 |
| 1.1.b | HA: redundancy, FHRP, SSO | 18 Switch Stacking, 19 SSO | Ch 22; FHRP detail Ch 15 |
| 1.2.a | SD-WAN control/data plane elements | none yet | Ch 23 |
| 1.2.b | SD-WAN benefits and limitations | none yet | Ch 23 |
| 1.3.a | SD-Access control/data plane elements | none yet | Ch 23 |
| 1.3.b | Traditional campus interop with SD-Access | none yet | Ch 23 |
| 1.4 | Interpret QoS configurations | none yet | Ch 14 |

## 2.0 Virtualization (10%)
| Item | Topic | Jeremy videos | OCG chapters |
|---|---|---|---|
| 2.1.a | Hypervisor type 1 and 2 | none yet | Ch 27 |
| 2.1.b | Virtual machine | none yet | Ch 27 |
| 2.1.c | Virtual switching | none yet | Ch 27 |
| 2.2.a | VRF | 67 VRF-lite | Ch 6 (VRF section) |
| 2.2.b | GRE and IPsec tunneling | none yet | Ch 16 |
| 2.3.a | LISP | none yet | Ch 16 |
| 2.3.b | VXLAN | none yet | Ch 16 |

## 3.0 Infrastructure (30%)
| Item | Topic | Jeremy videos | OCG chapters |
|---|---|---|---|
| 3.1.a | Troubleshoot 802.1Q trunking | 27-28 VLANs, 29-30 DTP, 31-32 VTP (+59 MSTP & VTP) | Ch 5 |
| 3.1.b | Troubleshoot EtherChannels | 60 EtherChannel, 61 PAgP, 62 LACP | Ch 5 |
| 3.1.c | RSTP, MST + root guard, BPDU guard | STP groundwork 33-40; enhancements 43-46; RSTP 47-52; MSTP 53-59; (41-42 context only) | Ch 2, Ch 3, Ch 4 |
| 3.2.a | EIGRP vs OSPF concepts | 64 Dynamic Routing, 65 Route Selection (EIGRP not yet published) | Ch 6, Ch 7, Ch 8 |
| 3.2.b | OSPFv2/v3 multi-area, summarization, filtering | 63 Static Routing (prereq), 66 Summarization, 69-71 OSPF Basics/Adjacencies/Authentication (more coming) | Ch 8, Ch 9, Ch 10 |
| 3.2.c | eBGP neighbors, best path | none yet | Ch 11, Ch 12 |
| 3.2.d | Policy-based routing | 68 PBR | Ch 6 (PBR section) |
| 3.3.a | NTP and PTP | none yet | Ch 15 |
| 3.3.b | NAT/PAT | none yet | Ch 15 |
| 3.3.c | HSRP, VRRP | none yet | Ch 15 |
| 3.3.d | Multicast: RPF, PIM-SM, IGMP v2/v3, SSM, bidir, MSDP | none yet | Ch 13 (top up SSM/bidir/MSDP with current material) |

## 4.0 Network Assurance (10%)
| Item | Topic | Jeremy videos | OCG chapters |
|---|---|---|---|
| 4.1 | Debugs, traceroute, ping, SNMP, syslog | 21-22 ICMP, 23-24 Traceroute, 25-26 Debug | Ch 24 |
| 4.2 | Flexible NetFlow | none yet | Ch 24 |
| 4.3 | SPAN/RSPAN/ERSPAN | none yet | Ch 24 |
| 4.4 | IP SLA | none yet | Ch 24 |
| 4.5 | Catalyst Center (incl. AI workflows) | none yet | Ch 24 (as "DNA Center"; add current AI-workflow material) |
| 4.6 | NETCONF and RESTCONF | none yet | Ch 28 |

## 5.0 Security (20%)
| Item | Topic | Jeremy videos | OCG chapters |
|---|---|---|---|
| 5.1.a | Lines and local user authentication | none yet | Ch 26 |
| 5.1.b | AAA authentication and authorization | none yet | Ch 26 |
| 5.2.a | ACLs | none yet | Ch 26 |
| 5.2.b | CoPP | none yet | Ch 26 |
| 5.3 | REST API security | none yet | Ch 26/28 (check book index; supplement with current material) |
| 5.4.a | Threat defense | none yet | Ch 25 |
| 5.4.b | Endpoint security | none yet | Ch 25 |
| 5.4.c | Next-generation firewall | none yet | Ch 25 |
| 5.4.d | TrustSec and MACsec | none yet | Ch 25 (skip its 802.1X/MAB NAC config: removed in v1.2) |

## 6.0 Automation and Artificial Intelligence (15%)
| Item | Topic | Jeremy videos | OCG chapters |
|---|---|---|---|
| 6.1 | Basic Python components and scripts | none yet | Ch 29 |
| 6.2 | JSON-encoded files | none yet | Ch 28 |
| 6.3 | YANG data modeling principles | none yet | Ch 28 |
| 6.4 | Catalyst Center & SD-WAN Manager APIs | none yet | Ch 28 (older naming; supplement with DevNet) |
| 6.5 | REST response codes and payloads | none yet | Ch 28 |
| 6.6 | EEM applets | none yet | Ch 29 |
| 6.7 | Agent vs agentless orchestration | none yet | Ch 29 (skip Chef/Puppet/Ansible/SaltStack detail: removed in v1.2) |
| — | AI-assisted operations concepts | none yet | Not in book: Cisco U / current material |

## Book parts to skip or de-prioritise
- Part VI Wireless (Ch 17-21): removed in v1.2, skip entirely
- Ch 25 NAC configuration detail (802.1X/MAB/WebAuth): removed in v1.2
- Ch 14 QoS: interpretation depth only
- Ch 30-31: final prep / exam updates, read near exam day
