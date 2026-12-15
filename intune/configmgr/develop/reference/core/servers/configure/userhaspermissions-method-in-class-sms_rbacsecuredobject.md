---
title: UserHasPermissions Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the UserHasPermissions Windows Management Instrumentation class method determines whether the current user has the requested permissions for the specified object.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/userhaspermissions-method-in-class-sms_rbacsecuredobject
platformId: e503ead1-7a95-cb01-adca-0f8183e54292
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
document_id: 6848c55c-15dc-6a44-41c7-941d965807f2
document_version_independent_id: 4b07d30b-8268-1fff-0278-468480983c42
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/userhaspermissions-method-in-class-sms_rbacsecuredobject.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/userhaspermissions-method-in-class-sms_rbacsecuredobject
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/userhaspermissions-method-in-class-sms_rbacsecuredobject.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/userhaspermissions-method-in-class-sms_rbacsecuredobject.md
---

# UserHasPermissions Method - Configuration Manager

The `UserHasPermissions` Windows Management Instrumentation (WMI) class method, in Configuration Manager, determines whether the current user has the requested permissions for the specified object.

The following syntax is simplified from Managed Object Format (MOF) code and is intended to show the definition of the method.

## Syntax

```
Boolean UserHasPermissions(
     ref:SMS_BaseClass ObjectPath,
     UInt32 Permissions,
);
```

#### Parameters

`ObjectPath` Data type: `ref:SMS_BaseClass`

Qualifiers: [in]

Object being checked for access permissions, which can be a class name or instance path.

`Permissions` Data type: `UInt32`

Qualifiers: [in,out]

The permission the user has on the object specified by `ObjectPath`.

Possible values are defined by the properties of `SMS_SecuredObject Server WMI Class`.

## Return Values

Returns a `Boolean` data type that is `true` if the user has permissions.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).