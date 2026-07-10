# CCNP ENCOR 350-401 Study Notes (v1.2 Blueprint)

Topic-by-topic study notes and labs for the Cisco ENCOR 350-401 exam, organised
around the **v1.2 exam blueprint** (live since 19 March 2026). One markdown page
per blueprint topic. Wireless is excluded, as v1.2 removed it from the exam.

**Exam:** 120 minutes | Core exam for CCNP Enterprise, written qualifier for CCIE Enterprise
**Resources:** Jeremy's IT Lab (YouTube), *ENCOR 350-401 Official Cert Guide, 2nd
Edition*, supplementary video training, Cisco U / DevNet for newer v1.2 topics.
Practice exams: Boson ExSim-Max.

Verb depth guide: **describe** = concepts, **configure & verify** = lab it,
**troubleshoot** = fix a broken one.

---

## 1.0 Architecture — 15%

### 1.1 Enterprise design principles
- [ ] [2-tier, 3-tier, fabric, cloud design](./1-architecture/enterprise-design.md)
- [ ] [High availability: redundancy, FHRP, SSO](./1-architecture/high-availability.md)

### 1.2 Catalyst SD-WAN
- [ ] [Control/data plane elements, benefits & limitations](./1-architecture/catalyst-sdwan.md)

### 1.3 SD-Access
- [ ] [Control/data plane elements, traditional campus interop](./1-architecture/sd-access.md)

### 1.4 QoS
- [ ] [Interpret QoS configurations](./1-architecture/qos-interpretation.md)

---

## 2.0 Virtualization — 10%

### 2.1 Device virtualization (describe)
- [ ] [Hypervisors (type 1/2), VMs, virtual switching](./2-virtualization/hypervisors-vms-vswitching.md)

### 2.2 Data path virtualization (configure & verify)
- [ ] [VRF](./2-virtualization/vrf.md)
- [ ] [GRE and IPsec tunneling](./2-virtualization/gre-ipsec.md)

### 2.3 Network virtualization (describe)
- [ ] [LISP](./2-virtualization/lisp.md)
- [ ] [VXLAN](./2-virtualization/vxlan.md)

---

## 3.0 Infrastructure — 30%

### 3.1 Layer 2
- [ ] [Troubleshoot 802.1Q trunking (static & dynamic)](./3-infrastructure/3.1-layer2/8021q-trunking.md)
- [ ] [Troubleshoot EtherChannels (static & dynamic)](./3-infrastructure/3.1-layer2/etherchannel.md)
- [ ] [Configure & verify RSTP and MST](./3-infrastructure/3.1-layer2/stp-rstp-mst.md)
- [ ] [STP enhancements: root guard, BPDU guard](./3-infrastructure/3.1-layer2/stp-enhancements.md)

### 3.2 Layer 3
- [ ] [EIGRP vs OSPF: metrics, path selection, area types](./3-infrastructure/3.2-layer3/eigrp-vs-ospf.md)
- [ ] [OSPFv2/v3: multi-area, summarization, filtering, network types](./3-infrastructure/3.2-layer3/ospfv2-v3.md)
- [ ] [eBGP: neighbors, best path selection](./3-infrastructure/3.2-layer3/ebgp.md)
- [ ] [Policy-based routing](./3-infrastructure/3.2-layer3/policy-based-routing.md)

### 3.3 IP Services
- [ ] [NTP and PTP](./3-infrastructure/3.3-ip-services/ntp-ptp.md)
- [ ] [NAT/PAT](./3-infrastructure/3.3-ip-services/nat-pat.md)
- [ ] [HSRP, VRRP](./3-infrastructure/3.3-ip-services/fhrp-hsrp-vrrp.md)
- [ ] [Multicast: RPF, PIM-SM, IGMP v2/v3, SSM, bidir, MSDP](./3-infrastructure/3.3-ip-services/multicast.md)

---

## 4.0 Network Assurance — 10%

- [ ] [Diagnostics: debug, traceroute, ping, SNMP, syslog](./4-network-assurance/diagnostics.md)
- [ ] [Flexible NetFlow](./4-network-assurance/flexible-netflow.md)
- [ ] [SPAN / RSPAN / ERSPAN](./4-network-assurance/span-rspan-erspan.md)
- [ ] [IP SLA](./4-network-assurance/ip-sla.md)
- [ ] [Catalyst Center: traditional and AI-powered workflows](./4-network-assurance/catalyst-center.md)
- [ ] [NETCONF and RESTCONF](./4-network-assurance/netconf-restconf.md)

---

## 5.0 Security — 20%

- [ ] [Device access control: lines, local auth, AAA](./5-security/device-access-aaa.md)
- [ ] [ACLs](./5-security/acls.md)
- [ ] [CoPP](./5-security/copp.md)
- [ ] [REST API security](./5-security/rest-api-security.md)
- [ ] [Security design: threat defense, endpoint, NGFW, TrustSec, MACsec](./5-security/security-design.md)

---

## 6.0 Automation and AI — 15%

- [ ] [Python components and scripts](./6-automation-ai/python-basics.md)
- [ ] [JSON](./6-automation-ai/json.md)
- [ ] [YANG](./6-automation-ai/yang.md)
- [ ] [Catalyst Center & SD-WAN Manager APIs](./6-automation-ai/controller-apis.md)
- [ ] [REST response codes and payloads](./6-automation-ai/rest-response-codes.md)
- [ ] [EEM applets](./6-automation-ai/eem.md)
- [ ] [Agent vs agentless orchestration](./6-automation-ai/orchestration.md)

---

## Labs
Lab topologies and configs live in [`labs/`](./labs/). See also my
[Hybrid Network Observability Lab](https://github.com/omarx10850/nms-lab-pi) for the production-style
monitoring project.

*Blueprint source: Cisco 350-401 ENCOR v1.2 exam topics (condensed). The exam may
include related topics beyond these guidelines.*
