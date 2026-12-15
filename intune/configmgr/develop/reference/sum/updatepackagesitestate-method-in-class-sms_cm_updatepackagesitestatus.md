---
title: UpdatePackageSiteState Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the UpdatePackageSiteState Windows Management Instrumentation class method updates the package installation state of the site.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/updatepackagesitestate-method-in-class-sms_cm_updatepackagesitestatus
platformId: 4f7db239-7ba4-d979-84ad-3fe8efd2e1f8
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
document_id: 587c7b70-619c-674b-3118-e53d8f52645d
document_version_independent_id: e2de7a3c-afec-3413-79e2-3dbb71af00c2
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/updatepackagesitestate-method-in-class-sms_cm_updatepackagesitestatus.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/updatepackagesitestate-method-in-class-sms_cm_updatepackagesitestatus
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/updatepackagesitestate-method-in-class-sms_cm_updatepackagesitestatus.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/updatepackagesitestate-method-in-class-sms_cm_updatepackagesitestatus.md
---

# UpdatePackageSiteState Method - Configuration Manager

The `UpdatePackageSiteState` Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the package installation state of the site.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 UpdatePackageSiteState(  
     UInt32 State  
);  

```

#### Parameters

`State` Data type: `UInt32`

Qualifiers: [in]

The installation state.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).