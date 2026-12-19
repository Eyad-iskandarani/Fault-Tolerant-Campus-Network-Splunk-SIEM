# Verification and results

The revised report (19 December 2026) records 30/30 passing tests. The original report recorded 29 tests; T30 is new and T24–T27 reflect the updated DMZ policy. This is a transcription/summary of team-reported results; the lab has not been independently rerun by the portfolio editor.

| ID | Test | Documented result |
|---|---|---|
| T1 | VLAN configuration | Pass |
| T2 | 802.1Q trunks | Pass |
| T3 | SVIs and routing | Seven block-1 SVIs up |
| T4 | Same-VLAN connectivity | Pass |
| T5 | Inter-VLAN connectivity | Pass |
| T6 | STP root selection | Intended root split |
| T7 | STP on access uplinks | Intended root/alternate roles |
| T8 | EtherChannel | Both members bundled |
| T9 | Distribution member removal | 0/61 pings lost; agent 0% loss |
| T10 | VRRP roles | Intended master split |
| T11 | Gateway failover | 3 pings lost (~3 s) |
| T12 | Access uplink failover | Alternate path used |
| T13 | Syslog | Events from all five initial switches |
| T14 | SNMP | All five initial switches polled |
| T15 | Agent | Probe data available |
| T16 | OSPF neighbors | Five FULL neighbors on C1 |
| T17 | ECMP | Two equal routes toward other block |
| T18 | Cross-block connectivity | Pass |
| T19 | Core member removal | 0/59 pings lost; adjacency stayed FULL |
| T20 | Core switch failure | 2 pings lost |
| T21 | Expanded monitoring | 11/11 switches polled |
| T22 | Internet/DNS via firewall | Pass |
| T23 | Production to DMZ | 5/5 replies |
| T24 | Administration to DMZ | 5/5 replies; permitted by revised campus rule |
| T25 | DMZ isolation | Gateway and internet each 5/5 replies; new DMZ-to-campus traffic blocked |
| T26 | Firewall events in Splunk | DMZ-to-campus block and Administration-to-DMZ pass events visible |
| T27 | HA synchronization | Rules, NAT and VIPs synchronized; fourth VIP present in both supplied XMLs |
| T28 | Primary firewall failure | 2 pings lost per tested host (original three VIPs) |
| T29 | Firewall recovery | Primary/backup roles restored |
| T30 | Simulated outside to DMZ via 1:1 NAT | 4/4 replies (TTL 63) |

## Reproduction checks

Inspect VLANs, trunk status, spanning tree, port-channel membership, VRRP, OSPF neighbors and routing tables. Run continuous pings between Production and QC, between blocks and toward the internet. In the isolated lab, remove one member link and then separately stop the active device. Restore each component before the next test. Correlate the observed events with the Splunk dashboard and firewall status.

After applying the revised firewall policy, verify campus-to-DMZ reachability, outside-to-DMZ through the private lab WAN VIP, the explicit logged DMZ-to-campus denial and synchronization on FW2. Re-test failover specifically for the additional fourth VIP; the earlier failover screenshots only demonstrate the original three VIPs. The original blocked Administration-to-DMZ screenshot is retained as historical evidence.

These tests demonstrate ICMP continuity and policy outcomes in the tested scenarios, not a production SLA, throughput benchmark or verified survival of every application session.

Source: revised graduation report, Chapter 6, Table 6.2 and Stage 5 settings (19 December 2026).
