---
title: CheckDecommissionState Method - Configuration Manager | Microsoft Learn
description: Learn how to check to see if site mapping can be decommissioned using CheckDecommissionState class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/migration/checkdecommissionstate-method-in-class-sms_migrationsitemapping
platformId: ed5cb297-9d66-0bb5-c382-a4a82861da7e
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
document_id: 832dd88a-b5a9-aa29-cba0-8def2116ca4f
document_version_independent_id: f061e510-199a-16cc-265f-6b3c2538028f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/migration/checkdecommissionstate-method-in-class-sms_migrationsitemapping.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/migration/checkdecommissionstate-method-in-class-sms_migrationsitemapping
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/migration/checkdecommissionstate-method-in-class-sms_migrationsitemapping.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/migration/checkdecommissionstate-method-in-class-sms_migrationsitemapping.md
---

# CheckDecommissionState Method - Configuration Manager

The `CheckDecommissionState` Windows Management Instrumentation (WMI) class method, in Configuration Manager, checks to see if site mapping can be decommissioned.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 CheckDecommissionState();  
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