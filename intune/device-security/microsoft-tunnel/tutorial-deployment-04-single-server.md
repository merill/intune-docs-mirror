---
title: 'Tutorial: Deploy a single Microsoft Tunnel server - Microsoft Intune | Microsoft Learn'
description: Deploy a single Microsoft Tunnel server on RHEL. Configure DNS, firewall access, an Intune site, and a Linux VM, then install and register the gateway.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-04-single-server
platformId: 221952c4-fe97-9db7-1e56-c97c01171285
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
document_id: c398d032-a136-37cc-d27e-437b6b76f591
document_version_independent_id: c398d032-a136-37cc-d27e-437b6b76f591
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-04-single-server.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-04-single-server
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-04-single-server.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-04-single-server.md
---

# Tutorial: Deploy a single Microsoft Tunnel server - Microsoft Intune

This is part 4 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to deploy a single Microsoft Tunnel server. Review the prerequisites before you begin.

In this tutorial, you:

- Configure DNS, firewall, certificates, and the Intune site
- Provision the RHEL virtual machine
- Install and register the Tunnel gateway

## Prerequisites

- Review the preceding part: [Tutorial: Plan a highly available Microsoft Tunnel deployment](tutorial-deployment-03-high-availability).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Simple deployment

### Architecture

This deployment utilizes a single Hyper-V VM and a network adapter on-premises. The MTG server is connected to the same network where the internal resources are located. Traffic from the Internet reaches the corporate firewall, which allows or redirects the traffic to the MTG server.

[!\[Screenshot of Microsoft Azure Portal - Virtual Machine - Networking.\](media/deployment-guide/source-p027-image-01.png)
 A diagram of a firewall](media/deployment-guide/source-p027-image-01.png#lightbox)

*Figure 28. Microsoft Azure Portal - Virtual Machine - Networking*

### Create a DNS record for the MS tunnel gateway server

This step will vary depending on your DNS service provider. The goal is to make the MTG server reachable from the Internet. To achieve this, the MTG service name must be associated with a public IP address and registered on a public DNS server.

In this guide, a third-party public DNS service is used and the domain name used is “tunnel.contoso.com”. For a production environment, a more robust corporate DNS service is recommended.

The process of creating a DNS record may differ based on the DNS service used. However, once the DNS name is registered, it should be resolvable from the Internet. This can be verified using a command like `Resolve-DnsName` in PowerShell.

[!\[Screenshot of Windows PowerShell – Test name resolution.\](media/deployment-guide/source-p027-image-02.png)
 A black background with white text](media/deployment-guide/source-p027-image-02.png#lightbox)

*Figure 29. Windows PowerShell – Test name resolution*

### Configure the firewall to allow external traffic to reach the MTG server

An essential part of the deployment is ensuring that the firewall protecting the network permits traffic from clients to reach the MTG server. The specific configuration will depend on the firewall solution in use. However, the key requirement is to allow incoming traffic to the VPN server's IP address and redirect it to the MTG server on ports 443/TCP and 443/UDP.

Similarly, if there is a firewall or proxy managing outgoing traffic from the MTG server to the Internet, it must be configured to allow traffic to the required Intune endpoints.

### Create the TLS certificate for the MTG server

Refer to [Create and export the TLS certificate](tutorial-deployment-02-planning-certificates#source-page13) in this guide for detailed instructions on creating the TLS certificate. Once created for this demo, the certificate should have the following characteristics:

- **File name and format**: site.pfx
- **Subject Name**: tunnel.contoso.com
- **Subject Alternative Name**: tunnel.contoso.com
- **Validity Period**: 1 year
- **AIA (Authority Information Access)**: HTTP location reachable from the Internet
- **CDP (CRL Distribution Points)**: HTTP location reachable from the Internet
- **Key Size**: 2048 bits

### Configure MTG service in Microsoft Intune admin center

#### Create the server configuration

This configuration defines the VPN settings the client will use to connect to the service. It starts by creating the “Server Configuration.”

1. In the Microsoft Intune admin center, select **Tenant administration** &gt; **Microsoft Tunnel Gateway** &gt; **Server configurations**.
2. Click **Create new**.
3. Enter a name to the server configuration, in this demo we use: “Contoso server configuration” and click **Next**.
4. In this section, configure the following settings:

    - **IP address range**: Leave this setting unchanged. This address range is used only for communication between the VPN client and the Tunnel server. The traffic remains within the Tunnel server and isn't routed to the corporate network.
    - **Server port**: enter the port the MTG server is listening for incoming VPN connection, by default the port is 443/TCP.
    - **DNS servers**: Enter the IP addresses of the DNS servers the VPN clients will use. Ensuring the DNS server can resolve both Internal and external names (or have a forwarder for names it cannot resolve). If multiple DNS servers are configured, verify all of them can resolve the same names.
    - **Split tunneling rules**: Specify the subnets that can be accessed via the VPN tunnel. The subnets must be in Classless Inter-Domain Routing (CIDR) format. There are two sections to configure: **IP ranges to include** and **IP ranges to exclude**.

        For example, you might configure an "include" rule for subnet 10.0.0.0 with a netmask of 255.0.0.0, then add 10.0.0.0/8 to the "IP ranges to include" section. Anything not defined in the "include" section will not be routed through the VPN tunnel (except in the iOS per-app VPN scenario, which ignores the split tunneling rules). If nothing is defined as included or excluded, all traffic will go through the VPN tunnel.

        Note

        Either *include* or *exclude* should be configured, but not both. If both are configured, all subnets that must be accessed by the VPN user would need to be explicitly declared in the configuration. Because organizations cannot be aware of all networks on the internet, it is nearly impossible for all subnets to be defined. If even one subnet is omitted, routing issues will occur, as any attempt to connect to an undefined network (not listed in *include* or *exclude*) will fail.

    [!\[Screenshot of Microsoft Intune portal – Server configuration creation.\](media/deployment-guide/source-p029-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p029-image-01.png#lightbox)

    *Figure 30. Microsoft Intune portal – Server configuration creation*
5. Click **Next**. Leave the **Scope tags** section as it is and then click **Next**.
6. **Review and Create** section summarizes the configuration, click **Create** to complete the process. This finalizes the server configuration.

#### Create the site

Next, create the Site for this configuration, the Site defines the VPN public name the clients will use to reach the VPN server, the VPN server upgrade methodology, and the Internal URL used for network access validation.

In the Microsoft Intune admin center, select **Tenant administration** &gt; **Microsoft Tunnel Gateway** &gt; **Sites**, then select **create**.

1. On the **Create a site** pane, enter a site name in the **Name** field, then click **Next**.
2. Under the **Settings** pane, configure the following properties:

    - **Public IP address or FQDN**: enter the public name the clients will connect to the VPN server.
    - **Server configuration**: Specifies which server configuration the VPN servers associated with this site will use. In this case we enter the name of the server configuration we created before: “Contoso server configuration”.
    - **URL for internal network access**: This property allows you to define a health URL available in the corporate network. The MTG server uses it to verify that it can reach an internal resource. If the server can access the URL, clients should be able to as well.
    - **Automatically upgrade servers at this site**: it is configured to yes to automatic update the servers once an upgrade is available.
    - Limit server upgrades to the maintenance window is configured to prevent server upgrades during business hours. This property allows you to define the start and end times for the upgrade, and it also allows you to define the time zone.

    [!\[Screenshot of Microsoft Intune portal – Site creation.\](media/deployment-guide/source-p030-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p030-image-01.png#lightbox)

    *Figure 31. Microsoft Intune portal – Site creation*
3. After completing the configuration, click **Next**. Leave the **Scope tags** section unchanged, then click **Next**.
4. Review the configuration in **Review and Create**, then click **Create** to complete the site configuration.

The Microsoft Intune configuration is ready to be deployed to the MTG server.

### Provision a Linux server to host Microsoft Tunnel: Create a RHEL 9.4 with podman

For this demonstration, a Hyper-V VM will be used. Since this is a single network adapter scenario, the VM will be connected to the same network switch that the on-premises resources and external firewall are connected to, as depicted in [Single-server architecture](tutorial-deployment-04-single-server#source-architecture-1) in this guide.

To create a Hyper-V virtual machine, follow the guidance from [how to create a VM on a Hyper-V server](/en-us/windows-server/virtualization/hyper-v/get-started/create-a-virtual-machine-in-hyper-v?tabs=hyper-v-manager#create-a-virtual-machine), on learn.microsoft.com.

You can obtain an ISO copy of Red Hat Enterprise Linux (RHEL) 9.4 from their website through a subscription your organization may have or via a developer subscription, as detailed on their website: https://developers.redhat.com/products/rhel/download. Review their developer subscription requirements to see if this option is available for you.

The configuration settings for this VM are:

- **Name**: demo1
- **Store location**: D:\VM's\demo1
- **Generation**: Generation 1
- **Startup memory**: 4096MB

    - **Use Dynamic Memory for this virtual machine**: enabled
- **Configure Networking**: **Connection**: Default Switch
- **Connect virtual hard disk**: Create a virtual hard disk

    - **Name**: demo1.vhdx
    - **Location**: D:\VM's\demo1\demo1\Virtual Hard Disks\
    - **Size**: 127GB
- **Installation options**: Install an operating system from a bootable CD/DVD-ROM

    - **Image file (.iso)**: rhel-9.4.iso

After creating the VM, install RHEL 9.4.

Note

These images are specific to RHEL 9.4 and may differ from the version you are installing. Always refer to the official RHEL documentation for the correct installation steps for your specific RHEL version.

1. After booting the VM, the ISO image will load, and the RHEL installation screen will appear, select “Install Red Hat Enterprise Linux 9.4”.

    [!\[Screenshot of RHEL installation – Start the installation.\](media/deployment-guide/source-p031-image-01.png)
 A screen shot of a computer](media/deployment-guide/source-p031-image-01.png#lightbox)

    *Figure 32. RHEL installation – Start the installation*
2. Select the language and region that apply to you, then click **continue**.

    [!\[Screenshot of RHEL installation – Language selection.\](media/deployment-guide/source-p031-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p031-image-02.png#lightbox)

    *Figure 33. RHEL installation – Language selection*
3. Configure the following options in the installation summary:

    - Installation destination: select it option to confirm default settings, then click **Done**.
    - Network & Host Name: In this scenario, only one network adapter is configured. Configure it with a static or dynamic IP based on your preferences to manage the network configuration. In this demo, we configured a static network setup, which includes the IP address, network subnet, default gateway, and DNS server. The server's hostname can also be configured at this stage. Once you are done with this configuration, click **Done**.
    - Connect to Red Hat: Edit this option to enter your authentication account or activation key. This configuration depends on the subscription you have with Red Hat. Once registration is completed, click **Done**.
    - **Software selection**: This option allows you to define the installation source. Red Hat CDN is the default, but you can change it depending on your requirements.
    - **Root Password**: To define the Root user’s password.
    - **User creation**: Create a user to manage the Operating System.

    [!\[Screenshot of RHEL installation – Installation summary.\](media/deployment-guide/source-p032-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p032-image-01.png#lightbox)

    *Figure 34. RHEL installation – Installation summary*
4. Once the requirements for the installation are completed, click **Begin installation**.
5. After installation completes, click **Reboot System** to reboot the server and finish the installation.

    [!\[Screenshot of RHEL installation – Installation completed.\](media/deployment-guide/source-p032-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p032-image-02.png#lightbox)

    *Figure 35. RHEL installation – Installation completed*
6. Podman is installed by default. Run `podman version` to confirm that it is installed and view its version. If you need to install it, run `dnf install podman`.

    [!\[Screenshot of RHEL – review Podman version.\](media/deployment-guide/source-p033-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p033-image-01.png#lightbox)

    *Figure 36. RHEL – review Podman version*

### Install Microsoft Tunnel Gateway on RHEL 9.4 VM

With the server ready, configure the prerequisites before installing Microsoft Tunnel Gateway. Run each command as the root user.

1. Enable IP forwarding:

    - Run `nano /etc/sysctl.conf` to edit the file, and add:

    ```ini
    # Uncomment the next line to enable packet forwarding for IPv4
    net.ipv4.ip_forward=1
    ```

    - Then, run: `sysctl -p` to apply the change.

    [!\[Screenshot of MTG installation – pre-requisites.\](media/deployment-guide/source-p033-image-02.png)
 A screen shot of a computer screen](media/deployment-guide/source-p033-image-02.png#lightbox)

    *Figure 37. MTG installation – pre-requisites*
2. Load ip\_tables into kernel: Run `echo ip_tables > /etc/modules-load.d/mstunnel_iptables.conf`.
3. Load tun into kernel: Run `echo tun > /etc/modules-load.d/mstunnel_tun.conf`.
4. Reboot the server.

    [!\[Screenshot of MTG installation – pre-requisites.\](media/deployment-guide/source-p033-image-03.png)
 Figure 38. MTG installation – pre-requisites](media/deployment-guide/source-p033-image-03.png#lightbox)

    *Figure 38. MTG installation – pre-requisites*

#### Run the readiness checks

Next, use the mst-readiness script to validate if the network and authentication prerequisites are in place:

1. Download the script from [MTG readiness tool](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites#run-the-readiness-tool).
2. Make it executable by running `chmod +x mst-readiness`.
3. Run the following commands:

    - `./mst-readiness network` to validate the server can reach the Intune service endpoints.
    - `./mst-readiness utils` to make sure the prerequisites are in place.
    - `./mst-readiness account` to ensure the server can enroll in Intune. It requires an account with Intune service administrator permission, as well as an Intune license assigned.

#### Installing Microsoft Tunnel Gateway

Download the installer and register the Tunnel server with Intune by using these steps:

1. From the Linux server, run `wget --output-document=mstunnel-setup https://aka.ms/microsofttunneldownload` to download the [setup file](https://aka.ms/microsofttunneldownload).
2. Make the file executable by running `chmod +x mstunnel-setup`. The following screenshot shows the result:

    [!\[Screenshot of Figure39. MTG installation – download mstunnel-setup.\](media/deployment-guide/source-p034-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p034-image-01.png#lightbox)

    *Figure39. MTG installation – download mstunnel-setup*
3. After making the file executable, run `./mstunnel-setup` as root to start the installation.
4. The binaries will be downloaded, and the EULA prompt will appear. Scroll to the end of the EULA and press q to exit. Then accept the terms of the license by typing yes.

    [!\[Screenshot of MTG installation – running installation.\](media/deployment-guide/source-p034-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p034-image-02.png#lightbox)

    *Figure 40. MTG installation – running installation*
5. When the installer creates the directory for the configuration files, complete the two tasks named “Admin task 1” and “Admin task 2”.

    - Task 1: Validate that the information in the env.sh file is correct. It should match the details outlined in Task 1.
    - Task 2: This step provides instructions for importing the TLS certificate. The PFX format is the simplest method for importing, and this is the method used in this demo.
6. Open a second terminal to perform these tasks.

    - For Task 1, run: `cat /etc/mstunnel/env.sh` to print the env.sh file content, file contains the environment variables, in this demo:

    ```bash
    LANG=en_US.UTF-8
    Intune_env=PE
    ServerName=demo1
    ```

    [!\[Screenshot of MTG installation – env.sh validation.\](media/deployment-guide/source-p035-image-01.png)
 A black screen with white text](media/deployment-guide/source-p035-image-01.png#lightbox)

    *Figure 41. MTG installation – env.sh validation*

    - For Task 2, the TLS certificate PFX file was copied from a Windows machine (which was used to request the certificate) to the MTG server. The scp tool was used for the copy operation, but other tools can be used as well, in this demo: `scp c:\users\administrator\desktop\site.pfx may@172.31.185.194:/tmp/site.pfx`.

    [!\[Screenshot of MTG installation – TLS certificate copy.\](media/deployment-guide/source-p035-image-02.png)
 Figure 42. MTG installation – TLS certificate copy](media/deployment-guide/source-p035-image-02.png#lightbox)

    *Figure 42. MTG installation – TLS certificate copy*
7. Move the site.pfx file from “*/tmp”* to desired location “*/etc/mstunnel/private”*. Both admin tasks are completed by now.
8. Return to the first terminal, where the installation is running, and type yes. The installer downloads the payload from Microsoft endpoints to “*/etc/mstunnel”* and creates the agent service. When prompted, enter the TLS server certificate's password.

    [!\[Screenshot of MTG installation – TLS certificate configuration.\](media/deployment-guide/source-p036-image-01.png)
 A screenshot of a computer screen](media/deployment-guide/source-p036-image-01.png#lightbox)

    *Figure 43. MTG installation – TLS certificate configuration*
9. Enter the TLS certificate's password. The certificate will be installed, then the sign-in request to enroll the server in your Intune tenant is prompted. The prompt will provide a code needed to authenticate.

    [!\[Screenshot of MTG installation – MTG server registration.\](media/deployment-guide/source-p036-image-02.png)
 A screen shot of a computer](media/deployment-guide/source-p036-image-02.png#lightbox)

    *Figure 44. MTG installation – MTG server registration*
10. On a machine with a user interface, open a browser at https://microsoft.com/devicelogin. Enter the code shown on the Linux server and click **Next**.

    [!\[Screenshot of MTG installation – Authentication phase, enter code.\](media/deployment-guide/source-p036-image-03.png)
 A screenshot of a computer error](media/deployment-guide/source-p036-image-03.png#lightbox)

    *Figure 45. MTG installation – Authentication phase, enter code*
11. Enter the username of an account with Intune service administrator permission and an assigned Intune license. Click **Next**, enter the password, and click **Sign in**.

    [!\[Screenshot of MTG installation – Authentication phase enter email address.\](media/deployment-guide/source-p037-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p037-image-01.png#lightbox)

    *Figure 46. MTG installation – Authentication phase enter email address*
12. When prompted to confirm that you are signing in to Microsoft Tunnel Gateway Agent, click **Continue**.

    [!\[Screenshot of MTG installation – enroll MTG in Intune.\](media/deployment-guide/source-p037-image-02.png)
 A screenshot of a computer error](media/deployment-guide/source-p037-image-02.png#lightbox)

    *Figure 47. MTG installation – enroll MTG in Intune*

    [!\[Screenshot of MTG installation – Authentication phase completed.\](media/deployment-guide/source-p037-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p037-image-03.png#lightbox)

    *Figure 48. MTG installation – Authentication phase completed*
13. Return to the MTG installer and select the site ID for the correct site. Copy the value into the “*enter site ID to join*” prompt so that the server receives the appropriate server configuration from Intune.

    [!\[Screenshot of Figure49. MTG installation – site selection.\](media/deployment-guide/source-p037-image-04.png)
 A screenshot of a computer program](media/deployment-guide/source-p037-image-04.png#lightbox)

    *Figure49. MTG installation – site selection*
14. The server configuration associated with the selected site is downloaded to the server. The server then creates the “mstunnel-server” container and restarts it to apply the configuration. This completes the installation process.

    [!\[Screenshot of MTG installation – installation completed.\](media/deployment-guide/source-p038-image-01.png)
 A screen shot of a computer screen](media/deployment-guide/source-p038-image-01.png#lightbox)

    *Figure 50. MTG installation – installation completed*

#### Check the server health

The server will appear in the Microsoft Intune admin center, which may take a few minutes to report its health status.

[!\[Screenshot of Intune portal – list new server.\](media/deployment-guide/source-p038-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p038-image-02.png#lightbox)

*Figure 51. Intune portal – list new server*