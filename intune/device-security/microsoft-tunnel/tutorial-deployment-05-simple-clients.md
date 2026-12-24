---
title: 'Tutorial: Connect Android and iOS apps to Microsoft Tunnel - Microsoft Intune | Microsoft Learn'
description: Connect Android and iOS apps to Microsoft Tunnel. Configure VPN and trusted certificate profiles, deploy client apps, and review the connection experience.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-05-simple-clients
platformId: 3c31a36a-6dda-9469-baae-8c557bb6181b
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
document_id: 688c9edb-5380-db12-9a12-94517e8e6bcb
document_version_independent_id: 688c9edb-5380-db12-9a12-94517e8e6bcb
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-05-simple-clients.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-05-simple-clients
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-05-simple-clients.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-05-simple-clients.md
---

# Tutorial: Connect Android and iOS apps to Microsoft Tunnel - Microsoft Intune

This is part 5 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to connect Android and iOS apps to Microsoft Tunnel. Review the prerequisites before you begin.

In this tutorial, you:

- Configure the Android MDM Tunnel client
- Configure the iOS MAM Tunnel client
- Follow the two end-user connection examples

## Prerequisites

- Review the preceding part: [Tutorial: Deploy a single Microsoft Tunnel server](tutorial-deployment-04-single-server).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Configure the client side for MDM tunnel scenario

Now that the server-side configuration is complete, the next steps are to create VPN and Trusted Certificate profiles and then deploy the Microsoft Defender for Endpoint app in the Microsoft Intune console. In this example, this procedure will be conducted for Android devices.

### Create VPN profile

Create an Android VPN profile that specifies the Tunnel site and per-app settings:

1. In the Microsoft Intune admin center, select **Devices** &gt; **Android** &gt; **Configuration** &gt; **Create** &gt; **New Policy**.
2. Under platform, select **Android Enterprise** and Profile Type: **Personally, Owned Work Profile** &gt; **VPN**, then click **Create**.
3. For policy name, enter: “*AEWP – MTG per-app* VPN”, then click **Next**.
4. Here is where the VPN client connection is configured:

    - **Connection type**: Microsoft Tunnel
    - **Base VPN** section:

        - **Connection name**: enter “*Contoso VPN”*. This is the VPN connection name the end-user will see in the Microsoft Defender app.
        - **Microsoft Tunnel site**: Select the MTG site the VPN client will connect to. In this case the Microsoft Tunnel site name is “Contoso site”.
    - Under **Per-app VPN** section, add the applications allowed to use the VPN connection, for this demo, we include Microsoft Edge.
    - For the **Always-on VPN** and **Proxy** sections, the settings are optional and not configured for this demo.
    - In the **Custom Settings** section, configure the following keys to enable VPN functionality while keeping Defender for Endpoint functionalities disabled.

    | Configuration Key | Value type | Configuration value |
    | --- | --- | --- |
    | ```plaintext<br>    vpn<br>    ``` | ```plaintext<br>    Integer<br>    ``` | ```plaintext<br>    1<br>    ``` |
    | ```plaintext<br>    antiphishing<br>    ``` | ```plaintext<br>    Integer<br>    ``` | ```plaintext<br>    0<br>    ``` |
    | ```plaintext<br>    defendertoggle<br>    ``` | ```plaintext<br>    Integer<br>    ``` | ```plaintext<br>    0<br>    ``` |

    [!\[Screenshot of Client settings– VPN profile configuration.\](media/deployment-guide/source-p040-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p040-image-01.png#lightbox)

    *Figure 52. Client settings– VPN profile configuration*
5. Click **Next** and assign the VPN profile to the user group targeted by the profile.
6. Click **Create** to create the profile and complete its configuration.

### Create the trusted certificate profile

Since the VPN server has a private TLS certificate, the Root Certificate Authority that issued the certificate must be deployed to the device. Follow [Create trusted certificate profiles](/en-us/mem/intune/protect/certificates-trusted-root#create-trusted-certificate-profiles), then assign the profile to the same group that received the VPN profile.

### Deploy the applications

There are two applications we need to deploy for this demo:

- Microsoft Defender for Endpoint: this app is mandatory as it manages the VPN connection.
- Microsoft Edge is an application that will use the VPN tunnel due to the per-app VPN configuration for this demo. While other apps can be deployed via Intune, they will not send traffic through the VPN tunnel.

For app deployment instructions, see [Add Android Enterprise apps](/en-us/mem/intune/apps/apps-add-android-for-work).

With these steps the deployment for Android enrolled devices is completed.

## End-user experience when connecting on Tunnel for MDM scenario – Android

Complete the client setup and connect to the VPN on the Android device:

1. After the Android device receives the VPN settings from Intune, open the Microsoft Defender app and tap the user account.
2. When the Microsoft Defender license terms appear, tap **Accept**.
3. Next, tap **Begin** to complete the configuration.
4. Tap **Allow** to stop battery optimization.

    [!\[Screenshot of Defender app– Initial configuration.\](media/deployment-guide/source-p041-image-01.png)
 A screenshot of a phone](media/deployment-guide/source-p041-image-01.png#lightbox)

    *Figure 53. Defender app– Initial configuration*
5. Tap **Allow** to let Microsoft Defender send you notifications.
6. Now, the VPN connection can be established, the end user must toggle the setting to the right to trigger the VPN connection.
7. Tap **OK** in the connection request prompt to continue. This prompt appears when you first configure the connection.
8. Finally, the VPN will show connected.

    [!\[Screenshot of Figure54. Defender app– VPN connection.\](media/deployment-guide/source-p041-image-02.png)
 Screens screenshots of a phone](media/deployment-guide/source-p041-image-02.png#lightbox)

    *Figure54. Defender app– VPN connection*
9. Launch the Microsoft Edge app (as this is the app defined under the per-app setting) to access any website via the VPN. Other apps will not be allowed to use the VPN tunnel.

## Configure the client side for MAM tunnel scenario - iOS

The other scenario for this demo involves using the VPN client from a device not enrolled in Intune, which can be achieved by using Tunnel for MAM devices. This demo will focus on the iOS platform.

### Create the trusted certificate profile in Intune

This step is needed so that the iOS clients can trust the CA that issued the TLS certificate, as well as any certificates (such as a web server certificate) associated with corporate resources the client will access via the VPN. In this case, however, the profile was already created in the previous step, so there is no need to repeat it.

If these resources have a certificate issued by a public CA, this step is not required.

### Create an app configuration profile

The profile deploys the VPN settings to the Microsoft Edge app.

1. In the **Microsoft Intune admin center**, select **Apps** &gt; **App configuration policies** &gt; **Create** &gt; **managed apps**.
2. Give the profile a name: “*Tunnel MAM iOS*”
3. Target policy to: **Selected apps**
4. Under select public apps, add: **Microsoft Edge for iOS/iPadOS**

    [!\[Screenshot of MTG MAM configuration– App Configuration profile.\](media/deployment-guide/source-p042-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p042-image-01.png#lightbox)

    *Figure 55. MTG MAM configuration– App Configuration profile*
5. Under **settings catalog** select **Next**.
6. In the **Settings** section, configure the following VPN settings for the app in this demo:

    General Configuration settings:

    - ```ini
        	com.microsoft.intune.mam.managedbrowser.TunnelAvailable.IntuneMAMOnly = True
        ```
    - ```ini
        	com.microsoft.intune.mam.managedbrowser.StrictTunnelMode = True
        ```

    Microsoft Tunnel for Mobile Application Management settings:

    - Use Microsoft Tunnel for MAM: **Yes**
    - **Connection name**: “*Contoso VPN*”
    - **Select site**: “Contoso site”
    - **Root Certificate**: Included two Trusted certificate profiles as these are CA’s that issued the VPN server certificate and the web server certificate for the internal resource.
    - Select **Next**.
7. Assign the profile to the user group and click **Next**.
8. Under **Review + Create** section click **Create**.

    Note

    There is no need to assign the Trusted certificate profile to the user, the Certificate will be deployed to the app as part of the app configuration payload.

    [!\[Screenshot of MTG MAM configuration– App Configuration profile.\](media/deployment-guide/source-p043-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p043-image-01.png#lightbox)

    *Figure 56. MTG MAM configuration– App Configuration profile*

### Create an app protection profile

This policy provides the necessary data protection and establishes a method for delivering app configuration policies to apps. To create an app protection policy, follow these steps:

1. In the **Microsoft Intune admin center**, select **Apps** &gt; **App protection policies** &gt; **+ Create policy** &gt; **iOS/iPadOS**.
2. Give the profile a name, in this demo: “*Tunnel MAM app protection iOS*”.
3. Target policy to: **Selected apps**.
4. Under select public apps, add: **Microsoft Edge**.
5. Leave the default values under Data protection, Access Requirements and Conditional launch.
6. Assign the profile to the user group and click **Next**.
7. Under **Review + Create** section click **Create**.

This completes the MAM for Tunnel setup for iOS devices. From the App Store on the device, Microsoft Edge must be downloaded. Once the app is installed, sign in with the corporate account to leverage the VPN connection.

## End-user experience when connecting on Tunnel for MAM scenario – iOS

Complete the Microsoft Edge setup on iOS to connect through Tunnel for MAM:

1. Launch Microsoft Edge and tap **Add account…**
2. Enter the username and tap **Next**. Enter the password to complete the sign-in.
3. Tap **Confirm** to complete the initial configuration.

    [!\[Screenshot of iOS MTG MAM– Edge app configuration.\](media/deployment-guide/source-p044-image-01.png)
 Screens screenshot of a phone](media/deployment-guide/source-p044-image-01.png#lightbox)

    *Figure 57. iOS MTG MAM– Edge app configuration*
4. The app protection and app configuration policies will take effect. A message saying “your organization is now protecting its data in this app” will pop up. Tap **OK**. The Microsoft Edge app will then close.
5. Next time Edge app is launched, the VPN will automatically connect, at this point internal resources can be accessed.

    [!\[Screenshot of iOS MTG MAM– Edge VPN connection.\](media/deployment-guide/source-p045-image-01.png)
 Screenshots of a phone screen](media/deployment-guide/source-p045-image-01.png#lightbox)

    *Figure 58. iOS MTG MAM– Edge VPN connection*