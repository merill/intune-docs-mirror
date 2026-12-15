---
title: GetProperty method in class CCM_Application - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the GetProperty Windows Management Instrumentation class method that gets an application property value.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/getproperty-method-in-class-ccm_application
platformId: 1565e410-57c2-dbb8-3c57-f4a50218f071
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
document_id: 812f137c-4e41-86f0-26c7-cce2a7336283
document_version_independent_id: dfe0c7e0-9bff-989a-d01d-791016ed853f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/getproperty-method-in-class-ccm_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/getproperty-method-in-class-ccm_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/getproperty-method-in-class-ccm_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/getproperty-method-in-class-ccm_application.md
---

# GetProperty method in class CCM_Application - Configuration Manager

The `GetProperty` Windows Management Instrumentation (WMI) class method in Configuration Manager that gets an application property value.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 GetProperty
{
    [IN]    UInt32 LanguageId
    [IN]    String PropertyName
    [OUT]   String PropertyValue
};
```

## Parameters

`LanguageId` Data type: `UInt32`

Qualifiers: [id("0"), in]

Language identifier.

`PropertyName` Data type: `String`

Qualifiers: [id("1"), in]

Property name.

`PropertyValue` Data type: `String`

Qualifiers: [id("2"), out]

Property value.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).