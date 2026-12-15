---
title: RemoveSiteSystem method in class SMS_BoundaryGroup - Configuration Manager | Microsoft Learn
description: A Windows Management Instrumentation class method that removes site systems from a boundary group.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/removesitesystem-method-in-class-sms_boundarygroup
platformId: 775f0b76-8e7c-5305-73a6-ff651a712dca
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
document_id: 6a19dad1-ea9e-54f4-c2d4-269a4b347ad8
document_version_independent_id: ca07aacf-7a66-7fe6-b884-ebbcae7fe83d
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/removesitesystem-method-in-class-sms_boundarygroup.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/removesitesystem-method-in-class-sms_boundarygroup
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/removesitesystem-method-in-class-sms_boundarygroup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/removesitesystem-method-in-class-sms_boundarygroup.md
---

# RemoveSiteSystem method in class SMS_BoundaryGroup - Configuration Manager

The `RemoveSiteSystem` Windows Management Instrumentation (WMI) class method, in Configuration Manager, removes site systems from this boundary group.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 RemoveSiteSystem(
   String ServerNALPath[]
);
```

#### Parameters

`ServerNALPath` Data type: `String` Array

Qualifiers: [in]

NAL path to the server.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).