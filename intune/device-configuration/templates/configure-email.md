---
title: Configure Email Settings in Microsoft Intune - Microsoft Intune | Microsoft Learn
description: Create an email device configuration profile in Microsoft Intune, and deploy this profile to Android, iOS, iPadOS, and Windows devices.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-email
platformId: 393831e4-d0b9-ff2e-8d18-6ea341cca14d
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: sdeines-msft
ms.author: sdeines
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.subservice: configuration
ms.date: 2026-12-10T00:00:00Z
ms.topic: how-to
document_id: 26b6ef00-b6fd-2e2c-280a-31e2f67aa0e3
document_version_independent_id: 26b6ef00-b6fd-2e2c-280a-31e2f67aa0e3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-configuration/templates/configure-email.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-configuration/templates/configure-email
moniker_range_name: ''
source_path: intune/device-configuration/templates/configure-email.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-configuration/templates/configure-email.md
---

# Configure Email Settings in Microsoft Intune - Microsoft Intune

Intune includes different email settings you can deploy to devices in your organization. Email device configuration profiles include the connection settings your email app uses to access organization email.

Configuring email settings in Intune is a two-step process. First, deploy the email app. Then, create and deploy the email profile.

Most platforms have a native or built-in email app on the device. By using Intune, you can configure the built-in email app or deploy other email apps that connect to your email system, like Exchange. In another Intune profile, add your email system settings, like an email server name and authentication method.

When the policies are ready, assign them to your users and groups. When assigned, your users get access to your organization's email without configuring it themselves.

When you configure the email settings by using Intune, you:

- Confirm settings are standard across many devices.
- Reduce support calls from end users who don't know the correct email settings.

Use email profiles to configure email settings for the following devices:

- Android device administrator on Samsung Knox Standard 5.0 and newer
- Android Enterprise personally owned devices with a work profile
- iOS 11.0 and newer
- iPadOS 13.0 and newer
- Windows

This article shows you how to create an email profile in Microsoft Intune. It also includes links to the different platforms for more specific settings.

Important

Android device administrator (DA) management is deprecated. It's no longer available for devices with access to Google Mobile Services (GMS). If you currently use DA management, we recommend switching to another Android management option.

Support and help documentation remain available for some Android 15 and earlier devices without GMS. For more information, see [Ending support for Android device administrator on GMS devices](https://techcommunity.microsoft.com/t5/intune-customer-success/microsoft-intune-ending-support-for-android-device-administrator/ba-p/3915443).

## Before you begin

- Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) with an account that has the **[Policy and Profile Manager](../../fundamentals/role-based-access-control/ref-built-in-roles#policy-and-profile-manager)** built-in role. For more information on the built-in roles, go to [Role-based access control for Microsoft Intune](../../fundamentals/role-based-access-control/overview).
- Intune deploys email profiles for the user who enrolls the device. To configure the email profile, Intune uses the Microsoft Entra properties in the user's email profile during enrollment. The email app your organization uses must support Entra identities.
- Email is based on identity and user settings. Typically, you assign email profiles to user groups, not device groups. Some considerations:

    - If the email profile includes user certificates, assign the email profile to user groups. You can assign multiple user certificate profiles. These multiple profiles create a chain of profile deployments. Deploy this profile chain to user groups.

        If you deploy one profile in this chain to a device group, users might be continuously prompted to enter their password.
    - Device groups are typically used when there's no primary user, or if you don't know who the user will be. However, email profiles targeted to device groups might not be delivered if the device has no associated user.

        For example, your email profile targets an all iOS and iPadOS devices group. Ensure all these devices have a user.

        - If any device doesn't have a user, the email profile might not deploy. You limit the profile, and could miss some devices.
        - If the device has a primary user, deploying to device groups should work.

        For more information, see [Common issues with email profiles](/en-us/troubleshoot/mem/intune/troubleshoot-email-profiles-in-microsoft-intune).

## Step 1 - Deploy your email app

On user devices, decide the email apps that can connect to and access organization email. You also need to determine the email apps your organization allows, and then deploy the email app to your users.

After you deploy the email app, create and deploy an email device configuration profile if you need the email profile. Depending on the platform and email app you choose, use an app configuration policy or an email device configuration profile to preconfigure the email app with your organization settings.

This section describes some of the common email apps you can use, and the policy or profile type you can use for each platform.

### Android Enterprise

In Intune, you can use organization owned devices and personally owned devices:

- **Android Enterprise organization-owned devices**: The organization owns these devices, you enroll them in Intune, and you fully manage them.

    These devices have a built-in email app that's typically hidden when the device enrolls in Intune. This behavior also depends on the hardware manufacturer, so it can be different on your devices.

    The built-in email app is also considered a system app. For more information on system apps and Intune, see [Manage Android Enterprise system apps in Microsoft Intune](../../app-management/configuration/manage-system-apps-android).
- **Android Enterprise personally owned devices with a work profile**: End users own these devices. Users enroll their devices and a work profile is automatically created. You manage the work profile, including apps and data in the work profile.

    For more information, see [Deployment guide: Enroll Android devices - BYOD: Android Enterprise personally owned devices with a work profile](../../device-enrollment/android/guide#byod-android-enterprise-personally-owned-devices-with-a-work-profile).

    These personal devices have a built-in email app that isn't typically used for organization email. Organizations that use Conditional Access (CA) can create CA policies to block native mail apps, or only allow specific apps.

#### Email app options for Android Enterprise

On both types of Android Enterprise devices, you can add and deploy an email app.

# [Outlook](#tab/outlook-android)
The **Microsoft Outlook** app is available in the managed Play Store. To use Outlook as the email app, add the Outlook app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- If you want to customize Outlook or preconfigure it with your organization settings, [create an app configuration policy](../../app-management/configuration/configure-managed-android). When the policy is ready, deploy this app configuration policy to your users or user groups.
- If you don't want to customize Outlook or preconfigure it for your users, you don't have to. After Outlook is installed, users need to enter the information that connects to their work or school account, like the email server link and more.

# [Gmail](#tab/gmail)
The **Gmail** app is available in the managed Play Store. To use Gmail as the email app, add the Gmail app to Intune, and assign the app to your users or user groups. The app also installs.

Tip

If your profile uses Gmail and you want to use modern authentication, you might have to deploy the Google Chrome app to the work profile.

After you deploy and install the app:

- On **Android Enterprise organization-owned devices**:

    - If you want to customize Gmail or preconfigure it with your organization settings, [create an app configuration policy](../../app-management/configuration/configure-managed-android). When the policy is ready, deploy this app configuration policy to your users or user groups. App configuration policies are optional.
    - If you don't want to customize Gmail or preconfigure it for your users, you don't have to. After Gmail is installed, users need to enter the information that connects to their work or school account, like the email server link.
- On **Android Enterprise personally owned devices with a work profile**:

    - If you want to customize Gmail or preconfigure it with your organization settings, create an email device configuration profile. When the profile is ready, deploy this email device configuration profile to your users or user groups. The profile includes the settings that connect the Gmail app to your email system, such as Microsoft Exchange. Email device configuration profiles are optional.
    - If you don't want to customize Gmail or preconfigure it for your users, you don't have to. After Gmail is installed, users need to enter the information that connects to their work or school account, like the email server link.

# [Nine Work](#tab/nine-work)
The **Nine Work** app is available in the managed Play Store. To use Nine Work as the email app, add the Nine Work app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- On **Android Enterprise organization-owned devices**:

    - If you want to customize Nine Work or preconfigure it with your organization settings, [create an app configuration policy](../../app-management/configuration/configure-managed-android). When the policy is ready, deploy this app configuration policy to your users or user groups.
    - If you don't want to customize Nine Work or preconfigure it for your users, you don't have to. After Nine Work is installed, users need to enter the information that connects to their work or school account, like the email server link.
- On **Android Enterprise personally owned devices with a work profile**:

    - If you want to customize Nine Work or preconfigure it with your organization settings, create an email device configuration profile. When the profile is ready, deploy this email device configuration profile to your users or user groups. The profile includes the settings that connect the Nine Work app to your email system, such as Microsoft Exchange.
    - If you don't want to customize Nine Work or preconfigure it for your users, you don't have to. After Nine Work is installed, users need to enter the information that connects to their work or school account, like the email server link.

# [Other email apps](#tab/other-email-apps-android)
**Other email apps** that support Microsoft Entra identities are available in the managed Play Store. To use these email apps, add the app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- If you want to customize the app or preconfigure it with your organization settings, [create an app configuration policy](../../app-management/configuration/configure-managed-android). When the policy is ready, deploy this app configuration policy to your users or user groups.
- If you don't want to customize the app or preconfigure it for your users, you don't have to. After the app is installed, users need to enter the information that connects to their work or school account, like the email server link.

---

For more information about app configuration policies, see:

- [Learn about app configuration policies in Microsoft Intune](../../app-management/configuration/overview)
- [Add app configuration policies for managed Android Enterprise devices](../../app-management/configuration/configure-managed-android)
- [Manage messaging collaboration access by using Outlook for iOS and Android with Microsoft Intune](../../app-management/configuration/configure-outlook)
- [Deploy Outlook for iOS and Android app configuration settings in Exchange Online](/en-us/exchange/clients-and-mobile-in-exchange-online/outlook-for-ios-and-android/outlook-for-ios-and-android-configuration-with-microsoft-intune)

Tip

When you create an app configuration policy, select the enrollment type: **Managed devices** or **Managed apps**. Be sure you know what to choose.

For more information about these options, see [App configuration policies for Microsoft Intune](../../app-management/configuration/overview).

### iOS/iPadOS

In Intune, you can use organization owned devices and personally owned devices:

- **Organization owned devices**: The organization owns these devices. They're enrolled in Intune and fully managed by you.
- **Personally owned devices**: End users own these devices. Users can enroll their entire devices in Intune for full management by you, or they can enroll only the apps that access organization data.

    For more information about enrollment options for personal devices, see [Deployment guide: Enroll iOS and iPadOS devices - BYOD User and Device enrollment](../../device-enrollment/apple/guide-ios-ipados#byod-user-and-device-enrollment).

    Depending on the enrollment method for personal devices, we recommend [app protection policies](../../app-management/protection/ref-settings-ios) on the email app.

#### Email app options for iOS/iPadOS

On all iOS/iPadOS devices, you can add and deploy an email app.

# [Outlook](#tab/outlook-ios)
The **Microsoft Outlook** app is available in the App Store. To use Outlook as the email app, add the Outlook app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- If you want to customize Outlook or preconfigure it with your organization settings, [create an app configuration policy](../../app-management/configuration/configure-managed-ios). When the policy is ready, deploy this app configuration policy to your users or user groups.
- If you don't want to customize Outlook or preconfigure it for your users, you don't have to. After Outlook is installed, users need to enter the information that connects to their work or school account, like the email server link.

# [Built-in Mail app](#tab/built-in-mail-app-ios)
The **Built-in Mail app** comes preinstalled with the operating system. Use it to access personal email and organization email. If you don't want to use the built-in Mail app, organizations that use Conditional Access (CA) can create CA policies to block native mail apps. Or, use CA to only allow specific apps.

- If you want to customize the Mail app or preconfigure it with your organization settings, create an email device configuration profile. When the profile is ready, deploy this email device configuration profile to your users or user groups. The profile includes the settings that connect the Mail app to your email system, such as Microsoft Exchange.
- If you don't want to customize the Mail app or preconfigure it for your users, you don't have to. To use the Mail app for organization email, users need to enter the information that connects to their work or school account, like the email server link.

# [Other email apps](#tab/other-email-apps-ios)
**Other email apps** that support Microsoft Entra identities are available in the App Store. To use these email apps, add the app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- If you want to customize the app or preconfigure it with your organization settings, [create an app configuration policy](../../app-management/configuration/configure-managed-ios). When the policy is ready, deploy this app configuration policy to your users or user groups.
- If you don't want to customize the app or preconfigure it for your users, you don't have to. After the app is installed, users need to enter the information that connects to their work or school account, like the email server link.

---

For more information on app configuration policies, see:

- [Learn about app configuration policies in Microsoft Intune](../../app-management/configuration/overview)
- [Add app configuration policies for managed iOS/iPadOS devices](../../app-management/configuration/configure-managed-ios)
- [Deploy Outlook for iOS and Android app configuration settings in Exchange Online](/en-us/exchange/clients-and-mobile-in-exchange-online/outlook-for-ios-and-android/outlook-for-ios-and-android-configuration-with-microsoft-intune)

Tip

When you create an app configuration policy, select the enrollment type: **Managed devices** or **Managed apps**. Be sure you know what to choose.

For more information about these options, see [App configuration policies for Microsoft Intune](../../app-management/configuration/overview).

### Windows client

In Intune, you can use organization owned devices and personally owned devices:

- **Organization owned devices**: The organization owns these devices. They're enrolled in Intune and fully managed by you.
- **Personally owned devices**: End users own these devices. Users can enroll their entire devices in Intune for you to fully manage.

    For more information about enrollment options for personal devices, see [Deployment guide: Enroll Windows devices - BYOD: User enrollment](../../device-enrollment/windows/guide#byod-user-enrollment).

#### Email app options for Windows client

On all Windows devices, you can add and deploy an email app.

# [Outlook](#tab/outlook-windows)
The **Microsoft Outlook** app is available in the Microsoft 365 Apps suite. To use Outlook as the email app, add the Outlook app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- If you want to customize Outlook or preconfigure it with your organization settings, create an email device configuration profile. When the profile is ready, deploy this email device configuration profile to your users or user groups. The profile includes the settings that connect the Outlook app to your email system, such as Microsoft Exchange.
- If you don't want to customize Outlook or preconfigure it for your users, you don't have to. After Outlook is installed, users need to enter the information that connects to their work or school account, like the email server link.

# [Built-in Mail app](#tab/built-in-mail-app-windows)
The **Built-in Mail app** comes preinstalled with the operating system. Use it to access personal email and organization email. If you don't want to use the built-in Mail app, organizations that use Conditional Access (CA) can create CA policies to block native mail apps. Or, use CA to only allow specific apps.

- If you want to customize the Mail app or preconfigure it with your organization settings, create an email device configuration profile. When the profile is ready, deploy this email device configuration profile to your users or user groups. The profile includes the settings that connect the Mail app to your email system, such as Microsoft Exchange.
- If you don't want to customize the Mail app or preconfigure it for your users, you don't have to. To use the Mail app for organization email, users need to enter the information that connects to their work or school account, like the email server link.

# [Other email apps](#tab/other-email-apps-windows)
**Other email apps** that support Entra identities are available in the Store. To use these email apps, add the app to Intune, and assign the app to your users or user groups. The app also installs.

After you deploy and install the app:

- If you want to customize the email app or preconfigure it with your organization settings, create an email device configuration profile. When the profile is ready, deploy this email device configuration profile to your users or user groups. The profile includes the settings that connect the email app to your email system, such as Microsoft Exchange.
- If you don't want to customize the app or preconfigure it for your users, you don't have to. After the app is installed, users need to enter the information that connects to their work or school account, like the email server link.

---

## Step 2 - Create the email profile

After you assign the email app to the device, create the device configuration policy that sets up the email connection. If your email app uses an app configuration policy to set up the app, skip this step.

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy**.
3. Enter the following properties:

    - **Platform**: Select the platform of your devices. Your options:

        - **Android device administrator** (Samsung Android Knox Standard only)
        - **Android Enterprise** personally owned work profiles
        - **iOS/iPadOS**
        - **Windows 10 and later**
    - **Profile type**: Select **Email**. Or, select **Templates** &gt; **Email**.
4. Select **Create**.
5. In **Basics**, enter the following properties:

    - **Name**: Enter a descriptive name for the policy. Name your policies so you can easily identify them later. For example, a good policy name is **Email settings for all Windows devices**.
    - **Description**: Enter a description for the policy.
6. Select **Next**.
7. In **Configuration settings**, depending on the platform you chose, the settings you can configure are different. Select your platform for detailed settings:

    - [Android device administrator (Samsung Knox Standard)](ref-email-settings-android)
    - [Android Enterprise](ref-email-settings-android-enterprise)
    - [iOS/iPadOS](ref-email-settings-ios)
    - [Windows](ref-email-settings-windows)
8. Select **Next**.
9. In **Scope tags** (optional), assign a tag to filter the profile to specific IT groups, such as `US-NC IT Team` or `JohnGlenn_ITDepartment`. For more information, see [Use role-based access control (RBAC) and scope tags for distributed IT](../../fundamentals/role-based-access-control/scope-tags).

    Select **Next**.
10. In **Assignments**, select the users or device groups to receive your profile. For more information about assigning profiles, see Before you begin. For more guidance, see [Assign user and device profiles](../assign-device-profile).

    Select **Next**.
11. In **Review + create**, review your settings. When you select **Create**, you save your changes and assign the profile. The policy also appears in the profiles list.

## Remove an email profile

You can remove an email profile from devices in different ways, even when there's only one email profile on the device:

- **Option 1**: Open the email profile (**Devices** &gt; **Manage devices** &gt; **Configuration**, and then select your profile), and select **Assignments**. The **Include** tab shows the groups that are assigned the profile. Right-click the group and select **Remove**. Be sure to **Save** your changes.
- **Option 2**: [Wipe or retire the device](../../device-management/actions/wipe). Use these actions to selectively or fully remove data and settings.

## Secure email access

Use the following options to help secure email profiles:

- **Certificates**: When you create the email profile, you select a certificate profile previously created in Intune. This certificate is known as the identity certificate. It authenticates against a trusted certificate profile or a root certificate to confirm a user's device is allowed to connect. The trusted certificate is assigned to the computer that authenticates the email connection. Typically, this computer is the native mail server.

    If you use certificate-based authentication for your email profile, deploy the email profile, certificate profile, and trusted root profile to the same groups. This deployment ensures each device can recognize the legitimacy of your certificate authority.

    For more information about how to create and use certificate profiles in Intune, see [How to configure certificates with Intune](../../fundamentals/certificates/overview).
- **User name and password**: The end user authenticates to the native mail server by entering a user name and password. The password doesn't exist in the email profile. The end user enters the password when connecting to email.

## How Intune handles existing email accounts

If the user already configured an email account, Intune assigns the email profile differently depending on the platform.

- **Android device administrator Samsung Knox Standard**: Intune detects an existing, duplicate email profile based on the email address, and overwrites it with the Intune profile. Android doesn't use the host name to identify the profile. Don't create multiple email profiles using the same email address on different hosts. The profiles overwrite each other.
- **Android Enterprise personally owned work profiles**: Intune provides two Android work email apps that you can configure: Gmail and Nine Work. These apps are available in the Google Play Store, and install in the personally owned work profile. These apps don't create duplicate profiles. To use email connectivity, deploy one of these email apps to your user devices. Then, create and deploy the email profile.

    You can also use certificate profiles on Gmail and Nine Work. Any Gmail or Nine Work device configuration policies that you create continue to apply to the device. It's not necessary to move them to app configuration policies. Email apps, such as Nine Work, might not be free. Review the app's licensing details, or contact the app company with any questions.
- **iOS/iPadOS**: Intune detects an existing, duplicate email profile based on host name and email address. The duplicate email profile blocks the assignment of an Intune profile. In this case, the Microsoft Intune Company Portal app notifies the user that they aren't compliant, and prompts the end user to manually remove the configured profile. To help prevent this scenario, tell your end users to enroll *before* installing an email profile, which allows Intune to set up the profile.
- **Windows:** Intune detects an existing, duplicate email profile based on host name and email address. Intune overwrites the existing email profile created by the end user.

## Changes to assigned email profiles

If you make changes to an email profile you previously assigned, end users might see a message asking them to approve the reconfiguration of their email settings.