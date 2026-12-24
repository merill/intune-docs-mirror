---
title: 'Tutorial: Configure Microsoft Tunnel client scenarios - Microsoft Intune | Microsoft Learn'
description: Configure Microsoft Tunnel client scenarios for Android and iOS. Review per-app and on-demand VPN behavior, custom settings, and MAM certificate requirements.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-11-client-scenarios
platformId: 7ad874ac-bb49-0eca-3388-fa3b1677d180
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
document_id: 1f4743f8-c1eb-d0dd-e713-218d7864b251
document_version_independent_id: 1f4743f8-c1eb-d0dd-e713-218d7864b251
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-11-client-scenarios.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-11-client-scenarios
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-11-client-scenarios.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-11-client-scenarios.md
---

# Tutorial: Configure Microsoft Tunnel client scenarios - Microsoft Intune

This is part 11 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to configure Microsoft Tunnel client scenarios. Review the prerequisites before you begin.

In this tutorial, you:

- Review the MDM and MAM client requirements
- Follow the platform-specific per-app and on-demand examples
- Review Tunnel for MAM certificate and licensing guidance

## Prerequisites

- Review the preceding part: [Tutorial: Configure Microsoft Tunnel settings and silent installation](tutorial-deployment-10-advanced-silent-install).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Configuring client devices

Besides the type of clients your organization has (MAM, MDM, or both), there are required steps and configurations that need to be in place to allow these clients to connect to the VPN.

For Intune-enrolled devices, the minimum configuration to deploy is:

- A VPN profile to deliver the settings the device needs to successfully connect to the VPN.
- Microsoft Defender for Endpoint app to manage the VPN connection.

For non-enrolled devices (MAM scenarios) they will need to receive their configuration via an App configuration and an App Protection profile. In addition, the apps to install will vary depending on the operating system.

For iOS and iPadOS devices:

- Microsoft Edge app needs to be installed.

For Android devices:

- Microsoft Edge application
- Intune Company portal app
- Defender for Endpoint app

Note

It is important to mention that while an Intune enrolled device could receive the VPN for MAM Scenario, it is not supported to have both MDM and MAM scenarios applied to the same device.

For general guidance, please refer to the following sections of this guide for details on how to configure these scenarios.

- Reference to: [Configure the client side for MDM tunnel scenario](tutorial-deployment-05-simple-clients#source-configure-the-client-side-for-mdm-tunnel-scenario)
- Reference to: [Configure the client side for MAM tunnel scenario](tutorial-deployment-05-simple-clients#source-configure-the-client-side-for-mam-tunnel-scenario---ios)

You can also check out [Create a VPN profile](/en-us/mem/intune/protect/microsoft-tunnel-configure#create-a-vpn-profile) for instructions on how to deploy a VPN profile for MDM devices.

If you're looking for MAM scenarios, you can refer to [Microsoft Tunnel for Mobile Application Management](/en-us/mem/intune/protect/microsoft-tunnel-mam) for more details. Both links open content on learn.microsoft.com.

## Specific scenarios and key configuration insights

While the above information will help you to familiarize yourself with the configuration and achieve common scenarios, we want to describe some specific scenarios and key comments around specific configurations.

### Per-app VPN mode: iOS vs Android

Per-app VPN behaves differently on iOS and Android due to the differences in their operating systems and features. The meaning of the per-app VPN feature also varies between the two platforms:

- iOS: Per-app VPN means that the selected apps will trigger the VPN connection and send their traffic through the VPN tunnel.
- Android: Per-app VPN acts as an allowed list, meaning only the listed apps are permitted to send traffic through the VPN tunnel. However, these applications do not trigger the VPN connection themselves.

### Android Strict Tunnel Mode

When configuring Strict Tunnel Mode, keep the following in mind to avoid configuration issues:

- The device must be managed through Android Management API (AM API). Devices using the legacy Android Enterprise management model must be migrated to AM API before Strict Tunnel Mode can be used.
- The VPN connection type must be set to Microsoft Tunnel.
- Don't configure Per-app VPN together with the Strict Tunnel Mode app exclusion list. This configuration will be blocked.
- Always-on VPN must be enabled to use Strict Tunnel Mode.

### Proxy setting and split tunnel rules

When a proxy is configured on the VPN profile, the client sends traffic to the proxy server's address, not to the actual destination. For example, if a proxy server is configured with split tunneling, all traffic will go through the tunnel if the proxy server's address is in the include list, or all traffic will go directly to the internet if the proxy server's address is in the exclude list.

This may cause the split tunnel rules not to behave as expected, as the traffic that is supposed to go through the included/excluded list is routed via the proxy. This behavior does not mean the split tunnel rules are ignored, but it is related to their priority as the proxy has priority.

An alternative to this scenario may be to configure the proxy settings via a PAC file, as it could be configured such that traffic not intended to be included in the VPN tunnel bypasses the proxy. In this case, the split tunnel rules will take effect.

### iOS per-app and on-demand VPN settings

While the Microsoft Intune portal allows you to enable both VPN modes, ensure that you select one or the other, but not both together. Enabling both simultaneously can cause random connection failures and is not supported.

**iOS per-app**

When associating apps with the VPN profile, keep in mind that the Microsoft Defender app must not be associated with the VPN profile.

**iOS per-app and split tunnel rules**

Due to platform limitations with iOS MDM, the split tunneling rules will be ignored if the Tunnel client profile is configured to be per-app. It means the traffic generated by the app will go via the VPN tunnel.

**iOS and multiple per-app VPN profiles**

Multiple MDM per-app Tunnel profiles can coexist if they target different apps. Similarly, an app integrated with MAM Tunnel SDK can coexist with different apps targeted by MDM per-app Tunnel profiles. The same coexistence scenarios do not work on Android due to platform limitations.

#### iOS on-demand

It allows defined rules that govern the VPN status. While the public documentation covers this concept, we wanted to share some example scenarios and describe them for learning purposes.

The following example will connect the VPN if the iOS device is unable to resolve the domain name “ad.contoso.com”. The iOS device will use the DNS servers configured via the cellular network or Wi-Fi to perform name resolution. If the name resolution is successful, the VPN will not connect. If it fails, the VPN will connect.

1. From the **Microsoft Intune admin center**, edit the iOS VPN profile you intend to use to deploy this configuration.
2. From **On-Demand VPN rules**, select **Add** and configure the following values:

    - **I want to do the following**: Evaluate each connection attempt
    - **Choose whether to connect**: Connect if needed
    - **When users try to access these domains**: Enter the domain name that should trigger the action. In this demo: ad.contoso.com.
3. Click **Save**.

    [!\[Screenshot of Configure iOS on-demand rules.\](media/deployment-guide/source-p080-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p080-image-01.png#lightbox)

    *Figure 103. Configure iOS on-demand rules*

This second example will trigger the connection if the domain microsoft.com cannot be resolved. However, the DNS query will be attempted to the DNS server listed in the configuration, in this case, 192.168.0.50. This configuration is useful for split-horizon DNS.

While microsoft.com can be resolved externally, the DNS server listed is available via the VPN. Hence, when the initial name resolution fails, the VPN will connect.

1. From the **Microsoft Intune admin center**, edit the iOS VPN profile you intend to use to deploy this configuration.
2. From **On-Demand VPN rules**, select **Add** and configure the following values:

    - **I want to do the following**: Evaluate each connection attempt
    - **Choose whether to connect**: Connect if needed
    - **When users try to access these domains**: Microsoft.com
    - **Use the following DNS servers to resolve the domain you entered**: 192.168.0.50
3. Click **Save**.

    [!\[Screenshot of Configure iOS on-demand rules.\](media/deployment-guide/source-p081-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p081-image-01.png#lightbox)

    *Figure 104. Configure iOS on-demand rules*

In this last example, probing URL is implemented. Basically, when the device wants to access any domain name listed under the domains section (in this case, microsoft.com), the device will perform an HTTP GET request to the configured URL (https://corporate.ad.contoso.com/probe). If the device receives a 200 status code, the VPN will not connect, as it can reach an internal resource. However, if the device cannot reach the URL or does not receive a 200 http status code, the VPN will be triggered.

1. From the **Microsoft Intune admin center**, edit the iOS VPN profile you intend to use to deploy this configuration.
2. From **On-Demand VPN rules**, select **Add** and configure the following values:

    - **I want to do the following**: Evaluate each connection attempt
    - **Choose whether to connect**: Connect if needed
    - **When users try to access these domains**: Microsoft.com
    - **Enter the HTTP or HTTPS probing URL**: https://corporate.ad.contoso.com/probe
3. Click **Save**.

    [!\[Screenshot of Configure iOS on-demand rules.\](media/deployment-guide/source-p082-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p082-image-01.png#lightbox)

    *Figure 105. Configure iOS on-demand rules*

### iOS always-on connected VPN configuration

Create an on-demand VPN rule that connects to all domains:

1. To enable always-on with an on-demand VPN rule, go to **Microsoft Intune admin center** and edit the iOS VPN profile that will receive this configuration.
2. From **On-Demand VPN rules**, select **Add** and configure the following values:

    - **I want to do the following**: Connect VPN
    - **I want to restrict to**: All domains
3. Click **Save**.

    [!\[Screenshot of Configure iOS always-on VPN.\](media/deployment-guide/source-p082-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p082-image-02.png#lightbox)

    *Figure 106. Configure iOS always-on VPN*

    [!\[Screenshot of Configure iOS always-on VPN.\](media/deployment-guide/source-p083-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p083-image-01.png#lightbox)

    *Figure 107. Configure iOS always-on VPN*

Note

Using on-demand rules to connect to all domains with Single Sign-On is not supported.

### iOS VPN setting: Disconnect on sleep

When enabled, this setting will disconnect the VPN before the device enters sleep mode. This helps save battery life and improves performance on the MTG servers. Depending on the type of VPN used (e.g., per-app), when the device wakes up and the user launches the app, it will trigger the VPN connection again.

If the setting is not enabled, the device will enter sleep mode with the VPN in an active state. Unless there is a specific business reason to keep the setting disabled, it is recommended to enable **Disconnect on Sleep**.

### Deploying custom settings via the VPN profile

Custom settings allow you to customize the Microsoft Defender app settings. There may be scenarios where the Defender app receives settings via an App Configuration profile. This could cause a conflict if you are deploying custom settings via the VPN profile. Ensure that only one source of configuration is used. You may need to remove the settings from the App Configuration profile and deploy them via the VPN profile. For more details, see [Use custom settings for Microsoft Defender for Endpoint](/en-us/mem/intune/protect/microsoft-tunnel-configure#use-custom-settings-for-microsoft-defender-for-endpoint).

### MAM for Tunnel: Configuring root certification authority certificates

Note a difference between iOS and Android regarding how they use the Trusted Certificate profiles defined under the **Root Certificate** section of the App Configuration profile when setting up the Tunnel for MAM scenario.

For iOS, the Root certificate added in the configuration is used to validate both the TLS server certificate and any corporate resources protected by a TLS certificate, such as an internal website.

For Android, however, the Root certificate is only used to validate the TLS certificates protecting internal resources. It is not used to validate the TLS server certificate assigned to the VPN server.

This distinction is important because if the TLS certificate assigned to the VPN is a private one, Android will not trust the CA that issued such a certificate, and the connection will fail. A way to mitigate this issue is by using a TLS server certificate issued by a well-known public Certification Authority.

## Microsoft Tunnel for MAM

Tunnel for MAM extends VPN capabilities to devices that are not enrolled in Microsoft Intune, allowing secure access to your organization’s on-premises apps and resources. It supports modern authentication, single sign-on, and Conditional Access. With Tunnel for MAM, users can use their personal devices (BYOD) for work and personal tasks without giving the organization’s IT team control over their devices.

To learn more, see [Microsoft Tunnel for Mobile Application Management](/en-us/mem/intune/protect/microsoft-tunnel-mam) on learn.microsoft.com.

Note

This capability is available when you add Microsoft Intune Plan 2 or Microsoft Intune Suite as an add-on license. For more information, see [Use Microsoft Intune Suite add-on capabilities](/en-us/mem/intune/fundamentals/intune-add-ons) on learn.microsoft.com

Considering that the server-side configuration does not change to support MAM clients, MAM clients require an app configuration, and an app protection profile deployed via Intune. Additionally, the configuration may vary depending on the operating system and the applications installed. Refer to [Configure Tunnel for MAM on iOS](tutorial-deployment-05-simple-clients#source-configure-the-client-side-for-mam-tunnel-scenario---ios) of this guide to see a step-by-step configuration. You can also find further details in the following learn.microsoft.com articles based on the platform you want to support:

- [Microsoft Tunnel for Mobile Application Management for iOS/iPadOS](/en-us/mem/intune/protect/microsoft-tunnel-mam-ios)
- [Microsoft Tunnel for Mobile Application Management for Android](/en-us/mem/intune/protect/microsoft-tunnel-mam-android)