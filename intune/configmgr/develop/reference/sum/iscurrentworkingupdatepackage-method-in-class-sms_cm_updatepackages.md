---
title: IsCurrentWorkingUpdatePackage Method - Configuration Manager | Microsoft Learn
description: The IsCurrentWorkingUpdatePackage WMI class method checks whether the update package is the package that setup is currently working on.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/iscurrentworkingupdatepackage-method-in-class-sms_cm_updatepackages
platformId: dd50a7a0-434a-bb51-73ad-02aea47879a2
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
document_id: 633deed0-073d-3100-9896-0dbd50d9266a
document_version_independent_id: bab3caa4-dbb1-6321-2e7e-38203c73db6a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/iscurrentworkingupdatepackage-method-in-class-sms_cm_updatepackages.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/iscurrentworkingupdatepackage-method-in-class-sms_cm_updatepackages
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/iscurrentworkingupdatepackage-method-in-class-sms_cm_updatepackages.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/iscurrentworkingupdatepackage-method-in-class-sms_cm_updatepackages.md
---

# IsCurrentWorkingUpdatePackage Method - Configuration Manager

The `IsCurrentWorkingUpdatePackage` Windows Management Instrumentation (WMI) class method, in Configuration Manager, checks whether the update package is the package that setup is currently working on.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 IsCurrentWorkingUpdatePackage(
     boolean IsCurrentWorkingUpdatePackage
);

```

#### Parameters

`IsCurrentWorkingUpdatePackage` Data type: `Boolean`

Qualifiers: [out]

`true` if the update package is the package that setup is currently working on; otherwise, `false`.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).