---
title: SMS_PowerAgentConfig Class - Configuration Manager | Microsoft Learn
description: The SMS_PowerAgentConfig Windows Management Instrumentation class is an SMS Provider server class, in Configuration Manager, that specifies power management settings on client computers.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/config/sms_poweragentconfig-server-wmi-class
platformId: def8b24f-a741-b9bc-e8fb-649b5c512a9e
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
document_id: a7d113ca-fec6-5ddf-d740-4ee010b3efbb
document_version_independent_id: e531741c-7bb2-de27-6841-fdfa2a78ab7b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/config/sms_poweragentconfig-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/config/sms_poweragentconfig-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/config/sms_poweragentconfig-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/config/sms_poweragentconfig-server-wmi-class.md
---

# SMS_PowerAgentConfig Class - Configuration Manager

The `SMS_PowerAgentConfig` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that specifies power management settings on client computers.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_PowerAgentConfig : SMS_ClientAgentConfig_BaseClass
{
    UInt32 AgentID;
    Boolean AllowUserToOptOutFromPowerPlan;
    Boolean Enabled;
    Boolean EnableP2PWakeupSolution; (obsolete in SP1)
    Boolean EnableWakeupProxy;
    Boolean EnableUserIdleMonitoring;
    UInt32 MaxCPU;
    UInt32 MaxMachinesPerManager;
    UInt32 MinimumServersNeeded;
    UInt32 NumOfDaysToKeep;
    UInt32 NumOfMonthsToKeep;
    UInt32 Port;
    UInt32 WakeupProxyDirectAccessPrefixList;
    UInt32 WakeupProxyFirewallFlags;
    UInt32 WolPort;
};
```

## Methods

The `SMS_PowerAgentConfig` class does not define any methods.

## Properties

`AgentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, read]

Identifies the client agent component. The Power Management Agent ID is 18.

`AllowUserToOptOutFromPowerPlan` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` to allow users to exclude their device from power management.

`Enabled` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if the agent is enabled.

`EnableP2PWakeupSolution` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

This method/property has been removed or deprecated in Configuration Manager SP1.

`EnableWakeupProxy` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

EnableWakeupProxy.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

`EnableUserIdleMonitoring` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if user idle status needs to be monitored. The default value is `true`.

`MaxCPU` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Reserved for future use.

`MaxMachinesPerManager` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Reserved for future use.

`MinimumServersNeeded` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Reserved for future use.

`NumOfDaysToKeep` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Maximum number of days that power data will be kept on the client computer. The default value is 31.

`NumOfMonthsToKeep` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Maximum number of months that power data will be kept on the client computer. The default value is 13.

`Port` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Reserved for future use.

`WakeupProxyDirectAccessPrefixList` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

WakeupProxyDirectAccessPrefixList.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

`WakeupProxyFirewallFlags` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

WakeupProxyFirewallFlags.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

`WolPort` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Reserved for future use.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).