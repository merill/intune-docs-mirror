---
title: SMS_DPGroupCollections Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class that describes collection association for a given distribution point group.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupcollections-server-wmi-class
platformId: 4946bc19-b9ca-6707-f4ce-ed1d036af6b7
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
document_id: d1e1bbc7-f683-51df-7129-9982448954ba
document_version_independent_id: 81f1b809-d979-9365-9ea2-3a4d0adf0a30
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupcollections-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_dpgroupcollections-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupcollections-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupcollections-server-wmi-class.md
---

# SMS_DPGroupCollections Class - Configuration Manager

The `SMS_DPGroupCollections` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that describes collection association for a given distribution point group.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_DPGroupCollections : SMS_BaseClass
{
    String CollectionDescription;
    String CollectionID;
    UInt32 CollectionMemberCount;
    String CollectionName;
    String GroupDescription;
    String GroupID;
    String GroupName;
};
```

## Methods

The `SMS_DPGroupCollections` class does not define any methods.

## Properties

`CollectionDescription` Data type: `String`

Access type: Read/Write

Qualifiers: none

Description of the collection.

`CollectionID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Collection associated with the distribution point group.

`CollectionMemberCount` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the collection members.

`CollectionName` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name of the collection.

`GroupDescription` Data type: `String`

Access type: Read/Write

Qualifiers: none

Description of the distribution point group.

`GroupID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Identifier for the distribution point group.

`GroupName` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name of the distribution point group.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).