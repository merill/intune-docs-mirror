---
title: IsClientOperationAllowed Method - Configuration Manager | Microsoft Learn
description: checks whether a user has permission to execute an operation.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/protect/isclientoperationallowed-method-in-class-sms_clientoperation
platformId: 94b03a2f-0799-9492-0c4d-8037752a89d7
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
document_id: 7c21a595-2a0c-95cb-3162-1e58afdc64d5
document_version_independent_id: 5972b325-91c3-e90f-6e1a-85a061efce39
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/protect/isclientoperationallowed-method-in-class-sms_clientoperation.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/protect/isclientoperationallowed-method-in-class-sms_clientoperation
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/protect/isclientoperationallowed-method-in-class-sms_clientoperation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/protect/isclientoperationallowed-method-in-class-sms_clientoperation.md
---

# IsClientOperationAllowed Method - Configuration Manager

The `IsClientOperationAllowed` Windows Management Instrumentation (WMI) class method in Configuration Manager that checks whether a user has permission to execute an operation.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 IsClientOperationAllowed
{
    [IN]    UInt32 Type
    [IN]    String TargetCollectionID
    [IN]    UInt32 TargetResourceIDs[]
};
```

## Parameters

`Type` Data type: `UInt32`

Qualifiers: [id("0"), in]

Type.

`TargetCollectionID` Data type: `String`

Qualifiers: [id("1"), in]

TargetCollectionID.

`TargetResourceIDs` Data type: `UInt32 Array`

Qualifiers: [id("2"), in, optional]

TargetResourceIDs.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).