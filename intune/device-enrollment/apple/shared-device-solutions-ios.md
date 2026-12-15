---
title: Shared iOS and iPadOS Devices - Microsoft Intune | Microsoft Learn
description: Shared iPad vs. Shared Device Mode in Microsoft Intune. Compare requirements, supported apps, and policies to pick the best iOS/iPadOS shared device strategy.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-enrollment/apple/shared-device-solutions-ios
platformId: c7fa9d71-2022-ade6-631c-59afb84ed325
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
ms.date: 2026-12-04T00:00:00Z
ms.topic: overview
document_id: 308e83fb-4f12-350b-7998-261ee39a5176
document_version_independent_id: 308e83fb-4f12-350b-7998-261ee39a5176
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-enrollment/apple/shared-device-solutions-ios.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-enrollment/apple/shared-device-solutions-ios
moniker_range_name: ''
source_path: intune/device-enrollment/apple/shared-device-solutions-ios.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-enrollment/apple/shared-device-solutions-ios.md
---

# Shared iOS and iPadOS Devices - Microsoft Intune

Important

Shared device mode for iOS and iPadOS isn't currently available for GCC High tenants.

Shared devices are organization-owned multiple user devices. These devices can be special purpose or multipurpose as needed in each environment. Shared devices enable front-line workers in healthcare, hospitality, retail, manufacturing, and other industries to access critical applications and tools essential to their role in the organization. In education, shared devices are used as learning aids or test-taking devices in classrooms.

Microsoft Intune supports two types of shared device solutions for iOS and iPadOS:

- [Shared iPads](shared-ipad)
- [Shared Device Mode](/en-us/azure/active-directory/develop/msal-ios-shared-devices)

## Compare solutions

The following table captures the key differences between the two available shared devices solutions on iOS and iPadOS. Review this information to select the most appropriate iOS and iPadOS shared device strategy for your organization.

| Consideration | Shared iPad | Shared Device Mode |
| --- | --- | --- |
| Supported device types | iPad | iPhone, iPod touch, iPad |
| Minimum device requirements | iPadOS 13.4 or later with at least 32 GB of storage. | iOS 13 or later, iPadOS 13 or later |
| Microsoft Entra federation with Apple Business or School Manager | Required. This federation enables users to sign in by using their Microsoft Entra username and password. | Not required |
| Managed Apple ID | Entra federation automatically creates a Managed Apple ID when a user signs in on Shared iPad for the first time.<br>If Entra federation isn't set up, create Managed Apple IDs manually in Apple Business or School Manager and share them with users for signing in. | Not required |
| Device provisioning | Enable Shared iPad on iPads enrolled by using Automated Device Enrollment without user affinity. | Configure Shared Device Mode on devices enrolling by using Automated Device Enrollment without user affinity. For more information, see [Microsoft Entra shared device mode for iOS devices](/en-us/azure/active-directory/develop/msal-ios-shared-devices#use-intune-to-enable-shared-device-mode--sso-extension). |
| Temporary session without signing in | By default, allow temporary sessions that don't require a Managed Apple ID or password. Intune policy can allow or block temporary sessions. For more information, see [Shared iPad](../../device-configuration/templates/ref-device-restrictions-apple). | Not applicable |
| Supported app types | Device-licensed purchased or custom apps (VPP), line-of-business apps, web apps. | Apps modified to support Shared Device Mode including MSAL integration. For more information, see [Modify your iOS application to support shared device mode](/en-us/azure/active-directory/develop/msal-ios-shared-devices#modify-your-ios-application-to-support-shared-device-mode). |
| Policy and app assignment | Support device-assigned required apps and policies. The same apps and policies apply to any user signing in on a Shared iPad.Some device configuration policies can be user-assigned. For more information, see [Configure settings for Shared iPads](shared-ipad#configure-settings-for-shared-ipads). | Support device-assigned required apps and policies.App Protection Policies. |
| Unsupported scenarios | Conditional Access.\*App Protection Policies.Microsoft Intune Company Portal app.Available apps. | Company Portal app.Available apps.Apps that don't support Shared Device Mode.User-assigned policies and apps. |

\* The following Conditional Access configurations aren't supported with Shared iPad:

- Granting Conditional Access conditions for a device that require an approved client app, require an app protection policy, require [per-device terms of use](/en-us/azure/active-directory/conditional-access/terms-of-use#per-device-terms-of-use), or require the device to be marked as compliant.
- Conditional Access conditions that use filters for devices.

## Recommended iOS/iPadOS shared device strategy

Shared iPad is the recommended shared device solution for Microsoft 365 on iPadOS. If you're planning your organization's shared device strategy, choose iPadOS devices that meet the minimum requirements for Shared iPad (see preceding section).

If your organization's shared device strategy requires cellular capabilities or includes iOS devices, use Shared Device Mode. It's the recommended shared device solution on iOS.

Review the differences between Shared iPad and Shared Device Mode to ensure that the recommendations above fit your organization's needs.