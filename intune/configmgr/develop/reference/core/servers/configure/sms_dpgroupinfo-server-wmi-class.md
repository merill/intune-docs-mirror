---
title: SMS_DPGroupInfo Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class that describes a distribution point group.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupinfo-server-wmi-class
platformId: 9b1fc3bb-0446-5e0f-2094-2165c1bde8d2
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
document_id: cf1473ab-ae29-6670-2500-64b89370b800
document_version_independent_id: ca29afd5-49f1-0e40-e117-00808b30f441
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupinfo-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_dpgroupinfo-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupinfo-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_dpgroupinfo-server-wmi-class.md
---

# SMS_DPGroupInfo Class - Configuration Manager

The `SMS_DPGroupInfo` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that describes a distribution point group.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_DPGroupInfo : SMS_BaseClass
{
    UInt32 AssignedContentCount;
    String Description;
    UInt32 FeatureType;
    String GroupID;
    UInt32 MembersCount;
    String Name;
    UInt32 NumberErrors;
    UInt32 NumberInProgress;
    UInt32 NumberSuccess;
    UInt32 NumberUnknown;
};
```

## Methods

The `SMS_DPGroupInfo` class does not define any methods.

## Properties

`AssignedContentCount` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the packages or applications targeted to this distribution point group.

`Description` Data type: `String`

Access type: Read/Write

Qualifiers: none

Description for this distribution point group.

`FeatureType` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Deployment type for monitoring.

`GroupID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Unique identifier for the distribution point group.

`MembersCount` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the distribution point members.

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name of the distribution point group.

`NumberErrors` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the number of packages or applications with failed to be distributed to this distribution point.

`NumberInProgress` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the number of packages or applications being distributed to this distribution point.

`NumberSuccess` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the number of packages or applications successfully distributed to this distribution point group.

`NumberUnknown` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Count of the number of packages or applications that are in an unknown state.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).