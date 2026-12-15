---
title: CheckLockRequests Method - Configuration Manager | Microsoft Learn
description: The CheckLockRequests Windows Management Instrumentation (WMI) class method, in Configuration Manager, checks multiple lock requests.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/checklockrequests-method-in-class-sms_objectlock
platformId: 0947f2aa-9531-6475-fc21-1c2174ee1457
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
document_id: 7f3b81b6-2f43-5d69-ee66-39a2813baff0
document_version_independent_id: 22e03f18-ffdb-de3e-92e7-cbf5cf352913
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/checklockrequests-method-in-class-sms_objectlock.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/checklockrequests-method-in-class-sms_objectlock
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/checklockrequests-method-in-class-sms_objectlock.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/checklockrequests-method-in-class-sms_objectlock.md
---

# CheckLockRequests Method - Configuration Manager

The `CheckLockRequests` Windows Management Instrumentation (WMI) class method, in Configuration Manager, checks multiple lock requests.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 CheckLockRequests(
    string RequestIDs[],
    uint32 Timeout,
    SMS_ObjectLockRequest ObjectLockRequests[]
);
```

#### Parameters

`RequestIDs` Data type: `String` Array

Qualifiers: [in]

Array of unique identifiers of the request.

`Timeout` Data type: `UInt32`

Qualifiers: [in, optional]

Seconds to wait for lock request response.

`ObjectLockRequests` Data type: `SMS_ObjectLockRequest` Array

Qualifiers: [out]

A WMI class that represents object lock request information.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).