---
title: 'Device Action: Autopilot Reset - Microsoft Intune | Microsoft Learn'
description: Learn how to use Autopilot reset with Microsoft Intune.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-management/actions/autopilot-reset
platformId: 18051411-5081-6194-a057-44fdcff33cf6
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: madakeva
ms.author: madakeva
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.subservice: remote-actions
ms.date: 2025-10-27T00:00:00Z
ms.topic: how-to
document_id: 995f0db1-4e57-ab92-4ddd-6b7ac348a5a7
document_version_independent_id: 995f0db1-4e57-ab92-4ddd-6b7ac348a5a7
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-management/actions/autopilot-reset.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-management/actions/autopilot-reset
moniker_range_name: ''
source_path: intune/device-management/actions/autopilot-reset.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-management/actions/autopilot-reset.md
---

# Device Action: Autopilot Reset - Microsoft Intune

Use the *Autopilot Reset* action in Intune to prepare a Windows device for reuse while maintaining its Microsoft Entra ID and Intune enrollment. Autopilot Reset removes user data, settings, and apps, and reapplies the original device configuration.

The reset preserves key settings, including Wi-Fi profiles and credentials, allowing the device to reconnect automatically after the reset. Region, language, and keyboard settings are also retained.

Autopilot Reset is designed for scenarios where a device needs to be repurposed or reassigned. It returns the device to a fully configured, IT-approved state without requiring a full reimage.

For more information, see [Windows Autopilot Reset](/en-us/autopilot/windows-autopilot-reset#reset-devices-with-remote-windows-autopilot-reset).

## Prerequisites

![](../../media/icons/16/devices.svg)**Device platform requirements**

> 
> This action supports the following platforms:
> 
> - Windows
> 

![](../../media/icons/16/rbac.svg)**Roles requirements**

> 
> To run this action, use an account with at least one of the following roles:
> 
> - [Help Desk Operator](/en-us/intune/fundamentals/role-based-access-control/ref-built-in-roles#help-desk-operator)
> - [School Administrator](/en-us/intune/fundamentals/role-based-access-control/ref-built-in-roles#school-administrator)
> - [Custom role](/en-us/intune/fundamentals/role-based-access-control/create-custom-role)that includes:
>     - The permission **Remote tasks/Wipe**
>     - Permissions that provide visibility into and access to managed devices in Intune (for example, Organization/Read, Managed devices/Read)
> 

## How to use Autopilot reset from the Intune admin center

1. In the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431), select [**Devices**](https://go.microsoft.com/fwlink/?linkid=2109431#view/Microsoft_Intune_DeviceSettings/DevicesMenu/%7E/overview) &gt; [**All devices**](https://go.microsoft.com/fwlink/?linkid=2109431#view/Microsoft_Intune_DeviceSettings/DevicesMenu/%7E/allDevices).
2. From the devices list, select a device.
3. At the top of the device overview pane, find the row of action icons. Select **Remove data** &gt; **Autopilot reset**.
4. To confirm, select **Yes**.

## Reference links

- Configuration service provider (CSP) used to initiate the action: [RemoteWipe CSP](/en-us/windows/client-management/mdm/remotewipe-csp)
- Microsoft Graph API: [wipe action](/en-us/graph/api/intune-devices-manageddevice-wipe)