---
title: GenerateCCRByName Method - Configuration Manager | Microsoft Learn
description: Learn how to generate a client configuration request by computer name using the GenerateCCRByName class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/generateccrbyname-method-in-class-sms_collecton
platformId: 6b433b68-a827-a9b4-9edd-5efe05fc3191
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
document_id: d784c987-b971-e05f-cfa9-addfb4931ed4
document_version_independent_id: 72dab5c3-2d54-8041-6ad7-8ffd51841c29
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/generateccrbyname-method-in-class-sms_collecton.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/generateccrbyname-method-in-class-sms_collecton
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/generateccrbyname-method-in-class-sms_collecton.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/generateccrbyname-method-in-class-sms_collecton.md
---

# GenerateCCRByName Method - Configuration Manager

The `GenerateCCRByName` Windows Management Instrumentation (WMI) class method generates a client configuration request by computer name.

The following syntax is simplified from Managed Object Format (MOF) code and is intended to show the definition of the method.

## Syntax

```
SInt32 GenerateCCRByName(
     String Name
     String PushSiteCode
     Boolean Forced
);
```

#### Parameters

`Name` Data type: `String`

Qualifiers: [in]

Name of the computer.

`PushSiteCode` Data type: `String`

Qualifiers: [in]

PushSiteCode defines which site will initiate the actual push. The specified site will push its client files to the client and do the actual installation.

`Forced` Data type: `Boolean`

Qualifiers: [in]

`true` to force installation. The value defaults to false, if not specified.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).