---
title: AllowThreat Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the AllowThreat WMI class method that allows the specified threat to all members in a specific collection.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/protect/allowthreat-method-in-class-sms_clientoperation
platformId: 26e9d424-6c1b-0bde-aaa8-c3816d90a22e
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
document_id: 9ca877de-827c-4149-6803-ffa6af92a9df
document_version_independent_id: 70c4e2cc-d9f2-1799-3047-1e6c43a4d4ed
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/protect/allowthreat-method-in-class-sms_clientoperation.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/protect/allowthreat-method-in-class-sms_clientoperation
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/protect/allowthreat-method-in-class-sms_clientoperation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/protect/allowthreat-method-in-class-sms_clientoperation.md
---

# AllowThreat Method - Configuration Manager

The `AllowThreat` Windows Management Instrumentation (WMI) class method in Configuration Manager that allows the specified threat (identified by `ThreatID`) to all members in a specific collection.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 AllowThreat
{
    [IN]    UInt64 ThreatID
    [IN]    String AllowSettingsUniqueID
    [IN]    String TargetCollectionID
    [OUT]   UInt32 OperationID
};
```

## Parameters

`ThreatID` Data type: `UInt64`

Qualifiers: [id("0"), in]

Threat identifier.

`AllowSettingsUniqueID` Data type: `String`

Qualifiers: [id("1"), in]

Antimalware settings (with allow threat identifier enabled) unique identifier.

`TargetCollectionID` Data type: `String`

Qualifiers: [id("2"), in]

Identifier of target collection.

`OperationID` Data type: `UInt32`

Qualifiers: [id("3"), out]

Unique identifier for the operation.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).