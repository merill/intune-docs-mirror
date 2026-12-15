---
title: SMS_FailedImageUpdateView Class - Configuration Manager | Microsoft Learn
description: Learn how the SMS_FailedImageUpdateView Windows Management Instrumentation (WMI) class is an SMS Provider server class in Configuration Manager that represents failed software update information in offline servicing image.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_failedimageupdateview-server-wmi-class
platformId: 7e535d90-7944-ffc6-2290-d5f10ce70128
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
document_id: f43f4981-cb5c-9e73-5b70-12d66de8ce6f
document_version_independent_id: 8cbae470-8323-1dcb-acda-7406a95d38f4
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_failedimageupdateview-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_failedimageupdateview-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_failedimageupdateview-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_failedimageupdateview-server-wmi-class.md
---

# SMS_FailedImageUpdateView Class - Configuration Manager

The `SMS_FailedImageUpdateView` Windows Management Instrumentation (WMI) class is an SMS Provider server class in Configuration Manager that represents failed software update information in offline servicing image.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_FailedImageUpdateView : SMS_BaseClass
{
    SInt32 FailedImageCount;
    String Title;
    SInt32 UpdateID;
};
```

## Methods

The `SMS_FailedImageUpdateView` class doesn't define any methods.

## Properties

`FailedImageCount` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Offline image count that failed to install this update.

`Title` Data type: `String`

Access type: Read/Write

Qualifiers: none

Software update display name.

`UpdateID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: [key]

Software update local unique ID.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).