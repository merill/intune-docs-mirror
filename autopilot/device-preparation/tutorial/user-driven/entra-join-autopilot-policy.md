---
title: Windows Autopilot device preparation user-driven Microsoft Entra join - Step 6 - Create a Windows Autopilot device preparation policy | Microsoft Learn
description: Create a Windows Autopilot device preparation policy for a user-driven Microsoft Entra join deployment.
canonicalUrl: https://learn.microsoft.com/en-us/autopilot/device-preparation/tutorial/user-driven/entra-join-autopilot-policy
platformId: 9f1dfff4-9c18-f554-c9d6-0f3e4638727f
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
ms.date: 2026-12-07T00:00:00Z
ms.topic: tutorial
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
document_id: eb5fe99f-2b03-8d96-c4b8-90fe658a6870
document_version_independent_id: eb5fe99f-2b03-8d96-c4b8-90fe658a6870
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/autopilot/device-preparation/tutorial/user-driven/entra-join-autopilot-policy.md
site_name: Docs
depot_name: MSDN.autopilot
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.autopilot/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-preparation/tutorial/user-driven/entra-join-autopilot-policy
moniker_range_name: ''
source_path: autopilot/device-preparation/tutorial/user-driven/entra-join-autopilot-policy.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/autopilot/device-preparation/tutorial/user-driven/entra-join-autopilot-policy.md
---

# Windows Autopilot device preparation user-driven Microsoft Entra join - Step 6 - Create a Windows Autopilot device preparation policy

Windows Autopilot device preparation user-driven Microsoft Entra join steps:

- Step 1: [Set up Windows automatic Intune enrollment](entra-join-automatic-enrollment)
- Step 2: [Allow users to join devices to Microsoft Entra ID](entra-join-allow-users-to-join)
- Step 3: [Create an assigned device group](entra-join-device-group)
- Step 4: [Create a user group](entra-join-user-group)
- Step 5: [Assign applications and PowerShell scripts to device group](entra-join-assign-apps-scripts)

- **Step 6: Create Windows Autopilot device preparation policy**

- Step 7, option 1: [Add Windows corporate identifier to device](entra-join-corporate-identifier)
- Step 7, option 2: [Associate devices](entra-join-device-association)

For an overview of the Windows Autopilot device preparation user-driven Microsoft Entra join workflow, see [Windows Autopilot device preparation user-driven Microsoft Entra join overview](entra-join-workflow#workflow).

## Create user-driven Microsoft Entra join Windows Autopilot device preparation policy

The Windows Autopilot device preparation policy specifies how the device is configured during Windows Setup and what is shown during the out-of-box experience (OOBE). For user-driven deployments, it can also enable the desktop onboarding experience in Company Portal after the user reaches the desktop.

To create a user-driven Microsoft Entra join Windows Autopilot device preparation policy, follow these steps:

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. In the **Home** screen, select **Devices** in the left hand pane.
3. In the **Devices | Overview** screen, under **By platform**, select **Windows**.
4. In the **Windows | Windows devices** screen, under **Device onboarding**, select **Enrollment**.
5. In the **Windows | Windows enrollment** screen, under **Windows Autopilot device preparation**, select **Device preparation policies**.
6. In the **Device preparation policies** screen, select **Create**, and then select **User Driven**.
7. The **Create profile** screen opens. In the **Introduction** page, select **Next**.
8. In the **Basics** page:

    1. In the **Name** text box, enter a name for the Windows Autopilot device preparation policy.
    2. In the **Description** text box, if desired, enter a description for the Windows Autopilot device preparation policy.
    3. Once a name and description is entered, select **Next**.
9. In the **Device group** page, select the **Search by group name..** box, and then either select or search for the device group created in [Step 3: Create an assigned device group](entra-join-device-group). Make sure to select the device group created in [Step 3: Create an assigned device group](entra-join-device-group) and not the user group created in [Step 4: Create a user group](entra-join-user-group). Once the correct device group is selected, select **Next**.
10. In the **Configuration settings** page, configure the various settings as desired and then select **Next**. For detailed information on the configurations on this page, see the next section Configuration settings.
11. In the **Scope tags** page, select **Next**.

    Note

    **Scope tags** are optional. For this tutorial, scope tags are being skipped and left at the default scope tag. However if a custom scope tag needs to be specified, do so at this page. For more information about scope tags, see [Use role-based access control and scope tags for distributed IT](/en-us/intune/fundamentals/role-based-access-control/scope-tags).
12. In the **Assignments** page, select the **Search by group name..** box, and then either select or search for the user group created in [Step 4: Create a user group](entra-join-user-group). Make sure to select the user group created in [Step 4: Create a user group](entra-join-user-group) and not the device group created in [Step 3: Create an assigned device group](entra-join-device-group). Once the correct user group is selected, select **Next**.
13. In the **Review + create** page, review all settings to make sure they're all correct. Once everything is verified, select **Save** to finish creating the Windows Autopilot device preparation policy.

## Configuration settings

The **Configuration settings** page has several configuration options. The following section describes each option in the **Configuration settings** page and what each option should be set to for a Microsoft Entra join Windows Autopilot device preparation deployment.

In the **Configuration settings** page:

1. Expand the **Deployment settings** section by selecting it:

    1. **Deployment mode** - Select **User-driven** in the drop-down menu.
    2. **Deployment type** - Select **Single user** in the drop-down menu.
    3. **Join type** - Select **Microsoft Entra joined** in the drop-down menu.
    4. **User account type** - Select either **Standard User** or **Administrator** as desired by toggling the switch.

    Important

    By default, when a device is enrolled in Microsoft Entra ID, the user is automatically added to the **Administrator** group on the device. If this setting is set to **Standard User**, the Windows Autopilot device preparation deployment ensures that the user is removed from the **Administrator** group before the deployment completes, the user is signed in, and the user reaches the desktop.
2. Expand the **Out-of-box experience settings** section by selecting it.

    1. **Minutes allowed before showing installation error** - Enter the number of minutes allowed before failing a deployment.

        The value entered is for the whole deployment and not for an individual application install or PowerShell script. The acceptable value is an integer between 15 and 720.
    2. **Custom error message** - Enter a custom message to display to the end-user if the deployment fails.
    3. **Allow users to skip setup after multiple attempts** - Select either **Yes** or **No** as desired by toggling the switch.

        Normally after a deployment failure, a **Retry** button is displayed allowing the end-user to retry the deployment. Setting this option as **Yes** also adds a **Continue anyway** button that allows the deployment to just fail, signs the end-user in, and lets them continue to the desktop.
    4. **Show link to diagnostics** - Select either **Yes** or **No** as desired by toggling the switch.

        If there's a deployment failure, setting this option to **Yes** displays a link at the deployment failure page allowing the end-user to retrieve diagnostic logs.

    Important

    The out-of-box experience settings that follow—**Language (Region)**, **Automatically configure keyboard**, **Hide Microsoft Software License Terms**, **Hide privacy settings**, **Hide change account options**, and **Apply device name template**—are **only available to associated devices**. They take effect only when the device is bound to your tenant using [device association](entra-join-device-association), and they have no effect on devices that aren't associated, such as devices onboarded with corporate identifiers only. This limitation doesn't apply to the **Apps** or **Scripts** sections, which apply to all Windows Autopilot device preparation deployments.

    1. **Language (Region)** - Sets the language and region applied to the device during OOBE.
    2. **Automatically configure keyboard** - Skips the keyboard selection page in OOBE.

        Note

        When the device uses a Wi-Fi network connection during OOBE, the language and keyboard selection screens aren't hidden.
    3. **Hide Microsoft Software License Terms** - Hides the Microsoft Software License Terms (EULA) page in OOBE.
    4. **Hide privacy settings** - Hides the privacy settings page in OOBE.
    5. **Hide change account options** - Prevents change account options from appearing on the company sign-in and domain error pages. This setting requires company branding to be configured in Microsoft Entra ID.
    6. **Apply device name template** - Renames the device before enrollment using a custom prefix combined with `%RAND:4%` (four random characters) or `%SERIAL%` (the device serial number). The resulting device name can be up to 63 characters long.
3. Expand the **Apps** section by selecting it:

    The **Apps** section lets you select up to 25 managed applications to install during deployment. Select the essential applications that must be installed before the end user can use the device.

    Important

    The applications selected in this setting should be assigned to the device security group previously specified in the **Device group** page. If applicable, the applications should also be configured to install in the **System** context since it's installed during OOBE when no user is signed in.

    1. Under **Allowed Applications**, select **Add**. The **Select Apps** pane opens.
    2. In the **Select Apps** pane:

        1. Scroll through the list of applications or use the **Search** box to search for desired applications.
        2. Once a desired application is found, select the **Add** button next to the application. The application is added to the list under **Selected Apps**.
        3. Once all of the desired applications are selected, select **Save**.

    All of the selected applications should display under **Allowed Applications**.

    Note

    The following types of applications are supported for use with Windows Autopilot device preparation:

    - [Line-of-business (LOB)](/en-us/intune/app-management/deployment/add-lob-windows).
    - [Win32](/en-us/intune/app-management/deployment/create-win32-package).
    - [Microsoft Store](/en-us/intune/app-management/deployment/add-microsoft-store) - only Microsoft Store apps that support WinGet are supported.
    - [Microsoft 365](/en-us/intune/app-management/deployment/add-microsoft-365-windows).
    - [Enterprise App Catalog](/en-us/intune/app-management/deployment/add-enterprise-catalog-app).
    - [Enterprise App Catalog auto-update apps](/en-us/intune/app-management/deployment/enterprise-app-management#auto-update-for-enterprise-app-catalog-apps).

    In addition, Windows Autopilot device preparation supports deploying both Win32 and line-of-business (LOB) applications in the same deployment.
4. Expand the **Scripts** section by selecting it:

    The **Scripts** section allows selection of up to 10 PowerShell scripts to install during the deployment. The PowerShell scripts specified here should be the essential PowerShell scripts that should run on the device before the end-user can start using the device.

    Important

    The PowerShell scripts selected in this setting should be assigned to the device security group previously specified in the **Device group** page. The PowerShell script should also be configured to run in the **System** context since the PowerShell scripts run during OOBE when no user is signed in. The PowerShell script can be set to run in the **System** context by setting the option **Run this script using the logged on credentials** to **No** in the properties of the PowerShell script.

    1. Under **Allowed Scripts**, select **Add**. The **Select Scripts** pane opens.
    2. In the **Select Scripts** pane:

        1. Scroll through the list of PowerShell scripts or use the **Search** box to search for desired PowerShell scripts.
        2. Once a desired PowerShell script is found, select the **Add** button next to the PowerShell script. The PowerShell script is added to the list under **Selected Scripts**.
        3. Once all of the desired PowerShell scripts are selected, select **Save**.

    All of the selected PowerShell scripts should display under **Allowed Scripts**.

## Policy priority

If multiple Windows Autopilot device preparation policies are assigned to a user, the policy with the highest priority takes precedence. On the **Home** &gt; **Enroll devices | Windows enrollment** &gt; **Device preparation policies** screen, the highest-priority policy appears at the top of the list and has the smallest number in the **Priority** column. To change a policy's priority, drag it to a different position in the list.

A device preparation policy can be assigned to a device or to a user. When a device has both a device-based assignment and a user-based assignment, the **device-based assignment takes precedence**. For example, if you assign a device preparation policy directly to a device when you [pre-associate the device](entra-join-device-association), that policy is used instead of any policy assigned to the user who signs in during enrollment.

## Desktop onboarding settings

Important

The desktop onboarding experience in Company Portal requires app version **11.2.2099.0** or later. Configure the Windows Company Portal app to install in the **System** context, assign it as **Required** to the device group specified in this policy, and select it under **Apps** &gt; **Allowed Applications** so that it installs before the user reaches the desktop. Device association isn't required.

To enable desktop onboarding for this policy, complete these steps.

1. In the policy's **Configuration settings** page, expand **Desktop onboarding settings**.
2. Set **Automatically launch the Company Portal app and display status for remaining configuration** to **Yes** to enable the desktop onboarding experience in Company Portal.

    After device preparation completes and the user first signs in, Company Portal automatically opens to show required app installation progress and device compliance status. Users can begin working while the remaining setup continues.

    The experience indicates that provisioning is complete when the device is compliant and all tracked required apps have reached a final installation state of **Installed** or **Failed**.

The experience is also available with [automatic device preparation policies](../automatic/automatic-autopilot-policy). For the complete requirements, configuration steps, and user experience, see [the desktop onboarding experience in Company Portal](../../desktop-onboarding).

## Next step: Onboard trusted devices

After you create the device preparation policy, choose **one** of the following methods to make sure only trusted devices are prepared. You don't need to use both:

- **Corporate identifiers** (optional) - Upload device identifiers so only trusted devices can enroll when personal-device enrollment is blocked.
- **Device association** (optional) - Bind devices to your tenant before enrollment. Associated devices are automatically treated as corporate-owned, so you **don't** need to upload corporate identifiers for them. Device association also enables the out-of-box experience settings that are only available to associated devices.

To use corporate identifiers:

To use device association instead:

Note

Windows Autopilot device preparation only requires [corporate identifiers for Windows](../../overview#corporate-identifiers-for-windows) if Intune enrollment restrictions are being used to block personal device enrollments. If enrollment restrictions aren't blocking personal devices and you aren't using device association, then the next step is to deploy the device.