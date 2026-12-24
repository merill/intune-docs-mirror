---
title: 'Tutorial: Configure Azure Load Balancer for Microsoft Tunnel - Microsoft Intune | Microsoft Learn'
description: Configure Azure Load Balancer for Microsoft Tunnel. Create frontend and backend settings, traffic rules, public DNS, and the Intune site configuration.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-07-azure-load-balancer
platformId: b5378081-c255-8a60-fc44-ce08feb34fde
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
document_id: 1a9c8232-d417-c03d-9620-19fb5f154604
document_version_independent_id: 1a9c8232-d417-c03d-9620-19fb5f154604
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-07-azure-load-balancer.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-07-azure-load-balancer
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-07-azure-load-balancer.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-07-azure-load-balancer.md
---

# Tutorial: Configure Azure Load Balancer for Microsoft Tunnel - Microsoft Intune

This is part 7 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to configure Azure Load Balancer for Microsoft Tunnel. Review the prerequisites before you begin.

In this tutorial, you:

- Configure the Azure Load Balancer and its rules
- Configure public DNS and the TLS certificate
- Create the Microsoft Intune server configuration and site

## Prerequisites

- Review the preceding part: [Tutorial: Create Microsoft Tunnel servers and networks in Azure](tutorial-deployment-06-azure-network).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Provision a load balancer in Microsoft Azure

Create a Standard Azure Load Balancer for the Tunnel virtual machines by using the settings below.

1. From **Azure portal**, search for **Load Balancer**, and select it.
2. Next, create a Standard load balancer with the following configuration:

    - **Subscription**: Select the subscription you are using for this demo.
    - **Resource group**: Select the resource group you are using for this demo.
    - **Name**: MTG-LB
    - **Region**: Select your region. In this demo: West US 2.
    - **SKU**: Standard (Recommended)
    - **Type**: Public
    - **Tier**: Regional

    [!\[Screenshot of Configure Azure Load Balancer – Edit basics.\](media/deployment-guide/source-p056-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p056-image-01.png#lightbox)

    *Figure 71. Configure Azure Load Balancer – Edit basics*
3. Click **Next: Frontend IP configuration**. Select **Add a frontend IP configuration** and enter the following configuration:

    - **Name**: MTG-LB-Frontend
    - **IP version**: IPv4
    - **IP type**: IP address
    - Public IP address: Select **Create new**. This is the IP the VPN clients will connect to.

    [!\[Screenshot of Configure Azure Load Balancer – Add frontend IP configuration.\](media/deployment-guide/source-p056-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p056-image-02.png#lightbox)

    *Figure 72. Configure Azure Load Balancer – Add frontend IP configuration*

    - The **Add a public IP address** window pops up, configure:

        - **Name**: MTG-LB-Frontend-IP
        - **Availability zone**: No Zone
    - Click **Save**.

    [!\[Screenshot of Configure Azure Load Balancer – Add public IP address.\](media/deployment-guide/source-p057-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p057-image-01.png#lightbox)

    *Figure 73. Configure Azure Load Balancer – Add public IP address*
4. Click **Save** one more time.
5. Configure the backend pool to connect the Load Balancer to the MTG VMs. Click **+ Add a backend pool** and configure:

    - **Name**: A logical name for the backend pool, in this case “MTG-LB-Backend”.
    - **Virtual network**: Select the virtual network you created, in this demo “example-vnet”.
    - **Backend Pool Configuration**: NIC
6. Under the **IP configurations** section, click **+Add**. Then, select the VMs and their respective public facing IP configurations.

    [!\[Screenshot of Configure Azure Load Balancer – Add IP’s to backend pool.\](media/deployment-guide/source-p057-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p057-image-02.png#lightbox)

    *Figure 74. Configure Azure Load Balancer – Add IPs to backend pool*
7. Select **Add** and then **Save**.

    [!\[Screenshot of Figure75. Configure Azure Load Balancer – Configure backend pool.\](media/deployment-guide/source-p058-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p058-image-01.png#lightbox)

    *Figure 75. Configure Azure Load Balancer – Configure backend pool*
8. Click **Next: Inbound rules** to create the load-balancing rules. The rules determine which traffic is routed, which VM pool and health probes are used, and how session persistence is controlled. Create two rules, one for TCP and one for UDP traffic. Click **+ Add a load balancing rule** to create the first rule.

    - **Name**: “MTG-LB-Connection-rule-TCP”
    - **IP Version**: IPv4
    - **Frontend IP address**: MTG-LB-Frontend (to be created)
    - **Backend pool**: MTG-LB-Backend
    - **Protocol**: Select TCP
    - **Port**: 443
    - **Backend port**: 443
    - Health probe: Select **Create new** and provide the following values and then save it:

        - **Name**: “MTG-LB-Health-Probe”
        - **Protocol**: TCP
        - **Port**: 443
        - **Interval (seconds)**: 5
    - **Session persistence**: Source IP
    - **Idle timeout (minutes)**: 4
    - **Enable TCP Reset**: Enabled
    - **Enable Floating IP**: Not configured
    - **Outbound source network address translation (SNAT)**: (Recommended) Use outbound rules to provide backend pool members access to the internet.

    [!\[Screenshot of Configure Azure Load Balancer – Configure rules.\](media/deployment-guide/source-p059-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p059-image-01.png#lightbox)

    *Figure 76. Configure Azure Load Balancer – Configure rules*
9. Then click **Save**. Next proceed creating the second rule for UDP traffic. Follow the same steps for the rule creation, with only one difference:

    - **Protocol**: UDP

    Note

    Note the same health probe method can be used as there is no option for UDP. At this time, only TCP, HTTP or HTTPS are available.

    [!\[Screenshot of Configure Azure Load Balancer – Configure rules summary.\](media/deployment-guide/source-p059-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p059-image-02.png#lightbox)

    *Figure 77. Configure Azure Load Balancer – Configure rules summary*
10. After creating both rules, click **Next: outbound rule**. Skip the outbound rule for this demo because the VMs have public IPs. In a production environment where the VMs do not have public IPs, you may want to configure an outbound rule by selecting **+Add an outbound rule**. For management, you can access the VMs through Azure Bastion or a similar solution.
11. Next, select **Tags**, then **Review + Create**, and finally **Create**.

    [!\[Screenshot of Configure Azure Load Balancer – Configure Load Balancer summary.\](media/deployment-guide/source-p060-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p060-image-01.png#lightbox)

    *Figure 78. Configure Azure Load Balancer – Configure Load Balancer summary*

### Configure the public DNS name

This completes the Azure Load Balancer creation, but we’re not done yet. At this point, you need to create a DNS "A" or "CNAME" record for the Load Balancer's public IP object with your domain provider (in this case, we use example-tunnel.westus2.cloudapp.azure.com). This ensures that when the VPN clients attempt to connect to the site name, the public DNS servers will resolve that name to the Load Balancer's IP address. Then the client will start the connection to that IP address, the Load Balancer will redirect and distribute the traffic to the MTG VMs based on its configuration.

To configure the public DNS name:

1. Go to the **Azure portal**, search for **Public IP addresses** service, and select the one associated with the Load Balancer. In this demo **MTG-LB-Frontend-IP**.

    [!\[Screenshot of MTG public name creation in Azure – Configure public IP.\](media/deployment-guide/source-p061-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p061-image-01.png#lightbox)

    *Figure 79. MTG public name creation in Azure – Configure public IP*
2. Under **Settings**, select **Configuration**, and then enter the Load Balancer’s public name. Only the first label is needed, (for example, “example-tunnel”), as this guide uses the default Azure domain name: westus2.cloudapp.azure.com.

    CNAME records can be used to support multiple names, but this is not necessary for the purposes of this demo.

    [!\[Screenshot of MTG public name creation in Azure – associating the name to a public IP.\](media/deployment-guide/source-p061-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p061-image-02.png#lightbox)

    *Figure 80. MTG public name creation in Azure – associating the name to a public IP*
3. Click **Save**. On a machine connected to the internet, open a PowerShell console and run `Resolve-DnsName example-tunnel.westus2.cloudapp.azure.com` to test name resolution. The name will resolve to the Azure public IP address.

    [!\[Screenshot of MTG public name – Testing name resolution via PowerShell.\](media/deployment-guide/source-p062-image-01.png)
 A black screen with white text](media/deployment-guide/source-p062-image-01.png#lightbox)

    *Figure 81. MTG public name – Testing name resolution via PowerShell*

Note

This is the FQDN – example-tunnel.westus2.cloudapp.azure.com - we will use when creating the MSTG site object in the Intune portal as well as the Subject and Subject Alternative Name value to define in the TLS certificate to be installed on each MTG server.

## Create a TLS certificate for MTG server

Refer to [Create and export the TLS certificate](tutorial-deployment-02-planning-certificates#source-page13) of this guide for detailed instructions on creating the certificate. Once created for this demo, the certificate should have the following characteristics:

- **File name and format**: site.pfx
- **Subject Name**: example-tunnel.westus2.cloudapp.azure.com
- **Subject Alternative Name**: example-tunnel.westus2.cloudapp.azure.com
- **Validity Period**: 2 years
- **AIA (Authority Information Access)**: HTTP location reachable from the Internet.
- **CDP (CRL Distribution Points)**: HTTP location reachable from the Internet.
- **Key Size**: 2048 bits

## Configure MTG service in Microsoft Intune admin center

Refer to [Configure the Microsoft Tunnel service](tutorial-deployment-04-single-server#source-configure-mtg-service-in-microsoft-intune-admin-center) of this guide for the steps provided for the simple deployment. These steps also apply to this deployment.

When creating the server configuration, define the following values:

- **Server port**: 443. This is the port we configured for the Azure Load Balancer.
- **DNS servers**: 10.0.1.12. This is the DNS server we have for this demo. Note that the DNS server should be a corporate DNS server capable of resolving internal names and have a forwarder configured to resolve external names.
- **IP ranges to include**: 10.0.1.0/24. This demo leverages split tunneling rules, where only traffic intended for the 10.0.1.0/24 subnet will go through the tunnel. All other traffic will bypass the VPN tunnel.

[!\[Screenshot of MTG setup via Intune portal – server configuration.\](media/deployment-guide/source-p063-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p063-image-01.png#lightbox)

*Figure 82. MTG setup via Intune portal – server configuration*

Next, create the MTG site with the following values:

- **Public IP address or FQDN**: example-tunnel.westus2.cloudapp.azure.com
- **Server configuration**: NYC SC
- **URL for internal network access check**: Enter the URL that the MTG servers will use to validate their ability to reach internal resources. In this demo we enter: https://portal.branch.contoso.com.
- **Automatically upgrade servers at this site**: Yes
- **Limit server upgrades to maintenance window**: No

[!\[Screenshot of MTG setup via Intune portal – site configuration.\](media/deployment-guide/source-p063-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p063-image-02.png#lightbox)

*Figure 83. MTG setup via Intune portal – site configuration*