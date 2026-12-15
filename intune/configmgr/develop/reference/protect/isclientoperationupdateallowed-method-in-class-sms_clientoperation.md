---
title: IsClientOperationUpdateAllowed Method - Configuration Manager | Microsoft Learn
description: The IsClientOperationUpdateAllowed Windows Management Instrumentation (WMI) class method, in Configuration Manager, that checks whether a user has permission to update an operation. The following syntax is simplified from Managed Object Format (MOF) code and defines the method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/protect/isclientoperationupdateallowed-method-in-class-sms_clientoperation
platformId: 44d4afe6-66cb-e149-bad1-6246948df980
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
document_id: 2ba7c05f-bd09-f18d-ba77-4a0f3f57e0fc
document_version_independent_id: 0e5613d4-35c7-23b8-6497-b37fb947569f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/protect/isclientoperationupdateallowed-method-in-class-sms_clientoperation.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/protect/isclientoperationupdateallowed-method-in-class-sms_clientoperation
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/protect/isclientoperationupdateallowed-method-in-class-sms_clientoperation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/protect/isclientoperationupdateallowed-method-in-class-sms_clientoperation.md
---

# IsClientOperationUpdateAllowed Method - Configuration Manager

The `IsClientOperationUpdateAllowed` Windows Management Instrumentation (WMI) class method, in Configuration Manager, that checks whether a user has permission to update an operation.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 IsClientOperationUpdateAllowed
{
    [IN]    UInt32 OperationID
};
```

## Parameters

`OperationID` Data type: `UInt32`

Qualifiers: [id("0"), in]

OperationID.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).