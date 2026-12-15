---
title: SMS_TaskSequence_VariableConditionExpression Class - Configuration Manager | Microsoft Learn
description: The SMS_TaskSequence_VariableConditionExpression WMI class is an SMS Provider server class, in Configuration Manager, that represents a condition expression to check for the existence of a variable.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_tasksequence_variableconditionexpression-server-wmi-class
platformId: 97f6f1a2-891b-cd71-dcfe-3c88534a1e5e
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
document_id: 3c9d7443-61f3-c4d7-ccd1-753d06b05590
document_version_independent_id: 74047f38-5306-95d3-3e8d-5bcd5d12935f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_tasksequence_variableconditionexpression-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_tasksequence_variableconditionexpression-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_tasksequence_variableconditionexpression-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_tasksequence_variableconditionexpression-server-wmi-class.md
---

# SMS_TaskSequence_VariableConditionExpression Class - Configuration Manager

The `SMS_TaskSequence_VariableConditionExpression` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a condition expression to check for the existence of a variable and, optionally, compare the variable to a specific value.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_TaskSequence_VariableConditionExpression : SMS_TaskSequence_ConditionExpression
{
      String Operator;
      String Value;
      String Variable;
};
```

## Methods

The `SMS_TaskSequence_VariableConditionExpression` class does not define any methods.

## Properties

`Operator` Data type: `String`

Access type: Read/Write

Qualifiers: [Not\_Null]

Operator to use in the verification. Possible values are:

- exists
- notExists
- equals
- notEquals
- less
- lessEqual
- greater
- greaterEqual

    `Value` Data type: `String`

    Access type: Read/Write

    Qualifiers: None

    Optional value to which the variable can be compared.

    `Variable` Data type: `String`

    Access type: Read/Write

    Qualifiers: [Not\_Null]

    The name of the variable to verify.

## Remarks

There are no class qualifiers for this class. For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

This condition expression is used to test the value of a task sequence variable. For example, to perform a step only if the task sequence is not running under Windows PE, you would set the following:

`Variable` - \_SMSTSInWinPE.

`Operator` - equals

`Value` - false

For more information, see [OS deployment task sequence variables](../../../osd/understand/task-sequence-variables).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).