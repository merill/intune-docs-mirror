---
title: SyncNow Method - Configuration Manager | Microsoft Learn
description: Learn how to perform a manual synchronization of the Software Update Point using SyncNow class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/syncnow-method-in-class-sms_softwareupdate
platformId: 2f99406c-a244-103a-2245-259ae23381e3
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
document_id: 9692ed8e-ef9a-8529-4a6d-b8510037881b
document_version_independent_id: 7dc293be-45dc-74aa-3757-77170689930c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/syncnow-method-in-class-sms_softwareupdate.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/syncnow-method-in-class-sms_softwareupdate
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/syncnow-method-in-class-sms_softwareupdate.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/syncnow-method-in-class-sms_softwareupdate.md
---

# SyncNow Method - Configuration Manager

The `SyncNow` Windows Management Instrumentation (WMI) class method, in Configuration Manager, performs a manual synchronization of the Software Update Point.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 SyncNow(  
     Boolean fullSync  
);  
```

#### Parameters

`fullSync` Data type: `Boolean`

Qualifiers: [in]

`true` if a full sync should be performed. The default value is `false`.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).