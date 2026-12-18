---
title: Add Preference File Settings to macOS Devices in Microsoft Intune - Microsoft Intune | Microsoft Learn
description: Use a preference file device configuration profile to change key information in the property list file, and assign it to your macOS devices in Microsoft Intune.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-preference-file-macos
platformId: 257102da-80b8-dd14-c9eb-e1fec33451db
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: TimShererWithAquent
ms.author: v-tishe
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.subservice: configuration
ms.date: 2026-12-10T00:00:00Z
ms.topic: how-to
ms.reviewer: beflamm
document_id: ebd9914a-a101-ddac-0fa8-cb592e1219fe
document_version_independent_id: ebd9914a-a101-ddac-0fa8-cb592e1219fe
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-configuration/templates/configure-preference-file-macos.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-configuration/templates/configure-preference-file-macos
moniker_range_name: ''
source_path: intune/device-configuration/templates/configure-preference-file-macos.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-configuration/templates/configure-preference-file-macos.md
---

# Add Preference File Settings to macOS Devices in Microsoft Intune - Microsoft Intune

Using Microsoft Intune, you can add a property list file (`.plist`) for macOS devices, or apps on macOS devices.

This feature applies to:

- macOS 10.7 and newer

Property list files, also called *preference files*, include information about your macOS apps. You define app properties or settings that you want to preconfigure. When the file is ready, you can use Intune to deploy the file to your devices and configure the app settings in your file.

You typically use property list files for web browsers, like Google Chrome, [Microsoft Defender for Endpoint](/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-endpoint-mac), and custom apps.

Warning

There are sample `.plist` files at [ManagedPreferencesApplications examples on GitHub](https://github.com/ProfileCreator/ProfileManifests/tree/master/Manifests/ManagedPreferencesApplications). This GitHub repository isn't owned, maintained, or created by Microsoft. Use the information at your own risk.

Tip

For Microsoft Edge version 77 and newer, use the settings catalog. You don't have to use a preference file. For more information, see [Settings catalog](../settings-catalog/).

For more information about `plist` files, see [About Information Property List Files](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/AboutInformationPropertyListFiles.html).

This article describes the different property list file settings you can add to macOS devices. As part of your mobile device management (MDM) solution, use these settings to add the app bundle ID (`com.company.application`), and add the app's `.plist` file.

Add these settings to a device configuration profile in Intune, and then assign or deploy the profile to your macOS devices.

## Prerequisites

- Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) with an account that has the **[Policy and Profile Manager](../../fundamentals/role-based-access-control/ref-built-in-roles#policy-and-profile-manager)** built-in role. For more information on the built-in roles, go to [Role-based access control for Microsoft Intune](../../fundamentals/role-based-access-control/overview).
- The device must be enrolled and MDM managed by Intune. For more information, see [macOS enrollment guide for Microsoft Intune](../../device-enrollment/apple/guide-macos).

## What you need to know

- Test your changes before assigning the profile to your devices. Intune doesn't validate the settings in the property list file.
- Review the app's preference file by using [Xcode](https://developer.apple.com/xcode/) to see how the setting is configured. If you're not sure how to enter an app key, change the setting within the app. Then, review the app's preference file by using [Xcode](https://developer.apple.com/xcode/).

    Apple recommends removing nonmanageable settings by using Xcode before importing the file.
- Only some apps work with managed preferences, and they might not allow you to manage all settings.
- Upload property list files that target device channel settings, not user channel settings. Property list files target the entire device.
- Use the [Settings catalog](../settings-catalog/) to configure Microsoft Edge version 77 and newer. For a list of the settings you can configure, see [Microsoft Edge - Policies](/en-us/DeployEdge/microsoft-edge-policies).

    Ensure macOS is listed as a supported platform. If some settings aren't available in the settings catalog, use the preference file.

## Create the profile

Note

Intune might support more settings than the settings listed in this article. Not all settings are documented, and won't be documented. To see the settings you can configure, create a device configuration policy, and select **Settings catalog**. For more information, go to [settings catalog](../settings-catalog/).

[Tasks you can complete using the Settings Catalog in Intune](../settings-catalog/common-tasks) is also a good resource.

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy**.
3. Enter the following properties:

    - **Platform**: Select **macOS**.
    - **Profile type**: Select **Templates** &gt; **Preference file**.
4. Select **Create**.
5. In **Basics**, enter the following properties:

    - **Name**: Enter a descriptive name for the policy. Name your policies so you can easily identify them later. For example, **macOS-plist file for Microsoft Defender for Endpoint**.
    - **Description**: Enter a description for the policy.
6. Select **Next**.
7. In **Configuration settings**, configure your settings:

    - **Preference domain name**: Enter the bundle ID for your app, like `com.company.application`. For example, enter `com.Contoso.applicationName`, `com.Microsoft.Edge`, or `com.microsoft.wdav`.

        When you create a preference domain, you also create a bundle ID.
    - **Property list file**: Select the property list file associated with your app. Ensure it's a `.plist` or `.xml` file. For example, upload a `YourApp-Manifest.plist` or `YourApp-Manifest.xml` file.

        The key information in the property list file is shown. If you need to change the key information, open the list file in another editor, and then reupload the file in Intune.

    Ensure your file is formatted correctly. The file should only have key value pairs, and shouldn't be wrapped in `<dict>`, `<plist>`, or `<xml>` tags. For example, your property list file should be similar to the following file:

    ```xml
    <key>SomeKey</key>
    <string>someString</string>
    <key>AnotherKey</key>
    <false/>
    ...
    ```

    To see some property list file examples, go to [Set preferences for Microsoft Defender for Endpoint](/en-us/windows/security/threat-protection/microsoft-defender-atp/mac-preferences).
8. Select **Next**.
9. In **Scope tags** (optional), assign a tag to filter the profile to specific IT groups, such as `US-NC IT Team` or `JohnGlenn_ITDepartment`. For more information, see [Use RBAC and scope tags for distributed IT](../../fundamentals/role-based-access-control/scope-tags).

    Select **Next**.
10. In **Assignments**, select the users or groups to receive your profile. For more information, see [Assign user and device profiles](../assign-device-profile).

    Select **Next**.
11. In **Review + create**, review your settings. When you select **Create**, you save your changes and assign the profile. The policy also appears in the profiles list.

## Resources

[Assign the profile](../assign-device-profile) and [monitor its status](../monitor-device-profile).

For more information on preference files for Microsoft Edge, see [Configure Microsoft Edge policy settings on macOS](/en-us/deployedge/configure-microsoft-edge-on-mac).