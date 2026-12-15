---
title: DeleteContextID Method - Configuration Manager | Microsoft Learn
description: Learn how to delete the status queue that is associated with the specified context ID for the boot image package using the DeleteContextID.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/deletecontextid-method-in-class-sms_bootimagepackage
platformId: eda12588-4e76-3f06-3d26-21ffb4b54926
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
document_id: 044e0977-6461-e456-752f-f020dbc7f68e
document_version_independent_id: 248c0cfb-7fb9-3fe2-fd61-117fe98c69d0
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/deletecontextid-method-in-class-sms_bootimagepackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/deletecontextid-method-in-class-sms_bootimagepackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/deletecontextid-method-in-class-sms_bootimagepackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/deletecontextid-method-in-class-sms_bootimagepackage.md
---

# DeleteContextID Method - Configuration Manager

The `DeleteContextID` Windows Management Instrumentation (WMI) class method, in Configuration Manager, deletes the status queue that is associated with the specified context ID for the boot image package.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 DeleteContextID(
     String ContextID
);
```

#### Parameters

`ContextID` Data type: `String`

Qualifiers: [in]

The ID of the context that is associated with the boot image package status.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).