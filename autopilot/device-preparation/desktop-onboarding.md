---
title: Configure desktop onboarding in Company Portal | Microsoft Learn
description: Configure the desktop onboarding experience in Company Portal to show required app progress and device compliance after Windows Autopilot device preparation.
canonicalUrl: https://learn.microsoft.com/en-us/autopilot/device-preparation/desktop-onboarding
platformId: 7c856e84-32ef-5931-4336-cfc60e0f514c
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
ms.date: 2026-12-14T00:00:00Z
ms.topic: how-to
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1033
document_id: 1cfddafb-00ba-9f13-cb66-d2e3c41f8491
document_version_independent_id: 1cfddafb-00ba-9f13-cb66-d2e3c41f8491
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/autopilot/device-preparation/desktop-onboarding.md
site_name: Docs
depot_name: MSDN.autopilot
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.autopilot/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-preparation/desktop-onboarding
moniker_range_name: ''
source_path: autopilot/device-preparation/desktop-onboarding.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/autopilot/device-preparation/desktop-onboarding.md
---

# Configure desktop onboarding in Company Portal

The desktop onboarding experience in Company Portal helps users complete setup after Windows Autopilot device preparation. After the user reaches the desktop, the Windows Company Portal app automatically opens to show required app installation progress and device compliance status. Users can begin working while the remaining setup continues.

The experience is available with both [user-driven](tutorial/user-driven/entra-join-workflow) and [automatic](tutorial/automatic/automatic-workflow) device preparation policies. To compare deployment modes, see [Windows Autopilot device preparation scenarios](tutorial/scenarios).

Use the desktop onboarding experience in Company Portal to keep only essential apps in the out-of-box experience (OOBE) and give users visibility into the required apps that install after they reach the desktop.

## Benefits

The desktop onboarding experience in Company Portal provides the following benefits:

- **Get users working sooner.** Keep only essential apps and scripts in OOBE so users can reach the desktop and start working while the remaining setup continues in the background.
- **Give users clear setup status.** Company Portal opens automatically after the initial sign-in to show required app installation progress and device compliance status.
- **Help reduce setup-related support requests.** Visible installation progress and a completion message help users understand what is still being configured and when onboarding has finished.

## How the desktop onboarding experience in Company Portal works

The desktop onboarding experience in Company Portal extends the Windows Autopilot device preparation experience. It doesn't replace the device preparation process or the app assignments configured in Intune.

| Phase | What happens |
| --- | --- |
| **During OOBE** | The device joins Microsoft Entra ID, enrolls in Intune, installs the selected apps, and runs the selected scripts. Company Portal must be installed during this phase. |
| **After the user reaches the desktop** | Company Portal automatically opens the Desktop onboarding page. The page shows required app installation progress and device compliance status while the remaining setup continues. |

Note

If Windows Autopilot device preparation fails during OOBE, the desktop onboarding experience in Company Portal doesn't launch.

Selecting an app in the device preparation policy and assigning an app as **Required** are separate actions:

- Apps selected in the policy's **Apps** section are tracked during device preparation and must be assigned to the device group specified in the policy.
- Additional required apps assigned to that device group, but not selected in the policy, are delivered after device preparation. The desktop onboarding experience in Company Portal provides visibility into the required apps included in its onboarding tracking set.

For more information about the deployment sequences, see [Windows Autopilot device preparation user-driven Microsoft Entra join process](tutorial/user-driven/entra-join-workflow#windows-autopilot-device-preparation-user-driven-microsoft-entra-join-process) and [Windows Autopilot device preparation in automatic mode for Windows 365 process](tutorial/automatic/automatic-workflow#windows-autopilot-device-preparation-in-automatic-mode-for-windows-365-process).

Important

The desktop onboarding experience in Company Portal lets users work while the remaining required apps install and device compliance is evaluated. Select any apps and scripts that must complete before desktop access in the device preparation policy.

## Requirements

Before configuring the desktop onboarding experience in Company Portal, make sure your environment meets the following requirements:

- The [Windows Autopilot device preparation requirements](requirements), including licensing, networking, and administrator permissions.
- A Windows 11 device deployed through Windows Autopilot device preparation by using a [user-driven Microsoft Entra join policy](tutorial/user-driven/entra-join-workflow) or an [automatic policy](tutorial/automatic/automatic-workflow).
- Windows Company Portal version **11.2.2099.0** or later.
- Company Portal configured to install in the **System** context.
- Company Portal assigned as **Required** to the enrollment-time device group specified in the device preparation policy.
- Company Portal selected in the device preparation policy's **Apps** section so that it installs before the user reaches the desktop.
- Network connectivity during onboarding.

Device association isn't required for the desktop onboarding experience in Company Portal. If your organization blocks personal device enrollment, configure an appropriate trusted-device onboarding method, such as corporate identifiers or device association. For more information, see [Onboard trusted devices](tutorial/user-driven/entra-join-autopilot-policy#next-step-onboard-trusted-devices).

### Configure single sign-on in the European Economic Area

In the European Economic Area (EEA), configure the Windows single sign-on (SSO) admin control on eligible managed devices. This supports automatic sign-in to Company Portal during desktop onboarding. Deploy the `AutoAcceptSsoPermission` registry value as a DWORD set to `1`, using Microsoft Intune or another supported management tool. This control automatically accepts the Windows SSO permission prompt for Microsoft Entra ID accounts. For supported Windows versions, required updates, and configuration instructions, see [Admin control for SSO prompts in Windows](/en-us/entra/identity/devices/sso-admin-control).

## Configure the desktop onboarding experience in Company Portal

### Step 1: Deploy Company Portal

Important

Company Portal must install before the user reaches the desktop. Assigning Company Portal as **Required** isn't sufficient by itself. You must also select it in the device preparation policy's **Apps** section.

To deploy Company Portal before desktop access, complete these steps.

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Add the Windows Company Portal app by using **Microsoft Store app (new)**. For instructions, see [Add Microsoft Store apps to Microsoft Intune](/en-us/intune/app-management/deployment/add-microsoft-store).
3. Configure the app to install in the **System** context.
4. Assign the app as **Required** to the device group specified in your Windows Autopilot device preparation policy.
5. Make sure that the deployed Company Portal version is **11.2.2099.0** or later.

You can also configure Company Portal branding and help contact information for your organization.

### Step 2: Configure the device preparation policy

To enable desktop onboarding for this policy, complete these steps.

1. In the Microsoft Intune admin center, go to **Devices** &gt; **Windows** &gt; **Enrollment**.
2. Under **Windows Autopilot device preparation**, select **Device preparation policies**.
3. Create a **User-driven** or **Automatic** policy, or select an existing policy of either type to edit.
4. Make sure the policy uses the device group to which you assigned Company Portal.
5. In **Configuration settings**, under **Apps**, add Company Portal to **Allowed Applications**. Include any other essential apps that must install before desktop access.
6. Under **Desktop onboarding settings**, set **Automatically launch the Company Portal app and display status for remaining configuration** to **Yes**.
7. Complete the remaining policy settings and assignments, and save the policy.

For the complete policy creation workflows, see [Create a user-driven Windows Autopilot device preparation policy](tutorial/user-driven/entra-join-autopilot-policy) or [Create an automatic Windows Autopilot device preparation policy](tutorial/automatic/automatic-autopilot-policy).

### Step 3: Prepare the remaining app assignments

Decide which apps must install before the user reaches the desktop and which can install afterward.

- Keep Company Portal and other essential apps selected in the device preparation policy.
- Assign additional apps that can install after device preparation as **Required**, without adding them to the policy's OOBE app list.
- Finalize the intended assignments before onboarding starts.

The desktop onboarding experience in Company Portal tracks required apps of the supported app types, not apps assigned as **Available**. It captures the initial app assignment set and doesn't recalculate that set when group membership or app assignments change during onboarding.

## User experience

After the device completes Windows Autopilot device preparation and the user first signs in to Windows, Company Portal automatically opens the Desktop onboarding page.

The page displays:

- Your organization's Company Portal branding.
- Required app installation status and progress.
- Device compliance status.
- An indication that provisioning is complete when the device is compliant and all tracked required apps have reached a final installation state of **Installed** or **Failed**.

The experience is non-blocking. Users can begin working while the remaining setup continues. Configuration continues even if the user closes the Company Portal app. Until onboarding completes, the onboarding page appears when Company Portal is opened.

### Onboarding completion

The **You're all set!** message indicates that provisioning is complete for the desktop onboarding experience in Company Portal. It appears when both of the following conditions are met:

- The device is compliant.
- All required apps tracked by the desktop onboarding experience in Company Portal have reached a final installation state of **Installed** or **Failed**.

After these completion conditions are met, the Desktop onboarding page no longer appears when Company Portal is opened.

## Monitor

Use the Windows Autopilot device preparation deployment report to review the OOBE deployment, including installation of Company Portal and other apps selected in the device preparation policy. Select a device to open its deployment details. Under **Device**, **Status details** provides more information about the deployment status, including whether the Desktop onboarding page was displayed in Company Portal. For more details, see [Windows Autopilot device preparation reporting and monitoring](reporting-monitoring).

## Limitations

The following limitations apply:

- The desktop onboarding experience in Company Portal displays Win32 apps, WinGet apps, Enterprise App Catalog apps, and Enterprise App Catalog auto-update apps.
- Line-of-business (LOB) apps aren't currently displayed. Support for displaying LOB apps is planned for a future update.
- Company Portal automatically launches only after the initial sign-in. It doesn't automatically launch again after a restart.
- Apps assigned as **Available** aren't tracked.
- The initial onboarding app set isn't recalculated when assignments or group membership change during onboarding.