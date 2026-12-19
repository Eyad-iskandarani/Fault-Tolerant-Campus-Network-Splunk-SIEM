# Network architecture

This virtual manufacturing campus was built collaboratively in EVE-NG with Arista vEOS-lab. Two core switches (C1–C2), four distribution switches (D1–D4) and five access switches (A1–A5) form two distribution blocks. Each access switch has redundant distribution uplinks; every distribution switch connects to both core switches using two-member routed LACP port-channels. Two pfSense firewalls protect the edge and a DMZ.

## Segmentation and addressing

| VLAN | Function | Block 1 | Block 2 |
|---|---|---|---|
| 10 | Production | 10.10.10.0/24 | 10.20.10.0/24 |
| 20 | Quality control | 10.10.20.0/24 | 10.20.20.0/24 |
| 30 | Engineering | 10.10.30.0/24 | 10.20.30.0/24 |
| 40 | Warehouse | 10.10.40.0/24 | 10.20.40.0/24 |
| 50 | Administration | 10.10.50.0/24 | 10.20.50.0/24 |
| 60 | SIEM monitoring | 10.10.60.0/24 | 10.20.60.0/24 |
| 99 | Management | 10.10.99.0/24 | 10.20.99.0/24 |
| 999 | Unused native/parking | Not routed | Not routed |

The VRRP virtual gateway is .1; distribution SVIs use .2 and .3. In each block, STP root and VRRP master are aligned: the first distribution switch serves VLANs 10/30/50/99, the second serves 20/40/60. The distribution peers share Po1 (LACP). OSPF area 0 and ECMP connect blocks through routed core links; VLANs do not extend across the core.

## Edge and monitoring

pfSense uses CARP virtual IPs, pfsync and XMLRPC configuration synchronization. The revised 19 December 2026 policy permits all campus departments to reach the DMZ. The IPv4 DMZ-to-campus block is explicit and logged; the DMZ can reach its CARP gateway and the simulated internet. A fourth CARP VIP (VHID 4, 192.168.181.110/24) on the private lab WAN publishes the DMZ server (10.30.10.10) through 1:1 NAT. This is reachability from the simulated outside/VMware NAT network, not public Internet exposure. Outbound NAT provides lab internet access.

Splunk Enterprise collects switch syslog and SNMP counters, firewall syslog, and Linux agent telemetry. The agent measures the Production-to-QC path. VLAN separation alone does not enforce all interdepartmental security policies.

Source: revised graduation report, Chapters 4–5 and Stage 5 configuration files (19 December 2026).
