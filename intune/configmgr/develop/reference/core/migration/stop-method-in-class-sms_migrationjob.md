---
title: Stop Method - Configuration Manager | Microsoft Learn
description: Learn how to stop the migration job in Configuration Manager using the Stop class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/migration/stop-method-in-class-sms_migrationjob
platformId: 596f6bdc-df62-4604-7409-1053f493a83d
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
document_id: c617aacb-ef46-72d9-c658-67e239ee42d8
document_version_independent_id: a5477636-d8c3-c779-094c-22ccd28be485
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/migration/stop-method-in-class-sms_migrationjob.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/migration/stop-method-in-class-sms_migrationjob
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/migration/stop-method-in-class-sms_migrationjob.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/migration/stop-method-in-class-sms_migrationjob.md
---

# Stop Method - Configuration Manager

The `Stop` Windows Management Instrumentation (WMI) class method, in Configuration Manager, stops the migration job.

Important

This requires the Manage Migration Job right.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 Stop();
```

#### Parameters

None.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../core/reqs/server-development-requirements).