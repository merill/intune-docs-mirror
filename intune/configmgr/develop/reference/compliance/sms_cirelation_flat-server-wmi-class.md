---
title: SMS_CIRelation_Flat Class - Configuration Manager | Microsoft Learn
description: The SMS_CIRelation_Flat Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that provides a flat list of relationship information for directly or indirectly related configuration items.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/compliance/sms_cirelation_flat-server-wmi-class
platformId: 251c0187-c054-0c55-8c86-43c11196013e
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
document_id: f5a57529-6dfd-9124-4ccd-8435dc85317e
document_version_independent_id: 9ef49a8c-d1b3-20de-ae10-dcbbdd967f84
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/compliance/sms_cirelation_flat-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/compliance/sms_cirelation_flat-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/compliance/sms_cirelation_flat-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/compliance/sms_cirelation_flat-server-wmi-class.md
---

# SMS_CIRelation_Flat Class - Configuration Manager

The `SMS_CIRelation_Flat` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that provides a flat list of relationship information for directly or indirectly related configuration items.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_CIRelation_Flat : SMS_BaseClass
{
    UInt32 FromCIID;
    Boolean IsVersionSpecific;
    UInt32 Level;
    UInt32 RelationType;
    UInt32 ToCIID;
};
```

## Methods

The `SMS_CIRelation_Flat` class does not define any methods.

## Properties

`FromCIID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

[SMS_CIRelation Server WMI Class](../sum/sms_cirelation-server-wmi-class)

`IsVersionSpecific` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

[SMS_CIRelation Server WMI Class](../sum/sms_cirelation-server-wmi-class)

`Level` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Level represents the depth of the relationships between configuration items. A direct relationship to the configuration item is 1 and an indirect relationship can be 2 or higher.

`RelationType` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

[SMS_CIRelation Server WMI Class](../sum/sms_cirelation-server-wmi-class)

`ToCIID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

[SMS_CIRelation Server WMI Class](../sum/sms_cirelation-server-wmi-class)

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).