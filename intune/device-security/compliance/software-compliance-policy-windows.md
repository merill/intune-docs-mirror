---
title: Create a Windows software compliance policy in Microsoft Intune - Microsoft Intune | Microsoft Learn
description: Create a Windows software compliance policy in Microsoft Intune to mark devices noncompliant when Intune detects restricted software in inventory.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/compliance/software-compliance-policy-windows
platformId: 39a544a3-45b8-7d0d-be26-5b49eeb8b83e
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: rishitasarin
ms.author: rishitasarin
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- tier1
- M365-identity-device-management
- compliance
ms.subservice: protect
manager: andcerat
ms.date: 2026-10-14T00:00:00Z
ms.topic: how-to
ms.localizationpriority: medium
ms.reviewer: ''
document_id: 032a3770-996e-548c-7201-f6f2c34b29aa
document_version_independent_id: 032a3770-996e-548c-7201-f6f2c34b29aa
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/compliance/software-compliance-policy-windows.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/compliance/software-compliance-policy-windows
moniker_range_name: ''
source_path: intune/device-security/compliance/software-compliance-policy-windows.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/compliance/software-compliance-policy-windows.md
---

# Create a Windows software compliance policy in Microsoft Intune - Microsoft Intune

Important

This feature is in public preview.

Software compliance policies are a Windows-specific set of rules and settings regarding software presence on a device that you deploy to groups of users or devices. Devices evaluate the rules in the policy to report a device compliance status. A noncompliant status can result in one or more actions for noncompliance. Microsoft Entra Conditional Access policies can also use that status to block access to organizational resources from that device.

With this policy type, you can define software that should be restricted on a managed Windows device, and Intune marks the device noncompliant if the restricted software is detected on the device.

This article:

- Lists the prerequisites and steps to create a software compliance policy.
- Shows you how to assign the policy to your user and device groups.
- Describes other features, including scope tags to "filter" your policies, and steps you can take on devices that aren't compliant.
- Lists the check-in refresh cycle times when devices receive policy updates.

This feature applies to:

- Windows 10/11

## Requirements

![](../../media/icons/16/devices.svg)**Device platform requirements**

![](../../media/icons/16/licensing.svg)**Licensing requirements**

> 
> - Microsoft Intune subscription
> - If you use Conditional Access, then you need Microsoft Entra ID P1 or P2 edition. [Microsoft Entra pricing](https://azure.microsoft.com/pricing/details/active-directory/) lists what you get with the different editions. Intune compliance doesn't require Microsoft Entra ID.
> 

> 
> - Windows 10/11
> 

Important

Android device administrator (DA) management is deprecated. It's no longer available for devices with access to Google Mobile Services (GMS). If you currently use DA management, we recommend switching to another Android management option.

Support and help documentation remain available for some Android 15 and earlier devices without GMS. For more information, see [Ending support for Android device administrator on GMS devices](https://techcommunity.microsoft.com/t5/intune-customer-success/microsoft-intune-ending-support-for-android-device-administrator/ba-p/3915443).

![](../../media/icons/16/enrollment.svg)**Enrollment methods**

> 
> - Enroll devices in Intune (required to see the compliance status)
> - Enroll devices to one user, or enroll without a primary user. Single devices can't be enrolled to multiple users.
> 

Windows also supports a separate [custom compliance settings](custom-settings) experience when you need to evaluate settings beyond built-in device compliance settings or restricted software detection.

## Create a software compliance policy

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Go to **Devices**.
3. Under **Manage devices**, select **Compliance**. Then choose **Create policy**.
4. For **Platform**, select **Windows 10 and later**.
5. For **Policy type**, select **Software compliance**.
6. On the **Basics** tab, enter a name and optional description for the policy, and then select **Next**.
7. On the **Software** tab, define the restricted software for the policy:

    - Enter the software details manually.
    - Import a JSON file that contains the software definitions.

    When you enter software details manually, provide the software information required by the policy, such as the **product family name** and **MSI product code** when applicable.
8. On the **Actions for noncompliance** tab, select a sequence of actions to apply automatically to devices that don't meet this compliance policy.

    You can add multiple actions, and configure schedules and details for some actions. For example, you might change the schedule of the default action **Mark device noncompliant** to occur after one day. You can then add an action to send an email to the user when the device isn't compliant to warn them of that status. You can also add actions that lock or retire devices that remain noncompliant.

    For information about the actions you can configure, see [Add actions for noncompliant devices](configure-noncompliance-actions), including how to create notification emails to send to your users.

    Another example includes the use of Locations where you add at least one location to a compliance policy. In this case, the default action for noncompliance applies when you select at least one location. If the device isn't connected to any of the selected locations, it's considered not compliant. You can configure the schedule to give your users a grace period, such as one day.
9. On the **Scope tags** tab, select tags to help filter policies to specific groups, such as `US-NC IT Team` or `JohnGlenn_ITDepartment`. After you add the settings, you can also add a scope tag to your compliance policies.

    For information on using scope tags, see [Use scope tags to filter policies](../../fundamentals/role-based-access-control/scope-tags).
10. On the **Assignments** tab, assign the policy to your groups.

    Select **Add groups**, and then assign the policy to one or more groups. The policy applies to these groups when you save the policy after the next step.
11. On the **Review + create** tab, review the settings and select **Create** when ready to save the software compliance policy.

    Intune evaluates the users or devices targeted by your policy for compliance when they check in with Intune.

## Refresh cycle times

Intune uses different refresh cycles to check for updates to compliance policies. If the device recently enrolled, the check-in runs more frequently. [Policy and profile refresh cycles](../../device-configuration/troubleshoot-device-profiles#policy-refresh-intervals) lists the estimated refresh times.

At any time, users can open the Company Portal app, and sync the device to immediately check for policy updates.

### Client-driven compliance evaluation

For software compliance policies, Intune supports client-driven compliance evaluation. With this capability, a device can detect certain local state changes and proactively request a compliance re-evaluation, rather than waiting for the next scheduled check-in cycle.

State changes that can trigger a client-driven compliance evaluation include uninstallation of a restricted software. For more information, see [How compliance calculation is triggered on Windows devices](ref-windows-settings#compliance-recalculation-triggers).

### Assign an InGracePeriod status

The InGracePeriod status for a compliance policy is a value. This value is determined by the combination of a device's grace period, and a device's actual status for that compliance policy.

Specifically, if a device has a NonCompliant status for an assigned compliance policy, and:

- The device has no grace period assigned to it, then the assigned value for the compliance policy is NonCompliant
- The device has a grace period that's expired, then the assigned value for the compliance policy is NonCompliant
- The device has a grace period that's in the future, then the assigned value for the compliance policy is InGracePeriod

The following table summarizes these points:

| Actual compliance status | Value of assigned grace period | Effective compliance status |
| --- | --- | --- |
| NonCompliant | No grace period assigned | NonCompliant |
| NonCompliant | Yesterday's date | NonCompliant |
| NonCompliant | Tomorrow's date | InGracePeriod |

### Assign a resulting compliance policy status

If a device has multiple compliance policies, and the device has different compliance statuses for two or more of the assigned compliance policies, then a single resulting compliance status is assigned. This assignment is based on a conceptual severity level assigned to each compliance status. Each compliance status has the following severity level:

| Status | Severity |
| --- | --- |
| Unknown | 1 |
| NotApplicable | 2 |
| Compliant | 3 |
| InGracePeriod | 4 |
| NonCompliant | 5 |
| Error | 6 |

When a device has multiple compliance policies, Intune assigns the highest severity level of all the policies to that device.

For example, a device has three compliance policies assigned to it: one Unknown status (severity = 1), one Compliant status (severity = 3), and one InGracePeriod status (severity = 4). The InGracePeriod status has the highest severity level, so the device is given the InGracePeriod compliance status.

## Monitor software compliance policies

Software compliance policies use the same compliance reporting experience as other Intune compliance policies. You don't need a separate report to monitor them.

Use the following reports:

- [Monitor device compliance](monitor-policy) for overall policy, device, and per-setting status.