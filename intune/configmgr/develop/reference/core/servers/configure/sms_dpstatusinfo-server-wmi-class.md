---
title: SMS_DPStatusInfo Class - Configuration Manager | Microsoft Learn
description: Learn how the SMS_DPStatusInfo class is an SMS Provider server class, in Configuration Manager, that represents distribution point status information.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_dpstatusinfo-server-wmi-class
platformId: ba2cf706-1f77-a2c1-c638-fed2540cb6c2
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
document_id: c7f8831c-1783-66ff-ddd9-a61a3dfa1bdd
document_version_independent_id: 1605333f-1a14-b8f1-9672-fc4017dc3442
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_dpstatusinfo-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_dpstatusinfo-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_dpstatusinfo-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_dpstatusinfo-server-wmi-class.md
---

# SMS_DPStatusInfo Class - Configuration Manager

The `SMS_DPStatusInfo` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents distribution point status information.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_DPStatusInfo : SMS_BaseClass
{
    Boolean IsDPMonEnabled;
    Boolean IsMulticast;
    Boolean IsPullDP;
    Boolean IsPXE;
    DateTime LastStatusTime;
    UInt32 MessageCount;
    UInt32 MessageState;
    String NALPath;
    String Name;
    UInt32 NumberErrors;
    UInt32 NumberInProgress;
    UInt32 NumberInstalled;
    UInt32 NumberUnknown;
    String Version;
};
```

## Methods

The `SMS_DPStatusInfo` class does not define any methods.

## Properties

`IsDPMonEnabled` Data type: `Boolean`

Access type: Read-only

Qualifiers: [not\_null, read]

`true` if this distribution point is monitored by distribution point monitor.

`IsMulticast` Data type: `Boolean`

Access type: Read-only

Qualifiers: [not\_null, read]

`true` if this distribution point is multicast enabled.

`IsPullDP` Data type: `Boolean`

Access type: Read-only

Qualifiers: [read, not\_null]

`true` if this is a pull distribution point.

`IsPXE` Data type: `Boolean`

Access type: Read-only

Qualifiers: [not\_null, read]

`true` if this distribution point is PXE enabled.

`LastStatusTime` Data type: `DateTime`

Access type: Read-only

Qualifiers: [read]

Time of the last status message.

`MessageCount` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Count of the number of messages on this distribution point.

`MessageState` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

State of the message.

| Value | Message state |
| --- | --- |
| 1 | Success |
| 2 | InProgress |
| 3 | Error |

`NALPath` Data type: `String`

Access type: Read-only

Qualifiers: [key, not\_null, read]

Distribution point NAL path.

`Name` Data type: `String`

Access type: Read-only

Qualifiers: [read]

Name of the distribution point.

`NumberErrors` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Count of the failed content installations.

`NumberInProgress` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Count of the content installations in progress.

`NumberInstalled` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Count of the installed content.

`NumberUnknown` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Count of the unknown content.

`Version` Data type: `String`

Access type: Read-only

Qualifiers: [read]

Version to which the distribution point is upgraded.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).