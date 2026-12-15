---
title: GetNumResults Method - Configuration Manager | Microsoft Learn
description: Learn how to get a count of all members in a collection, not including subcollections using GetNumResults.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/getnumresults-method-in-class-sms_collection
platformId: 23328717-9b3c-84b2-fdc0-61d654537f5f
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
document_id: 5a23428e-6397-7884-4e4f-88025cfb6f86
document_version_independent_id: 3655c756-630b-785d-1f63-24243c94dd5b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/getnumresults-method-in-class-sms_collection.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/getnumresults-method-in-class-sms_collection
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/getnumresults-method-in-class-sms_collection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/getnumresults-method-in-class-sms_collection.md
---

# GetNumResults Method - Configuration Manager

The `GetNumResults` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets a count of all members in a collection, not including subcollections.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 GetNumResults(
     ref:SMS_Collection Collection,
     UInt32 Result
);
```

#### Parameters

`Collection` Data type: `ref:SMS_Collection`

Qualifiers: [in]

Collection ID or object path of the collection. The collection ID is the value of the `CollectionID` property of [SMS_Collection Server WMI Class](sms_collection-server-wmi-class).

`Result` Data type: `UInt32`

Qualifiers: [out]

Number of collection members.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).