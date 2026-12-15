---
title: SMS_InventoryReportClass Class - Configuration Manager | Microsoft Learn
description: The SMS_InventoryReportClass WMI class is an SMS Provider server class embedded in SMS_InventoryReport that represents the classes that are enabled to be collected in this inventory report.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/manage/sms_inventoryreportclass-server-wmi-class
platformId: 55e41b85-1493-c42f-90fe-474fdcf55009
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
document_id: 8327ce1b-43ac-33a6-da37-198c2ae453c3
document_version_independent_id: 7356868e-553e-7e37-fbe0-d1ac1f213929
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/manage/sms_inventoryreportclass-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/manage/sms_inventoryreportclass-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/manage/sms_inventoryreportclass-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/manage/sms_inventoryreportclass-server-wmi-class.md
---

# SMS_InventoryReportClass Class - Configuration Manager

The `SMS_InventoryReportClass` Windows Management Instrumentation (WMI) class is an SMS Provider server class embedded in `SMS_InventoryReport` that represents the classes that are enabled to be collected in this inventory report.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_InventoryReportClass :
{
    String Filter;
    String ReportProperties[];
    String SMSClassID;
    UInt32 Timeout;
};
```

## Methods

The `SMS_InventoryReportClass` class doesn't define any methods.

## Properties

`Filter` Data type: `String`

Access type: Read/Write

Qualifiers: none

Reserved for future use.

`ReportProperties` Data type: `String Array`

Access type: Read/Write

Qualifiers: none

The property name in this class to collect.

`SMSClassID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

The class ID that uniquely identifies this class.

`Timeout` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [not\_null]

The timeout for the query.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).