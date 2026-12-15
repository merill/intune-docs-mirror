---
title: SMS_VirtualEnvironment Classes - Configuration Manager | Microsoft Learn
description: Learn how to track the history of a request each time a request is updated using SMS_VirtualEnvironment in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_virtualenvironment-server-wmi-classes
platformId: b1b9786a-04d3-1aa4-f3e9-99a1c73863e2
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
document_id: 03d06e1e-5e99-62fa-9974-312b120d04aa
document_version_independent_id: f31329a3-d907-2ad2-9fbe-0a0ff11092f8
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_virtualenvironment-server-wmi-classes.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_virtualenvironment-server-wmi-classes
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_virtualenvironment-server-wmi-classes.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_virtualenvironment-server-wmi-classes.md
---

# SMS_VirtualEnvironment Classes - Configuration Manager

The `SMS_VirtualEnvironment` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_UserApplicationRequestHistoryItem :
{
    boolean IsReadOnly;;
    SMS_CI_LocalizedProperties LocalizedInformation[];
    uint32 NumReferringApplications;
    uint32 NumReferringDeploymentTypes;
    uint32 ReferringDeploymentTypes[];
};
```

## Methods

The `SMS_UserApplicationRequestHistoryItem` class does not define any methods.

## Properties

`IsReadOnly` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

Flag to indicate the virtual environment is read-only.

`LocalizedInformation` Data type: `SMS_CI_LocalizedProperties` Array

Access type: Read/Write

Qualifiers: [lazy]

Localized information.

`NumReferringApplications` Data type: `UInt32`

Access type: Read

Qualifiers: [read, not\_null]

The number of referring applications.

`NumReferringDeploymentTypes` Data type: `UInt32`

Access type: Read

Qualifiers: [read, not\_null]

The number of referring deployment types.

`ReferringDeploymentTypes` Data type: `UInt32` Array

Access type: Read/Write

Qualifiers: [lazy]

A list of CI\_IDs of the referring deployment types.

## Remarks

## Requirements

Each time a request is updated, an instance of this class is created to track the history of the request.

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).