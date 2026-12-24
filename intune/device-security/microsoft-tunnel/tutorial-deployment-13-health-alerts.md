---
title: 'Tutorial: Monitor Microsoft Tunnel health with Power Automate - Microsoft Intune | Microsoft Learn'
description: Monitor Microsoft Tunnel health with Power Automate. Register an application, query server health with Microsoft Graph, and send Microsoft Teams notifications.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-13-health-alerts
platformId: 67b8b3e8-597d-1235-54aa-cc843dc28761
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
document_id: 12e505a2-5566-b870-a3a3-e8a6f8787c52
document_version_independent_id: 12e505a2-5566-b870-a3a3-e8a6f8787c52
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-13-health-alerts.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-13-health-alerts
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-13-health-alerts.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-13-health-alerts.md
---

# Tutorial: Monitor Microsoft Tunnel health with Power Automate - Microsoft Intune

This is part 13 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to monitor Microsoft Tunnel health with Power Automate. Review the prerequisites before you begin.

In this tutorial, you:

- Use the operations commands and portal health views
- Configure the Microsoft Entra application and Power Automate flow
- Configure the Microsoft Teams health notification

## Prerequisites

- Review the preceding part: [Tutorial: Troubleshoot Microsoft Tunnel connections](tutorial-deployment-12-troubleshoot).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Operations

In this section, we will cover what’s available from a monitoring and reporting perspective with MTG. To begin, as an IT pro, you should become familiar with the `mst-cli` command to monitor and perform some management tasks. The command allows you to restart the server and agent containers, check the server status, replace the TLS certificate, list the VPN clients, and more. These are well documented at [mst-cli command-line tool for Microsoft Tunnel Gateway](/en-us/mem/intune/protect/microsoft-tunnel-reference#mst-cli-command-line-tool-for-microsoft-tunnel-gateway) on learn.microsoft.com.

For example, you can use `mst-cli servers show users` to list the users connected to the VPN via the server where the command is executed:

[!\[Screenshot of mst-cli command – list connected users.\](media/deployment-guide/source-p091-image-01.png)
 Figure 120. mst-cli command – list connected users.](media/deployment-guide/source-p091-image-01.png#lightbox)

*Figure 120. mst-cli command – list connected users.*

Or you can include the user ID to search for a specific user’s connection, for example: `mst-cli servers show user userID`

Note

One way to list the user ID is to open the Azure portal and select **Entra ID** &gt; **Manage** &gt; **Users**. Select the desired user, and the value will be listed under the **Object ID** property.

[!\[Screenshot of mst-cli command – list connected user details.\](media/deployment-guide/source-p091-image-02.png)
 A computer screen shot of a computer](media/deployment-guide/source-p091-image-02.png#lightbox)

*Figure 121. mst-cli command – list connected user details*

This could be useful, for example, if your MTG site has multiple servers behind a load balancer and you need to identify which server is handling a specific connection. This command will help you determine that. If, instead, you get a “user or ID not found” output, it means that the server is not handling the connection. In that case, run the query on the next server.

## Monitoring

As an IT pro you can view the server configuration and server health in the Microsoft Intune admin center. For documentation you can reference [Use the admin center UI](/en-us/mem/intune/protect/microsoft-tunnel-monitor#use-the-admin-center-ui) on learn.microsoft.com.

[!\[Screenshot of Intune console – MTG server health status.\](media/deployment-guide/source-p092-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p092-image-01.png#lightbox)

*Figure 122. Intune console – MTG server health status*

The server’s “Name” is a hyperlink which will allow you to have a deeper look at several key metrics.

[!\[Screenshot of Intune console – MTG server health status details.\](media/deployment-guide/source-p092-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p092-image-02.png#lightbox)

*Figure 123. Intune console – MTG server health status details*

The thresholds for metrics can be adjusted. See: [Manage health status thresholds](/en-us/mem/intune/protect/microsoft-tunnel-monitor#manage-health-status-thresholds) on learn.microsoft.com.

## Monitor Microsoft Tunnel Gateway servers health with Power Automate

MTG server health is available in the Microsoft Intune admin center. However, administrators might not continuously monitor the portal and could become aware of a server issue only after users report problems accessing internal resources.

You can use Microsoft Graph and Power Automate to periodically check the health of Tunnel servers and proactively notify administrators when a server requires attention.

The following example uses an application registered in Microsoft Entra ID to authenticate to Microsoft Graph. The application uses the OAuth 2.0 client credentials flow, which allows the scheduled flow to authenticate with the application's identity without requiring a user to sign in.

Important

- *The Microsoft Tunnel Graph API used in this example is available through the Microsoft Graph /beta endpoint. Microsoft supports the Intune /beta APIs, but beta APIs are subject to changes.*
- *Note: The HTTP connector used in this example is a Premium connector in Power Automate. Verify that your Power Automate license includes access to Premium connectors before implementing the workflow.*

### Register an application in Microsoft Entra ID

Note

Note this step may be optional if you already have a registered app with the required permissions assigned.

Because the Power Automate flow queries a protected Microsoft Graph API, an application must be registered in Microsoft Entra ID and granted permission to read the required Intune configuration information.

1. In the Microsoft Entra admin center, go to the **Enterprise Application** , select **New Application** and then **Create your own application**.
2. Enter a name for the application, select: “Register an application to integrate with Microsoft Entra ID (App you’re developing)”, then select **Create**.

    [!\[Screenshot of Monitoring – create Entra ID application.\](media/deployment-guide/source-p093-image-01.png)
 Figure 124. Monitoring – create Entra ID application.](media/deployment-guide/source-p093-image-01.png#lightbox)

    *Figure 124. Monitoring – create Entra ID application.*
3. Configure **Supported account types** to Single tenant only. Leave the **Redirected URI** empty. Then, click **Register**.

    [!\[Screenshot of Monitoring – configure Entra ID application.\](media/deployment-guide/source-p093-image-02.png)
 Figure 125. Monitoring – configure Entra ID application.](media/deployment-guide/source-p093-image-02.png#lightbox)

    *Figure 125. Monitoring – configure Entra ID application.*
4. After registration, record the following values from the application's Overview page:

    - Application (client) ID
    - Directory (tenant) ID

    You'll use these values later when configuring authentication in Power Automate.
5. Once the app is registered, grant the read-only permission to perform the operation. To do it go to the app we just registered. Select **Permissions** and then **Application registration**.

    [!\[Screenshot of Monitoring –Entra ID application configure permissions.\](media/deployment-guide/source-p094-image-01.png)
 Figure 126. Monitoring –Entra ID application configure permissions.](media/deployment-guide/source-p094-image-01.png#lightbox)

    *Figure 126. Monitoring –Entra ID application configure permissions.*
6. Select **Add a permission** and under Microsoft APIs, select **Microsoft Graph**, then **Application permissions**; finally, select DeviceManagementConfiguration.Read.All.

    [!\[Screenshot of Monitoring –Entra ID application permissions.\](media/deployment-guide/source-p094-image-02.png)
 Figure 127. Monitoring –Entra ID application permissions](media/deployment-guide/source-p094-image-02.png#lightbox)

    *Figure 127. Monitoring –Entra ID application permissions*
7. After adding permissions, click: **Grant admin consent for *your\_tenant\_name***. It should look as follows:

    [!\[Screenshot of Monitoring –Entra ID application permissions.\](media/deployment-guide/source-p095-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p095-image-01.png#lightbox)

    *Figure 128. Monitoring –Entra ID application permissions*

    [!\[Screenshot of Monitoring –Entra ID API permissions.\](media/deployment-guide/source-p095-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p095-image-02.png#lightbox)

    *Figure 129. Monitoring –Entra ID API permissions*
8. Next, under **Manage**, select **Certificates & secrets** &gt; **New client secret**. This secret will be used by the Power Automate flow to authenticate as itself against the Graph API.
9. Give a description and set the expiration time that meets your organization’s credential-management policy, then select **Add**.

    [!\[Screenshot of Monitoring – health status creates certificates &amp;amp; secrets.\](media/deployment-guide/source-p095-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p095-image-03.png#lightbox)

    *Figure 130. Monitoring – health status creates certificates & secrets.*
10. Copy and securely store the value of the client secret. The secret value is displayed only when it's created and is required later when you configure authentication in Power Automate.

    Restrict access to the stored secret. Rotate it before it expires and update the flow's stored credential. If you suspect exposure, revoke the secret and replace it.

    [!\[Screenshot of Monitoring – health status, copy value ID.\](media/deployment-guide/source-p096-image-01.png)
 Figure 131. Monitoring – health status, copy value ID.](media/deployment-guide/source-p096-image-01.png#lightbox)

    *Figure 131. Monitoring – health status, copy value ID.*

After completing app registration, configure Power Automate.

### Create the Power Automate flow

Create a scheduled flow that checks Tunnel server health and sends a Microsoft Teams notification:

1. Go to the Power Automate portal at https://make.powerautomate.com, select **My Flows** &gt; **New Flow** &gt; **Scheduled Cloud Flow**.

    [!\[Screenshot of Power Automate – create flow.\](media/deployment-guide/source-p096-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p096-image-02.png#lightbox)

    *Figure 132. Power Automate – create flow*
2. Configure the start time and the recurrence interval for the flow. In this example, configure the flow to check the server health every hour.

    [!\[Screenshot of Power Automate – set schedule.\](media/deployment-guide/source-p096-image-03.png)
 Figure 133. Power Automate – set schedule](media/deployment-guide/source-p096-image-03.png#lightbox)

    *Figure 133. Power Automate – set schedule*
3. Add an HTTP action to query the Microsoft Tunnel Gateway site that you want to monitor.

    Under Parameters:

    - **Method**: GET
    - **URI**: [https://graph.microsoft.com/beta/deviceManagement/microsoftTunnelSites/{microsoftTunnelSiteId}/microsoftTunnelServers](https://graph.microsoft.com/beta/deviceManagement/microsoftTunnelSites/%7bmicrosoftTunnelSiteId%7d/microsoftTunnelServers)

        To obtain the {microsoftTunnelSiteId}, in the **Intune admin center**, select **Tenant Administration** &gt; **Microsoft Tunnel Gateway** &gt; **Sites**, and then select the site you want to monitor. Copy the site ID from the browser URL.

    [!\[Screenshot of Power Automate – obtain MTG site ID.\](media/deployment-guide/source-p097-image-01.png)
 Figure 134. Power Automate – obtain MTG site ID](media/deployment-guide/source-p097-image-01.png#lightbox)

    *Figure 134. Power Automate – obtain MTG site ID*

    - Under **Advanced parameters**, enable **Authentication** and configure the following values.

        - **Authentication Type**: Active Directory OAuth.
        - The **authority**: https://login.microsoft.com.
        - **Tenant ID**: which is listed under the basic information of the Entra ID portal.
        - **Audience**: which is the API our registered app has permissions on: https://graph.microsoft.com.
        - **Client ID**: which is the Application ID our registered app has assigned.
        - **Credential type**: Secret.
        - **Secret**: is the value that you saved during the app registration process.

    [!\[Screenshot of Power Automate – HTTP flow configuration.\](media/deployment-guide/source-p098-image-01.png)
 Figure 135. Power Automate – HTTP flow configuration.](media/deployment-guide/source-p098-image-01.png#lightbox)

    *Figure 135. Power Automate – HTTP flow configuration.*

    Note

    If you have multiple MTG sites, create an HTTP action for each site that you want to monitor. You can use parallel branches so that the HTTP action run independently and simultaneously.
4. Add a Parse JSON action to parse the JSON response returned by the HTTP action. Configure the following fields:

    - **Content**: select Body from the HTTP action
    - The **Schema**: Copy and paste the following JSON schema. You don’t need to use Generate from sample.

    ```json
    {
        "type": "object",
        "properties": {
            "@@odata.context": {
                "type": "string"
            },
            "value": {
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "id": {
                            "type": "string"
                        },
                        "displayName": {
                            "type": "string"
                        },
                        "tunnelServerHealthStatus": {
                            "type": "string"
                        },
                        "lastCheckinDateTime": {
                            "type": "string"
                        },
                        "agentImageDigest": {
                            "type": "string"
                        },
                        "serverImageDigest": {
                            "type": "string"
                        }
                    },
                    "required": [
                        "id",
                        "displayName",
                        "tunnelServerHealthStatus",
                        "lastCheckinDateTime",
                        "agentImageDigest",
                        "serverImageDigest"
                    ]
                }
            }
        }
    }
    ```

    [!\[Screenshot of Power Automate – HTTP body configuration.\](media/deployment-guide/source-p100-image-01.png)
 Figure 136. Power Automate – HTTP body configuration.](media/deployment-guide/source-p100-image-01.png#lightbox)

    *Figure 136. Power Automate – HTTP body configuration.*
5. Add an Apply to each control. Under Select an output from previous steps, select the value output from the Parse JSON action. In this example, select Body value.

    This allows the flow to process each Tunnel server returned for the site individually.

    [!\[Screenshot of Power Automate – Apply to each control.\](media/deployment-guide/source-p100-image-02.png)
 Figure 137. Power Automate – Apply to each control](media/deployment-guide/source-p100-image-02.png#lightbox)

    *Figure 137. Power Automate – Apply to each control.*
6. Inside Apply to each, add a Condition action. Configure the condition as follows:

    ```plaintext
    tunnelServerHealthStatus is not equal to healthy
    ```

    If tunnelServerHealthStatus isn't healthy, the flow proceeds to the If yes branch. If the server is healthy, no action is taken.

    This configuration generates a notification for any health state other than healthy, including states such as unhealthy, warning, offline, upgradeFailed, and upgradeInProgress.

    [!\[Screenshot of Power Automate – condition action.\](media/deployment-guide/source-p100-image-03.png)
 Figure 138. Power Automate – condition action](media/deployment-guide/source-p100-image-03.png#lightbox)

    *Figure 138. Power Automate – condition action.*
7. In the If yes branch, add the Post message in a chat or channel Microsoft Teams action. Configure the following fields:

    - **Post as**: Flow bot
    - **Post in** chat with flow bot
    - **Recipient**: Enter the Microsoft Teams address of the recipient.
    - **Message**: Enter the notification message. Use dynamic content to include information about the affected server, such as its display name, health status, and last check-in time.

    [!\[Screenshot of Power Automate – Condition configuration.\](media/deployment-guide/source-p101-image-01.png)
 Figure 139. Power Automate – Condition configuration.](media/deployment-guide/source-p101-image-01.png#lightbox)

    *Figure 139. Power Automate – Condition configuration.*

### Monitor additional sites

If you have more than one Microsoft Tunnel Gateway site, add a parallel branch for each additional site that you want to monitor.

Because the URI in each HTTP action contains a specific site ID, configure the corresponding {microsoftTunnelSiteId} for each branch.

The following example shows multiple Tunnel servers distributed across two sites.

[!\[Diagram of Power Automate – flow diagram.\](media/deployment-guide/source-p101-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p101-image-02.png#lightbox)

*Figure 140. Power Automate – flow diagram.*

### Review the Teams notification

When the flow runs, it evaluates the health status of each Tunnel server. If a server matches the configured condition, the flow sends a Microsoft Teams notification to the configured recipient. This allows administrators to investigate the server status before users report connectivity issues.

The following example shows a server health notification received through Microsoft Teams.

[!\[Screenshot of Power Automate – health status notification via Teams.\](media/deployment-guide/source-p102-image-01.png)
 Figure 141. Power Automate – health status notification via Teams.](media/deployment-guide/source-p102-image-01.png#lightbox)

*Figure 141. Power Automate – health status notification via Teams.*