---
title: RestoreQuarantinedItem Method - Configuration Manager | Microsoft Learn
description: The RestoreQuarantinedItem WMI class method that restores quarantined items to all members in a collection infected by specified threat.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/protect/restorequarantineditem-method-in-class-sms_clientoperation
platformId: bba8322b-c2af-f1b8-5d48-f1f5bced0b07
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
document_id: c04e83ac-39d2-6ae0-4bf8-8691f9584cad
document_version_independent_id: ba2f828b-ff0f-a709-a71b-7b7261ff0ed7
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/protect/restorequarantineditem-method-in-class-sms_clientoperation.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/protect/restorequarantineditem-method-in-class-sms_clientoperation
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/protect/restorequarantineditem-method-in-class-sms_clientoperation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/protect/restorequarantineditem-method-in-class-sms_clientoperation.md
---

# RestoreQuarantinedItem Method - Configuration Manager

The `RestoreQuarantinedItem` Windows Management Instrumentation (WMI) class method in Configuration Manager that restores quarantined items to all members in a collection infected by specified threat.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 RestoreQuarantinedItem
{
    [IN]    UInt64 ThreatID
    [IN]    String ThreatName
    [IN]    Boolean IncludeDependencies
    [IN]    String TargetCollectionID
    [OUT]   UInt32 OperationID
};
```

## Parameters

`ThreatID` Data type: `UInt64`

Qualifiers: [id("0"), in]

ThreatID.

`ThreatName` Data type: `String`

Qualifiers: [id("1"), in]

ThreatName.

`IncludeDependencies` Data type: `Boolean`

Qualifiers: [id("2"), in]

IncludeDependencies.

`TargetCollectionID` Data type: `String`

Qualifiers: [id("3"), in]

TargetCollectionID.

`OperationID` Data type: `UInt32`

Qualifiers: [id("4"), out]

OperationID.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).