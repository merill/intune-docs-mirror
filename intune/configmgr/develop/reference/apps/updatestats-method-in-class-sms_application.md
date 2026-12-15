---
title: UpdateStats method in class SMS_Application - Configuration Manager | Microsoft Learn
description: Learn how to update the statistics for the application using UpdateStats class method in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/updatestats-method-in-class-sms_application
platformId: 173fe49a-586c-696b-db25-5986b2d84134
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
document_id: 3ab146a5-8c73-a46b-8fb1-ad2372a73932
document_version_independent_id: dcc4bb48-0935-dd3a-c28f-72127dbd9799
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/updatestats-method-in-class-sms_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/updatestats-method-in-class-sms_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/updatestats-method-in-class-sms_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/updatestats-method-in-class-sms_application.md
---

# UpdateStats method in class SMS_Application - Configuration Manager

The `UpdateStats` Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the statistics for this application.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 UpdateStats();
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