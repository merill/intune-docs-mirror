---
title: GetCIDocumentBody Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the GetCIDocumentBody WMI class method gets the configuration item document body.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/getcidocumentbody-method-in-class-sms_application
platformId: 4fca25f8-dc1f-c58a-3858-313b68763942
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
document_id: ff6d9fa3-41ec-6985-61b9-cee62d0d754e
document_version_independent_id: eb1ac68a-3d1e-6007-6588-a32dddf7764d
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/getcidocumentbody-method-in-class-sms_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/getcidocumentbody-method-in-class-sms_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/getcidocumentbody-method-in-class-sms_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/getcidocumentbody-method-in-class-sms_application.md
---

# GetCIDocumentBody Method - Configuration Manager

The `GetCIDocumentBody` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the configuration item document body.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 GetCIDocumentBody (
     string DocumentID,
     string Document
);
```

#### Parameters

`DocumentID` Data type: `String`

Qualifiers: [in]

ID of the document.

`Document` Data type: `String`

Qualifiers: [out]

Body of the document.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).