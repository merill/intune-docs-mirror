---
title: Set up automatic enrollment in Intune - Microsoft Intune | Microsoft Learn
description: Enable Intune automatic enrollment of Windows devices that join or register with your Microsoft Entra ID.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-enrollment/windows/quickstart-automatic-mdm
platformId: 6b5c11e0-6cf1-1710-e6c4-eaeedd14e459
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.subservice: enrollment
services: microsoft-intune
ms.topic: how-to
ms.date: 2026-01-27T00:00:00Z
document_id: 0510b1ae-dbc5-242e-575c-15085a232f5d
document_version_independent_id: 0510b1ae-dbc5-242e-575c-15085a232f5d
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-enrollment/windows/quickstart-automatic-mdm.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-enrollment/windows/quickstart-automatic-mdm
moniker_range_name: ''
source_path: intune/device-enrollment/windows/quickstart-automatic-mdm.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-enrollment/windows/quickstart-automatic-mdm.md
---

# Set up automatic enrollment in Intune - Microsoft Intune

In this article, you set up Microsoft Intune to automatically enroll Windows corporate-owned devices, and user-owned devices for bring-your-own-device (BYOD) deployments. You can scope automatic enrollment to some Microsoft Entra users, all users, or no users.

This article is [part of an Evaluate and Try series](../../fundamentals/try-overview) that helps you evaluate Microsoft Intune's capabilities.

## Prerequisites

![](../../media/icons/16/licensing.svg)**Licensing requirements**

> 
> - A Microsoft Intune subscription. [Sign up for a free trial account](../../fundamentals/free-trial-sign-up).
> - [Microsoft Entra ID P1 or P2](/en-us/azure/active-directory/active-directory-get-started-premium) or the [Premium trial subscription](https://go.microsoft.com/fwlink/?LinkID=816845). You can activate a free Premium trial subscription during setup.
> 

![](../../media/icons/16/rbac.svg)**Roles requirements**

> 
> Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) with the following role:
> 
> - Built-in **[Intune Administrator](/en-us/entra/identity/role-based-access-control/permissions-reference#intune-administrator)** Microsoft Entra role
> 

![](../../media/icons/16/configuration.svg)**Device configuration requirements**

> 
> To complete this step, you must:
> 
> - [Create a user](../../fundamentals/tenant-administration/quickstart-create-user).
> - [Create a group](../../fundamentals/tenant-administration/quickstart-create-group).
> 

## Set up automatic enrollment

In this example, you configure Microsoft Intune mobile device management (MDM) enrollment settings so that corporate-owned and personal devices automatically enroll in Microsoft Intune. *MDM user scope* enables automatic enrollment for Microsoft Intune device management.

1. In the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431), go to **Devices** &gt; **Enrollment**.
2. Go to the **Windows** tab. Then select **Automatic Enrollment**.

    Important

    Automatic MDM enrollment is a premium Microsoft Entra feature available for Microsoft Entra ID Premium subscribers. If you can't see the automatic enrollment settings, select **Automatic MDM enrollment is available only for Microsoft Entra ID Premium subscribers** to activate a free trial.
3. Select **Microsoft Intune**.
4. Configure the MDM and WIP user scope.

    1. For **MDM user scope** select **All**. Or you can select **Some** and select **Contoso Testers** as the group. Make sure users aren't members of a group targeted by the WIP user scope.
    2. For **WIP user scope**, select **None**. You're only setting up automatic enrollment for mobile device management.
5. Use the default values for the remaining settings on the page.
6. Choose **Save**.

Important

If you configure both user scope types for the same user:

- The MDM user scope takes precedence if they're on a corporate-owned device. The device automatically enrolls in Microsoft Intune when they set it up for work.
- The WIP user scope takes precedence if they bring their own device. The device doesn't enroll in Microsoft Intune for device management. Microsoft Purview Information Protection policies are applied if you configured them.

## Clean up resources

To reconfigure Intune automatic enrollment, see [Set up enrollment for Windows devices](enable-automatic-mdm).