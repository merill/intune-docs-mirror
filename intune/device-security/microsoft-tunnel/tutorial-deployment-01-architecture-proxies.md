---
title: 'Tutorial: Plan Microsoft Tunnel architecture and proxies - Microsoft Intune | Microsoft Learn'
description: Plan Microsoft Tunnel connectivity for iOS/iPadOS and Android devices. Review gateway components, connection flows, and static or PAC proxy configurations.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-01-architecture-proxies
platformId: fe080141-09ac-00f7-158b-b6305e7780b9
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
document_id: 0aa12835-d37d-9604-48a9-40fbce705ab5
document_version_independent_id: 0aa12835-d37d-9604-48a9-40fbce705ab5
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-01-architecture-proxies.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-01-architecture-proxies
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-01-architecture-proxies.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-01-architecture-proxies.md
---

# Tutorial: Plan Microsoft Tunnel architecture and proxies - Microsoft Intune

This is part 1 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to plan Microsoft Tunnel architecture and proxies. Review the prerequisites before you begin.

In this tutorial, you:

- Review Tunnel components and connection flows
- Compare static proxy and PAC configurations
- Follow the PAC file example

## Prerequisites

- Review the [deployment guide index](./) for the complete tutorial sequence.

## Overview

Microsoft Tunnel Gateway (MTG) is a VPN gateway solution for Microsoft Intune. The MTG service provides access to on-premises resources from Apple iOS/iPadOS and Android Enterprise devices using modern authentication and Conditional Access.

MTG leverages the Open Container Initiative (OCI) to provide a container image of the MTG service. MTG supports Docker and Podman as the underlying container engines. A Linux server is required to run either Docker or Podman. The Linux server can be a physical machine in your on-premises environment or a virtual machine running on-premises or in a cloud service such as Azure.

This deployment guide provides a step-by-step approach to install and configure MTG, with a focus on using Red Hat Enterprise Linux (RHEL) 9.4 as the Linux server host and Podman as the container engine for MTG.

This guide also covers the use of Azure Network Load Balancer for high availability of the MTG when deployed on virtual machines in the Azure Cloud service.

The deployment guide will cover:

- Architecture
- Planning
- Installation Overview
- Configuring client devices
- Troubleshooting
- Operations

### Online documentation references

[Azure DNS](https://azure.microsoft.com/products/dns/)

[Create an Azure ExpressRoute circuit](/en-us/azure/expressroute/expressroute-howto-circuit-portal-resource-manager)

[Azure Monitor Agent overview](/en-us/azure/azure-monitor/agents/azure-monitor-agent-overview)

[Collect device data with Microsoft Edge](/en-us/troubleshoot/mem/intune/app-protection-policies/troubleshoot-app-protection-policy-deployment#step-6-collect-device-data-with-microsoft-edge)

[How to collect Apple crash reports](https://developer.apple.com/documentation/xcode/acquiring-crash-reports-and-diagnostic-logs#Locate-crash-reports-and-memory-logs-on-the-device)

[How to connect using SSH to an Azure VM](/en-us/azure/virtual-machines/windows/connect-ssh?tabs=azurecli)

[Create a virtual machine in Hyper-V](/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v?tabs=hyper-v-manager#create-a-virtual-machine)

[How to create a VPN profile](/en-us/mem/intune/protect/microsoft-tunnel-configure#create-a-vpn-profile)

[Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

[Install podman in RHEL](https://access.redhat.com/solutions/3650231)

[Active Directory Certificate Services documentation](/en-us/windows-server/identity/ad-cs/)

[Microsoft CA: manage certificate templates](/en-us/windows-server/identity/ad-cs/manage-certificate-templates)

[Microsoft Tunnel for MAM](/en-us/mem/intune/protect/microsoft-tunnel-mam)

[Monitor Microsoft Tunnel](/en-us/mem/intune/protect/microsoft-tunnel-monitor)

[mst-cli command-line tool for Microsoft Tunnel Gateway](/en-us/mem/intune/protect/microsoft-tunnel-reference#mst-cli-command-line-tool-for-microsoft-tunnel-gateway)

[MTG readiness tool](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites#run-the-readiness-tool)

[Overview of Microsoft Tunnel](/en-us/mem/intune/protect/microsoft-tunnel-overview#overview-of-microsoft-tunnel)

[Prerequisites for the Microsoft Tunnel in Intune](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites)

[Product Life Cycles | Red Hat Customer Portal](https://access.redhat.com/product-life-cycles)

[QuickStart: Use the Azure portal to create a virtual network](/en-us/azure/virtual-network/quick-create-portal)

[Ubuntu release cycle | Ubuntu](https://ubuntu.com/about/release-cycle)

[Use Conditional Access with Microsoft Tunnel in Intune](conditional-access)

[Use SCP to move files to and from a VM](/en-us/azure/virtual-machines/copy-files-to-vm-using-scp)

[Virtual machines in Azure](/en-us/azure/virtual-machines/overview)

[What is Azure Load Balancer?](/en-us/azure/load-balancer/load-balancer-overview)

## Architecture

The following is an excerpt from the online documentation: [Learn about the Microsoft Tunnel VPN solution for Microsoft](/en-us/mem/intune/protect/microsoft-tunnel-overview)[Intune | Microsoft Docs](/en-us/mem/intune/protect/microsoft-tunnel-overview).

The following diagram is the high-level architecture of the MTG components, configuration/deployment actions, and authentication/connection flows:

[!\[Diagram of Tunnel Gateway Architecture.\](media/deployment-guide/source-p006-image-01.png)
 Microsoft Tunnel Gateway architecture diagram illustrates traffic and management flow linking Intune, Entra ID, managed mobile devices, network edge, and corporate network. Numbered green steps 1–7 trace authentication, device management, tunneling, proxying, and routing through Management Agent and MS Tunnel Server/Agent containers, with Docker/Podman, port address translation IPs, Ubuntu/RHEL, and labeled endpoints including WWW and Corp network. AI-generated content may be incorrect.](media/deployment-guide/source-p006-image-01.png#lightbox)

*Figure 1. Tunnel Gateway Architecture*

### Tunnel components

- A – Microsoft Intune service.
- B – Microsoft Entra ID service.
- C – Linux server running Docker or Podman to manage containers.

    - C.1 – VPN Server engine.
    - C.2 – Management Agent.
    - C.3 – Authentication plugin – Authorization plugin, which authenticates with Entra ID.
- D – Network edge: Represents network devices between the VPN client and Microsoft Tunnel, such as firewalls, routers, and load balancers
- E – MDM or MAM device.
- F – Internal Proxy Server (optional).
- G – Corporate / public networks.
- H – Public network.

### Tunnel actions

The numbered actions in the architecture diagram describe this sequence:

1. In the Microsoft Intune admin center, the Intune administrator configures Server configuration and Site. Server configuration is associated with a Site and includes the IP address range for clients (defining the DHCP address pool), the DNS servers that clients will use, configuration for split tunneling configuration, which defines which traffic is intended to go inside or outside the VPN tunnel. Sites are logical groups created to apply a common server configuration to one or more servers. In most cases these sites would represent your data centers or physical locations.
2. Intune administrator installs MTG, and the authentication plugin authenticates MTG with Entra ID. MTG server is assigned to a site.
3. Management Agent communicates with Microsoft Intune service to retrieve the server configuration, and to send telemetry logs to Intune service.
4. The Intune administrator creates and deploys VPN profiles and the Defender app to enrolled devices or creates app configuration and app protection profiles for MAM devices.
5. The device authenticates to Entra ID. If configured, Conditional Access policies are applied for compliance evaluation.
6. With split tunnel:

    - Some traffic goes directly to the public internet.
    - Some traffic goes to your public facing IP address for the Tunnel.

    If no split tunnel is configured, all traffic routes through the VPN server.
7. The Tunnel routes traffic to the internal proxy (optional) and the corporate or public network. (Client traffic will have the source IP address of the Linux server host, MTG uses Port Address Translation (PAT). PAT is a type of NAT where multiple private IP addresses are mapped to a single public IP address (many-to-one) by using ports.)

Note

MTG maintains two connections/channels with the client. The main VPN channel is established over TCP, HTTP and TLS. This is the control channel as well as the backup data channel. After its establishment, a UDP channel using [DTLS (Datagram TLS)](https://wikipedia.org/wiki/Datagram_Transport_Layer_Security) is initiated which serves as the main data channel. If the UDP channel fails to establish or is temporarily unavailable, the backup channel over TCP/TLS is used.

When a proxy for the VPN client is configured, the split tunneling rules apply to the address of the proxy server and not to the real destinations. For example, if a single proxy server is configured with split tunneling, all traffic will go through Tunnel if the address of the proxy server is in the include list, or all traffic will go directly to the internet if the address of the proxy server is in the exclude list.

### Additional authentication and authorization details

- Conditional Access evaluation is accomplished via the VPN client and is based on creating a Conditional Access rule targeting the cloud app “MS Tunnel Gateway”. Non-compliant devices won’t receive an access token from Entra ID and can’t access the VPN server unless they meet the grant condition for that Conditional Access rule. For more information about using Conditional Access with MTG, see [Use Conditional Access with the Microsoft Tunnel.](/en-us/mem/intune/protect/microsoft-tunnel-conditional-access)

- The Management Agent is authorized against Entra ID using Azure app ID/secret keys.
- MTG client authentication makes use of “certificate pinning”, an online application security technique, originally devised as a means of thwarting man-in-the-middle attacks (MITM), that accepts only authorized (“pinned”) certificates for authentication of client-server connections. Any attempted secure connection requests utilizing certificates other than the pinned certificate are refused. As a result, Tunnel does not support break and inspect functionality for clients. Use of firewalls, proxies, load balancers, or any technology that terminates and inspects the client sessions (Refer to F, D, and C in Architecture diagram above) going into the MTG server are not supported and will cause clients connections to fail. However, you can use “break and inspect” technologies at the Internal proxy server (Refer to G in the Architectural diagram) as long as this is supported by the destination server/service on the internal network (Refer to H in the Architectural diagram).

## Proxy notes

Proxies can be configured for both the MTG server and VPN clients.

MTG Server: The server uses this configuration to manage connections originating from the server itself. The configuration can be set at the Linux Operating System (OS) and/or container levels:

- OS Level: When configured at the OS level, the proxy is used for traffic generated by the OS. For example, this applies when the OS connects to an endpoint to download a package or update the OS.
- Container Level: When configured at the container level, the proxy is used for traffic generated within the container. For example, it proxies the communication initiated by the management agent with Microsoft endpoints.

Note

A proxy configured for the MTG server is not used to route connections from VPN clients.

VPN Clients: This connection is set via the VPN profile or app configuration profile (for MAM scenarios) and is used as a proxy for VPN clients, handling any connection generated by the client.

The following section of our public documentation covers how to configure a proxy server for different container’s scenarios: [proxy server with MTG](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites#proxy).

### Proxy types and configuration

Proxy configuration can vary depending on where the proxy is used in a Microsoft Tunnel deployment and the requirements of the network environment. Two common configuration methods are a static proxy and a Proxy Auto-Configuration (PAC) file.

#### Static proxy

With a static proxy configuration, the proxy server hostname or IP address and port are explicitly configured. For example:

```plaintext
	Proxy server: proxy.contoso.com
	Port: 8080
```

Traffic configured to use the proxy is sent to the specified proxy server, which then establishes the connection to the destination on behalf of the client.

A static proxy is useful when traffic should consistently use the same proxy server, and no destination-based proxy selection is required.

In a Microsoft Tunnel deployment, static proxy configuration can be used in different locations depending on the scenario:

- MTG server: A proxy can be configured at the Linux operating system or container level for connections initiated by the server or Microsoft Tunnel components.
- VPN clients: Proxy settings can be delivered to supported clients through the applicable VPN or app configuration.

#### Proxy auto-configuration (PAC) file

A PAC file provides more flexibility than a static proxy configuration. Instead of configuring a specific proxy server directly, the client is configured with the URL of a PAC file. For example:

```plaintext
	https://proxy.contoso.com/proxy.pac
```

The client retrieves the PAC file and evaluates its FindProxyForURL() function to determine how a connection to a particular destination should be handled. Depending on the rules in the PAC file, traffic can:

- Use a specific proxy server.
- Use a different proxy server for certain destinations.
- Connect directly to the destination without using a proxy.

This can be useful when an organization needs different proxy behavior depending on the destination.

Note

In a Microsoft Tunnel deployment, PAC-based proxy configuration applies to supported VPN client configurations. MTG server-side proxy configuration uses an explicitly configured proxy rather than a PAC file.

#### Create a PAC file

A PAC file is a text file containing JavaScript and can be created with a text editor. The file defines a FindProxyForURL() function that returns the appropriate proxy action for a requested destination.

In this example:

PROXY proxy1.contoso.com:8080 instructs the client to send traffic matching the internal domain or subnet conditions through Proxy 1.

PROXY proxy2.contoso.com:9090 instructs the client to send traffic matching the specified application through Proxy 2.

DIRECT instructs the client to connect directly to all other destinations without using a proxy.

```javascript
	function FindProxyForURL(url, host) {
	    if (dnsDomainIs(host, "internal.contoso.com") ||
	        isInNet(dnsResolve(host), "10.10.0.0", "255.255.0.0")) {
	        return "PROXY proxy1.contoso.com:8080";
	    }
	    if (shExpMatch(url, "*secure.contoso.com*")) {
	        return "PROXY proxy2.contoso.com:9090";
	    }
	    return "DIRECT";
	}
```

This example demonstrates how a PAC file can apply different proxy-routing decisions based on the destination.

PAC files can contain more complex rules to select different proxies or direct connections based on hostnames, domains, IP addresses, or other conditions.

For more information about PAC syntax and available functions, see

https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Proxy_servers_and_tunneling/Proxy_Auto-Configuration_PAC_file

Note

The example is provided for illustration only. PAC rules should be designed and validated according to your organization's network and security requirements.

#### Host the PAC file

The PAC file must be hosted at a location that the device can reach when it needs to retrieve the proxy configuration. For Microsoft Tunnel deployments, we recommend hosting the PAC file on a web server within the corporate network rather than exposing the PAC file directly to the Internet.

Consider the following when selecting the location:

- Ensure the device can resolve the hostname of the web server hosting the PAC file.
- Ensure the device can reach the PAC file when the Microsoft Tunnel VPN connection is established.
- If the PAC file is hosted on an internal network, ensure the applicable Tunnel routing configuration allows access to the network or host where the PAC file is located.
- Restrict access to the PAC file and protect it from unauthorized modification. A modified PAC file could change whether client traffic is sent directly to its destination or through a proxy.
- The PAC file can be hosted over HTTP or HTTPS. When using HTTPS, ensure the client can reach the PAC server and complete TLS certificate validation before the PAC file is retrieved and its proxy rules are applied.

Configure the VPN client with the URL of the PAC file. For example: `http://proxy.contoso.com/proxy.pac`

The URL must point directly to the PAC file and be reachable by the client.

For Microsoft Tunnel deployments, configure the PAC URL using the applicable proxy settings in the VPN profile or app configuration profile.

### PAC file design and troubleshooting

PAC file design and proxy-routing decisions depend on the organization's network topology, proxy infrastructure, and security requirements. Work with your network, proxy, or security administrator to design and validate the PAC rules for your environment.

### Considerations around Proxies when Break and Inspect (B&I) feature is enabled

- Authenticated proxies are not supported for the management agent communicating with Intune endpoints.
- Authenticated proxies are supported for VPN clients. When the end user connects to the VPN and tries to access a website, they will receive a credential prompt.
- The proxy configured at the container level cannot perform Break and Inspect (B&I) because the Linux server uses TLS mutual authentication when the management agent connects to Intune endpoints.
- The proxy configured for VPN clients can have B&I enabled. However, while this is supported, it is possible for the end user to attempt to access a web resource that does not support it, such as login.microsoftonline.com. In that case, the connection fails, but that is outside the scope of MTG.

In any scenario where B&I is allowed but the proxy has the feature enabled, the proxy administrator must ensure that the required Microsoft endpoints are excluded from the B&I analysis. To learn more, see [MTG network endpoints required](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites#firewall).