---
title: AddChangeNotification method in class SMS_DeviceSettingPackage - Configuration Manager | Microsoft Learn
description: Learn how to use Configuration Manager AddChangeNotification Windows Management Instrumentation (WMI) class method to add a device setting package change notification.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/addchangenotification-method-in-class-sms_devicesettingpackage
platformId: 5a2ce3fc-31aa-dfe7-dc3f-7f831c64386b
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: configuration-manager
feedback_product_url: https://feedbackportal.microsoft.com/feedback/forum/4669adfc-ee1b-ec11-b6e7-0022481f8472
ms.reviewer:
- umaikhan
- brianhun
- payur
- hugowu
- qiani
ms.date: 2016-09-20T00:00:00Z
ms.subservice: sdk
ms.topic: reference
ms.collection: tier3
document_id: e9a2dd78-1f9b-6dbc-6ee0-3c9360e530b8
document_version_independent_id: ba8168fd-5761-4e5f-ed20-4a1b40101454
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/addchangenotification-method-in-class-sms_devicesettingpackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/addchangenotification-method-in-class-sms_devicesettingpackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/addchangenotification-method-in-class-sms_devicesettingpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/addchangenotification-method-in-class-sms_devicesettingpackage.md
---

# AddChangeNotification method in class SMS_DeviceSettingPackage - Configuration Manager

The `AddChangeNotification` Windows Management Instrumentation (WMI) class method, in Configuration Manager, adds a device setting package change notification.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 AddChangeNotification();
```

#### Parameters

None.

## Return Values

An `SInt32` data type that is 0 to indicate success or nonzero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements