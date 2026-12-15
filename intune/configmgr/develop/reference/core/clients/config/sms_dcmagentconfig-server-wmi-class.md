---
title: SMS_DCMAgentConfig Class - Configuration Manager | Microsoft Learn
description: Learn how the SMS_DCMAgentConfig Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that specifies how client computers retrieve compliance settings.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/config/sms_dcmagentconfig-server-wmi-class
platformId: ea5ccf3f-ddaf-d943-e544-3dc63a070957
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
document_id: 21c8c5d8-374e-7e1b-92e5-ded52a1f9b68
document_version_independent_id: a320ae96-e4cc-7237-e731-a333fdda7a0a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/config/sms_dcmagentconfig-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/config/sms_dcmagentconfig-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/config/sms_dcmagentconfig-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/config/sms_dcmagentconfig-server-wmi-class.md
---

# SMS_DCMAgentConfig Class - Configuration Manager

The `SMS_DCMAgentConfig` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that specifies how client computers retrieve compliance settings.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_DCMAgentConfig : SMS_ClientAgentConfig_BaseClass
{
    UInt32 AgentID;
    Boolean Enabled;
    Boolean EnableUserStateManagement;
    UInt32 PerProviderTimeout;
    UInt32 PerScanDefaultPriority;
    UInt32 PerScanTimeout;
    UInt32 PerScanTTL;
};
```

## Methods

The `SMS_DCMAgentConfig` class doesn't define any methods.

## Properties

`AgentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, read]

Identifies the client agent component. The Settings Management Agent identifier is 1.

`Enabled` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if the agent is enabled.

`EnabledUserStateManagement` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` to enable user state management.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

`PerProviderTimeout` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Indicated the timeout value for accessing the provider.

`PerScanDefaultPriority` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Priority of the Settings Management evaluation job. Possible values are:

| Value | Settings scan priority |
| --- | --- |
| priIdle | Idle |
| priNormal | Normal (recommended) |
| priHigh | High |
| priForeground | Foreground |

`PerScanTimeout` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Time after which an in-progress Settings Management evaluation will be canceled.

This property is deprecated.

`PerScanTTL` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Time to live (TTL) for the baseline evaluation result. If a baseline is evaluated and then quickly evaluated again, the second evaluation may be ignored depending TTL value.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).