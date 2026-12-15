---
title: ExportRole Method - Configuration Manager | Microsoft Learn
description: The ExportRole Windows Management Instrumentation class method, in Configuration Manager, exports roles to an XML string.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/exportrole-method-in-class-sms_role
platformId: a214492e-2bc5-94a8-68d3-1f7d4ecc6369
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
document_id: bdfec048-9a44-1ceb-2dc7-18428bd493f3
document_version_independent_id: 0ae8077a-bb5e-82b1-8c53-e5364a9032d8
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/exportrole-method-in-class-sms_role.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/exportrole-method-in-class-sms_role
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/exportrole-method-in-class-sms_role.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/exportrole-method-in-class-sms_role.md
---

# ExportRole Method - Configuration Manager

The `ExportRole` Windows Management Instrumentation (WMI) class method, in Configuration Manager, exports roles to an XML string.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 ExportRole(
     String RoleID,
     String ExportedXML,
);
```

#### Parameters

`RoleID` Data type: `String`

Qualifiers: [in]

The id of the role.

`ExportedXML` Data type: `String`

Qualifiers: [out]

The XML blob for the role.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).