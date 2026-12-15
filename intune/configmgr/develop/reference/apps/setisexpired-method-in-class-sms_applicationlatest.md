---
title: SetIsExpired method in class SMS_ApplicationLatest - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the SetIsExpired WMI class method sets the expired status of this application.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/setisexpired-method-in-class-sms_applicationlatest
platformId: 6630a7e8-0701-ccbf-a504-9c3e2712caca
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
document_id: 5a8b7e3e-ccdf-8444-98a2-b2639183b6ac
document_version_independent_id: 9c656637-065d-dd31-5405-42991ecbc096
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/setisexpired-method-in-class-sms_applicationlatest.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/setisexpired-method-in-class-sms_applicationlatest
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/setisexpired-method-in-class-sms_applicationlatest.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/setisexpired-method-in-class-sms_applicationlatest.md
---

# SetIsExpired method in class SMS_ApplicationLatest - Configuration Manager

The `SetIsExpired` Windows Management Instrumentation (WMI) class method, in Configuration Manager, sets the expired status of this application.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 SetIsExpired (
     boolean Expired
);
```

#### Parameters

`Expired` Data type: `Boolean`

Qualifiers: [in]

`true` to set the state to expired. The default value is `true`.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).