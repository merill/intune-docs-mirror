---
title: ImportRole Method - Configuration Manager | Microsoft Learn
description: The ImportRole Windows Management Instrumentation (WMI) class method imports a role defined by an XML string to the database.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/importrole-method-in-class-sms_role
platformId: 5ee43b94-3bcd-3238-9db1-cf07bdf687c1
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
document_id: 6c007dbe-ddad-d6d5-577f-80d2880680db
document_version_independent_id: 0b24e555-b586-7e86-a7f6-7d3e6046c3d0
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/importrole-method-in-class-sms_role.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/importrole-method-in-class-sms_role
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/importrole-method-in-class-sms_role.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/importrole-method-in-class-sms_role.md
---

# ImportRole Method - Configuration Manager

The `ImportRole` Windows Management Instrumentation (WMI) class method, in Configuration Manager, imports a role defined by an XML string to the database.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 ImportRole(
     String RolesXml,
     Boolean OverwrittenExisted,
     String ErrorStr,
);
```

#### Parameters

`RolesXml` Data type: `String`

Qualifiers: [in]

The id of the role.

`OverwrittenExisted` Data type: `Boolean`

Qualifiers: [in]

`true`, if an existing role should be overwritten. The default value is true.

`ErrorStr` Data type: `String`

Qualifiers: [out]

The error information if there is any error while importing the role.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).