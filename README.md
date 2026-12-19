# Fault-Tolerant Manufacturing Campus Network & Splunk SIEM

A collaborative graduation project at Al-Ahliyya Amman University, demonstrating enterprise campus design, high availability, firewall policy and centralized monitoring in an EVE-NG laboratory.

## At a glance

| Metric | Project scope |
|---|---|
| Campus | Three-tier hierarchy, two distribution blocks |
| Switching | 11 Arista vEOS-lab switches |
| Edge security | 2 pfSense firewalls, CARP, pfsync, DMZ, NAT |
| Segmentation | 7 functional VLANs plus an unused native/parking VLAN |
| Monitoring | Splunk Enterprise, syslog, SNMP, Universal Forwarder |
| Verification | 30/30 tests documented as passed in the revised report |

## Architecture

### EVE-NG implementation

![Three-tier manufacturing campus topology in EVE-NG](Campus-Network-Topology.png)

*Actual lab topology, including redundant firewall, core, distribution and access layers. The far-right endpoint is partially cropped in this screenshot.*

### Logical topology

```mermaid
flowchart TD
    WAN[Lab WAN]
    F1[pfSense FW1]
    F2[pfSense FW2]
    DMZ[DMZ server]
    C1[Core C1]
    C2[Core C2]
    D1[Distribution D1]
    D2[Distribution D2]
    D3[Distribution D3]
    D4[Distribution D4]
    WAN --- F1 & F2
    F1 --- F2
    F1 & F2 --- DMZ
    F1 & F2 --- C1 & C2
    C1 --- C2
    C1 & C2 --- D1 & D2 & D3 & D4
    D1 --- D2
    D3 --- D4
    D1 & D2 --- A1[Access A1] & A2[Access A2] & A3[Access A3]
    D3 & D4 --- A4[Access A4] & A5[Access A5]
```

Simplified logical diagram: physical port-channel members, shared transit segments, endpoint links and external VM bridges are omitted.

## Technical implementation

- VLANs, 802.1Q trunks and SVI-based routing.
- Rapid PVST+ root split aligned with VRRP gateway roles; redundant LACP port-channels.
- Routed core connectivity with OSPF area 0 and equal-cost multipath.
- Stateful pfSense firewall policies with redundant virtual IPs, state synchronization, configuration synchronization, and updated campus/DMZ access policies with 1:1 NAT.
- Splunk Enterprise dashboards, switch and firewall syslog, SNMP counters, Bash-based path probes and Universal Forwarder telemetry.

## Documented failover results

| Scenario | Observed result |
|---|---|
| Distribution port-channel member removal | 0/61 pings lost |
| Distribution switch stopped | 3 pings lost (~3 seconds) |
| Core port-channel member removal | 0/59 pings lost |
| Core switch stopped | 2 pings lost |
| Primary firewall stopped | 2 pings lost per tested host |
| Campus-to-DMZ (Production and Administration tested) | 5/5 replies each |
| Simulated outside host to DMZ via 1:1 NAT | 4/4 replies (T30) |
| DMZ-to-campus test | Blocked |
| Expanded network monitoring | 11/11 switches polled |

Results are from the project team's documented lab tests, not an independently rerun benchmark.

## Implementation and testing evidence

### Splunk monitoring dashboard

![Splunk dashboard showing network monitoring](Splunk-Monitoring-Dashboard.png)

The captured dashboard shows 11/11 switches polled, one connected forwarder and 0% measured Production-to-QC packet loss in the displayed monitoring window. A link-down event and port-channel traffic counters are also visible.

### pfSense high availability

![CARP master and backup roles](pfSense-CARP-High-Availability.png)

Historical normal-operation snapshot: FW1 is MASTER and FW2 is BACKUP for the original WAN, LAN and DMZ virtual IPs. The revised configuration adds a fourth CARP VIP on the simulated WAN.

### Firewall policy enforcement and SIEM logging

![Blocked firewall traffic recorded in Splunk](Splunk-Firewall-Block-Events.png)

This screenshot records the **original** Production-only DMZ policy, under which Administration-to-DMZ traffic was blocked. The revised policy allows all campus departments to reach the DMZ and explicitly blocks and logs new IPv4 DMZ-to-campus connections. The revised report documents both the new allowed Administration-to-DMZ flow and the blocked DMZ-to-campus flow.

### Firewall failover test

![Continuous ping results during firewall failover](Firewall-Failover-Test.png)

The Production endpoint and DMZ host each show two missed ping replies followed by successful replies. The original report identifies this as the primary-firewall failover test (T28). This evidence covers the original three VIPs; failover of the newly added fourth VIP should be tested separately.

## Firewall policy update — 19 December 2026

The revised Stage 5 policy allows all campus departments to reach the DMZ, publishes the DMZ server via a fourth CARP VIP and 1:1 NAT on the private simulated WAN, and explicitly blocks and logs new IPv4 DMZ-to-campus traffic. The revised report adds test T30 for outside-to-DMZ reachability and updates T24–T27. The WAN rule allows all IPv4 protocols in the isolated lab; production deployments should restrict it to required service ports. See the [security notes](docs/security.md) for details.

## Documentation

- [Network architecture and addressing](docs/architecture.md)
- [Verification matrix — 30 tests](docs/verification.md)
- [Security controls and limitations](docs/security.md)
- [Reproduction and setup guide](docs/setup.md)

## Download and reproduce the lab

- [Manufacturing Campus Lab — source code and EVE-NG topology (ZIP)](Manufacturing-Campus-Lab-Portfolio.zip)

The updated Stage 5 reference files are also available separately:

- [Stage 5 README](project04/README_STAGE5.txt)
- [FW1 reference configuration](project04/configs/stage5/config-FW1.xml)
- [FW2 reference configuration](project04/configs/stage5/config-FW2.xml)
- [Firewall settings and change log](project04/configs/stage5/FW1_FW2_pfSense_settings.txt)

1. Open the ZIP file link and select GitHub's download option, then extract the archive locally. Use the four updated reference files above in place of their counterparts in the extracted `project04` folder if the archive is the earlier revision. The separately published reference files are authoritative for the 19 December firewall update.
2. Obtain authorized Arista vEOS-lab, pfSense and other required images separately; they are not included.
3. Import the EVE-NG topology. Apply the supplied switch configuration stages and configure the firewall pair using the reference configurations.
4. Replace credential placeholders with unique lab-only values and recreate any required local certificates. Configure the external Ubuntu Splunk server and agent bridges for your own environment.
5. Follow the [setup guide](docs/setup.md) and [verification matrix](docs/verification.md).

The archive contains the project configurations, scripts, dashboards and topology, rather than a preconfigured virtual machine image. The topology has no embedded startup configurations. The full lab has not been independently rerun from this portfolio bundle.

## Project scope and limitations

This is an academic virtual laboratory, not a production deployment. SNMPv3, interdepartmental ACLs, automated Splunk alerting, IDS/IPS and VPN integration are future work. ICMP failover tests do not establish an application availability SLA. See the security notes for details.

## Contributions

Four-person graduation project team; members collaborated on design, implementation, monitoring, testing and documentation.

- Eyad Mahmoud Iskandarani
- Tareq Ziad Mousa
- Mohammad Majed Mousa
- Jawad Qasem Hasan

Student identification numbers and original academic report are intentionally omitted. No proprietary VM images are distributed.
