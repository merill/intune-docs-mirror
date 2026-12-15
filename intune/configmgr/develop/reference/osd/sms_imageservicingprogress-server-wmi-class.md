---
title: SMS_ImageServicingProgress Class - Configuration Manager | Microsoft Learn
description: The SMS_ImageServicingProgress WMI class is an SMS Provider server class that represents software update installation status in offline servicing image.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_imageservicingprogress-server-wmi-class
platformId: 5045bbb0-d19c-09c6-e8cf-9a57ed944653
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
document_id: 42a292e2-fbd4-6c2f-5a17-f5845458bc96
document_version_independent_id: 1f9afff7-38fd-443e-411a-997b7a62cf63
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_imageservicingprogress-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_imageservicingprogress-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_imageservicingprogress-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_imageservicingprogress-server-wmi-class.md
---

# SMS_ImageServicingProgress Class - Configuration Manager

The `SMS_ImageServicingProgress` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents software update installation status in offline servicing image.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ImageServicingProgress : SMS_BaseClass
{
    SInt32 FailedUpdateID;
    String ImagePackageID;
    DateTime RunDateTime;
    SInt32 ScheduleID;
    SInt32 Status;
    SInt32 Win32ErrorCode;
};
```

## Methods

The `SMS_ImageServicingProgress` class does not define any methods.

## Properties

`FailedUpdateID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Failed software update local unique ID.

`ImagePackageID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Package ID of the image applied to the target computer.

`RunDateTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

Last run time of software update.

`ScheduleID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: [key]

Schedule ID for software update installation.

`Status` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Status for software update installation.

| Value | Installation status |
| --- | --- |
| 1 | Running |
| 2 | Success |
| 3 | Failed |

`Win32ErrorCode` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Win32 error code for software update installation.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).