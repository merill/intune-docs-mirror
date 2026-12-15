---
title: Authentication methods for Apple automated device enrollment - Microsoft Intune | Microsoft Learn
description: Learn about authentication methods for Apple automated device enrollment in Intune include Company Portal and Setup Assistant.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-enrollment/apple/ref-automated-authentication-methods
platformId: dfe3b50b-75e4-b622-1e5e-c7c1c6cd2397
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: beflamm
ms.author: beflamm
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.subservice: enrollment
ms.date: 2026-12-09T00:00:00Z
ms.topic: how-to
document_id: 7783d6be-1e76-78c8-6203-18ab252d1b26
document_version_independent_id: 7783d6be-1e76-78c8-6203-18ab252d1b26
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-enrollment/apple/ref-automated-authentication-methods.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-enrollment/apple/ref-automated-authentication-methods
moniker_range_name: ''
source_path: intune/device-enrollment/apple/ref-automated-authentication-methods.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-enrollment/apple/ref-automated-authentication-methods.md
---

# Authentication methods for Apple automated device enrollment - Microsoft Intune

*Applies to iOS/iPadOS*

This article describes the authentication methods available for iOS/iPadOS devices enrolled in Intune by using automated device enrollment. Available authentication methods include:

- Intune Company Portal app
- Setup Assistant with modern authentication
- Just in Time (JIT) Registration for Setup Assistant with modern authentication

Important

Intune has ended support for **Setup Assistant (legacy)** authentication for iOS/iPadOS and macOS automated device enrollment with user affinity with the October 2026 (2610) service release. Existing profiles that use this method are automatically updated to **Setup Assistant with modern authentication**, and the legacy option is no longer available when creating or editing profiles. Already-enrolled devices aren't affected and remain enrolled. For details, see Retirement of Setup Assistant (legacy).

All methods are available for corporate-owned devices with user affinity and purchased through Apple Business or Apple School Manager.

For iOS/iPadOS ADE with user affinity, we recommend **Setup Assistant with modern authentication** with just-in-time (JIT) registration. With this configuration, users complete Microsoft Entra registration and compliance checks in an app configured with the Apple SSO extension, without needing to sign in to Company Portal. JIT registration is configured with Setup Assistant with modern authentication; it isn't a separate authentication method to select in the enrollment policy.

## Option 1: Intune Company Portal app

Use the Intune Company Portal app as the authentication method if you want to:

- Use multifactor authentication (MFA).
- Prompt users to change their passwords when they first sign in.
- Prompt users to reset their expired passwords during enrollment.
- Register devices in Microsoft Entra ID and use features available with Microsoft Entra ID, such as Conditional Access.
- Automatically install the Company Portal app during enrollment. If your company uses the Volume Purchase Program (VPP), you can automatically install the Company Portal app during enrollment without user Apple IDs.
- Lock the device until the Company Portal app installs.

Caution

Intune blocks an enrollment that uses this authentication method if the device user is targeted with an [account driven Apple user enrollment policy type](setup-account-driven-user). This behavior is expected. The user receives an error message that says their account doesn't support enrollment through the Company Portal app, and that they need to enroll through the Company Portal website.

To ensure successful enrollments by using automated device enrollment, use [Option 2: Setup Assistant with modern authentication](ref-automated-authentication-methods#option-2-setup-assistant-with-modern-authentication) as the authentication method when working with account driven Apple User Enrollment policy types.

## Option 2: Setup Assistant with modern authentication

This option provides the same security as Intune Company Portal authentication but it lets the device user access parts of the device even if the Company Portal isn't installed. Use this option for authentication when you want to:

- Wipe the device.
- Use multifactor authentication (MFA).
- Prompt users to change their passwords when they first sign in.
- Prompt users to reset their expired passwords during enrollment.
- Register devices in Microsoft Entra ID and use features available with Microsoft Entra ID, such as Conditional Access.
- Automatically install the Company Portal app during enrollment. If your company uses the Volume Purchase Program (VPP), you can automatically install Company Portal app during enrollment without user Apple IDs.
- Allow users to use the device even when the Company Portal app isn't installed.

Setup Assistant with modern authentication is supported on devices running iOS/iPadOS 13.0 and later.

### Automatically install Company Portal app

If your company uses the Volume Purchase Program (VPP), you can automatically install the Company Portal app during enrollment without user Apple IDs. To enable automatic installation in your enrollment policy, select **Yes** for **Install Company Portal with VPP**. We recommend using this option.

If you don't use the VPP option, the device user must enter their Apple ID during Setup Assistant or when Intune tries to install Company Portal.

In both scenarios, the Company Portal installation option is hidden from the device user. The Company Portal becomes a required app on their device. When the user reaches the home screen, Intune automatically applies the correct app configuration policy to the device.

Caution

Don't send a separate app configuration policy to the Company Portal for iOS/iPadOS devices after enrolling with Setup Assistant with modern authentication. Doing so results in an error.

### Multifactor authentication

Caution

Setup Assistant for iOS/iPadOS doesn't support phishing-resistant MFA. Users enrolling iOS/iPadOS devices by using Automated Device Enrollment with Setup Assistant and modern authentication must have an alternate MFA method available to complete device enrollment. For more information about choosing an alternate MFA method, see [Requiring multifactor authentication](/en-us/entra/identity/conditional-access/policy-all-users-mfa-strength#authentication-strength).

Multifactor authentication is required if you apply a [Conditional Access policy that requires it](../configure-multifactor-authentication) at enrollment or during Company Portal sign-in. MFA is optional, based on the Microsoft Entra settings in the targeted Conditional Access policy.

Microsoft Entra ID supports external authentication methods, which means you can use your preferred MFA solution to facilitate MFA during device enrollment. If you choose to use a third-party MFA provider, before you deploy enrollment policies to all devices, do a test run to ensure that both the Microsoft Entra MFA screen and MFA work during enrollment. For more information and support details about external authentication methods, see [Public preview: External authentication methods in Microsoft Entra ID](https://techcommunity.microsoft.com/t5/microsoft-entra-blog/public-preview-external-authentication-methods-in-microsoft/ba-p/4078808).

### Company Portal action required

After they go through the Setup Assistant screens, the device user lands on the home page. At this point, their user affinity is established. Until the user signs in to the Company Portal by using their Microsoft Entra credentials and selects **Begin**, the device:

- Isn't fully registered with Microsoft Entra ID.
- Doesn't show up in the user's device list in Microsoft Entra ID.
- Doesn't have access to resources protected by Conditional Access.
- Isn't evaluated for device compliance.
- Is redirected to the Company Portal from other apps if the user tries to open any managed applications that are protected by Conditional Access.

## Option 3: Just-in-Time Registration for Setup Assistant with modern authentication

This option is the same as Setup Assistant with modern authentication, except that Company Portal isn't required for Microsoft Entra registration or compliance. Instead, Microsoft Entra registration and compliance checks are fully integrated in a designated Microsoft or non-Microsoft app that's configured with the Apple single sign-on (SSO) app extension. The extension reduces authentication prompts and establishes SSO across the whole device. JIT Registration prompts users to authenticate twice:

- One authentication handles enrollment and user-device affinity, and happens when the device user turns on their device and signs into Setup Assistant.
- Another authentication handles Microsoft Entra registration and happens when the user signs into the designated app. Compliance checks are also done in this app.

Note

If your organization uses Microsoft Defender for Endpoint, for JIT registration and compliance remediation to work as expected, make sure the Microsoft Defender for Endpoint app *isn't* the first app users open.

When the device user reaches the home screen, they can sign in to any work or school app that's configured with the SSO extension to complete Microsoft Entra registration and compliance checks. SSO signs the user into all apps that are a part of your SSO extension policy. At that point, they can also manually sign in to any app that isn't configured to use the SSO extension.

To set up JIT Registration with automated device enrollment:

1. Create a device configuration policy and configure the settings under the **Single sign-on app extension** category. See [Set up just-in-time registration](setup-just-in-time-registration).
2. [Create an Apple enrollment policy](setup-automated-ios#create-an-apple-enrollment-policy) and select **Setup Assistant with modern authentication** as the authentication method. An active automated device enrollment token from Apple Business or Apple School Manager must be present in Intune to complete this step.
3. When you get to the **Assignments** page in the enrollment policy, assign the policy to the devices synced from Apple Business and Apple School Manager. After you assign the policy, employees and students can complete setup and authentication on their devices.

    Note

    The Company Portal is still sent to devices as a required app, even though it isn't required for Microsoft Entra registration or compliance. Device users can use the Company Portal app to [gather and upload logs](../../user-help/diagnostics/collect-logs-ios) if they experience issues in the app.

### Example of successful authentication

The following sequence of events describes an example of a successful authentication with JIT Registration for Setup Assistant by using modern authentication. Your organization's experience might be different depending on your automated device enrollment configurations.

1. The device user turns on the device.
2. Setup Assistant starts. The device user authenticates by using their Microsoft Entra credentials in Setup Assistant.
3. The device user completes multifactor authentication if the Conditional Access policy requires it.
4. The device finishes enrolling in Intune and user-device affinity is established.
5. The device user lands on the home screen and opens Microsoft Teams or another Office app and signs in by using their work account. If the device meets all compliance requirements, the device user can access their messages and calendar right away.

    Note

    During Microsoft Entra registration, the device user might see a short spinner while Intune finishes the compliance checks. This behavior is expected.
6. The SSO extension establishes single sign-on in all other targeted apps and all Microsoft apps.
7. The device is registered with Microsoft Entra ID and compliant. You can view the status of the device in the admin center and Microsoft Entra ID. The device user can view the status in Intune Company Portal and use Company Portal for compliance, app inventory, device syncs, and log sharing.
8. The device user opens Teams and is automatically signed in.

## Retirement of Setup Assistant (legacy)

To improve security and align with modern authentication standards, Intune has ended support for Setup Assistant (legacy) authentication for iOS/iPadOS and macOS automated device enrollment with user affinity with the October 2026 (2610) service release.

As part of this change:

- Existing ADE enrollment profiles with user affinity that use Setup Assistant (legacy) are automatically updated to **Setup Assistant with modern authentication**.
- The Setup Assistant (legacy) option is no longer available when creating or editing ADE enrollment profiles.
- Devices that are already enrolled aren't affected and remain enrolled.

Important

For new enrollments using migrated iOS/iPadOS profiles, Intune deploys Company Portal as a required app, even if **Install Company Portal** was set to **No** in the legacy profile. Devices that are already enrolled aren't affected.

To install Company Portal without requiring users to sign in with an Apple ID, configure **Install Company Portal with VPP** to **Yes**. Otherwise, users must enter their Apple ID during Setup Assistant or when Intune attempts to install Company Portal. For more information, see Automatically install Company Portal app.

With just-in-time (JIT) registration, Company Portal isn't required for Microsoft Entra registration or compliance checks, but it's still deployed as a required app.

Review your iOS/iPadOS and macOS ADE enrollment profiles in the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) and test the **Setup Assistant with modern authentication** enrollment experience in your environment. No manual profile update is required for the automatic migration.

For platform-specific setup instructions, see [Set up automated device enrollment for iOS/iPadOS](setup-automated-ios) and [Set up automated device enrollment for macOS](setup-automated-macos).