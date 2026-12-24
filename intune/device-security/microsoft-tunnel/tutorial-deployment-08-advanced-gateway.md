---
title: 'Tutorial: Install highly available Microsoft Tunnel gateways - Microsoft Intune | Microsoft Learn'
description: Install Microsoft Tunnel gateways on Azure RHEL virtual machines. Configure networking, install Podman, register gateways, and set up client access.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-08-advanced-gateway
platformId: 91545e35-2580-d10b-c56e-c540ff4b9048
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
document_id: 2f624576-c12c-3bda-b6cf-267eefae0a34
document_version_independent_id: 2f624576-c12c-3bda-b6cf-267eefae0a34
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-08-advanced-gateway.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-08-advanced-gateway
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-08-advanced-gateway.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-08-advanced-gateway.md
---

# Tutorial: Install highly available Microsoft Tunnel gateways - Microsoft Intune

This is part 8 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to install highly available Microsoft Tunnel gateways. Review the prerequisites before you begin.

In this tutorial, you:

- Configure VM networking and install Podman
- Install and register the Tunnel gateways
- Configure Conditional Access and the Android client example

## Prerequisites

- Review the preceding part: [Tutorial: Configure Azure Load Balancer for Microsoft Tunnel](tutorial-deployment-07-azure-load-balancer).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Connecting to the Linux VM over SSH

Connect to MTG-VM1 from your workstation (a Windows device in this example). Inbound port 22/TCP is already open from VM creation. Launch Windows Terminal and use the PEM file obtained during VM creation. To connect, run `ssh -i pem-file username@LinuxpublicIP`.

[!\[Screenshot of SSH Connection to Azure VM via PowerShell.\](media/deployment-guide/source-p064-image-01.png)
 A screenshot of a computer screen](media/deployment-guide/source-p064-image-01.png#lightbox)

*Figure 84. SSH Connection to Azure VM via PowerShell*

Note

Many of the commands required during installation need elevated privileges, which can be achieved by running them as the root user. You can switch from your standard user (the one you defined during VM creation) to root without being prompted for a password. For example, running `sudo -s` will switch to the root user.

### Configure network settings for the VMs

When servers have two or more network interfaces it is important to set up the routing and network settings correctly. In this demo each VM has two NICs, as follows:

- Eth0 connects the device with the external network, this is the interface connected to the Azure Load balancer and will listen for VPN clients incoming connections. This interface needs the following configuration:

    - IP address and subnet
    - Default gateway
    - DNS server (corporate)
- Eth1 connects to the corporate network. Traffic destined for the corporate network (e.g., 10.0.1.0/24) is directly routed through eth1:

    - IP address and subnet
    - DNS server (corporate)

We will start by checking the routing table, via the `ip -4 route` command, to determine how the default gateway is configured. See that the routing is correctly set up. The first line shows that traffic will go via 10.0.4, which is the MTG server interface connected to the Azure Load Balancer—this is the public-facing NIC.

Traffic intended for the well-known network (10.0.1.0/24) will go via 10.0.10, which is the private-facing interface.

[!\[Screenshot of Linux VM – checking routing table.\](media/deployment-guide/source-p064-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p064-image-02.png#lightbox)

*Figure 85. Linux VM – checking routing table*

Next, we ensure that the correct DNS server is set. By default, the Azure VM uses the Microsoft DNS server, but we need to specify our internal DNS server to allow the Linux server to resolve internal names. (Note that this is not the DNS server the VPN clients will use.) DNS servers can be set in multiple ways, but for this demo, they are set at the network interface level via the Azure portal. To do it:

1. Go to the **Azure portal** and locate the virtual machine, then select it.
2. Select **Network settings** and then choose the network interface to configure.

    [!\[Screenshot of Azure portal Network settings – Configure DNS server at NIC level.\](media/deployment-guide/source-p065-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p065-image-01.png#lightbox)

    *Figure 86. Azure portal Network settings – Configure DNS server at NIC level*
3. Select **DNS servers** option and then change the DNS servers from **Inherit from virtual network** to **custom.**

    [!\[Screenshot of Azure portal Network settings – Configure DNS server, select Custom DNS server.\](media/deployment-guide/source-p065-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p065-image-02.png#lightbox)

    *Figure 87. Azure portal Network settings – Configure DNS server, select Custom DNS server*
4. Under the **DNS server** property, enter the DNS server’s IP address to use, in this demo: “10.0.1.12”, and click on **Save**.

    [!\[Screenshot of Azure portal Network settings – Configure DNS server, enter DNS server IP address.\](media/deployment-guide/source-p065-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p065-image-03.png#lightbox)

    *Figure 88. Azure portal Network settings – Configure DNS server, enter DNS server IP address*

This process is repeated for each interface configured for these VMs. Another approach would be to configure the DNS server at the virtual network level, which would apply to all VMs connected to that virtual network.

To confirm the DNS server IP change impacted the VM, connect to the VM and run (as root):

1. ```bash
    systemctl restart NetworkManager
    ```
2. Run `nmcli device show` and check the `IP4.DNS` and `IP6.DNS` fields for the configured DNS servers.

    [!\[Screenshot of Linux VM – checking DNS server configuration.\](media/deployment-guide/source-p066-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p066-image-01.png#lightbox)

    *Figure 89. Linux VM – checking DNS server configuration*

## Install Podman

Run `podman version` to check whether Podman is installed. If it is not installed, check that the RHEL version is 9.4 by running `cat /etc/redhat-release`. Then run `sudo -s` to switch to sudo and `dnf install podman` to install Podman.

[!\[Screenshot of Linux VM – install podman.\](media/deployment-guide/source-p066-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p066-image-02.png#lightbox)

*Figure 90. Linux VM – install podman*

Once the installation is completed, run `podman version` to confirm the version installed. In this demo, the output shows “5.2.2”.

[!\[Screenshot of Linux VM – validating podman installation.\](media/deployment-guide/source-p066-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p066-image-03.png#lightbox)

*Figure 91. Linux VM – validating podman installation*

## Copy TLS certificate for MTG

Copy the exported PFX certificate (site.pfx) to the Linux server (RHEL) host by using the OpenSSH SCP (Secure Copy) utility included in Windows Terminal. Run this command:

```console
scp -i <your_VM_SSH_PrivateKey> <your_exported_PFX_cert_file>  LinuxAdmin@vm_name.azuredns_region:/home/linuxuseraccount
```

[!\[Screenshot of Copy TLS certificate to Linux VM.\](media/deployment-guide/source-p067-image-01.png)
 Figure 92. Copy TLS certificate to Linux VM](media/deployment-guide/source-p067-image-01.png#lightbox)

*Figure 92. Copy TLS certificate to Linux VM*

If you are using an SSH password instead of an SSH private key, the SCP command to copy the PFX certificate to your Linux host would be:

```console
scp <your_exported_PFX_cert_file> LinuxAdmin@vm_name.azuredns_region:/home/linuxuseraccount
```

## Install MTG container on Azure VMs

After provisioning the VMs, preparing the network infrastructure, and creating the TLS certificate, install the MTG image on RHEL 9.4. Run these steps on each Linux VM in the deployment. This example uses MTG-VM1 and MTG-VM2.

The steps are the same as those followed during the container installation for the simple deployment. Refer to [Install Microsoft Tunnel Gateway on RHEL](tutorial-deployment-04-single-server#source-install-microsoft-tunnel-gateway-on-rhel-9.4-vm) of this guide for detailed instructions. At a high level:

1. Run the `mst-readiness` script to make sure the network and accounting prerequisites are in place.
2. Enable IP forwarding.
3. Enable IP\_tables at boot.
4. Enable Tun at boot.
5. Restart the server.
6. Download mstunnel-setup.
7. Make mstunnel-setup executable.
8. Run the installation:

    - Select the right TLS certificate.
    - Select the right MTG site.

    [!\[Screenshot of MTG installation – site selection.\](media/deployment-guide/source-p067-image-02.png)
 A screen shot of a computer code](media/deployment-guide/source-p067-image-02.png#lightbox)

    *Figure 93. MTG installation – site selection*

Once the installation is complete, the VMs will show up in the **Microsoft Intune admin center** &gt; **Tenant Administration** &gt; **Microsoft Tunnel Gateway** &gt; **Servers**.

[!\[Screenshot of MTG installation – servers are listed in the Intune portal.\](media/deployment-guide/source-p068-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p068-image-01.png#lightbox)

*Figure 94. MTG installation – servers are listed in the Intune portal*

## Use Conditional Access with MTG

One of the benefits of MTG is its ability to allow or deny devices access to corporate resources. This is achieved by leveraging Conditional Access, Microsoft's Zero Trust policy engine.

There are two steps to achieve this scenario:

1. Provision for the tenant to support MTG for Conditional Access.
2. Create the Conditional Access policy to evaluate compliance state. Devices that are compliant can connect to the VPN.

More details can be found at [Use Conditional Access with Microsoft Tunnel in Intune](/en-us/mem/intune/protect/microsoft-tunnel-conditional-access), on learn.microsoft.com.

For this demo we will enable Conditional Access evaluation and only allow access to the corporate resources via the VPN to the devices that are in a compliant state.

The first step is to configure the tenant to support Microsoft Tunnel Gateway for Conditional Access. This is achieved by adding the Microsoft Tunnel app to the Tenant Cloud apps. Once the script is executed and the credentials provided, the App is provisioned in our tenant.

[!\[Screenshot of Conditional Access evaluation for MTG – Microsoft tunnel app provisioning via PowerShell.\](media/deployment-guide/source-p068-image-02.png)
 A screenshot of a computer program](media/deployment-guide/source-p068-image-02.png#lightbox)

*Figure 95. Conditional Access evaluation for MTG – Microsoft tunnel app provisioning via PowerShell*

Create the Conditional Access policy by using these steps:

1. In the **Microsoft Intune admin center**, select **Endpoint security** &gt; **Conditional access**.
2. Under **Overview**, go to **Create new policy**.
3. Give the policy a name, in this demo “MTG Compliance evaluation”.
4. Under, **Assignments**, define:

    - Users (these are the users who will connect to the VPN)
    - Target resources. Under **Include** &gt; **Select Resources** &gt; **Select specific resources** then search for **Microsoft Tunnel Gateway**.
    - Select it.
5. Under **Access controls**, go to **Grant** &gt; **Grant access** and enable **Require device to be marked as compliant**, then click **Select** to save the configuration.
6. Under **Enable policy**, select **On**.
7. Click **Create** to complete the configuration.

    [!\[Screenshot of Conditional Access evaluation for MTG – Conditional Access policy creation.\](media/deployment-guide/source-p069-image-01.png)
 Figure 96. Conditional Access evaluation for MTG – Conditional Access policy creation](media/deployment-guide/source-p069-image-01.png#lightbox)

    *Figure 96. Conditional Access evaluation for MTG – Conditional Access policy creation*

## Configure the client side for MDM Tunnel scenario

After completing the server-side configuration, create VPN and Trusted Certificate profiles and deploy the Microsoft Defender for Endpoint app in the Microsoft Intune admin center. This example uses Android devices.

### Create VPN profile

Create the Android VPN profile for the Tunnel site and per-app settings:

1. In the **Microsoft Intune admin center**, select **Devices** &gt; **Android** &gt; **Configuration** &gt; **Create** &gt; **New Policy**.
2. Under platform, select: **Android Enterprise**. Profile Type: **Personally, Owned Work Profile** &gt; **VPN**, then **Create**.
3. Policy name: “AEWP – MTG per-app TME VPN” -&gt; **Next**.
4. Configure the VPN client connection by using the following settings:

    - Under **Base VPN**, configure the VPN connection name (this is the VPN connection name the end-user will use under the Microsoft Defender app) and the Microsoft Tunnel site the VPN will connect to. In this case, the VPN connection name is “TroubleshootMe VPN”, and the Microsoft Tunnel site name is NYC Site.
    - Under **Per-app VPN** settings, include the applications that can use the VPN, include Microsoft Edge.
    - **Always-on** is enabled.
    - **Proxy** and **Connectivity** sections are optional and not configured for this demo.
    - In the **custom settings**, only the VPN setting is enabled; other Defender for Endpoint functionalities are disabled.

    [!\[Screenshot of Intune portal - VPN configuration.\](media/deployment-guide/source-p071-image-01.png)
 Figure 97. Intune portal - VPN configuration](media/deployment-guide/source-p071-image-01.png#lightbox)

    *Figure 97. Intune portal - VPN configuration*

    - Click **Next** and assign the VPN profile to the user group that is targeted to this VPN.
    - Finally, click **Create** to create the profile.

### Create the trusted certificate profile

Since the VPN server has a private TLS certificate, the Root Certificate Authority that issued the certificate must be deployed to the device. Follow [Create trusted certificate profiles](/en-us/mem/intune/protect/certificates-trusted-root#create-trusted-certificate-profiles), then assign the profile to the same group that received the VPN profile.

### Deploy the applications

- Defender for Endpoint: this app is mandatory as it handles the VPN connection.
- Microsoft Edge is an application that will use the VPN tunnel due to the per-app VPN configuration for this demo. While other apps can be deployed via Intune, they will not send traffic through the VPN tunnel.

    For app deployment instructions, see [Add Android Enterprise apps](/en-us/mem/intune/apps/apps-add-android-for-work).

With these steps, the deployment for Android enrolled devices is completed.

## End-user experience when connecting on Tunnel for MDM scenarios – Android

Complete the client setup and review the always-on VPN experience on Android:

1. After the Android device receives the VPN settings from Intune, open the Microsoft Defender app and tap the user account.
2. When the Microsoft Defender license terms appear, tap **Accept**.
3. Next, tap **Begin** to complete the configuration.
4. Tap **Allow** to stop battery optimization.

    [!\[Screenshot of Defender app– Initial configuration.\](media/deployment-guide/source-p041-image-01.png)
 A screenshot of a phone](media/deployment-guide/source-p041-image-01.png#lightbox)

    *Figure 98. Defender app– Initial configuration*
5. The VPN connection will automatically connect (as it is configured for always-on).
6. Edge app (as this is the app defined under the per-app setting) can be used to browse any website via the VPN, other apps will not be allowed to use the VPN tunnel.

    [!\[Screenshot of Android device- corporate website via Edge app.\](media/deployment-guide/source-p073-image-01.png)
 Screenshots of a phone screen](media/deployment-guide/source-p073-image-01.png#lightbox)

    *Figure 99. Android device- corporate website via Edge app*