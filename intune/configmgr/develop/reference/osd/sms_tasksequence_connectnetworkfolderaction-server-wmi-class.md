---
title: SMS_TaskSequence_ConnectNetworkFolderAction Class - Configuration Manager | Microsoft Learn
description: Learn how to represent a task sequence action that makes a connection to a network share with SMS_TaskSequence_ConnectNetworkFolderAction.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_tasksequence_connectnetworkfolderaction-server-wmi-class
platformId: bb4eed30-8196-fa58-b3bb-999f3f30542d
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
document_id: 235e2161-30af-96e7-74a2-8a0c5bb460b9
document_version_independent_id: 1bf7c208-99c7-4ae0-af0f-a6399b8142b3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_tasksequence_connectnetworkfolderaction-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_tasksequence_connectnetworkfolderaction-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_tasksequence_connectnetworkfolderaction-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_tasksequence_connectnetworkfolderaction-server-wmi-class.md
---

# SMS_TaskSequence_ConnectNetworkFolderAction Class - Configuration Manager

The `SMS_TaskSequence_ConnectNetworkFolderAction` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a task sequence action that makes a connection to a network share.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_TaskSequence_ConnectNetworkFolderAction : SMS_TaskSequence_Action
{
      SMS_TaskSequence_Condition Condition;
      Boolean ContinueOnError;
      String Description;
      String DriveLetter;
      Boolean Enabled;
      String Name;
      String Password;
      String Path;
      String SupportedEnvironment;
      UInt32 Timeout;
      String Username;
};
```

## Methods

The `SMS_TaskSequence_ConnectNetworkFolderAction` class does not define any methods.

## Properties

`Condition` Data type: `SMS_TaskSequence_Condition`

Access type: Read/Write

Qualifiers: None

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`ContinueOnError` Data type: `Boolean`

Access type: Read/Write

Qualifiers: None

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`Description` Data type: `String`

Access type: Read/Write

Qualifiers: [AllowedLen("0-255")]

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`DriveLetter` Data type: `String`

Access type: Read/Write

Qualifiers: None

Drive letter to use for connection to the network share.

`Enabled` Data type: `Boolean`

Access type: Read/Write

Qualifiers: None

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: [AllowedLen("1-100")]

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`Password` Data type: `String`

Access type: Read/Write

Qualifiers: [VariableName("SMSConnectNetworkFolderPassword"), Not\_Null, Secret]

Password to use to connect to the network share.

The task sequence variable associated with this property is SMSConnectNetworkFolderPassword. For more information, see [OS deployment task sequence variables](../../../osd/understand/task-sequence-variables).

`Path` Data type: `String`

Access type: Read/Write

Qualifiers: [Not\_Null]

The path to which to connect.

`SupportedEnvironment` Data type: `String`

Access type: Read/Write

Qualifiers: [Not\_Null:ToInstance]

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`Timeout` Data type: `UInt32`

Access type: Read/Write

Qualifiers: None

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`Username` Data type: `String`

Access type: Read/Write

Qualifiers: [VariableName("SMSConnectNetworkFolderAccount"), Not\_Null]

Account that should be used to connect to the network share.

The task sequence variable associated with this property is SMSConnectNetworkFolderAccount. For more information, see [OS deployment task sequence variables](../../../osd/understand/task-sequence-variables).

## Remarks

Class qualifiers for this class include:

[CommandLine("smsnetuse.exe %SMSConnectNetworkFolderPath%"),

VariablePrefix("SMSConnectNetworkFolder"),

ActionCategory{"General,5,1"},ActionUI{"AdminUI.TaskSequenceEditor.dll", "Microsoft.ConfigurationManagement.AdminConsole.TaskSequenceEditor", "ConnectNetworkFolderControl", "TaskSequenceOptionControl"}]

For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).