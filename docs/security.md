# Security and monitoring

## Implemented in the lab

- Functional VLANs with an unused native/parking VLAN and redundant access uplinks.
- Rapid PVST+ with edge-port protection, VRRP and LACP redundancy.
- Routed core port-channels, OSPF and ECMP.
- Stateful pfSense firewall pair with DMZ access policy, outbound NAT and CARP failover, plus pfsync and configuration synchronization.
- Centralized switch and firewall syslog, SNMP polling and Universal Forwarder telemetry in Splunk.
- Dashboard panels track link state, traffic, packet loss, latency and agent health.

## Limitations and future work

SNMPv2c is a lab mechanism, not encrypted monitoring; use SNMPv3 in production. Interdepartmental ACLs, additional access-layer protections, automated Splunk notifications, IDS/IPS, VPN and NTP are proposed enhancements, not completed features. Management access on the lab WAN is deliberately constrained to the lab subnet; do not expose administrative interfaces to the public internet. The central SIEM and individual endpoint access links have not been demonstrated to be highly available. The tests measure ICMP behavior rather than persistent application-session continuity.

Use an isolated lab and unique credentials. Do not publish vendor images, private keys, account passwords, student IDs or raw configuration backups containing real secrets.

Source: original graduation report, Chapters 5–7.
