---
title: CheckSourceFolder Method - Configuration Manager | Microsoft Learn
description: Learn how to check the state of an empty driver source folder with CheckSourceFolder class im Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/checksourcefolder-method-in-class-sms_driverpackage
platformId: 03b7c72e-65e5-4200-cb68-60ae7391cbfe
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
document_id: 74719af0-2708-b3e1-1786-ca33a87783a8
document_version_independent_id: bc92e2a0-2909-3124-fa3c-7c437ef5fefb
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/checksourcefolder-method-in-class-sms_driverpackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/checksourcefolder-method-in-class-sms_driverpackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/checksourcefolder-method-in-class-sms_driverpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/checksourcefolder-method-in-class-sms_driverpackage.md
---

# CheckSourceFolder Method - Configuration Manager

The `CheckSourceFolder` Windows Management Instrumentation (WMI) class method in Configuration Manager that checks the state of an empty driver source folder.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 CheckSourceFolder
{
    [IN]    String SourceFolder
    [OUT]   SInt32 Result
};
```

## Parameters

`SourceFolder` Data type: `String`

Qualifiers: [id("0"), in]

Source folder.

`Result` Data type: `SInt32`

Qualifiers: [id("1"), out]

Results of check. Possible values are:

| Value | Result |
| --- | --- |
| 0 | No error. |
| 1 | The folder isn't in UNC format. |
| 2 | Can't read/write to the folder. |
| 4 | The folder isn't empty. |
| 8 | The folder is already used by another driver package. |

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).