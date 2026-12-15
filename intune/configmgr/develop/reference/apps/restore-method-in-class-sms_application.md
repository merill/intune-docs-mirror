---
title: Restore Method - Configuration Manager | Microsoft Learn
description: Restores this application and related deployment type as a current active application.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/restore-method-in-class-sms_application
platformId: 6de91de8-a8e4-304e-1e8b-c991bca982c4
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
document_id: 4deef7b7-bf07-566e-f357-5982c3a53d12
document_version_independent_id: a74c92d1-dab9-f767-77e1-6b3d1445ca70
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/restore-method-in-class-sms_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/restore-method-in-class-sms_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/restore-method-in-class-sms_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/restore-method-in-class-sms_application.md
---

# Restore Method - Configuration Manager

The `Restore` Windows Management Instrumentation (WMI) class method, in Configuration Manager, restores this application and related deployment type as a current active application.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 Restore();
```

#### Parameters

None.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).