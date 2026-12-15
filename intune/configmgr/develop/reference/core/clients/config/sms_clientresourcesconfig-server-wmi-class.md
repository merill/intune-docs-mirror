---
title: SMS_ClientResourcesConfig Class - Configuration Manager | Microsoft Learn
description: Learn how to represent the settings and properties used by the client agent using SMS_ClientResourcesConfig.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/config/sms_clientresourcesconfig-server-wmi-class
platformId: 404eac9b-111a-b961-2ba1-516900121375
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
document_id: bf69b188-6766-db56-a3e6-3c06afa05f4d
document_version_independent_id: e981fd3a-c32d-2db3-d110-50385a95e6be
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/config/sms_clientresourcesconfig-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/config/sms_clientresourcesconfig-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/config/sms_clientresourcesconfig-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/config/sms_clientresourcesconfig-server-wmi-class.md
---

# SMS_ClientResourcesConfig Class - Configuration Manager

The `SMS_ClientResourcesConfig` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the settings and properties used by the client agent.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ClientResourcesConfig : SMS_ClientAgentConfig_BaseClass
{
    UInt32 AgentID;
    Boolean DisableGlobalRandomization;
};
```

## Methods

The `SMS_ClientResourcesConfig` class does not define any methods.

## Properties

`AgentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, read]

Identifies the client agent component. The SMS\_ClientResourcesConfig Agent ID is 25.

`DisableGlobalRandomization` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` disables global randomization.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).