---
title: SMS_ImageUpdateStatus Class - Configuration Manager | Microsoft Learn
description: The SMS_ImageUpdateStatus Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents software update installation status of offline servicing image.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_imageupdatestatus-server-wmi-class
platformId: 63843b30-aeae-44cc-490d-a749b42b34b3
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
document_id: 857021a0-0e7c-e0ac-b396-3421bd6df139
document_version_independent_id: 226f9706-7b94-2d7c-f4dc-603fbf95adfb
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_imageupdatestatus-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_imageupdatestatus-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_imageupdatestatus-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_imageupdatestatus-server-wmi-class.md
---

# SMS_ImageUpdateStatus Class - Configuration Manager

The `SMS_ImageUpdateStatus` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents software update installation status of offline servicing image.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ImageUpdateStatus : SMS_BaseClass
{
    DateTime AppliedDateTime;
    SInt32 ImageIndex;
    String ImagePackageID;
    SInt32 UpdateID;
    SInt32 UpdateInstallationStatus;
    SInt32 UpdateStatus;
    String UpdateTitle;
};
```

## Methods

The `SMS_ImageUpdateStatus` class does not define any methods.

## Properties

`AppliedDateTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

Software update installation date.

`ImageIndex` Data type: `SInt32`

Access type: Read/Write

Qualifiers: [key]

Index for offline servicing image.

`ImagePackageID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

ID for offline servicing image.

`UpdateID` Data type: `SInt32`

Access type: Read/Write

Qualifiers: [key]

ID for software update in offline servicing image.

`UpdateInstallationStatus` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Error code for software update installation.

`UpdateStatus` Data type: `SInt32`

Access type: Read/Write

Qualifiers: none

Applicability state for software update.

| Value | Update status |
| --- | --- |
| 0 | Unknown |
| 1 | Not Required |
| 2 | Installed |
| 3 | Applicable |
| 4 | Applicability check not supported |
| 5 | Installed applicability check not supported |

`UpdateTitle` Data type: `String`

Access type: Read/Write

Qualifiers: none

Display name for software update.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).