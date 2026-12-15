---
title: SMS_BigGreenButtonConfig Class - Configuration Manager | Microsoft Learn
description: Learn how to stop clients from connecting to the client notification server with SMS_BigGreenButtonConfig.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/config/sms_biggreenbuttonconfig-server-wmi-class
platformId: 6f673bbc-c086-ba84-d2d7-d8373497180d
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
document_id: 3a8e542a-82e8-a67b-67d0-e8052b572073
document_version_independent_id: fee3f4bd-e369-864a-102c-bd398bd25b15
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/config/sms_biggreenbuttonconfig-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/config/sms_biggreenbuttonconfig-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/config/sms_biggreenbuttonconfig-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/config/sms_biggreenbuttonconfig-server-wmi-class.md
---

# SMS_BigGreenButtonConfig Class - Configuration Manager

The `SMS_BigGreenButtonConfig` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that can stop clients from connecting to the client notification server (a hidden role, co-located with management point).

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_BigGreenButtonConfig : SMS_ClientAgentConfig_BaseClass
{
    UInt32 AgentID;
    Boolean EnableClientNotification;
};
```

## Methods

The `SMS_BigGreenButtonConfig` class doesn't define any methods.

## Properties

`AgentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, read]

Identifies the client agent component. The BigGreenButton Agent ID is 18.

`EnableClientNotification` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`false` to stop clients from connecting to the client notification server (a hidden role, co-located with management point). No active connections are established between the clients and the client notification server. The default value is `true`.

This setting is part of the client infrastructure and turned on by default. This value would likely only be changed to troubleshoot a significant performance issue.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).