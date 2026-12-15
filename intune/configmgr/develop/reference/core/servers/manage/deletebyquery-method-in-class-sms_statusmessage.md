---
title: DeleteByQuery Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the DeleteByQuery WMI class method deletes status messages specified by a WQL query.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/manage/deletebyquery-method-in-class-sms_statusmessage
platformId: cab555c5-810d-c424-2b3b-968cc7e940e2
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
document_id: c7a3a12e-dc17-fe08-0555-b1ad0dc2eb9b
document_version_independent_id: e6883390-3e05-d0db-fae3-2510d28bae5a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/manage/deletebyquery-method-in-class-sms_statusmessage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/manage/deletebyquery-method-in-class-sms_statusmessage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/manage/deletebyquery-method-in-class-sms_statusmessage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/manage/deletebyquery-method-in-class-sms_statusmessage.md
---

# DeleteByQuery Method - Configuration Manager

The `DeleteByQuery` Windows Management Instrumentation (WMI) class method, in Configuration Manager, deletes status messages specified by a WQL query.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
UInt32 DeleteByQuery(
      String WQLSelect
);
```

#### Parameters

`WQLSelect` Data type: `String`

Qualifiers: [in]

A WQL SELECT statement.

## Return Values

A `UInt32` data type that indicates the number of rows deleted.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).