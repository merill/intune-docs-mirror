---
layout: Conceptual
title: Create and Deploy App Protection Policies - Microsoft Intune | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/intune/app-management/protection/create-policy
author: c-demello
ms.author: cdemello
breadcrumb_path: /intune/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-Intune
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- FocusArea_Apps_Protect
ms.subservice: apps
description: Create and assign Microsoft Intune app protection policies for iOS/iPadOS and Android apps. Learn how to secure work data on managed and unmanaged devices.
ms.date: 2026-11-16T00:00:00.0000000Z
ms.topic: how-to
ms.reviewer: beflamm
locale: en-us
document_id: 4c025bda-a818-b76a-412e-be1db74170fc
document_version_independent_id: 4c025bda-a818-b76a-412e-be1db74170fc
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/app-management/protection/create-policy.md
site_name: Docs
depot_name: MSDN.memdocs
page_type: conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: app-management/protection/create-policy
moniker_range_name: 
monikers: []
item_type: Content
source_path: intune/app-management/protection/create-policy.md
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
- https://authoring-docs-microsoft.poolparty.biz/devrel/fcc3cd4a-59ea-47a2-9cc1-784142a5a25d
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
- https://authoring-docs-microsoft.poolparty.biz/devrel/d7a55faf-a992-4e27-aa3a-eadc9830e778
platformId: 1d66f354-bbe1-d499-d4e4-1c0027a1b440
---

# Create and Deploy App Protection Policies - Microsoft Intune | Microsoft Learn

Learn how to create and assign Microsoft Intune app protection policies for users of your organization. This article also describes how to make changes to existing policies.

## Before you begin

App protection policies can apply to apps that run on devices that might or might not be managed by Intune. For a more detailed description of how app protection policies work and the scenarios that Intune app protection policies support, see [App protection policies overview](overview).

App protection policies enable organizations to tailor the protection to their specific needs. For some, it isn't obvious which policy settings you need to implement a complete scenario. To help organizations prioritize mobile client endpoint hardening, Microsoft introduced taxonomy for its app protection policies data protection framework for iOS and Android mobile app management.

The app protection policies data protection framework is organized into three configuration levels, with each level building off the previous level:

- *Enterprise basic data protection* (Level 1) ensures that apps are protected with a PIN and encrypted. The policy performs selective wipe operations. For Android devices, this level validates Android device attestation. This configuration is an entry level configuration that provides similar data protection control in Exchange Online mailbox policies and introduces IT and the user population to app protection policies.
- *Enterprise enhanced data protection* (Level 2) introduces app protection policies data leakage prevention mechanisms and minimum operating system requirements. This configuration level applies to most mobile users accessing work or school data.
- *Enterprise high data protection* (Level 3) introduces advanced data protection mechanisms, enhanced PIN configuration, and app protection policies Mobile Threat Defense. This configuration is desirable for users that are accessing high risk data.

For recommendations for each configuration level and the minimum apps that must be protected, see [Data protection framework using app protection policies](data-protection-framework).

For a list of apps that have integrated the Intune SDK, see [Microsoft Intune protected apps](../ref-protected-apps).

For information about adding your organization's line-of-business (LOB) apps to Microsoft Intune to prepare for app protection policies, see [Add apps to Microsoft Intune](../deployment/).

Note

To ensure that policies are enforced, we recommend using Conditional Access together with Intune app protection policies.

## App protection policies for iOS/iPadOS and Android apps

When you create an app protection policy for iOS/iPadOS and Android apps, you follow a modern Intune process flow that results in a new app protection policy. For information about creating app protection policies for Windows apps, see [App protection policy settings for Windows](ref-settings-windows).

### Create an iOS/iPadOS or Android app protection policy

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Apps** &gt; **Protection**. This selection opens the **Protection** details, where you create new policies and edit existing policies.
3. Select **Create policy** and select either **iOS/iPadOS** or **Android**. The **Create policy** pane is displayed.
4. On the **Basics** page, add the following values:

    | Value | Description |
    | --- | --- |
    | Name | The name of this app protection policy. |
    | Description | [Optional] The description of this app protection policy. |

    ![Screenshot of the Basics page of the Create policy pane.](media/create-policy/app-protection-add-policies-01.png)
5. Select **Next** to display the **Apps** page.

    The **Apps** page allows you to choose which apps this policy targets. You must add at least one app.

    | Value/Option | Description |
    | --- | --- |
    | Target policy to | In the **Target policy to** dropdown box, choose to target your app protection policy to **All Apps**, **Microsoft Apps**, or **Core Microsoft Apps**.<br>    - **All Apps** includes all Microsoft and partner apps that have integrated the Intune SDK.<br>    - **Microsoft Apps** includes all Microsoft apps that have integrated the Intune SDK.<br>    - **Core Microsoft Apps** includes the following apps: Microsoft Edge, Excel, Office, OneDrive, OneNote, Outlook, PowerPoint, SharePoint, Teams, To Do, and Word.<br><br>Next, you can select **View a list of the apps that will be targeted** to view a list of the apps that are affected by this policy. |
    | Public apps | If you don't want to select one of the predefined app groups, you can choose to target individual apps by selecting **Selected apps** in the **Target policy to** dropdown box. Select **Select public apps** to select public apps to target. |
    | Custom apps | If you don't want to select one of the predefined app groups, you can choose to target individual apps by selecting **Selected apps** in the **Target policy to** dropdown box. Select **Select custom apps** to select custom apps to target based on a Bundle ID. You can't choose a custom app when also targeting the options **All Apps**, **Microsoft Apps**, or **Core Microsoft Apps** in the same policy. |

    The apps you select appear in the public and custom apps list.

    Note

    **Public apps** are supported apps from Microsoft and partners that are commonly used with Microsoft Intune. These Intune protected apps have a rich set of support for mobile application protection policies. For more information, see [Microsoft Intune protected apps](../ref-protected-apps). Custom apps are LOB apps that are integrated with the Intune SDK or wrapped by the Intune App Wrapping Tool. For more information, see [Microsoft Intune App SDK Overview](../../developer/app-sdk/) and [Prepare line-of-business apps for app protection policies](../../developer/app-sdk/integration-methods).
6. Select **Next** to display the **Data protection** page.

    This page provides settings for data loss prevention (DLP) controls, including cut, copy, paste, and save-as restrictions. These settings determine how users interact with data in the apps that this app protection policy applies.

    **Data protection settings**:

    - **iOS/iPadOS data protection**. For more information, see [iOS/iPadOS app protection policy settings - Data protection](ref-settings-ios#data-protection).
    - **Android data protection**. For more information, see [Android app protection policy settings - Data protection](ref-settings-android#data-protection).
7. Select **Next** to display the **Access requirements** page.

    This page provides settings to allow you to configure the PIN and credential requirements that users must meet to access apps in a work context.

    **Access requirements settings**:

    - **iOS/iPadOS access requirements**. For more information, see [iOS/iPadOS app protection policy settings - Access requirements](ref-settings-ios#access-requirements).
    - **Android access requirements**. For more information, see [Android app protection policy settings - Access requirements](ref-settings-android#access-requirements).
8. Select **Next** to display the **Conditional launch** page.

    This page provides settings to set the sign-in security requirements for your app protection policy. Select a **Setting** and enter the **Value** that users must meet to sign in to your company app. Then select the **Action** you want to take if users don't meet your requirements. In some cases, multiple actions can be configured for a single setting.

    **Conditional launch settings**:

    - **iOS/iPadOS conditional launch**. For more information, see [iOS/iPadOS app protection policy settings - Conditional launch](ref-settings-ios#conditional-launch).
    - **Android conditional launch**. For more information, see [Android app protection policy settings - Conditional launch](ref-settings-android#conditional-launch).
9. Select **Next** to display the **Assignments** page.

    The **Assignments** page allows you to assign the app protection policy to groups of users. You must apply the policy to a group of users to have the policy take effect.
10. Select **Next: Review + create** to review the values and settings you entered for this app protection policy.
11. When you finish, select **Create** to create the app protection policy in Intune.

    Tip

    These policy settings are enforced only when using apps in the work context. When end users use the app to do a personal task, they aren't affected by these policies. When you create a new file, it's considered a personal file.

    Important

    It can take time for app protection policies to apply to existing devices. End users see a notification on the device when the app protection policy is applied. Apply your app protection policies to devices before applying conditional access rules.

Users can download the apps from the App Store or Google Play. For more information, see:

- [Where to find work or school apps for iOS/iPadOS](../../user-help/apps/managed-apps-ios)
- [Where to find work or school apps for Android](../../user-help/apps/managed-apps-android)

## Change existing policies

You can edit an existing policy and apply it to targeted users. For more information, see [Understand App Protection Policy delivery timing](policy-delivery-timing).

### To change the list of apps associated with the policy

1. In the **Protection** pane, select the policy you want to change.
2. In the **Intune App Protection** pane, select **Properties**.
3. Next to the section titled **Apps**, select **Edit**.
4. Use the **Apps** page to choose which apps to target with this policy. You must add at least one app.

    | Value/Option | Description |
    | --- | --- |
    | Public apps | In the **Target policy to** dropdown box, choose to target your app protection policy to **All public apps**, **Microsoft Apps**, or **Core Microsoft Apps**. Next, select **View a list of the apps that will be targeted** to view a list of the apps that will be affected by this policy.<br>If needed, choose to target individual apps by selecting **Select public apps**. |
    | Custom apps | Select **Select custom apps** to select custom apps to target based on a Bundle ID. |

    The apps you select appear in the public and custom apps list.
5. Select **Review + create** to review the apps selected for this policy.
6. When you finish, select **Save** to update the app protection policy.

#### To change the list of user groups

1. In the **Protection** pane, select the policy you want to change.
2. In the **Intune App Protection** pane, select **Properties**.
3. Next to the section titled **Assignments**, select **Edit**.
4. To add a new user group to the policy, on the **Include** tab choose **Select groups to include**, and select the user group. Select **Select** to add the group.
5. To exclude a user group, on the **Exclude** tab choose **Select groups to exclude**, and select the user group. Select **Select** to remove the user group.
6. To delete groups that you added previously, on either the **Include** or **Exclude** tabs, select the ellipsis (...) and select **Delete**.
7. Select **Review + create** to review the user groups selected for this policy.
8. After your changes to the assignments are ready, select **Save** to save the configuration and deploy the policy to the new set of users. If you select **Cancel** before you save your configuration, you discard all changes you made to the **Include** and **Exclude** tabs.

### To change policy settings

1. In the **Protection** pane, select the policy you want to change.
2. Select **Properties**.
3. Next to the section corresponding to the settings you want to change, select **Edit**. Then change the settings to new values.
4. Select **Review + create** to review the updated settings for this policy.
5. Select **Save** to save your changes. Repeat the process to select a settings area and modify and then save your changes, until all your changes are complete. You can then close the **Intune App Protection - Properties** pane.

## Target app protection policies based on device management state

In many organizations, it's common to allow end users to use both Intune Mobile Device Management (MDM) managed devices, such as corporate owned devices, and unmanaged devices protected with only Intune app protection policies. Unmanaged devices are often known as bring your own devices (BYOD).

Because Intune app protection policies target a user's identity, the protection settings for a user can apply to both enrolled (MDM managed) and nonenrolled devices (no MDM). You can target an Intune app protection policy to either Intune enrolled or unenrolled iOS/iPadOS and Android devices using filters. For more information, see [Use filters when assigning policies](../../fundamentals/filters/overview).

You can have one protection policy for unmanaged devices in which strict data loss prevention (DLP) controls are in place, and a separate protection policy for MDM managed devices, where the DLP controls might be a little more relaxed. For more information, see [App protection policies and work profiles](mam-vs-work-profiles-android).

To use these filters when assigning policies, in the Intune admin center, go to **Apps** &gt; **Protection**, and then select **Create policy**. You can also edit an existing app protection policy. Navigate to the **Assignments** page and select **Edit filter** to include or exclude filters for the assigned group.

### Device management types

Important

Android device administrator (DA) management is deprecated. It's no longer available for devices with access to Google Mobile Services (GMS). If you currently use DA management, we recommend switching to another Android management option.

Support and help documentation remain available for some Android 15 and earlier devices without GMS. For more information, see [Ending support for Android device administrator on GMS devices](https://techcommunity.microsoft.com/t5/intune-customer-success/microsoft-intune-ending-support-for-android-device-administrator/ba-p/3915443).

- **Unmanaged**: For iOS/iPadOS devices, unmanaged devices are any devices where either Intune MDM management or a partner MDM/EMM solution doesn't pass the `IntuneMAMUPN` key. For Android devices, unmanaged devices are devices where Intune MDM management isn't detected. This definition includes devices managed by partner MDM vendors.
- **Intune managed devices**: Managed devices are managed by Intune MDM.
- **Android device administrator**: Intune-managed devices that use the Android Device Administration API.
- **Android Enterprise**: Intune-managed devices that use Android Enterprise Work Profiles or Android Enterprise Full Device Management.
- **Android Enterprise corporate-owned dedicated devices with Microsoft Entra shared device mode**: Intune-managed devices that use Android Enterprise dedicated devices with Shared device mode.
- **Android (AOSP) user-associated devices**: Intune-managed devices that use AOSP user-associated management.
- **Android (AOSP) userless devices**: Intune-managed devices that use AOSP userless devices. These devices also use Microsoft Entra shared device mode.

Android devices prompt you to install the Intune Company Portal app regardless of which device management type you choose. For example, if you select *Android Enterprise*, users with unmanaged Android devices are still prompted to install the app.

For iOS/iPadOS devices, to enforce the device management type to Intune-managed devices, you need to configure other app settings. These settings communicate with the app protection policies service to indicate that the app is managed. The app protection policies settings don't apply until you deploy the app configuration policy. The following settings are required:

- **IntuneMAMUPN** and **IntuneMAMOID** must be configured for all MDM managed applications. For more information, see [How to manage data transfer between iOS/iPadOS apps in Microsoft Intune](manage-data-transfer-ios#configure-user-upn-setting-for-microsoft-intune-or-third-party-emm).
- **IntuneMAMDeviceID** must be configured for all third-party and line-of-business MDM-managed applications. Configure the **IntuneMAMDeviceID** to the device ID token. For example, `key=IntuneMAMDeviceID, value={{deviceID}}`. For more information, see [Add app configuration policies for managed iOS/iPadOS devices](../configuration/configure-managed-ios).
- If only the **IntuneMAMDeviceID** is configured, the Intune app protection policies consider the device unmanaged.

Important

Starting with Intune's September (2409) service release, the **IntuneMAMUPN**, **IntuneMAMOID**, and **IntuneMAMDeviceID** app configuration values are automatically sent to managed applications on Intune-enrolled iOS devices for the following apps: Microsoft Excel, Microsoft Outlook, Microsoft PowerPoint, Microsoft Teams, and Microsoft Word. Intune continues to expand this list to include more managed apps.

If you don't configure these values correctly for iOS devices, the app might not receive the policy, or it might receive the wrong policy. For more information, see [Support tip: Intune MAM users on iOS/iPadOS userless devices might be blocked in rare cases](https://techcommunity.microsoft.com/blog/intunecustomersuccess/support-tip-intune-mam-users-on-iosipados-userless-devices-may-be-blocked-in-rar/4254335).

## Policy settings

To see the policy settings for iOS/iPadOS and Android:

- [iOS/iPadOS policies](ref-settings-ios)
- [Android policies](ref-settings-android)