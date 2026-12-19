# Reproduction guide

Download and extract the [source and topology archive](../Manufacturing-Campus-Lab-Portfolio.zip) before following this guide. Use the [updated Stage 5 settings](../project04/configs/stage5/FW1_FW2_pfSense_settings.txt), [Stage 5 README](../project04/README_STAGE5.txt), [FW1 XML](../project04/configs/stage5/config-FW1.xml) and [FW2 XML](../project04/configs/stage5/config-FW2.xml) to supersede the corresponding files if your archive is the original revision.

## Prerequisites

- EVE-NG Community 6.2 (original lab version: 6.2.0-4)
- Arista vEOS-lab 4.32.11M, obtained through authorized vendor channels
- pfSense CE 2.7.2
- Ubuntu Server 24.04 LTS; Splunk Enterprise and Universal Forwarder 10.6.1
- VMware Workstation or equivalent supported virtualization; original lab used a 32 GB RAM host with hardware virtualization and KSM.

## Bring up the lab

1. Obtain licensed/authorized images separately. Images are not distributed here.
2. Import the exported EVE-NG topology and connect the two external Ubuntu VMs to the appropriate lab networks.
3. Apply base switch configurations, Stage 4 additions/new devices and final Stage 5 core/firewall settings in order. The topology export does not contain saved startup configurations.
4. Configure the VPCS hosts using the supplied address files. Review interface names and VM bridges for your host.
5. Configure the firewall pair, DMZ, NAT and HA synchronization, including the fourth CARP VIP and 1:1 NAT for the DMZ server. Use the revised campus access and logged DMZ-to-campus block rules in the Stage 5 settings. Recreate administrative credentials and certificates locally; supplied firewall backups are sanitized reference material, not turnkey restores.
6. Install/configure Splunk and the agent, apply the included app, inputs and dashboard, and adjust lab credentials and local paths.
7. Follow the verification matrix and confirm all expected routes, gateway roles and log feeds.

The original scripts target specific versions and lab IPs. Review them before executing, especially privileged installation commands. No production deployment or independent full execution is claimed.

Source: original report, Chapter 5 and appendices; source archive.
