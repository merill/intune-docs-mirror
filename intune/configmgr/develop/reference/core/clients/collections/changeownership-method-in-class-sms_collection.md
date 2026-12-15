---
title: ChangeOwnership Method - Configuration Manager | Microsoft Learn
description: Learn how the ChangeOwnership Windows Management Instrumentation (WMI) class method, in Configuration Manager, changes ownership of the devices.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/changeownership-method-in-class-sms_collection
platformId: 1475606b-5972-a590-c534-d5cf8fa4c193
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
document_id: 84f8e47a-3e1d-5cab-9215-a2bb9403ee10
document_version_independent_id: 08541a82-e01e-e82f-29b3-a5f3eeaffb44
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/changeownership-method-in-class-sms_collection.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/changeownership-method-in-class-sms_collection
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/changeownership-method-in-class-sms_collection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/changeownership-method-in-class-sms_collection.md
---

# ChangeOwnership Method - Configuration Manager

The `ChangeOwnership` Windows Management Instrumentation (WMI) class method, in Configuration Manager, changes ownership of the devices.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 ChangeOwnership(
     UInt32 ResourceIDs[],
     UInt32 DeviceOwner
     SInt32 ReturnValue
);
```

#### Parameters

`ResourceIDs` Data type: `UInt32` Array

Qualifiers: [in]

IDs of member resources.

`DeviceOwner` Data type: `UInt32`

Qualifiers: [in]

The new owner of the machines.

| Value | Device owner |
| --- | --- |
| 1 | Company |
| 2 | Personal |

`ReturnValue` Data type: `SInt32`

Qualifiers: [out]

The number of devices that were successfully reassigned ownership.

Important

Even if there is an error, some devices may still get reassigned ownership.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).