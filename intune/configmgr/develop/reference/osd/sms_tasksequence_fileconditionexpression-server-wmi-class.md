---
title: SMS_TaskSequence_FileConditionExpression Class - Configuration Manager | Microsoft Learn
description: Learn how to use the SMS_TaskSequence_FileConditionExpression class to represent a condition expression to check for the existence of a file and its creation time.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_tasksequence_fileconditionexpression-server-wmi-class
platformId: fdab61bc-51d0-764e-808b-5d23bf998f20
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
document_id: 2af492f9-c191-1f15-be66-f1c87ad809fb
document_version_independent_id: 59bbb6aa-acd9-62e6-df42-f79d9f552abc
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_tasksequence_fileconditionexpression-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_tasksequence_fileconditionexpression-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_tasksequence_fileconditionexpression-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_tasksequence_fileconditionexpression-server-wmi-class.md
---

# SMS_TaskSequence_FileConditionExpression Class - Configuration Manager

The `SMS_TaskSequence_FileConditionExpression` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a condition expression to check for the existence of a file and its creation time.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_TaskSequence_FileConditionExpression : SMS_TaskSequence_ConditionExpression
{
      DateTime DateTime;
      String DateTimeOperator;
      String Path;
      String Version;
      String VersionOperator;
};
```

## Methods

The `SMS_TaskSequence_FileConditionExpression` class does not define any methods.

## Properties

`DateTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: None

The date and time used to evaluate the target computer for a specific, user-specified timestamp on a file.

The timestamp that is displayed in the Configuration Manager console is the local time on the computer running the Configuration Manager console. The timestamp is converted to Coordinated Universal Time (UTC). The comparison on the target computer uses the UTC timestamp so that time zones and daylight savings time do not affect the comparison.

`DateTimeOperator` Data type: `String`

Access type: Read/Write

Qualifiers: None

The date and time operator. Possible values are:

- equals
- notEquals
- less
- lessEqual
- greater
- greaterEqual

    `Path` Data type: `String`

    Access type: Read/Write

    Qualifiers: [Not\_Null]

    The path on the target computer for the file that is being verified. The path can contain embedded task sequence and system environment variables, for example, %*windir*%\notepad.exe.

    `Version` Data type: `String`

    Access type: Read/Write

    Qualifiers: None

    Value used to evaluate the target computer for a specific, user-specified version of a file.

    `VersionOperator` Data type: `String`

    Access type: Read/Write

    Qualifiers: None

    The version operator. Possible values are:
- equals
- notEquals
- less
- lessEqual
- greater
- greaterEqual

## Remarks

There are no class qualifiers for this class. For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).