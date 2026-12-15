---
title: DeleteCertificate Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the DeleteCertificate WMI class method that deletes the certificate from the database.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/deletecertificate-method-in-class-sms_certificatedata
platformId: c384f46c-9336-798d-70a8-d998a7f2aad6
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
document_id: 68224bd1-66fe-5d5b-147b-81c2c63d3da0
document_version_independent_id: c73f0149-0f02-02fb-05b1-ce327e12d908
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/deletecertificate-method-in-class-sms_certificatedata.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/deletecertificate-method-in-class-sms_certificatedata
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/deletecertificate-method-in-class-sms_certificatedata.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/deletecertificate-method-in-class-sms_certificatedata.md
---

# DeleteCertificate Method - Configuration Manager

The `DeleteCertificate` Windows Management Instrumentation (WMI) class method, in Configuration Manager, that deletes the certificate from the database.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 DeleteCertificate(
    [IN] UInt32 CertType
);

```

## Parameters

`CertType` Data type: `UInt32`

Qualifiers: [in]

Certificate type.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).