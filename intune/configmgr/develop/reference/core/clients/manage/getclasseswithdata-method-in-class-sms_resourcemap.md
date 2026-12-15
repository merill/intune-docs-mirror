---
title: GetClassesWithData Method - Configuration Manager | Microsoft Learn
description: Learn how the GetClassesWithData Windows Management Instrumentation (WMI) class method gets the names of the classes that have inventory data for a resource.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/manage/getclasseswithdata-method-in-class-sms_resourcemap
platformId: 04ac6fca-3998-56cf-9b7c-6b4d88ba720c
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
document_id: 07103dc3-7cc8-480d-ba2d-f3e4b98fb612
document_version_independent_id: 4c91ecca-afdf-ed27-1ad1-30083311b728
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/manage/getclasseswithdata-method-in-class-sms_resourcemap.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/manage/getclasseswithdata-method-in-class-sms_resourcemap
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/manage/getclasseswithdata-method-in-class-sms_resourcemap.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/manage/getclasseswithdata-method-in-class-sms_resourcemap.md
---

# GetClassesWithData Method - Configuration Manager

The `GetClassesWithData` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the names of the classes that have inventory data for a resource.

## Syntax

```
SInt32 GetClassesWithData(
     UInt32 ResourceId,
     Boolean History,
     String ClassNames[]
);
```

#### Parameters

`ResourceId` Data type: `UInt32`

Qualifiers: [in]

ID of the resource.

`History` Data type: `Boolean`

Qualifiers: [in]

TRUE to include history.

`ClassNames` Data type: `String`

Qualifiers: [out]

Names of classes that have inventory for the specified resource.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).