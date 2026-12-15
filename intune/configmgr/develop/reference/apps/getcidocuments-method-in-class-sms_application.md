---
title: GetCIDocuments Method - Configuration Manager | Microsoft Learn
description: Gets all of the configuration item documents for the application installation.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/getcidocuments-method-in-class-sms_application
platformId: 44c7a5ba-3179-af10-c3b7-77e19279d643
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
document_id: a3c0a629-7246-48df-f650-9beb2eaf8bd6
document_version_independent_id: 0037e311-e574-4c75-c4dd-185b4f69dc8e
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/getcidocuments-method-in-class-sms_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/getcidocuments-method-in-class-sms_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/getcidocuments-method-in-class-sms_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/getcidocuments-method-in-class-sms_application.md
---

# GetCIDocuments Method - Configuration Manager

The `GetCIDocuments` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets all of the configuration item documents for the application installation.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 GetCIDocuments (
     uint32  DocCIID[],
     string DocumentID[],
     string DocumentType[]
);
```

#### Parameters

`DocCIID` Data type: `UInt32` Array

Qualifiers: [out]

Configuration item ID of the documents.

`DocumentID` Data type: `String` Array

Qualifiers: [out]

Document ID list.

`DocumentType` Data type: `String` Array

Qualifiers: [out]

Type of document. Possible values are:

| Value | Type of document |
| --- | --- |
| 1 | Represent a manifest document. |
| 2 | Represents a properties document. |
| 3 | Represents a policy document that is the latest version configuration item. |
| -3 | Represents a policy document that is not the latest version configuration item. |

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).