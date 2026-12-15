---
title: Manually Configure Jamf Pro Integration with Microsoft Intune - Microsoft Intune | Microsoft Learn
description: Manually integrate Jamf Pro with Intune to enforce macOS device compliance. Learn how to register an Entra app, set permissions, and connect both consoles.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/conditional-access-integration/setup-jamf-manually
platformId: a35b24dd-ab39-f50c-0bf6-0dd33afd70af
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- conditional-access
- sub-device-compliance
ms.subservice: protect
ms.date: 2026-12-01T00:00:00Z
ms.topic: how-to
document_id: 5ba5e075-b6da-f9fe-2e94-3051b2d728e2
document_version_independent_id: 5ba5e075-b6da-f9fe-2e94-3051b2d728e2
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/conditional-access-integration/setup-jamf-manually.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/conditional-access-integration/setup-jamf-manually
moniker_range_name: ''
source_path: intune/device-security/conditional-access-integration/setup-jamf-manually.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/conditional-access-integration/setup-jamf-manually.md
---

# Manually Configure Jamf Pro Integration with Microsoft Intune - Microsoft Intune

Important

**Jamf macOS device support for Conditional Access is being deprecated**.

Beginning on January 31, 2025, the platform that Jamf Pro's Conditional Access feature is built on will no longer be supported.

If you use Jamf Pro's Conditional Access integration for macOS devices, follow Jamf's documented guidelines to migrate your devices to Device Compliance integration at [Migrating from macOS Conditional Access to macOS Device Compliance – Jamf Pro Documentation](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/Conditional_Access.html#ariaid-title6).

If you need help, contact [***Jamf Customer Success***](https://jamf.service-now.com/csm). For more information, see the blog post at [**https://aka.ms/Intune/Jamf-Device-Compliance**](https://aka.ms/Intune/Jamf-Device-Compliance).

Tip

For guidance for integrating Jamf Pro with Intune and Microsoft Entra ID, including how to configure Jamf Pro to deploy the Intune Company Portal app to devices you manage with Jamf Pro, see [Integrate Jamf Pro with Intune to report compliance to Microsoft Entra ID](../compliance/jamf-entra-id).

Microsoft Intune supports integrating your Jamf Pro deployment to bring device compliance and Conditional Access policies to your macOS devices. Through integration, you can require that your macOS devices that are managed by Jamf Pro meet your Intune device compliance requirements before those devices are allowed to access your organization's resources. Resource access is controlled by your Microsoft Entra Conditional Access policies in the same way as for devices managed through Intune.

When Jamf Pro integrates with Intune, you can sync the inventory data from macOS devices with Intune, through Microsoft Entra ID. Intune's compliance engine then analyzes the inventory data to generate a report. Intune's analysis is combined with intelligence about the device user's Microsoft Entra identity to drive enforcement through Conditional Access. Devices that are compliant with the Conditional Access policies can gain access to protected company resources.

This article can help you manually integrate Jamf Pro with Intune.

Tip

Instead of manually configuring Jamf Pro integration with Intune, we recommend configuring and using the [Jamf Cloud Connector with Microsoft Intune](configure-jamf-cloud-connector). The Cloud Connector automates many of the steps that are required when you manually configure integration.

After you configure integration, [configure Jamf and Intune to enforce compliance with Conditional Access](assign-jamf-policies) on devices managed by Jamf.

## Prerequisites

### Products and services

You need the following to configure Conditional Access with Jamf Pro:

- Jamf Pro 10.1.0 or later
- Microsoft Intune and Microsoft Entra ID P1 licenses (recommended Microsoft Enterprise Mobility + Security license bundle)
- Global Administrator role in Microsoft Entra ID
- A user with Microsoft Intune Integration privileges in Jamf Pro
- [Company Portal app for macOS](https://aka.ms/macoscompanyportal)
- macOS devices with OS X 10.12 Yosemite or later

### Network ports

The following ports should be accessible for Jamf and Intune to integrate correctly:

- **Intune**: Port 443
- **Apple**: Ports 2195, 2196, and 5223 (push notifications to Intune)
- **Jamf**: Ports 80 and 5223

To allow APNS to function correctly on the network, you must also enable outgoing connections to, and redirects from:

- The Apple 17.0.0.0/8 block over TCP ports 5223 and 443 from all client networks.
- Ports 2195 and 2196 from Jamf Pro servers.

For more information about these ports, see the following articles:

- [Network endpoints for Microsoft Intune](../../fundamentals/endpoints)
- [Network Ports Used by Jamf Pro](https://www.jamf.com/jamf-nation/articles/34/network-ports-used-by-jamf-pro)
- [TCP and UDP ports used by Apple software products](https://support.apple.com/HT202944)

## Connect Intune to Jamf Pro

To connect Intune with Jamf Pro:

1. Create a new application in Azure.
2. Enable Intune to integrate with Jamf Pro.
3. Configure Conditional Access in Jamf Pro.

### Create an application in Microsoft Entra ID

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID** &gt; **App Registrations**, and then select **New registration**.
2. On the **Register an application** page, specify the following details:

    - For **Name**, enter a meaningful application name, for example *Jamf Conditional Access*.
    - For **Supported account types**, select **Accounts in any organizational directory**.
    - For **Redirect URI**, leave the default of Web, and then specify the URL for your Jamf Pro instance.
3. Select **Register** to create the application and to open the **Overview** page for the new app.
4. On the app **Overview** page, copy the **Application (client) ID** value and record it for use in later procedures.
5. Under **Manage**, select **Certificates & secrets**.
6. Select **New client secret**. Enter a value in **Description**, select any option for **Expires** and choose **Add**.

    Important

    Before you leave this page, copy the value for the client secret and record it for later use. You need this value in later procedures. This value isn't available again without recreating the app registration.
7. Select **API permissions** under **Manage**.
8. On the API permissions page, remove all permissions from this app by selecting the **...** icon next to each existing permission. The integration fails if there are any unexpected extra permissions in this app registration.
9. Add permissions to update device attributes. At the top left of the **API permissions** page, select **Add a permission** to add a new permission.
10. On the **Request API permissions** page, select **Intune**, and then select **Application permissions**. Select only **update\_device\_attributes** and save the new permission.
11. Under **Microsoft Graph**, select **Application permissions**, then select **Application.Read.All**.
12. Select **Add permissions**.
13. Go to **APIs my organization uses**. Search for and select **Windows Azure Active Directory**. Select **Application permissions**, and then select **Application.Read.All**.
14. Select **Add permissions**.
15. In the top left of the **API permissions** page, grant admin consent for this app by selecting **Grant admin consent for *&lt;your tenant&gt;***. You might need to reauthenticate your account in the new window and grant the application access by following the prompts.
16. At the top of the page, select **Refresh**. Confirm that admin consent has been granted for the **update\_device\_attributes** permission.
17. After you register the app successfully, the API permissions should only contain one permission called **update\_device\_attributes**, and should appear as follows:

    ![Screenshot shows the Configured permissions page with successful permissions.](media/setup-jamf-manually/sucessfull-app-registration.png)

The app registration process in Microsoft Entra ID is complete.

Note

If the client secret expires, you must create a new client secret in Azure and then update the Conditional Access data in Jamf Pro. Azure allows you to have both the old secret and new key active to prevent service disruptions.

### Enable Intune to integrate with Jamf Pro

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Tenant administration** &gt; **Connectors and tokens** &gt; **Partner device management**.
3. Paste the Application ID you saved during the previous procedure into the **Specify the Microsoft Entra App ID for Jamf** field to enable the *Compliance Connector for Jamf*.
4. Select **Save**.

### Configure Microsoft Intune Integration in Jamf Pro

1. Activate the connection in the Jamf Pro console:

    1. Open the Jamf Pro console and go to **Global Management** &gt; **Conditional Access**. Select **Edit** on the **macOS Intune Integration** tab.
    2. Select **Enable Intune Integration for macOS**. When this setting is enabled, Jamf Pro sends inventory updates to Microsoft Intune. Unselect it if you want to disable the connection but save your configuration.
    3. Under **Connection type** select **Manual**.
    4. From the **Sovereign Cloud** context menu, select the location of your Sovereign Cloud from Microsoft.
    5. Select **Open administrator consent URL** and follow the onscreen instructions to allow the Jamf Native macOS Connector app to be added to your Microsoft Entra tenant.
    6. Add the **Microsoft Entra tenant Name** from Microsoft Azure.
    7. Add the **Application ID** and **Client Secret**, previously called *Application Key*, for the Jamf Pro application from Microsoft Azure.
    8. Select **Save**. Jamf Pro tests your settings and verifies your success.

    Return to the **Partner device management** page in Intune to complete the configuration.
2. In Intune, go to the **Partner device management** page. Under **Connector Settings** configure groups for assignment:

    - Select **Include** and specify which User groups you want to target for macOS enrollment with Jamf.
    - Use **Exclude** to select groups of Users that don't enroll with Jamf and instead enroll their Macs directly with Intune.

    *Exclude* overrides *Include*, which means any device that is in both groups is excluded from Jamf and directed to enroll with Intune.

    Note

    This method of including and excluding user groups affects the enrollment experience of the user. Any user with a macOS device that's already enrolled in either Jamf or Intune who is then targeted to enroll with the other MDM must unenroll their device and then re-enroll it with the new MDM before management of the device works properly.
3. Select **Evaluate** to determine how many devices will be enrolled with Jamf, based on your group configurations.
4. To apply the configuration, select **Save**.
5. To proceed, use [Jamf to deploy the Company Portal for Mac](assign-jamf-policies#deploy-the-company-portal-app-for-macos-in-jamf-pro) so that users can register their devices to Intune.

## Set up compliance policies and register devices

After you configure integration between Intune and Jamf, [apply compliance policies to Jamf-managed devices](assign-jamf-policies).

## Disconnect Jamf Pro and Intune

Should you need to remove integration of Jamf Pro with Intune, use one of the following methods. Both methods apply to integration that is configured manually or by using the Cloud Connector.

### Deprovision Jamf Pro from within the Microsoft Intune admin center

1. In the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431), go to **Tenant administration** &gt; **Connectors and tokens** &gt; **Partner device management**.
2. Select the option **Terminate**. Intune displays a message about the action. Review the message and when ready, select **OK**. The option to *Terminate* the integration only appears when the Jamf connection exists.

After you terminate the integration, refresh the view of the admin center to update the view. Your organization's macOS devices are removed from Intune in 90 days.

### Deprovision Jamf Pro from within the Jamf Pro console

Use the following steps to remove the connection from within the Jamf Pro console.

1. In the Jamf Pro console, go to **Global Management** &gt; **Conditional Access**. On the **macOS Intune Integration** tab, select **Edit**.
2. Unselect **Enable Intune Integration for macOS**.
3. Select **Save**. Jamf Pro sends your configuration to Intune to terminate the connection.
4. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
5. Select **Tenant administration** &gt; **Connectors and tokens** &gt; **Partner device management** to verify that the status is now **Terminated**.

After you terminate the integration, your organization's macOS devices will be removed at the date shown in your console, which is after three months.