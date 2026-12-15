---
title: Overview of Windows Autopilot Device Preparation | Microsoft Learn
description: Learn how Windows Autopilot device preparation sets up and configures new devices, getting them ready for productive use.
canonicalUrl: https://learn.microsoft.com/en-us/autopilot/device-preparation/overview
platformId: 6b5742eb-415e-cbb7-acca-d4d97f0afad6
locale: en-us
uhfHeaderId: MSDocsHeader-Windows
page_type: conceptual
author: madakeva
ms.author: madakeva
ms.service: windows-client
ms.subservice: autopilot
ms.suite: ems
breadcrumb_path: /autopilot/breadcrumb/toc.json
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/ef1d6d38-fd1b-ec11-b6e7-0022481f8472
feedback_system: Standard
permissioned-type: public
ms.date: 2026-10-21T00:00:00Z
ms.topic: overview
ms.collection:
- M365-modern-desktop
- m365initiative-coredeploy
- essentials-overview
document_id: b049bc1a-0823-53b2-8f37-93c0cc733639
document_version_independent_id: b049bc1a-0823-53b2-8f37-93c0cc733639
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/autopilot/device-preparation/overview.md
site_name: Docs
depot_name: MSDN.autopilot
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.autopilot/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-preparation/overview
moniker_range_name: ''
source_path: autopilot/device-preparation/overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/autopilot/device-preparation/overview.md
---

# Overview of Windows Autopilot Device Preparation

Use Windows Autopilot device preparation to set up and configure new devices, getting them ready for productive use. Windows Autopilot device preparation aims to simplify device deployment by delivering consistent configurations, enhancing the overall setup speed, and improving troubleshooting capabilities.

This article explores the capabilities of the Windows Autopilot device preparation, its benefits for administrators, and the user experience it offers.

- Reduce the time IT spends on deploying devices.
- Reduce the infrastructure required to maintain the devices.
- Maximize ease of use for all types of end users.
- Improve troubleshooting.
- Achieve near real-time deployment status and monitoring.

Note

This article is for **Windows Autopilot device preparation**. For **Windows Autopilot**, see [Overview of Windows Autopilot](../overview).

## Requirements

- Windows 11, version 24H2 or later.
- Windows 11, version 23H2 with [KB5035942](https://support.microsoft.com/topic/march-26-2024-kb5035942-os-builds-22621-3374-and-22631-3374-preview-3ad9affc-1a91-4fcb-8f98-1fe3be91d8df) or later.
- Windows 11, version 22H2 with [KB5035942](https://support.microsoft.com/topic/march-26-2024-kb5035942-os-builds-22621-3374-and-22631-3374-preview-3ad9affc-1a91-4fcb-8f98-1fe3be91d8df) or later.
- Microsoft Entra ID. Only Microsoft Entra join is supported.
- If the device is registered as a Windows Autopilot device, which deployment runs depends on the device's association state.

    - If the device isn't associated with the tenant, the Windows Autopilot profile takes precedence.
    - If the device is associated, device association takes precedence and the Windows Autopilot device preparation deployment runs.

    To use Windows Autopilot device preparation on a registered device without associating it, first [deregister the device](../registration-overview#deregister-a-device).

For additional detailed requirements, see [Windows Autopilot device preparation requirements](requirements).

## Process overview

When new Windows devices are initially deployed, Windows Autopilot device preparation uses the OEM-optimized version of Windows client. The OEM-optimized version of Windows client is preinstalled on the device. You don't need to maintain custom images and drivers for every device model. Instead of re-imaging the device, by using Windows Autopilot device preparation, you can transform the existing Windows installation into a *business-ready* state that can:

- Deliver Windows Autopilot device preparation configuration during device provisioning.
- Automatically add devices to the device security group and receive selected applications and PowerShell scripts assigned to the group.
- **Show remaining setup progress after desktop access** - Use the desktop onboarding experience in Company Portal to show required app installation progress and device compliance status.

## Windows Autopilot device preparation improvements

Windows Autopilot device preparation is an improved profile experience that incorporates common customer requests. It improves the onboarding experience by providing a profile experience to deploy configurations efficiently, consistently, and remove the complexity out of troubleshooting. Its goal is to be:

- Simple
- Fast
- Observable
- Reliable

New features in Windows Autopilot device preparation include:

- **Utilizing enrollment time grouping in Intune**. The device is added to a device security group at enrollment time and configuration is delivered immediately. This feature provides a faster and more reliable setup. For more information, see Enrollment Time Grouping.
- **Granular reporting**. Improved monitoring and troubleshooting. Monitoring and reporting with near real-time status of deployments, including:

    - Applications status
    - PowerShell scripts status
    - Deployment time

    For more information, see [Windows Autopilot device preparation reporting and monitoring](reporting-monitoring).

### Cloud environments

Windows Autopilot device preparation supports [Government Community Cloud High (GCCH) and Department of Defense (DoD)](/en-us/intune/fundamentals/government-service) environments.

The device association capability isn't yet available in sovereign cloud environments.

Important

[Windows 365 Flex in shared mode](/en-us/windows-365/enterprise/introduction-windows-365-frontline) isn't supported for GCCH and DoD at this time.

## Capabilities

Windows Autopilot device preparation capabilities include:

- Set up user-driven or automatic deployment flow.
- By default, ensure users are standard non-administrator users.
- Select application and PowerShell script to deliver during device setup.
- Simplified and clear OOBE user experience with percentage progress indicator for user-driven flows.
- Deployment report for better troubleshooting.
- Enable the desktop onboarding experience in Company Portal for user-driven and automatic deployments. For more information, see Continue setup after desktop access.

## Improved experiences

### Admin experience

- Windows Autopilot device preparation simplifies admin configuration by providing a single profile to provision all policies in one location, including deployment and OOBE settings.
- Deploy line-of-business (LOB) and Win32 applications in the same deployment.

### User experience

Windows Autopilot device preparation also improves the user experience in the following ways:

- A simplified view during OOBE where the percentage of progress is displayed.
- The experience is more consistent.
- The user is informed when the OOBE setup is complete.
- When issues arise, you can export logs with ease.
- The end user gets to the desktop faster.

### Continue setup with the desktop onboarding experience in Company Portal

The desktop onboarding experience in Company Portal extends device preparation beyond OOBE for both [user-driven](tutorial/user-driven/entra-join-workflow) and [automatic](tutorial/automatic/automatic-workflow) policies. Keep Company Portal and other essential apps selected in the device preparation policy so that they install before the user reaches the desktop. Additional required apps can install afterward.

When the desktop onboarding experience in Company Portal is enabled, the app automatically opens after the user's initial sign-in to show required app installation progress and device compliance status. The experience is non-blocking, so users can begin working while the remaining setup continues.

The experience indicates that provisioning is complete when the device is compliant and all tracked required apps have reached a final installation state of **Installed** or **Failed**.

To enable the experience, set **Automatically launch the Company Portal app and display status for remaining configuration** to **Yes** in the device preparation policy's **Desktop onboarding settings**. Company Portal must be assigned as **Required** to the policy's device group, configured to install in the **System** context, and selected in the policy's **Apps** section.

For requirements, setup steps, completion behavior, and limitations, see [the desktop onboarding experience in Company Portal](desktop-onboarding).

### Troubleshooting and reporting

Windows Autopilot device preparation offers near real-time status updates on deployments. Windows Autopilot device preparation monitoring includes application and PowerShell script status information, allowing for improved troubleshooting and reporting. Deployment monitoring includes the following features:

- Easily track which devices went through Windows Autopilot device preparation.
- Track status and deployment phase for each device in near real-time.
- Each device has the following details in the monitoring report:

    - Device details
    - Profile name and version
    - Deployment status details
    - Apps applied with status
    - Scripts applied with status

### Enrollment time grouping

The key to Windows Autopilot device preparation is enrollment time grouping. When a user authenticates into a device, the device is added to a predefined device security group during enrollment. The device then receives applications, scripts, and policies assigned to that device group. When you directly assign devices to the device group, the deployment of applications, scripts, and policies happens faster and more efficiently than when you use a dynamic device group.

Enrollment time grouping consists of the following phases:

- **Configure applications and policies to a security group**. User authenticates and the Windows Autopilot device preparation configuration is delivered.
- **Select applications and PowerShell scripts to install during OOBE**. The device installs selected applications and PowerShell scripts assigned to the device security group. The device also joins the device security group.

For Windows Autopilot device preparation:

- You select the device group in the Windows Autopilot device preparation profile.
- Only applications and PowerShell scripts that you select in the Windows Autopilot device preparation profile deploy during OOBE. If the device group has other applications or PowerShell scripts assigned, the device installs them after the Windows Autopilot device preparation deployment finishes.
- For policies, Windows Autopilot device preparation syncs any policies assigned to the device group. However, it doesn't track if the policies are applied during the deployment. The policies might be applied either during the deployment or after the deployment finishes.

For more information, see [Enrollment time grouping in Microsoft Intune](/en-us/intune/intune-service/enrollment/enrollment-time-grouping).

### Corporate identifiers for Windows

Windows Autopilot device preparation supports the Intune corporate identifier enrollment feature. By using corporate identifiers in Intune, you can pre-upload Windows device identifiers such as the serial number, manufacturer, and model. This process ensures only trusted devices go through Windows Autopilot device preparation.

Windows Autopilot device preparation only requires corporate identifiers for Windows if you use Intune enrollment restrictions to block personal device enrollments. For more information, see:

- [Identify devices as corporate-owned](/en-us/intune/intune-service/enrollment/corporate-identifiers-add)
- [What are enrollment restrictions?](/en-us/intune/intune-service/enrollment/enrollment-restrictions-set)
- [Create device platform restrictions](/en-us/intune/intune-service/enrollment/create-device-platform-restrictions)

### Device association

Device association uses a device's Trusted Platform Module (TPM)-backed identity to establish a trusted relationship with your tenant before enrollment. The association is stored in the device's Unified Extensible Firmware Interface (UEFI) firmware and verified during onboarding.

Use device association to:

- Assign a device preparation policy directly to a device, regardless of which user signs in. A device-based policy assignment takes precedence over a user-based assignment.
- Automatically mark the device as corporate-owned.
- Apply a device name template during enrollment.
- Customize OOBE settings, such as language and keyboard configuration, and hide selected setup pages.

Device association is optional. For the full capabilities and lifecycle, see [Overview of Windows Autopilot device association](device-association/overview).

## Tutorial

To compare user-driven and automatic deployment modes and choose a walkthrough, see [Windows Autopilot device preparation scenarios](tutorial/scenarios).