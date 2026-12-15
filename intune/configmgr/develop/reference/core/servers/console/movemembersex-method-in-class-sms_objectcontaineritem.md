---
title: MoveMembersEx Method - Configuration Manager | Microsoft Learn
description: Learn how the MoveMembersEx Windows Management Instrumentation (WMI) class method, in Configuration Manager, moves folder items to another folder.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/console/movemembersex-method-in-class-sms_objectcontaineritem
platformId: 00d24047-5d85-fa3f-b324-802a31cf639c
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
document_id: cba53901-744b-acc4-9e3a-f82ea233bdb4
document_version_independent_id: 5b1f25e4-837c-1de9-3ac6-8f79c46a08a3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/console/movemembersex-method-in-class-sms_objectcontaineritem.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/console/movemembersex-method-in-class-sms_objectcontaineritem
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/console/movemembersex-method-in-class-sms_objectcontaineritem.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/console/movemembersex-method-in-class-sms_objectcontaineritem.md
---

# MoveMembersEx Method - Configuration Manager

The `MoveMembersEx` Windows Management Instrumentation (WMI) class method, in Configuration Manager, moves folder items to another folder.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 MoveMembers(
     String InstanceKeys[],
     UInt32 ContainerNodeID,
     UInt32 TargetContainerNodeID,
     UInt32 ObjectTypeName,
);
```

#### Parameters

`InstanceKeys` Data type: `String` Array

Qualifiers: [in]

Instance keys that identify the folder items to move.

`ContainerNodeID` Data type: `UInt32`

Qualifiers: [in]

ID of the folder, or node, from which to copy the items.

`TargetContainerNodeID` Data type: `UInt32`

Qualifiers: [in]

ID of the folder, or node, to which to move the items.

`ObjectTypeName` Data type: `UInt32`

Qualifiers: [in]

The name of the object supported by the console folder.

## Return Value

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Remarks

An item cannot be moved to a folder of a different type. The `ObjectType` properties of [SMS_ObjectContainerNode Server WMI Class](sms_objectcontainernode-server-wmi-class) and [SMS_ObjectContainerItem Server WMI Class](sms_objectcontaineritem-server-wmi-class) can be used to determine object types.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).