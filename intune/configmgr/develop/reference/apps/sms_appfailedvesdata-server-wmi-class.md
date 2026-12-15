---
title: SMS_AppFailedVEsData Class - Configuration Manager | Microsoft Learn
description: The SMS_AppFailedVEsData Windows Management Instrumentation (WMI) class is an SMS Provider server class in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_appfailedvesdata-server-wmi-class
platformId: e7ce094d-2c7d-98dc-136d-7b049d749cd2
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
document_id: 09a85184-ce52-7e5d-7d67-4af95329fe68
document_version_independent_id: 1c3b22b4-bc23-1275-d7c6-69bb36a94f5c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_appfailedvesdata-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_appfailedvesdata-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_appfailedvesdata-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_appfailedvesdata-server-wmi-class.md
---

# SMS_AppFailedVEsData Class - Configuration Manager

The `SMS_AppFailedVEsData` Windows Management Instrumentation (WMI) class is an SMS Provider server class in Configuration Manager.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_AppFailedVEsData : SMS_BaseClass
{
    UInt32 AssignmentID;
    String AssignmentUniqueID;
    String CollectionID;
    UInt32 ComplianceState;
    UInt32 DTCI;
    UInt64 DTResultID;
    UInt32 EnforcementState;
    UInt32 ErrorValue;
    String MachineName;
    String UserName;
    String VEDisplayName;
};
```

## Methods

The `SMS_AppFailedVEsData` class does not define any methods.

## Properties

`AssignmentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

AssignmentID

`AssignmentUniqueID` Data type: `String`

Access type: Read-only

Qualifiers: [not\_null, read]

AssignmentUniqueID

`CollectionID` Data type: `String`

Access type: Read-only

Qualifiers: [key, not\_null, read]

CollectionID

`ComplianceState` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

ComplianceState

`DTCI` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, not\_null, read]

DTCI

`DTResultID` Data type: `UInt64`

Access type: Read-only

Qualifiers: [not\_null, read]

DTResultID

`EnforcementState` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

EnforcementState

`ErrorValue` Data type: `UInt32`

Access type: Read-only

Qualifiers: [read]

ErrorValue

`MachineName` Data type: `String`

Access type: Read-only

Qualifiers: [key, not\_null, read]

MachineName

`UserName` Data type: `String`

Access type: Read-only

Qualifiers: [key, not\_null, read]

UserName

`VEDisplayName` Data type: `String`

Access type: Read-only

Qualifiers: [key, not\_null, read]

VEDisplayName

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).