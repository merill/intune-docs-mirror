---
title: ReleaseLocks Method - Configuration Manager | Microsoft Learn
description: A class method that releases locks to multiple global objects.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/releaselocks-method-in-class-sms_objectlock
platformId: a93b7e47-99bf-31b7-61ee-aa8a61c1b509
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
document_id: aca15571-074a-abce-6ab9-9818e25943cf
document_version_independent_id: e43aaca4-8883-8ce9-2e62-2e808779301a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/releaselocks-method-in-class-sms_objectlock.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/releaselocks-method-in-class-sms_objectlock
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/releaselocks-method-in-class-sms_objectlock.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/releaselocks-method-in-class-sms_objectlock.md
---

# ReleaseLocks Method - Configuration Manager

The `ReleaseLocks` Windows Management Instrumentation (WMI) class method, in Configuration Manager, releases locks to multiple global objects.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 ReleaseLocks(
    string ObjectRelPaths[]
);
```

#### Parameters

`ObjectRelPaths` Data type: `String` Array

Qualifiers: [in]

The paths of the objects from which to release the locks.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).