---
title: Start Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the Start Windows Management Instrumentation class method starts the migration job.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/migration/start-method-in-class-sms_migrationjob
platformId: d9357747-629f-ab2c-155a-d13bbc24a8d1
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
document_id: 1dce65f2-4a41-de90-1e3a-7601f6c7bd14
document_version_independent_id: d9965568-2788-551a-5e01-cda85823ed65
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/migration/start-method-in-class-sms_migrationjob.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/migration/start-method-in-class-sms_migrationjob
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/migration/start-method-in-class-sms_migrationjob.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/migration/start-method-in-class-sms_migrationjob.md
---

# Start Method - Configuration Manager

The `Start` Windows Management Instrumentation (WMI) class method, in Configuration Manager, starts the migration job.

Important

This requires the Manage Migration Job right.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 Start();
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