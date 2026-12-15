---
title: ImportGlobalUserAccount Method - Configuration Manager | Microsoft Learn
description: A Windows Management Instrumentation class method that encrypts data that's shared in the hierarchy.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/importglobaluseraccount-method-in-class-sms_site
platformId: 36a4fdd5-6aa5-e44d-f232-7be9f32fc146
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
document_id: 4764b4c5-be14-ec49-8039-feb6cf580725
document_version_independent_id: 08a47275-3fec-e8f8-4c31-eadcfff9fcaa
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/importglobaluseraccount-method-in-class-sms_site.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/importglobaluseraccount-method-in-class-sms_site
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/importglobaluseraccount-method-in-class-sms_site.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/importglobaluseraccount-method-in-class-sms_site.md
---

# ImportGlobalUserAccount Method - Configuration Manager

The `ImportGlobalUserAccount` Windows Management Instrumentation (WMI) class method, in Configuration Manager, encrypts data that is shared in the hierarchy.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 ImportGlobalUserAccount(
     String UserName,
     UInt8 Password[]
);
```

#### Parameters

`UserName` Data type: `String`

Qualifiers: [in]

Name of the user account to import.

`Password` Data type: `Uint8` Array

Qualifiers: [in]

Password.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).