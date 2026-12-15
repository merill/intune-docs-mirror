---
title: SMS_ImageUpdateHistory Class - Configuration Manager | Microsoft Learn
description: The SMS_ImageUpdateHistory Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents software update installation history of offline servicing image.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_imageupdatehistory-server-wmi-class
platformId: 6dd54c3f-3faa-53b1-5c20-b349eea7ffcd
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
document_id: d52417d7-8453-a14a-274b-09f19af4102e
document_version_independent_id: f5666c83-b5ed-5cac-3468-82669961248b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_imageupdatehistory-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_imageupdatehistory-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_imageupdatehistory-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_imageupdatehistory-server-wmi-class.md
---

# SMS_ImageUpdateHistory Class - Configuration Manager

The `SMS_ImageUpdateHistory` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents software update installation history of offline servicing image.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ImageUpdateHistory : SMS_BaseClass
{
    SInt32 FailedUpdateID;
    String ImagePackageID;
    DateTime RunDateTime;
    SInt32 ScheduleID;
    SInt32 Status;
};
```

## Methods

The `SMS_ImageUpdateHistory` class does not define any methods.

## Properties

`FailedUpdateID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

ID for software update that failed to install.

`ImagePackageID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

ID for offline servicing image.

`RunDateTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: [key]

Last run time for software update.

`ScheduleID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: [key]

ID for software update installation schedule.

`Status` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Software update installation status.

| Value | Installation status |
| --- | --- |
| 2 | Success |
| 3 | Failed |

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).