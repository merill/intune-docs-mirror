---
title: SMS_ImageServicingSchedule Class - Configuration Manager | Microsoft Learn
description: Learn about the simplified syntax, methods, properties, and requirements of the SMS_ImageServicingSchedule server class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_imageservicingschedule-server-wmi-class
platformId: e24e63cd-ed57-6325-94cc-8790659fb2ca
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
document_id: 07719c5f-62b5-82b1-cb71-1b94c82ac09d
document_version_independent_id: 87adf810-6481-ffde-2101-59baa24f5d11
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_imageservicingschedule-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_imageservicingschedule-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_imageservicingschedule-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_imageservicingschedule-server-wmi-class.md
---

# SMS_ImageServicingSchedule Class - Configuration Manager

The `SMS_ImageServicingSchedule` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents schedule details for offline servicing image.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ImageServicingSchedule : SMS_BaseClass
{
    SInt32 Action;
    Boolean ContinueOnError;
    String Description;
    DateTime LastRunDateTime;
    String Name;
    String Schedule;
    SInt32 ScheduleID;
    SInt32 State;
    Boolean UpdateDP;
};
```

## Methods

The `SMS_ImageServicingSchedule` class does not define any methods.

## Properties

`Action` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Action for software update.

| Value | Update action |
| --- | --- |
| 0 | None. |
| 1 | Install software update immediately. |
| 2 | Cancel software update installation. |

`ContinueOnError` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` to continue to apply software updates to the image when an error occurs. The default value is `false`.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

`Description` Data type: `String`

Access type: Read/Write

Qualifiers: none

Description for software update installation schedule.

`LastRunDateTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

Last run time for software update installation.

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name for software update installation schedule.

`Schedule` Data type: `String`

Access type: Read/Write

Qualifiers: none

Schedule for software update installation schedule.

`ScheduleID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: [key]

ID for software update installation schedule.

`State` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

State for software update installation at this scheduled time.

| Value | Installation state |
| --- | --- |
| 0 | None |
| 1 | Scheduled |
| 2 | Running |
| 3 | Succeeded |
| 4 | Failed |

`UpdateDP` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`True` to specify whether to update distribution points with the image after the software updates are successfully applied. The image might not be available until the image distribution is complete.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).