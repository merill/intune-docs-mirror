---
title: CheckReferencesShareType Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the CheckReferencesShareType WMI class method checks all referred packages for this task sequence and returns all packages that aren't shared.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/checkreferencessharetype-method-in-class-sms_tasksequencepackage
platformId: 5fc43e8d-6b75-bcca-6d4a-758b1c252fad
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
document_id: be5f7373-129d-a023-276d-7d8431b94dbb
document_version_independent_id: bb37fa2f-4a8b-8e5f-45eb-ee6273203346
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/checkreferencessharetype-method-in-class-sms_tasksequencepackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/checkreferencessharetype-method-in-class-sms_tasksequencepackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/checkreferencessharetype-method-in-class-sms_tasksequencepackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/checkreferencessharetype-method-in-class-sms_tasksequencepackage.md
---

# CheckReferencesShareType Method - Configuration Manager

The `CheckReferencesShareType` Windows Management Instrumentation (WMI) class method, in Configuration Manager, that checks all referred packages for this task sequence and returns all packages that aren't shared.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 CheckReferencesShareType
{
    [IN]    String PackageID
    [OUT]   Boolean CanRunFromDP
    [OUT]   String PacakgeIds[]
    [OUT]   String PackageNames[]
};
```

## Parameters

`PackageID` Data type: `String`

Qualifiers: [id("0"), in]

Task sequence package identifier.

`CanRunFromDP` Data type: `Boolean`

Qualifiers: [id("1"), out]

`true` if the package can be run from the distribution point.

`PacakgeIds` Data type: `String Array`

Qualifiers: [id("2"), out]

Package identifiers for all referred packages for this task sequence that aren't shared.

Note

The incorrect spelling of the variable "PacakgeIds" is hardcoded in WMI.

`PackageNames` Data type: `String Array`

Qualifiers: [id("3"), out]

Package names for all referred packages for this task sequence that aren't shared.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).