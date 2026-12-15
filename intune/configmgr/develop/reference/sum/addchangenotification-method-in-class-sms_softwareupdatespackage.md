---
title: AddChangeNotification method in class SMS_SoftwareUpdatesPackage - Configuration Manager | Microsoft Learn
description: The AddChangeNotification Windows Management Instrumentation (WMI) class method adds a software updates package change notification.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/addchangenotification-method-in-class-sms_softwareupdatespackage
platformId: 82b196ce-5a84-fb69-fdff-f6177da20eaf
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
document_id: 92ced43c-4436-93a6-ac4b-d0ae89e25d09
document_version_independent_id: 61421a97-0fb5-8157-edda-39aa00972828
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/addchangenotification-method-in-class-sms_softwareupdatespackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/addchangenotification-method-in-class-sms_softwareupdatespackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/addchangenotification-method-in-class-sms_softwareupdatespackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/addchangenotification-method-in-class-sms_softwareupdatespackage.md
---

# AddChangeNotification method in class SMS_SoftwareUpdatesPackage - Configuration Manager

The `AddChangeNotification` Windows Management Instrumentation (WMI) class method, in Configuration Manager, adds a software updates package change notification.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 AddChangeNotification();
```

#### Parameters

None.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).