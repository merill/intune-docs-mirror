---
title: CancelLockRequest Method - Configuration Manager | Microsoft Learn
description: The CancelLockRequest Windows Management Instrumentation (WMI) class method cancels a lock request.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/cancellockrequest-method-in-class-sms_objectlock
platformId: 562a161b-3f5a-4a6f-8d89-18a27f8c8cfc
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
document_id: 14c3e61b-534a-4d22-6a23-ac90b938867c
document_version_independent_id: 01406b3c-e90f-47e9-c2ab-65baae4ed29e
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/cancellockrequest-method-in-class-sms_objectlock.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/cancellockrequest-method-in-class-sms_objectlock
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/cancellockrequest-method-in-class-sms_objectlock.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/cancellockrequest-method-in-class-sms_objectlock.md
---

# CancelLockRequest Method - Configuration Manager

The `CancelLockRequest` Windows Management Instrumentation (WMI) class method, in Configuration Manager, cancels a lock request.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 CancelLockRequest(
    string RequestID
);
```

#### Parameters

`RequestID` Data type: `String`

Qualifiers: [in]

Unique identifier of the request.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).