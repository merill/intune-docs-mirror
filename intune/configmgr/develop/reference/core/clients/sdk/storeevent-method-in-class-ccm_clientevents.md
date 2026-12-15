---
title: StoreEvent Method - Configuration Manager | Microsoft Learn
description: The StoreEvent Windows Management Instrumentation class method generates store events.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/storeevent-method-in-class-ccm_clientevents
platformId: a2a0471d-5388-e09a-bc92-48f1d4e5b990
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
document_id: 5ca226d1-d4f6-cb75-b1f3-c89a35d7d1ce
document_version_independent_id: 05adfb78-4c78-fbef-ad18-911f6e96ac66
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/storeevent-method-in-class-ccm_clientevents.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/storeevent-method-in-class-ccm_clientevents
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/storeevent-method-in-class-ccm_clientevents.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/storeevent-method-in-class-ccm_clientevents.md
---

# StoreEvent Method - Configuration Manager

The `StoreEvent` Windows Management Instrumentation (WMI) class method generates store events.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```

 uint32 StoreEvent
{
     UInt32 DurationMS,
     String ComponentName,
     String EventName,
     String SessionId
 };

```

## Parameters

`DurationMS` Data type: `UInt32`

Qualifiers: [in]

The duration of the event in milliseconds.

`ComponentName` Data type: `String`

Qualifiers: [in]

The name of the component.

`EventName` Data type: `String`

Qualifiers: [in]

The name of the event.

`SessionId` Data type: `String`

Qualifiers: [in]

The ID of the session.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).