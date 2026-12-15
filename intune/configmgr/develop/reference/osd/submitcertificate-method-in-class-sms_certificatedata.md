---
title: SubmitCertificate Method - Configuration Manager | Microsoft Learn
description: The SubmitCertificate Windows Management Instrumentation (WMI) class method in Configuration Manager submits the specified certificate.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/submitcertificate-method-in-class-sms_certificatedata
platformId: 0ca8caef-10cf-b360-2bc0-a902598a8605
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
document_id: a990efba-6899-6f3f-9bf4-cea154d84508
document_version_independent_id: a284b051-ddf2-daae-56c0-d1c59995cdc4
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/submitcertificate-method-in-class-sms_certificatedata.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/submitcertificate-method-in-class-sms_certificatedata
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/submitcertificate-method-in-class-sms_certificatedata.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/submitcertificate-method-in-class-sms_certificatedata.md
---

# SubmitCertificate Method - Configuration Manager

The `SubmitCertificate` Windows Management Instrumentation (WMI) class method in Configuration Manager that submits the specified certificate.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 SubmitCertificate
{
    [IN]    UInt32 CertType
    [IN]    UInt8 CertData[]
    [IN]    UInt8 Password[]
    [IN]    String Name
    [IN]    String Description
};
```

## Parameters

`CertType` Data type: `UInt32`

Qualifiers: [id("0"), in]

Required. Certificate type. Possible values are:

| Value | Certificate type |
| --- | --- |
| 1 | Windows Intune Subscription |

`CertData` Data type: `UInt8 Array`

Qualifiers: [id("1"), in]

Required. Certificate PFX data.

`Password` Data type: `UInt8 Array`

Qualifiers: [id("2"), in, optional]

Optional. Password to read the certificate PFX data.

`Name` Data type: `String`

Qualifiers: [id("3"), in, optional]

Optional. Certificate name.

`Description` Data type: `String`

Qualifiers: [id("4"), in, optional]

Optional. Certificate description.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).