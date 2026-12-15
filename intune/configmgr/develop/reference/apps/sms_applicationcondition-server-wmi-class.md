---
title: SMS_ApplicationCondition Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class that represents relationships between global conditions and applications.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_applicationcondition-server-wmi-class
platformId: 6bf4e8cb-7fba-9266-ec9c-67971cab7991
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
document_id: f14bde92-d77d-008d-1936-8f0828dbeb5c
document_version_independent_id: 0c0835d5-e7d4-2918-d59c-3c794ab5739b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_applicationcondition-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_applicationcondition-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_applicationcondition-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_applicationcondition-server-wmi-class.md
---

# SMS_ApplicationCondition Class - Configuration Manager

The `SMS_ApplicationCondition` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents relationships between global conditions and applications.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ApplicationCondition : SMS_BaseClass
{
    String ApplicationGUID;
    String ConditionDisplayName;
    UInt32 ConditionID;
    String ConditionModelName;
};
```

## Methods

The `SMS_ApplicationCondition` class does not define any methods.

## Properties

`ApplicationGUID` Data type: `String`

Access type: Read-only

Qualifiers: [not\_null, read]

Unique identifier of the application.

`ConditionDisplayName` Data type: `String`

Access type: Read-only

Qualifiers: [read]

Condition display name.

`ConditionID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Identifier of the application condition.

`ConditionModelName` Data type: `String`

Access type: Read-only

Qualifiers: [not\_null, read]

Model name of the condition.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).