---
title: GetPendingComponentList Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the GetPendingComponentList Windows Management Instrumentation class method that gets the pending component list for an application.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/getpendingcomponentlist-method-in-class-ccm_application
platformId: c6a6e090-f2b8-49a8-5a5c-01791b89b771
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
document_id: 328a4683-da2e-314a-69bc-6b22f5910939
document_version_independent_id: 7687651a-7dbc-1ca8-b77f-598ce4e4eb7e
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/getpendingcomponentlist-method-in-class-ccm_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/getpendingcomponentlist-method-in-class-ccm_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/getpendingcomponentlist-method-in-class-ccm_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/getpendingcomponentlist-method-in-class-ccm_application.md
---

# GetPendingComponentList Method - Configuration Manager

The `GetPendingComponentList` Windows Management Instrumentation (WMI) class method in Configuration Manager that gets the pending component list for an application.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 GetPendingComponentList
{
    [IN]    String AppDeliveryTypeId
    [IN]    UInt32 Revision
    [OUT]   String PendingComponentList
};
```

## Parameters

`AppDeliveryTypeId` Data type: `String`

Qualifiers: [id("0"), in]

Application delivery type identifier.

`Revision` Data type: `UInt32`

Qualifiers: [id("1"), in]

Revision.

`PendingComponentList` Data type: `String`

Qualifiers: [id("2"), out]

Pending component list.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).