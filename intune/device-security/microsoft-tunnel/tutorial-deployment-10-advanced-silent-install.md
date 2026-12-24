---
title: 'Tutorial: Configure Microsoft Tunnel settings and silent installation - Microsoft Intune | Microsoft Learn'
description: Configure advanced Microsoft Tunnel settings with Microsoft Graph. Follow the silent installation and reinstallation examples for Linux gateway servers.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-10-advanced-silent-install
platformId: c8923c05-202c-15f4-80be-baf772f573d0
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
document_id: 964b02b2-2081-f668-dab7-d2a5aa2791ac
document_version_independent_id: 964b02b2-2081-f668-dab7-d2a5aa2791ac
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-10-advanced-silent-install.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-10-advanced-silent-install
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-10-advanced-silent-install.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-10-advanced-silent-install.md
---

# Tutorial: Configure Microsoft Tunnel settings and silent installation - Microsoft Intune

This is part 10 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to configure Microsoft Tunnel settings and silent installation. Review the prerequisites before you begin.

In this tutorial, you:

- Configure advanced settings through Graph Explorer
- Follow the silent reinstallation procedure
- Follow the silent new-installation procedure

## Prerequisites

- Review the preceding part: [Tutorial: Configure rootless Microsoft Tunnel and IP bans](tutorial-deployment-09-rootless-ip-ban).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Deploy custom server configuration settings

When deploying MTG, administrators typically configure server settings through the Server configuration experience in the Microsoft Intune admin center. The portal provides options for managing the most used server settings.

Some scenarios require additional configuration that isn't exposed in the Intune admin center, such as modifying the MTU, adjusting session timeout values, or configuring supported TLS ciphers. These advanced settings can be deployed through Microsoft Graph.

Using Microsoft Graph allows administrators to configure settings that are written to the Tunnel server configuration and persist across server upgrades.

The following example demonstrates how to configure advanced settings by using Graph Explorer.

1. Open https://developer.microsoft.com/en-us/graph/graph-explorer.
2. Sign in with an admin account with permissions to manage MTG server settings.
3. Run the following GET request:

    https://graph.microsoft.com/beta/deviceManagement/microsoftTunnelConfigurations
4. Locate the server configuration you want to modify and copy its ID value.

    [!\[Screenshot of Graph Explorer. Get the site configuration id.\](media/deployment-guide/source-p075-image-01.png)
 Figure 100. Graph Explorer. Get the site configuration id](media/deployment-guide/source-p075-image-01.png#lightbox)

    *Figure 100. Graph Explorer. Get the site configuration id*
5. Append the configuration ID to the URL used in the previous GET request. In the Request body section, specify the setting name and value to configure. Change the request method to PATCH and execute the request to apply the update.

    The following example updates the session-timeout setting to 5000:

    Note

    Note that the request body section should contain the settings you wish to update. Consider the format:

> 
> 
>     ```json
>     { 
>        "advancedSettings": [ 
>            { 
>                "name":
>     "session-timeout", 
>                "value": "5000" 
>            } 
>        ] 
>     }
>     ```

    A successful request returns a 204 No Content response.

    [!\[Screenshot of Graph Explorer. Apply custom settings.\](media/deployment-guide/source-p076-image-01.png)
 Figure 101. Graph Explorer. Apply custom settings](media/deployment-guide/source-p076-image-01.png#lightbox)

    *Figure 101. Graph Explorer. Apply custom settings*
6. To verify the change, run the GET request again and confirm that the updated value is returned.

    [!\[Screenshot of Graph Explorer. Confirm change applied.\](media/deployment-guide/source-p076-image-02.png)
 Figure 102. Graph Explorer. Confirm change applied](media/deployment-guide/source-p076-image-02.png#lightbox)

    *Figure 102. Graph Explorer. Confirm change applied*

### Additional information

Multiple settings can be updated in a single PATCH request. For example:

```json
{ 
   "advancedSettings": [ 
       { 
           "name":
"session-timeout", 
           "value": "5000" 
       }, 
  { 
        "name": "mtu", 
        "value": "1280" 
    }, 
    { 
        "name": "try-mtu-discovery", 
        "value": "False" 
    } 
   ] 
} 
```

In the request body:

- `name` specifies the setting to configure.
- `value` specifies the value assigned to that setting.

To review the settings currently configured on a Tunnel server, run:

```bash
cat /etc/mstunnel/ocserv.conf
```

Note

If a setting already exists, the new value replaces the existing value. If an unsupported or invalid value is specified, the VPN service ignores the setting.

## Silent reinstallation of MTG

A MTG server can be reinstalled in the silent mode in which no input is needed during the installation. A reinstalled MTG keeps the same server ID and is kept associated with the same server object in the Microsoft Intune admin center. The MTG server it replaces should be offline but not uninstalled - an uninstallation using command `mst-cli uninstall` will remove the server from the admin center. Silent reinstallation can be used in the scenarios where a server needs to be moved to a reprovisioned or new host while keeping its existing configurations. The new host needs to be behind the same load balancer as the old one.

Before bringing the old MTG server offline, save all the contents (subfolders, files, and their permissions) under the folder /etc/mstunnel to a secure location. The recommended command to archive the contents is:

```bash
tar -cvf tunnel_settings.tar -C /etc/mstunnel .
```

Use the following steps to silently reinstall the server to the new host:

1. Ensure all the Tunnel server prerequisites are met on the new host.
2. Bring the old server offline by running `mst-cli agent stop` and `mst-cli server stop`, or by shutting the server down. The server will appear to be offline in the Intune admin center. If the old server is still online after the reinstallation both servers will share the same server ID and be managed under the same server in the Intune admin center. It is also important not to uninstall the old server using `mst-cli uninstall` otherwise the server will be removed from the Intune admin center. Once the process is completed, the old server can be decommissioned using different methods, such as reinstalling the OS or wiping the disk where the MTG was installed. Manual cleanup, like deleting the /etc/mstunnel directory or Podman/Docker containers, could leave dependencies and logs on the system.
3. Create the “/etc/mstunnel” directory and copy the saved contents into it. If you used the recommended tar command to archive the contents, run the following command to extract them:

    ```bash
    tar -xvf tunnel_settings.tar -C /etc/mstunnel
    ```
4. Download the latest installer (mstunnel-setup). Run the following command to reinstall:

    ```bash
    mst_no_prompt=1 ./mstunnel-setup
    ```
5. Verify the health status of the gateway instance in the admin console. The new server will start reporting its health status as soon as the reinstallation is completed.

The name of the reinstalled server will remain the same as the old one, which is the host name of the old host. It can be changed in the admin center as needed.

## Silent installation of MTG

A new MTG server can be installed in the silent mode in which no input is needed during the installation. Silent installation can be used in MTG server installation automation.

The process consists of two parts as some setting files need to be pre-fetched from Intune. The following steps can be run on any Ubuntu or Red Hat machine.

1. Create a directory that will store the Intune settings for Microsoft Tunnel. Ensure the folder is at a secure location as it will store the client certificate used for authentication to Microsoft Intune: mkdir tunnel\_settings
2. Prefetch the Tunnel setting files (replace “podman” with “docker” if running on Ubuntu):

    ```bash
    podman run -it --rm -v=./tunnel_settings:/etc/ocserv \
    -v /run/systemd/journal/socket:/run/systemd/journal/socket \
    mcr.microsoft.com/tunnel/gateway/agent mstunnel configure
    ```

    Intune admin credentials will be needed to complete the above step.

With the Microsoft Tunnel settings ready, connect to the target server for the silent installation and complete the remaining steps:

1. Create the settings directory structure for MTG:

    ```bash
    mkdir /etc/mstunnel        
    mkdir /etc/mstunnel/private
    mkdir /etc/mstunnel/certs
    ```
2. Copy the Tunnel settings created during step 2:

    ```bash
    cp -r <tunnel_settings_location>/* /etc/mstunnel/
    ```
3. Mark EULA acceptance:

    ```bash
    touch /etc/mstunnel/EulaAccepted
    ```
4. Copy the MTG TLS certificate and key (PEM format):

    ```bash
    cp <cert_file_location> /etc/mstunnel/certs/site.crt
    cp <key_file_location> /etc/mstunnel/private/site.key
    ```
5. Download the installation script. Make it executable, then run it to complete the installation:

    ```bash
    wget --output-document=mstunnel-setup https://aka.ms/microsofttunneldownload
    chmod +x mstunnel-setup
    mst_no_prompt=1 ./mstunnel-setup
    ```