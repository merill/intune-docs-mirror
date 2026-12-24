---
title: Microsoft Tunnel deployment documentation - Microsoft Intune | Microsoft Learn
description: Plan, deploy, and manage Microsoft Tunnel Gateway with tutorials for architecture, certificates, clients, troubleshooting, and monitoring.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/
platformId: d1524a68-b448-0e32-40c8-0c1405579679
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: landing
summary: Plan, deploy, and manage Microsoft Tunnel Gateway. Follow deployment tutorials or find guidance for certificates, clients, troubleshooting, and monitoring.
schema: Landing
author: CharlotteChristenson-MSFT
ms.author: cchristenson
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.reviewer: ochukwunyere
ms.subservice: protect
ms.topic: landing-page
ms.date: 2026-12-16T00:00:00Z
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-generated
document_id: e821617b-831f-d32e-6d0f-50281e3b1145
document_version_independent_id: e821617b-831f-d32e-6d0f-50281e3b1145
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/index.yml
site_name: Docs
depot_name: MSDN.memdocs
toc_rel: ../../toc.json
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/index
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/index.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/index.yml
---

# Microsoft Tunnel deployment documentation

Plan, deploy, and manage Microsoft Tunnel Gateway. Follow deployment tutorials or find guidance for certificates, clients, troubleshooting, and monitoring.

## Plan architecture and proxies

### Tutorial

- [Tutorial: Plan Microsoft Tunnel architecture and proxies](tutorial-deployment-01-architecture-proxies)
- [Overview](tutorial-deployment-01-architecture-proxies#source-overview)
- [Online documentation references](tutorial-deployment-01-architecture-proxies#source-online-documentation-references)
- [Architecture](tutorial-deployment-01-architecture-proxies#source-architecture)
- [Tunnel components](tutorial-deployment-01-architecture-proxies#source-tunnel-components)
- [Tunnel actions](tutorial-deployment-01-architecture-proxies#source-tunnel-actions)
- [Additional authentication and authorization details](tutorial-deployment-01-architecture-proxies#source-additional-authentication-and-authorization-details)
- [Proxy notes](tutorial-deployment-01-architecture-proxies#source-proxy-notes)

## Plan servers and certificates

### Tutorial

- [Tutorial: Plan Microsoft Tunnel servers and certificates](tutorial-deployment-02-planning-certificates)
- [Planning](tutorial-deployment-02-planning-certificates#source-planning)
- [Linux distributions](tutorial-deployment-02-planning-certificates#source-linux-distributions)
- [RHEL and Ubuntu life cycle reference](tutorial-deployment-02-planning-certificates#source-rhel-and-ubuntu-life-cycle-reference)
- [PKI certificates](tutorial-deployment-02-planning-certificates#source-pki-certificates)
- [TLS certificate template configuration and issuance by an on-premises enterprise Microsoft CA](tutorial-deployment-02-planning-certificates#source-page13)
- [TLS certificate guidance for MTG servers behind a load balancer](tutorial-deployment-02-planning-certificates#source-tls-certificate-guidance-for-mtg-servers-behind-a-load-balancer)

## Deploy single-server and highly available sites

### Tutorial

- [Tutorial: Plan a highly available Microsoft Tunnel deployment](tutorial-deployment-03-high-availability)
- [Tutorial: Deploy a single Microsoft Tunnel server](tutorial-deployment-04-single-server)
- [High availability](tutorial-deployment-03-high-availability#source-high-availability)
- [Supported Azure technologies for MTG load balancing configuration](tutorial-deployment-03-high-availability#source-supported-azure-technologies-for-mtg-load-balancing-configuration)
- [General load balancing recommendations for on-premises scenarios](tutorial-deployment-03-high-availability#source-general-load-balancing-recommendations-for-on-premises-scenarios.)
- [General recommendations for network devices on-premises scenarios](tutorial-deployment-03-high-availability#source-general-recommendations-for-network-devices-on-premises-scenarios.)
- [ExpressRoute](tutorial-deployment-03-high-availability#source-express-route)
- [Tunnel client profile](tutorial-deployment-03-high-availability#source-tunnel-client-profile)
- [Installation overview](tutorial-deployment-03-high-availability#source-installation-overview)
- [Simple deployment outline](tutorial-deployment-03-high-availability#source-simple-deployment-outline)

### Tutorial

- [Advanced deployment outline - using Azure Network Load Balancer](tutorial-deployment-03-high-availability#source-advanced-deployment-outline-using-azure-network-load-balancer)
- [Simple deployment](tutorial-deployment-04-single-server#source-simple-deployment)
- [Architecture](tutorial-deployment-04-single-server#source-architecture-1)
- [Create a DNS record for the MS tunnel gateway server](tutorial-deployment-04-single-server#source-create-a-dns-record-for-the-ms-tunnel-gateway-server)
- [Configure the firewall to allow external traffic to reach the MTG server](tutorial-deployment-04-single-server#source-configure-the-firewall-to-allow-external-traffic-to-reach-the-mtg-server)
- [Create the TLS certificate for the MTG server](tutorial-deployment-04-single-server#source-create-the-tls-certificate-for-the-mtg-server)
- [Configure MTG service in Microsoft Intune admin center](tutorial-deployment-04-single-server#source-configure-mtg-service-in-microsoft-intune-admin-center)
- [Provision a Linux server to host Microsoft Tunnel: Create a RHEL 9.4 with podman](tutorial-deployment-04-single-server#source-provision-a-linux-server-to-host-microsoft-tunnel-create-a-rhel-9.4-with-podman)
- [Install Microsoft Tunnel Gateway on RHEL 9.4 VM](tutorial-deployment-04-single-server#source-install-microsoft-tunnel-gateway-on-rhel-9.4-vm)

## Connect mobile clients

### Tutorial

- [Tutorial: Connect Android and iOS apps to Microsoft Tunnel](tutorial-deployment-05-simple-clients)
- [Tutorial: Configure Microsoft Tunnel client scenarios](tutorial-deployment-11-client-scenarios)
- [Configure the client side for MDM tunnel scenario](tutorial-deployment-05-simple-clients#source-configure-the-client-side-for-mdm-tunnel-scenario)
- [End-user experience when connecting on Tunnel for MDM scenario - Android](tutorial-deployment-05-simple-clients#source-end-user-experience-when-connecting-on-tunnel-for-mdm-scenario-android)
- [Configure the client side for MAM tunnel scenario - iOS](tutorial-deployment-05-simple-clients#source-configure-the-client-side-for-mam-tunnel-scenario---ios)
- [End-user experience when connecting on Tunnel for MAM scenario - iOS](tutorial-deployment-05-simple-clients#source-end-user-experience-when-connecting-on-tunnel-for-mam-scenario-ios)
- [Configuring client devices](tutorial-deployment-11-client-scenarios#source-configuring-client-devices)
- [Specific scenarios and key configuration insights](tutorial-deployment-11-client-scenarios#source-specific-scenarios-and-key-configuration-insights)
- [Microsoft Tunnel for MAM](tutorial-deployment-11-client-scenarios#source-microsoft-tunnel-for-mam)

## Configure Azure networking and load balancing

### Tutorial

- [Tutorial: Create Microsoft Tunnel servers and networks in Azure](tutorial-deployment-06-azure-network)
- [Tutorial: Configure Azure Load Balancer for Microsoft Tunnel](tutorial-deployment-07-azure-load-balancer)
- [Advanced deployment](tutorial-deployment-06-azure-network#source-advanced-deployment)
- [Architecture](tutorial-deployment-06-azure-network#source-architecture-2)
- [Resource group](tutorial-deployment-06-azure-network#source-resource-group)
- [Virtual network](tutorial-deployment-06-azure-network#source-virtual-network)
- [Provision Linux RHEL 9.4 VMs](tutorial-deployment-06-azure-network#source-provision-linux-rhel-9.4-vms)
- [Provision a second NIC](tutorial-deployment-06-azure-network#source-provision-a-second-nic)
- [Add inbound security rule](tutorial-deployment-06-azure-network#source-add-inbound-security-rule)
- [Provision a load balancer in Microsoft Azure](tutorial-deployment-07-azure-load-balancer#source-provision-a-load-balancer-in-microsoft-azure)

### Tutorial

- [Create a TLS certificate for MTG server](tutorial-deployment-07-azure-load-balancer#source-create-a-tls-certificate-for-mtg-server)
- [Configure MTG service in Microsoft Intune admin center](tutorial-deployment-07-azure-load-balancer#source-configure-mtg-service-in-microsoft-intune-admin-center-1)

## Install highly available gateways

### Tutorial

- [Tutorial: Install highly available Microsoft Tunnel gateways](tutorial-deployment-08-advanced-gateway)
- [Connecting to the Linux VM over SSH](tutorial-deployment-08-advanced-gateway#source-connecting-to-the-linux-vm-over-ssh)
- [Configure network settings for the VMs](tutorial-deployment-08-advanced-gateway#source-configure-network-settings-for-the-vms)
- [Install Podman](tutorial-deployment-08-advanced-gateway#source-install-podman)
- [Copy TLS certificate for MTG](tutorial-deployment-08-advanced-gateway#source-copy-tls-certificate-for-mtg)
- [Install MTG container on Azure VMs](tutorial-deployment-08-advanced-gateway#source-install-mtg-container-on-azure-vms)
- [Use Conditional Access with MTG](tutorial-deployment-08-advanced-gateway#source-use-conditional-access-with-mtg)
- [Configure the client side for MDM Tunnel scenario](tutorial-deployment-08-advanced-gateway#source-configure-the-client-side-for-mdm-tunnel-scenario-1)
- [End-user experience when connecting on Tunnel for MDM scenarios - Android](tutorial-deployment-08-advanced-gateway#source-end-user-experience-when-connecting-on-tunnel-for-mdm-scenarios-android)

## Configure advanced server settings

### Tutorial

- [Tutorial: Configure rootless Microsoft Tunnel and IP bans](tutorial-deployment-09-rootless-ip-ban)
- [Tutorial: Configure Microsoft Tunnel settings and silent installation](tutorial-deployment-10-advanced-silent-install)
- [Install MTG server in rootless mode](tutorial-deployment-09-rootless-ip-ban#source-install-mtg-server-in-rootless-mode)
- [IP-Ban system](tutorial-deployment-09-rootless-ip-ban#source-ip-ban-system)
- [Deploy custom server configuration settings](tutorial-deployment-10-advanced-silent-install#source-deploy-custom-server-configuration-settings)
- [Silent reinstallation of MTG](tutorial-deployment-10-advanced-silent-install#source-silent-reinstallation-of-mtg)
- [Silent installation of MTG](tutorial-deployment-10-advanced-silent-install#source-silent-installation-of-mtg)

## Troubleshoot connections

### Tutorial

- [Tutorial: Troubleshoot Microsoft Tunnel connections](tutorial-deployment-12-troubleshoot)
- [Troubleshooting - networking, client app logs and more](tutorial-deployment-12-troubleshoot#source-troubleshooting-networking-client-app-logs-and-more)
- [General Linux server host scenarios](tutorial-deployment-12-troubleshoot#source-general-linux-server-host-scenarios)
- [Client-side logs](tutorial-deployment-12-troubleshoot#source-client-side-logs)
- [Collect crash reports for iOS MAM Tunnel](tutorial-deployment-12-troubleshoot#source-collect-crash-reports-for-ios-mam-tunnel)

## Monitor gateway health

### Tutorial

- [Tutorial: Monitor Microsoft Tunnel health with Power Automate](tutorial-deployment-13-health-alerts)
- [Operations](tutorial-deployment-13-health-alerts#source-operations)
- [Monitoring](tutorial-deployment-13-health-alerts#source-monitoring)
- [Monitor Microsoft Tunnel Gateway servers health with Power Automate](tutorial-deployment-13-health-alerts#source-monitor-microsoft-tunnel-gateway-servers-health-with-power-automate)

## Collect and analyze logs

### Tutorial

- [Tutorial: Collect and interpret Microsoft Tunnel logs](tutorial-deployment-14-logging)
- [Tutorial: Collect Microsoft Tunnel logs with Azure Monitor](tutorial-deployment-15-azure-monitor)
- [Logging](tutorial-deployment-14-logging#source-logging)
- [Using Azure Monitor](tutorial-deployment-15-azure-monitor#source-using-azure-monitor)