---
title: InventoryActionStatus Client WMI Class - Configuration Manager | Microsoft Learn
description: The InventoryActionStatus class is a client Windows Management Instrumentation (WMI) class that defines the status of an inventory action.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/inventoryactionstatus-client-wmi-class
platformId: f36ef350-fbc0-5025-525d-a69384489479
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
document_id: 43eaab82-ea8d-7582-5855-9148110e8f7c
document_version_independent_id: 94295fa2-6e7d-99b6-4fc3-a571f2e97e57
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/inventoryactionstatus-client-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/inventoryactionstatus-client-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/inventoryactionstatus-client-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/inventoryactionstatus-client-wmi-class.md
---

# InventoryActionStatus Client WMI Class - Configuration Manager

In Configuration Manager, the `InventoryActionStatus` class is a client Windows Management Instrumentation (WMI) class that defines the status of an inventory action.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class InventoryActionStatus
{
      String InventoryActionID;
      DateTime LastCycleStartedDate;
      UInt32 LastMajorReportVersion;
      UInt32 LastMinorReportVersion;
      DateTime LastReportDate;
};
```

## Methods

The `InventoryActionStatus` class does not define any methods.

## Properties

`InventoryActionID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

The inventory action ID.

`LastCycleStartedDate` Data type: `DateTime`

Access type: Read/Write

Qualifiers: None

The time when the last inventory cycle started.

`LastMajorReportVersion` Data type: `UInt32`

Access type: Read/Write

Qualifiers: None

The major version of the last major report.

`LastMinorReportVersion` Data type: `UInt32`

Access type: Read/Write

Qualifiers: None

The minor version on the last report.

`LastReportDate` Data type: `DateTime`

Access type: Read/Write

Qualifiers: None

The date and time of the last report.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Client Runtime Requirements](../../../../core/reqs/client-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Client Development Requirements](../../../../core/reqs/client-development-requirements).