---
title: 'Tutorial: Create Microsoft Tunnel servers and networks in Azure - Microsoft Intune | Microsoft Learn'
description: Create Azure networks and RHEL virtual machines for Microsoft Tunnel. Configure subnets, network interfaces, and inbound rules for a load-balanced deployment.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-06-azure-network
platformId: 4a64bbe3-b3a8-0963-595f-2f9a057ca5a6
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
document_id: 8e4687ec-a736-2b32-b6a5-8aeae5e23ff1
document_version_independent_id: 8e4687ec-a736-2b32-b6a5-8aeae5e23ff1
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-06-azure-network.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-06-azure-network
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-06-azure-network.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-06-azure-network.md
---

# Tutorial: Create Microsoft Tunnel servers and networks in Azure - Microsoft Intune

This is part 6 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to create Microsoft Tunnel servers and networks in Azure. Review the prerequisites before you begin.

In this tutorial, you:

- Create the Azure resource group and virtual network
- Provision the two RHEL virtual machines
- Configure second network interfaces and inbound security rules

## Prerequisites

- Review the preceding part: [Tutorial: Connect Android and iOS apps to Microsoft Tunnel](tutorial-deployment-05-simple-clients).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Advanced deployment

### Architecture

For the advanced setup, two Azure VMs running RHEL 9.4 are utilized. These VMs are behind an Azure Load Balancer to distribute traffic. This Azure Load Balancer is associated with the MTG public name.

Each VM has two network interfaces: one connects to the Azure VM and receives traffic from the internet, and the other is connected to the corporate network. In a production environment, this network interface would connect to a subnet that communicates with ExpressRoute to reach corporate resources hosted on-premises.

For this demo, the corporate environment is simulated on a different subnet in Azure and is represented by two other VMs. These VMs host the domain controller, DNS, Certification Authority, and a web server. Each of these VMs has a single NIC connected to the private subnet.

The following diagram represents this lab setup.

[!\[Diagram of Advanced deployment – Architecture.\](media/deployment-guide/source-p045-image-02.png)
 A diagram of a computer network](media/deployment-guide/source-p045-image-02.png#lightbox)

*Figure 59. Advanced deployment – Architecture*

### Resource group

Start by creating a Resource Group which will group the resources used for this demo. Follow the instructions for the Resource Group creation at [Create resource groups](/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal#create-resource-groups), on learn.microsoft.com.

### Virtual network

Create the Virtual Network with the correct Resource Group and region. Define the public-facing and private-facing subnets during creation. For detailed guidance, follow [QuickStart: Use the Azure portal to create a virtual network](/en-us/azure/virtual-network/quick-create-portal).

During the virtual network creation, keep in mind:

1. Start with the Basics blade, which will allow you to define:

    - **Subscription**: Enter the subscription you are using for this demo.
    - **Resource Group**: Enter the resource group you created in the previous step.
    - **Virtual network name**: Enter the name you want to give to the network, in this demo “example-vnet”.
    - **Region**: Select the region you have for this demo.
2. Click **Next** to open the Security blade. Do not enable any settings. Click **Next** to continue.
3. Under the **IP Address** blade, define the subnets needed. In this case, create a subnet with the Address Space of “10.0.0.0/16”, under which you will create two additional subnets.

    - “10.0.0.0/24” named “Public-facing”
    - “10.0.1.0/24” named “Private-facing”
4. After adding the subnets, click **Review + Create**, then click **Create** to complete the process.

    [!\[Screenshot of Advanced deployment – Virtual network creation.\](media/deployment-guide/source-p047-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p047-image-01.png#lightbox)

    *Figure 60. Advanced deployment – Virtual network creation*

### Provision Linux RHEL 9.4 VMs

Create two Virtual machines, they will run RHEL 9.4 and will have two network interface cards (NICs):

- NIC1 handles incoming traffic from the VPN clients via the Azure Load Balancer. This NIC will have the public-facing subnet assigned.
- NIC2: This NIC handles traffic to on-premises resources and will have the private-facing subnet assigned.

Create the virtual machine by using these steps:

1. Go to **Azure portal**.
2. Type “virtual machines” in the search field.
3. Under **Services**, select **Virtual machines**.
4. In the **Virtual machines** page, select **Create** and then **Azure virtual machine**.
5. On the **Basics** tab of the **Create a virtual machine** page, configure the following settings:

    - **Subscription**: Select the subscription you are using for this demo.
    - **Resource group**: Select the resource group you are using for this demo.
    - **Virtual machine name**: Enter the name you want to give to the server, in this demo: “MTG-VM1”.
    - **Region**: Select the region you have for this demo.
    - **Availability options**: select the availability option you want, in this demo: Availability Set.
    - **Availability set**: select the availability set you have.
    - **Security type**: Standard
    - **Image**: Red Hat Enterprise Linux 9.4 (LVM) – x64 Gen2
    - **VM architecture**: x64
    - **Size**: Standard\_D4s\_v3 – 4 vcpus, 16GiB memory
    - **Authentication type**: SSH public key
    - **Username**: enter a username to connect to the VM, in this demo named “may”.
    - **SSH public key source**: Generate new key pair
    - **SSH Key Type**: RSA SSH Format
    - **Key pair name**: “MTG-VM1\_key”
    - **Public inbound ports**: Allow selected ports
    - **Select inbound ports**: SSH (22)

    [!\[Screenshot of Microsoft Azure portal – Virtual machine creation.\](media/deployment-guide/source-p049-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p049-image-01.png#lightbox)

    *Figure 61. Microsoft Azure portal – Virtual machine creation*
6. Click **Next: Disks** to configure the VM disk. Configure the following values:

    - **OS disk size**: Image default (64GiB)
    - **OS disk type**: Standard SSD (locally-redundant storage)
    - **Delete with VM**: enabled
    - **Key management**: Platform-managed key

    [!\[Screenshot of Microsoft Azure portal – Virtual machine creation.\](media/deployment-guide/source-p050-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p050-image-01.png#lightbox)

    *Figure 62. Microsoft Azure portal – Virtual machine creation*
7. Click **Next: Networking** to configure the subnet and network security group. This subnet connects the VM to the load balancer, which is not configured yet. Configure the following values:

    - **Virtual network**: select the virtual network you created before, in this demo, it was “example-vnet”
    - **Subnet**: Public-facing (10.0.0.0/24)
    - **Public IP**: “MTG-VM1-ip”
    - **NIC network security group**: None
    - **Delete NIC when VM is deleted**: Enabled
    - **Delete public IP when VM is deleted**: Enabled
    - **Enable accelerated networking**: Enabled
    - **Load balancing options**: None
8. Click **Review + Create** and then **Create**. The remaining tabs, such as **Management**, **Monitoring**, **Advanced**, and **Tags**, are left as they are.

    [!\[Screenshot of Microsoft Azure portal – Virtual machine creation.\](media/deployment-guide/source-p051-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p051-image-01.png#lightbox)

    *Figure 63. Microsoft Azure portal – Virtual machine creation*
9. Select “Download private key and create resource”. Use the generated key pair for the admin account to connect to the virtual machine through SSH or SCP.

    [!\[Screenshot of Microsoft Azure portal – Virtual machine creation – Generate new key pair.\](media/deployment-guide/source-p052-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p052-image-01.png#lightbox)

    *Figure 64. Microsoft Azure portal – Virtual machine creation – Generate new key pair*
10. The Virtual machine deployment process will start, the screens will show “Your deployment is complete” when it is done.

    [!\[Screenshot of Figure65. Microsoft Azure portal – Virtual machine deployment completion.\](media/deployment-guide/source-p052-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p052-image-02.png#lightbox)

    *Figure65. Microsoft Azure portal – Virtual machine deployment completion*
11. Repeat the same steps to create a second VM, which we named MTG-VM2.

    [!\[Screenshot of Figure66. Microsoft Azure portal – Virtual machine deployment completion.\](media/deployment-guide/source-p052-image-03.png)
 Figure66. Microsoft Azure portal – Virtual machine deployment completion](media/deployment-guide/source-p052-image-03.png#lightbox)

    *Figure66. Microsoft Azure portal – Virtual machine deployment completion*

### Provision a second NIC

This process requires the VMs to be stopped.

1. From the **Azure portal**, go to **Virtual machines** and select the VM to work on, in this case, MTG-VM1, under the **overview** blade click **Stop**.
2. Next, under **Networking** blade, go to **Network settings**, and then select **Attach network interface**.

    [!\[Screenshot of Microsoft Azure portal – Creating a second NIC.\](media/deployment-guide/source-p053-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p053-image-01.png#lightbox)

    *Figure 67. Microsoft Azure portal – Creating a second NIC*
3. Click on **Create and attach network interface** and configure the settings. Ensure the IP belongs to the subnet defined for corporate resources. In this case, assign the static IP 10.0.1.10 (the subnet is 10.0.1.0/24), then select **Create**.

    [!\[Screenshot of Microsoft Azure portal – Creating a second NIC.\](media/deployment-guide/source-p053-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p053-image-02.png#lightbox)

    *Figure 68. Microsoft Azure portal – Creating a second NIC*
4. With the process completed, repeat the provisioning steps to create a second NIC for the MTG-VM2 (static IP to assign: 10.0.0.11).

### Add inbound security rule

A security rule is needed to allow incoming traffic from the load balancer to the MTG server public facing interface.

1. From **Azure portal** search for **network security groups** (NSG).
2. Select the NSG associated to the virtual network.

    [!\[Screenshot of Create an inbound security rule – Edit security group.\](media/deployment-guide/source-p054-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p054-image-01.png#lightbox)

    *Figure 69. Create an inbound security rule – Edit security group*
3. Then, under **settings**, select **Inbound security rules** and then “**+Add**”.
4. Then create the rule to allow the incoming traffic from the Azure Load balancer to port 443 TCP and UDP, as follows:

    - **Source**: Any
    - **Source port Ranges**: \*
    - **Destination**: IP Addresses
    - **Destination IP addresses/CIDR ranges**: 10.0.0.0/24
    - **Service**: Custom
    - **Destination port ranges**: 443
    - **Protocol**: Any
    - **Action**: Allow
    - **Priority**: 100
    - **Name**: “AllowAnyCustom443Inbound”
    - **Description**: “Incoming traffic for MTG servers”

    [!\[Screenshot of Create an inbound security rule – Edit rule.\](media/deployment-guide/source-p055-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p055-image-01.png#lightbox)

    *Figure 70. Create an inbound security rule – Edit rule*
5. Once the values are configured select **Add** to create the rule.