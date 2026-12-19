# Security and monitoring

## Implemented in the lab

- Functional VLANs with an unused native/parking VLAN and redundant access uplinks.
- Rapid PVST+ with edge-port protection, VRRP and LACP redundancy.
- Routed core port-channels, OSPF and ECMP.
- Stateful pfSense firewall pair with DMZ access policy, outbound NAT and CARP failover, plus pfsync and configuration synchronization.
- Centralized switch and firewall syslog, SNMP polling and Universal Forwarder telemetry in Splunk.
- Dashboard panels track link state, traffic, packet loss, latency and agent health.

## Revised Stage 5 firewall policy — 19 December 2026

| Flow | Latest policy |
|---|---|
| Campus (10.0.0.0/8) → DMZ (10.30.10.0/24) | Allow and log; replaces the Production-only restriction |
| Simulated outside → DMZ server | Allow and log using 1:1 NAT from WAN CARP VIP 192.168.181.110 (VHID 4) to 10.30.10.10 |
| DMZ → firewall (self) | Allow ICMP for lab gateway checks |
| New IPv4 DMZ → campus traffic | Explicit block and log before the allow rule |
| DMZ → non-campus destinations | Allow under the lab internet rule |
| WAN → campus | No inbound campus allow rule in the supplied configuration |

The firewall XMLs contain matching filter rules and a fourth CARP VIP on each firewall (FW1 skew 0, FW2 skew 100). The updated report documents permitted Administration-to-DMZ traffic and blocked DMZ-to-campus attempts in Splunk. The original screenshot documenting blocked Administration-to-DMZ traffic is historical, not the current policy. See the [updated firewall settings](../project04/configs/stage5/FW1_FW2_pfSense_settings.txt).

## Limitations and future work

SNMPv2c is a lab mechanism, not encrypted monitoring; use SNMPv3 in production. Interdepartmental ACLs, additional access-layer protections, automated Splunk notifications, IDS/IPS, VPN and NTP are proposed enhancements, not completed features. Management access on the lab WAN is deliberately constrained to the lab subnet; do not expose administrative interfaces to the public internet. The WAN-to-DMZ rule allows all IPv4 protocols for the lab, and the DMZ rule allows non-campus destinations; neither should be treated as production least-privilege policy. Limit the published WAN rule to necessary service ports, restrict DMZ egress and management access, remove unnecessary default LAN rules, and validate IPv6 policies before real deployment. The outside test targets a private VMware NAT address, not an Internet-routable public address. The fourth VIP appears in both updated configurations; its specific failover behavior requires a dedicated test because the original failover evidence covers three VIPs. The central SIEM and individual endpoint access links have not been demonstrated to be highly available. The tests measure ICMP behavior rather than persistent application-session continuity.

Use an isolated lab and unique credentials. Do not publish vendor images, private keys, account passwords, student IDs or raw configuration backups containing real secrets.

Source: revised graduation report, Chapters 5–7, and updated FW1/FW2 reference configurations (19 December 2026).
