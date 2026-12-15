---
title: SetSourceSite method in class SMS_DeviceSettingPackage - Configuration Manager | Microsoft Learn
description: The SetSourceSite WMI class method sets the code of the source site for the device setting package.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/setsourcesite-method-in-class-sms_devicesettingpackage
platformId: fb3b24e3-305b-8a71-f3dc-86db03a4f846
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
document_id: 63d46ca1-26f2-1e27-b049-5a8766c4e2b4
document_version_independent_id: 0bd245ac-8111-a101-222e-7320b38f9b0b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/setsourcesite-method-in-class-sms_devicesettingpackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/setsourcesite-method-in-class-sms_devicesettingpackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/setsourcesite-method-in-class-sms_devicesettingpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/setsourcesite-method-in-class-sms_devicesettingpackage.md
---

# SetSourceSite method in class SMS_DeviceSettingPackage - Configuration Manager

The `SetSourceSite` Windows Management Instrumentation (WMI) class method, in Configuration Manager, sets the code of the source site for the device setting package.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 SetSourceSite(
   String SourceSite
);
```

#### Parameters

`SourceSite` Data type: `String`

Qualifiers: [in]

The code of the source site for the device setting package.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements