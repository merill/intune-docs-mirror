---
title: SMS_G_System_LastSoftwareScan Class - Configuration Manager | Microsoft Learn
description: The SMS_G_System_LastSoftwareScan WMI class is an SMS Provider server class that represents information about the most recent software inventory scan on the client computer.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/manage/sms_g_system_lastsoftwarescan-server-wmi-class
platformId: 726527f0-ccdb-0361-f957-e1a6cd87f55d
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
document_id: b3bf69c4-a6a7-d952-080a-c8ddc453673b
document_version_independent_id: f7164b14-e597-3f2e-1718-ca223aef72c9
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/manage/sms_g_system_lastsoftwarescan-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/manage/sms_g_system_lastsoftwarescan-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/manage/sms_g_system_lastsoftwarescan-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/manage/sms_g_system_lastsoftwarescan-server-wmi-class.md
---

# SMS_G_System_LastSoftwareScan Class - Configuration Manager

The `SMS_G_System_LastSoftwareScan` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents information about the most recent software inventory scan on the client computer.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_G_System_LastSoftwareScan : SMS_G_System
{
     UInt32 ResourceID;
     DateTime LastScanDate;
     UInt32 LastScanOpcode;
     DateTime LastCollectedFileScanDate;
};
```

## Methods

The `SMS_G_System_LastSoftwareScan` class does not define any methods.

## Properties

`ResourceID` Data type: **UInt32**

Access type: Read/Write

Qualifiers: [key]

See [SMS_G_System Server WMI Class](sms_g_system-server-wmi-class).

`LastCollectedFileScanDate` Data type: **DateTime**

Access type: Read/Write

Qualifiers: None

The date and time of the last scan for collected files.

`LastScanDate` Data type: **DateTime**

Access type: Read/Write

Qualifiers: None

Date and time of the most recent Configuration Manager software inventory scan.

`LastScanOpcode` Data type: **UInt32**

Access type: Read/Write

Qualifiers: None

Not used.

## Remarks

Class qualifiers for this class include:

- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../../../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).