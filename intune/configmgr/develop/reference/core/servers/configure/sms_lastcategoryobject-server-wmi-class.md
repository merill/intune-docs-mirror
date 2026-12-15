---
title: SMS_LastCategoryObject Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class that represents the object that has this assignment as the last category assignment.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_lastcategoryobject-server-wmi-class
platformId: 2fc619cb-99ac-c2df-e9a1-96ec5e4eb98d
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
document_id: 18581248-07fc-96ef-7c47-3e56228ea1b3
document_version_independent_id: ca3a50b9-3379-653d-b662-c1bacc4eb2c2
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_lastcategoryobject-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_lastcategoryobject-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_lastcategoryobject-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_lastcategoryobject-server-wmi-class.md
---

# SMS_LastCategoryObject Class - Configuration Manager

The `SMS_LastCategoryObject` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the object that has this assignment as the last category assignment.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_LastCategoryObject : SMS_BaseClass
{
    String CategoryID;
    String ObjectKey;
    UInt32 ObjectTypeID;
};
```

## Methods

The `SMS_LastCategoryObject` class does not define any methods.

## Properties

`CategoryID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

ID of the RBA security category.

`ObjectKey` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Object key.

`ObjectTypeID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

ID of the object type.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).