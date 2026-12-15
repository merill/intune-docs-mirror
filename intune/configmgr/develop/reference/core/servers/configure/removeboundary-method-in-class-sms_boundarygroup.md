---
title: RemoveBoundary method in class SMS_BoundaryGroup - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the RemoveBoundary WMI class method removes boundaries from a boundary group.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/removeboundary-method-in-class-sms_boundarygroup
platformId: 737e92cf-2e62-5df7-6683-7685f675d7b6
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
document_id: d18d3a24-d388-9562-bbd9-9940aa69b280
document_version_independent_id: a01e48b9-c942-f1ae-5490-980bdacbda75
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/removeboundary-method-in-class-sms_boundarygroup.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/removeboundary-method-in-class-sms_boundarygroup
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/removeboundary-method-in-class-sms_boundarygroup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/removeboundary-method-in-class-sms_boundarygroup.md
---

# RemoveBoundary method in class SMS_BoundaryGroup - Configuration Manager

The `RemoveBoundary` Windows Management Instrumentation (WMI) class method, in Configuration Manager, removes boundaries from this boundary group.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 RemoveBoundary(
   UInt32 BoundaryID[]
);
```

#### Parameters

`BoundaryID` Data type: `UInt32` Array

Qualifiers: [in]

Unique identifier of the boundary.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).