---
title: SMS_CH_Settings Class - Configuration Manager | Microsoft Learn
description: Learn how the SMS_CH_Settings class is an SMS Provider server class, in Configuration Manager, that represents client status settings.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/status/sms_ch_settings-server-wmi-class
platformId: ceca9f48-5993-3f3d-e57a-e34eacae0670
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
document_id: e72d9313-c85a-580c-a227-7bcf1cfe3276
document_version_independent_id: 91fdda17-46ea-055d-2467-1676e79339c5
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/status/sms_ch_settings-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/status/sms_ch_settings-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/status/sms_ch_settings-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/status/sms_ch_settings-server-wmi-class.md
---

# SMS_CH_Settings Class - Configuration Manager

The `SMS_CH_Settings` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents client status settings.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_CH_Settings : SMS_BaseClass
{
    String ADRetrievingSchedule;
    UInt32 CleanUpInterval;
    UInt32 DDRInactiveInterval;
    UInt32 HWInactiveInterval;
    Boolean NeedADLastLogonTime;
    UInt32 PolicyInactiveInterval;
    UInt32 SettingsID;
    UInt32 StatusInactiveInterval;
    UInt32 SWInactiveInterval;
};
```

## Methods

The `SMS_CH_Settings` class does not define any methods.

## Properties

`ADRetrievingSchedule` Data type: `String`

Access type: Read/Write

Qualifiers: none

Schedule for how frequently the system retrieves information from Active Directory.

`CleanUpInterval` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

History clean up interval.

`DDRInactiveInterval` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Heartbeat discovery inactive interval.

`HWInactiveInterval` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Hardware inventory inactive interval.

`NeedADLastLogonTime` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

Last logged on time from Active Directory.

`PolicyInactiveInterval` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Policy request inactive interval.

`SettingsID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

Settings ID.

`StatusInactiveInterval` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Status message inactive interval.

`SWInactiveInterval` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Software inventory inactive interval.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).