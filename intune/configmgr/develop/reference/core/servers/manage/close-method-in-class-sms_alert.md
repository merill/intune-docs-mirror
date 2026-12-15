---
title: Close Method in Class SMS_Alert - Configuration Manager | Microsoft Learn
description: Learn how the Close Windows Management Instrumentation (WMI) class method, in Configuration Manager, postpones the alert.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/manage/close-method-in-class-sms_alert
platformId: b8f80ddb-7203-7934-2544-62c70f5bc495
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
document_id: 8733edd8-d2ff-0186-a2aa-f4ff428ef72c
document_version_independent_id: cc3089c3-b139-2ff3-1c79-6ce31cefb136
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/manage/close-method-in-class-sms_alert.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/manage/close-method-in-class-sms_alert
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/manage/close-method-in-class-sms_alert.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/manage/close-method-in-class-sms_alert.md
---

# Close Method in Class SMS_Alert - Configuration Manager

The `Close` Windows Management Instrumentation (WMI) class method, in Configuration Manager, postpones the alert.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 Close(
     string Comments,
     datetime SkipUntil
);
```

#### Parameters

`Comments` Data type: `String`

Qualifiers: `[in, optional]`

Administrator-supplied comments for the postpone action.

`SkipUntil` Data type: `DateTime`

Qualifiers: `[out, optional]`

Don't start the evaluation until the specified time.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).