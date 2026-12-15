---
title: GetAdminExtendedData Method - Configuration Manager | Microsoft Learn
description: Learn how to get the extended data that the current user and its groups have using GetAdminExtendedData.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/getadminextendeddata-method-in-class-sms_admin
platformId: c38f7a6f-2b4e-9875-9c59-7b9c4c96fb9f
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
document_id: 038e2797-0652-7c6b-4fc4-f6073baa43c6
document_version_independent_id: e1f90a26-9e2b-c59b-1df0-665f56980c21
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/getadminextendeddata-method-in-class-sms_admin.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/getadminextendeddata-method-in-class-sms_admin
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/getadminextendeddata-method-in-class-sms_admin.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/getadminextendeddata-method-in-class-sms_admin.md
---

# GetAdminExtendedData Method - Configuration Manager

The `GetAdminExtendedData` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the extended data that the current user and its groups have for a given type.

Warning

This method is reserved for internal use.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 GetAdminExtendedData(
    [in] uint32 Type,
    [out] string ExtendedData[]);
};
```

#### Parameters

`Type` Data type: `UInt32`

Qualifiers: [in]

The type associated with the user.

`ExtendedData` Data type: `String` Array

Qualifiers: [out]

The extended data that the current user and its groups have for a given type.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).