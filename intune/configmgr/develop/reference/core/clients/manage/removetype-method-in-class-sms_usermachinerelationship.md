---
title: RemoveType Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the RemoveType WMI class method removes a type of the relationship between a user and a device.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/manage/removetype-method-in-class-sms_usermachinerelationship
platformId: 115a85c8-1ee1-dcd8-8b42-eda67ae5c309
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
document_id: ab568ac4-fe57-83cc-d701-e7bfb71db34c
document_version_independent_id: 77ef660c-cc7b-91de-b145-8715252f73aa
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/manage/removetype-method-in-class-sms_usermachinerelationship.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/manage/removetype-method-in-class-sms_usermachinerelationship
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/manage/removetype-method-in-class-sms_usermachinerelationship.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/manage/removetype-method-in-class-sms_usermachinerelationship.md
---

# RemoveType Method - Configuration Manager

The `RemoveType` Windows Management Instrumentation (WMI) class method, in Configuration Manager, removes a type of the relationship between a user and a device.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 RemoveType(
     uint32 TypeId
);
```

#### Parameters

`TypeId` Data type: `UInt32`

Qualifiers: `[in]`

The type ID.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).