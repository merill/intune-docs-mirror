---
title: BlockAccess Method - Configuration Manager | Microsoft Learn
description: Learn about the simplified syntax, parameters, return values, and requirement for the BlockAccess method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/blockaccess-method-in-class-sms_devicemethods
platformId: 18d4f1fe-f46b-7e33-1719-f8596da8c19f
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
document_id: 86b3f495-4708-fe32-13c2-1130e8f9a5f2
document_version_independent_id: 6aab1073-57b9-2ce7-6db8-cf8178cf16d7
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/blockaccess-method-in-class-sms_devicemethods.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/blockaccess-method-in-class-sms_devicemethods
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/blockaccess-method-in-class-sms_devicemethods.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/blockaccess-method-in-class-sms_devicemethods.md
---

# BlockAccess Method - Configuration Manager

The `BlockAccess` Windows Management Instrumentation (WMI) class method, in Configuration Manager, blocks the Exchange ActiveSync device from accessing Exchange.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 BlockAccess(
   UInt32 ResourceId
   String EASIdentities[]
);
```

#### Parameters

`ResourceId` Data type: `UInt32`

Qualifiers: [in]

ID of the resource.

`EASIdentities` Data type: `String` Array

Qualifiers: [in]

Array of Exchange ActiveSync identities.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements