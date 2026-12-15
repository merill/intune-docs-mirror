---
title: SMS_ConfigurationItemSettingReference Class - Configuration Manager | Microsoft Learn
description: Provides the rule relationship to the settings that are referenced from different configuration items.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/compliance/sms_configurationitemsettingreference-server-wmi-class
platformId: 0bc72e35-73d5-9144-b265-1026e87a5c24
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
document_id: 9d150f19-6ced-54c1-5542-e392d8c3e2f1
document_version_independent_id: 9d75b17a-f035-01bf-1321-0aae06fd3087
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/compliance/sms_configurationitemsettingreference-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/compliance/sms_configurationitemsettingreference-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/compliance/sms_configurationitemsettingreference-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/compliance/sms_configurationitemsettingreference-server-wmi-class.md
---

# SMS_ConfigurationItemSettingReference Class - Configuration Manager

The `SMS_ConfigurationItemSettingReference` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that provides the rule relationship to the settings that are referenced from different configuration items.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ConfigurationItemSettingReference : SMS_BaseClass
{
    UInt32 CI_ID;
    Boolean IsBroken;
    UInt32 Rule_ID;
    UInt32 Setting_ID;
    String SettingName;
};
```

## Methods

The `SMS_ConfigurationItemSettingReference` class does not define any methods.

## Properties

`CI_ID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

[SMS_ConfigurationItemLatestBaseClass Server WMI Class](sms_configurationitemlatestbaseclass-server-wmi-class)

`IsBroken` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

[SMS_ConfigurationItem Server WMI Class](sms_configurationitem-server-wmi-class)

`Rule_ID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

[SMS_ConfigurationItemRules Server WMI Class](sms_configurationitemrules-server-wmi-class)

`Setting_ID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

See [SMS_ConfigurationItemSettings Server WMI Class](sms_configurationitemsettings-server-wmi-class).

`SettingName` Data type: `String`

Access type: Read/Write

Qualifiers: none

See [SMS_ConfigurationItemSettings Server WMI Class](sms_configurationitemsettings-server-wmi-class).

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).