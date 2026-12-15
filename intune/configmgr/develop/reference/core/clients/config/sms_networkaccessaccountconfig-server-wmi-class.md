---
title: SMS_NetworkAccessAccountConfig Class - Configuration Manager | Microsoft Learn
description: Learn how to represent a computer or domain account used to access files on a Configuration Manager site system.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/config/sms_networkaccessaccountconfig-server-wmi-class
platformId: ff78446a-7fbf-2d90-d90a-88cc242d52b9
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
document_id: 35c2f5ad-35bd-772f-ecbd-362270e396b7
document_version_independent_id: ea7a382b-05c6-689d-95aa-959e7ea6168c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/config/sms_networkaccessaccountconfig-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/config/sms_networkaccessaccountconfig-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/config/sms_networkaccessaccountconfig-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/config/sms_networkaccessaccountconfig-server-wmi-class.md
---

# SMS_NetworkAccessAccountConfig Class - Configuration Manager

The `SMS_NetworkAccessAccountConfig` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a computer or domain account used to access files on a Configuration Manager site system.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_NetworkAccessAccountConfig : SMS_ClientAgentConfig_BaseClass
{
    UInt32 AgentID;
    Boolean SendToAllClients;
    String Username;
};
```

## Methods

The `SMS_NetworkAccessAccountConfig` class does not define any methods.

## Properties

`AgentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, read]

Identifies the client agent component. The Network Access Account Configuration Agent ID is 7.

`SendToAllClients` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

This property is no longer used in Configuration Manager.

`Username` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name of the user, including the domain name (domain\username).

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).