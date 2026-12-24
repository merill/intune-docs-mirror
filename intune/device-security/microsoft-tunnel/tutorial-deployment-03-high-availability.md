---
title: 'Tutorial: Plan a highly available Microsoft Tunnel deployment - Microsoft Intune | Microsoft Learn'
description: Plan a highly available Microsoft Tunnel deployment. Review load-balancing designs, network requirements, and single-server or Azure deployment sequences.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-03-high-availability
platformId: ecc7e979-f2fe-5f61-c244-fe8fd007f195
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: CharlotteChristenson-MSFT
ms.author: cchristenson
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- sub-infrastructure
ms.reviewer: ochukwunyere
ms.subservice: protect
ms.topic: tutorial
ms.date: 2026-12-18T00:00:00Z
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-generated
document_id: dfdb8116-ca59-d18a-0eef-428f57d57055
document_version_independent_id: dfdb8116-ca59-d18a-0eef-428f57d57055
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-03-high-availability.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-03-high-availability
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-03-high-availability.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-03-high-availability.md
---

# Tutorial: Plan a highly available Microsoft Tunnel deployment - Microsoft Intune

This is part 3 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to plan a highly available Microsoft Tunnel deployment. Review the prerequisites before you begin.

In this tutorial, you:

- Review high-availability and load-balancing designs
- Review network and Tunnel client profile considerations
- Follow the simple and advanced deployment outlines

## Prerequisites

- Review the preceding part: [Tutorial: Plan Microsoft Tunnel servers and certificates](tutorial-deployment-02-planning-certificates).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## High availability

In environments that require a high degree of scalability and availability, the recommendation is to deploy multiple MTG servers in conjunction with a load balancer. By targeting the Microsoft Tunnel site configuration at the public FQDN or IP of the load balancer, client traffic will be distributed across each MTG server that is part of the load balancer’s resource pool. This provides the ability to automatically balance loads across server instances and additionally ensure that if a MTG server is down, clients are automatically redirected to an active server. Load balancers can be implemented in both on-premises and cloud solutions.

The following image is a sample reference architecture for an MTG site, where traffic is distributed between three MTG servers by an Azure Load Balancer running on Azure.

[!\[Screenshot of MTG deployment with multiple servers - Certificate configuration.\](media/deployment-guide/source-p022-image-01.png)
 A diagram of a computer network](media/deployment-guide/source-p022-image-01.png#lightbox)

*Figure 25. MTG deployment with multiple servers - Certificate configuration*

### Supported Azure technologies for MTG load balancing configuration

MTG supports load-balanced configuration. When running servers on Azure VMs, the load-balancing technology must not terminate connections between the client and the MTG servers, as this is a VPN Layer 3 solution rather than an HTTP/HTTPS application. Supported load-balancing options are Azure Load Balancer (session persistence: Client IP) and Azure Traffic Manager. Services such as Azure Application Gateway (Layer 7) and Front Door (Layer 7) are not supported.

For details on the Azure load balancing technologies and their intended functions, refer to the online documentation at: [Load-balancing options - Azure Application Architecture Guide | Microsoft Docs](/en-us/azure/architecture/guide/technology-choices/load-balancing-overview).

In the reference architecture diagram that follows, the administrators have configured an Azure Traffic Manager to allow VPN clients to connect to their closest VPN server based on location. They have configured two Azure endpoints targeted to the “public IP address” resources of the load balancers for the US and Europe. Each of the endpoints is then configured to use Geo-mapping to distribute traffic. Finally, the Tunnel site name is configured to point at the Azure Traffic Manager profile DNS name.

1. The EU client connects to Azure Traffic Manager based on the Tunnel VPN Profile - Tunnel Site name (FQDN) DNS entry.
2. Azure Traffic Manager will look at the client IP address and use geo location to determine the client’s current region, then provide the closest Endpoint (i.e., EU Endpoint in this scenario).
3. The Tunnel client will connect directly to the load balancer in the EU region.

[!\[Screenshot of MTG deployment with Azure Traffic Manager.\](media/deployment-guide/source-p023-image-01.png)
 A screenshot of a computer diagram](media/deployment-guide/source-p023-image-01.png#lightbox)

*Figure 26. MTG deployment with Azure Traffic Manager*

### General load balancing recommendations for on-premises scenarios

Microsoft recommends consulting with your load balancing (LB) vendor for guidance on recommended settings for providing load balancing for VPN services. In general, irrespective of which load balancing solution you select for your MTG deployment, consider:

- It must not terminate connections between the client and MTG.
- LB affinity must be Layer 3 Client IP and port.
- LB must not perform cache management.

### General recommendations for network devices on-premises scenarios

Devices such as firewalls, proxies, and load balancers can help manage and protect communication. When implementing these devices between the VPN client and the MTG, keep the following in mind:

- These devices should not terminate the connection.
- Avoid using Break and Inspect (deep SSL inspection), cache management, or data loss prevention (DLP) on this traffic.
- Use transparent load balancing (client IP passed to MTG server).
- Enable session persistence/affinity (i.e., client IP affinity).
- Evaluate each type of health probe to determine what works best for your solution.
- Do not use Round Robin load balancing, as VPN tunnel client connections are session-based rather than stateless.

Work with the network team to ensure these devices handle MTG-related traffic properly.

Note

[Refer to the Architecture Diagram for reference.](tutorial-deployment-01-architecture-proxies#source-architecture) MS Tunnel client authentication makes use of “certificate pinning”, an online application security technique, originally devised as a means of thwarting man-in-the-middle attacks (MITM), that accepts only authorized (“pinned”) certificates for authentication of client-server connections. Any attempted secure connection requests utilizing certificates other than the pinned certificate are refused. As a result, Tunnel does not support break and inspect functionality for clients.

**Use of firewalls, proxies, load balancers, or any technology that terminates and inspects the client sessions (Refer to D in Architecture diagram) going into** **the MTG are not supported and will cause clients connections to fail. However, you can use “break and inspect” technologies at the Internal proxy server (Refer to F in the Architectural diagram).**

### ExpressRoute

If you plan to deploy MTG in Azure, and the resources you plan to make available are located on-premises, then you will need to use Azure ExpressRoute as a means of providing a network route from MTG servers to the on-premises resources your mobile clients require.

ExpressRoute provides the ability to connect your on-premises infrastructure to Azure through a private circuit via a connectivity provider. Deploying ExpressRoute requires that you work with your connectivity provider to provision the circuit and will allow Azure resources, like MTG VMs, to access your internal private network.

To create an ExpressRoute circuit, follow [Create an Azure ExpressRoute circuit](/en-us/azure/expressroute/expressroute-howto-circuit-portal-resource-manager).

Once the ExpressRoute circuit has been configured you will need to connect the vNets that your MTG servers internal NICs are bound to the ExpressRoute circuit. To create a connection from a vNet to an ExpressRoute circuit follow the guide here: [Connect a virtual network to ExpressRoute circuits using the Azure portal](/en-us/azure/expressroute/expressroute-howto-linkvnet-portal-resource-manager).

Sample diagram of MTG in Azure and ExpressRoute architecture:

[!\[Screenshot of MTG deployment with Azure ExpressRoute.\](media/deployment-guide/source-p025-image-01.png)
 A diagram of a computer network](media/deployment-guide/source-p025-image-01.png#lightbox)

*Figure 27. MTG deployment with Azure ExpressRoute*

### Tunnel client profile

Tunnel client profiles need to be created and deployed to the targeted devices (MDM) or apps (MAM) for the clients to get connected with the MTG.

Check out [create a VPN profile](/en-us/mem/intune/protect/microsoft-tunnel-configure#create-a-vpn-profile) on learn.microsoft.com for instructions on how to deploy a VPN profile for MDM devices. If you're looking for MAM scenarios, you can refer to [Microsoft Tunnel for MAM](/en-us/mem/intune/protect/microsoft-tunnel-mam) for more details, which is also on learn.microsoft.com.

## Installation overview

This guide offers two deployment options for implementing Microsoft Tunnel Gateway:

- Simple Deployment: Utilizes a single Hyper-V VM and a network adapter on-premises.
- Advanced Deployment: Provides high availability with multiple servers, two network adapters, a load balancer, hosted in Microsoft Azure and access evaluation via Conditional Access.

Additionally, other scenarios are available, such as deploying multiple servers on physical machines on-premises. These options will help you get familiar with the deployment process. The guide also includes instructions on configuring the client side for both MDM and MAM scenarios.

Note

For the advanced deployment, we emulate on-premises resources using Azure IaaS VMs. This setup includes an AD Domain Controller, a Certificate Authority, and a Web server (serving as an on-premises resource for access using an iOS or Android device).

Below is an ordered list of tasks to execute to implement both scenarios.

### Simple deployment outline

Use the following task sequence for the single-server deployment:

1. Architecture
2. Create a DNS record for the MTG server
3. Configure the Firewall to allow external traffic to reach the MTG server
4. Create the TLS certificate for the MTG server
5. Configure MTG service in Microsoft Intune console
6. Provision a Linux server to host MTG: Create a RHEL 9.4 VM with Podman
7. Install MTG on RHEL 9.4 VM
8. Configure the client side for MDM tunnel scenario
9. End-user experience when connecting on Tunnel for MDM scenarios – Android
10. Configure the client side for MAM tunnel scenario
11. End-user experience when connecting on Tunnel for MAM scenarios – iOS

### Advanced deployment outline – using Azure Network Load Balancer

Use the following task sequence for the Azure deployment with a load balancer:

1. Architecture
2. Create an Azure Resource Group
3. Create an Azure Virtual Network
4. Provision Linux RHEL 9.4 VMs
5. Provision a second NIC for the VMs
6. Create an inbound security rule
7. Provision a Load Balancer in Microsoft Azure
8. Create the TLS certificate for the MTG server
9. Configure MTG service in Microsoft Intune console
10. Configure network settings for the VMs
11. Install Podman
12. Copy MTG TLS certificate to VMs
13. Install MTG on RHEL 9.4 VMs
14. Use Conditional Access with Microsoft Tunnel in Intune
15. Configure the client side for MDM tunnel scenario
16. End-user experience when connecting on Tunnel for MDM scenarios – Android