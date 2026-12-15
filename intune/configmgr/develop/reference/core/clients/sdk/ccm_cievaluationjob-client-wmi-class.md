---
title: CCM_CIEvaluationJob Class - Configuration Manager | Microsoft Learn
description: The CCM_CIEvaluationJob Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a configuration item evaluation job.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/ccm_cievaluationjob-client-wmi-class
platformId: ee0590d8-3d48-8de4-b6ca-4331004245f5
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
document_id: 8f30ed0e-5eb7-f5f5-f750-b0fbe81f3c68
document_version_independent_id: b2fca4e7-5157-524a-27e3-ee081b51767f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/ccm_cievaluationjob-client-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/ccm_cievaluationjob-client-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/ccm_cievaluationjob-client-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/ccm_cievaluationjob-client-wmi-class.md
---

# CCM_CIEvaluationJob Class - Configuration Manager

The `CCM_CIEvaluationJob` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a configuration item evaluation job.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class CCM_CIEvaluationJob :
{
    String CIAgentJobId;
    UInt32 ErrorCode;
    String Id;
    Boolean IsMachineTarget;
    Boolean IsRebootRequired;
    String JobState;
    DateTime LastModifiedTime;
    String OwnerSID;
    String Type;
    String UserSID;
};
```

## Methods

The `CCM_CIEvaluationJob` class doesn't define any methods.

## Properties

`CIAgentJobId` Data type: `String`

Access type: Read/Write

Qualifiers: none

CI agent job identifier.

`ErrorCode` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Error code.

`Id` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Identifier.

`IsMachineTarget` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if this is a device targeted application.

`IsRebootRequired` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if a reboot is required.

`JobState` Data type: `String`

Access type: Read/Write

Qualifiers: [values]

Job state. Possible values are:

| Value |
| --- |
| Idle |
| Evaluating |
| Success |
| Error |
| CanceledOrDeleted |

`LastModifiedTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

Last modified time.

`OwnerSID` Data type: `String`

Access type: Read/Write

Qualifiers: none

Owner identifier (SID).

`Type` Data type: `String`

Access type: Read/Write

Qualifiers: [valuemap]

Job type. Possible values are:

| Value |
| --- |
| DesiredConfiguration |
| ApplicationManagement |
| SoftwareUpdates |

`UserSID` Data type: `String`

Access type: Read/Write

Qualifiers: none

User identifier (SID).

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).