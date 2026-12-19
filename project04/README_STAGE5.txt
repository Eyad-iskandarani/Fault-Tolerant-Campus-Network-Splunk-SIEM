=====================================================================
 PROJECT 04 - STAGE 5: FIREWALL PAIR (pfSense + CARP) AND DMZ
=====================================================================
configs/stage5/C1.txt, C2.txt              complete core configs (Stages 4-5)
configs/stage5/C1_stage5_additions.txt     only the Stage 5 commands for C1
configs/stage5/C2_stage5_additions.txt     only the Stage 5 commands for C2
configs/stage5/FW1_FW2_pfSense_settings.txt every pfSense setting, rules and tests
configs/stage5/DMZ-SRV_VPCS.txt            DMZ server address
configs/stage5/config-FW1.xml / config-FW2.xml  pfSense XML backups of 19 Dec 2026 (private key,
                                           admin password hash, HA sync and CARP passwords
                                           removed; for reading, not for restore)
splunk/stage5/firewall_blocked_traffic.spl  search used by the dashboard panel
The dashboard XML now has the "Firewall - Blocked Traffic" panel.

DMZ UPDATE (19 Dec 2026)
The DMZ now follows the standard model required by the supervisor: every campus
department and the outside network can reach the DMZ, while the DMZ cannot open
connections into the campus (blocked and logged to Splunk). The DMZ server is
published on 192.168.181.110 (CARP VIP, VHID 4) with 1:1 NAT to 10.30.10.10.
Details and the new tests are in configs/stage5/FW1_FW2_pfSense_settings.txt.
