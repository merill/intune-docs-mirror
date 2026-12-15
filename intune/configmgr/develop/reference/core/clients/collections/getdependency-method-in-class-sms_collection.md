---
title: GetDependency method - Configuration Manager | Microsoft Learn
description: Get the collection relationship info which the input collection depends on.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/getdependency-method-in-class-sms_collection
platformId: 5e012500-3d84-6436-a4ea-ee8bfb10eff5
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
ms.date: 2020-11-30T00:00:00Z
ms.subservice: sdk
ms.topic: reference
ms.collection: tier3
document_id: 7f4849ce-c0c1-bced-8411-546ff8633592
document_version_independent_id: 0164a175-3d96-6b5c-c857-ff7aeeed5e54
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/getdependency-method-in-class-sms_collection.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/getdependency-method-in-class-sms_collection
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/getdependency-method-in-class-sms_collection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/getdependency-method-in-class-sms_collection.md
---

# GetDependency method - Configuration Manager

Starting in version 2010, the `GetDependency` WMI class method in Configuration Manager gets the collection relationship info which the input collection depends on.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```MOF
sint32 GetDependency(
    string Relationship[]
);
```

## Parameters

### `Relationship`

Data type: `String[]` (array)

Qualifiers: [out]

JSON string array of collection dependency relationship.

## Return values

An `SInt32` data type that is `0` to indicate success, or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

### Runtime requirements

For more information, see [Configuration Manager server runtime requirements](../../../../core/reqs/server-runtime-requirements).

### Development requirements

For more information, see [Configuration Manager server development requirements](../../../../core/reqs/server-development-requirements).