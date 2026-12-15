---
title: SMS_TaskSequence_CaptureWindowsSettingsAction Class - Configuration Manager | Microsoft Learn
description: The SMS_TaskSequence_CaptureWindowsSettingsAction WMI class that represents a task sequence action that identifies the settings of the Windows operating system to capture from the target computer.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_tasksequence_capturewindowssettingsaction-server-wmi-class
platformId: 397ebe9b-affc-1d43-b504-5c5891e682a7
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
document_id: 0d4c60cb-2a40-feb8-507d-f498053d9dac
document_version_independent_id: 964510c9-887a-74d2-cc89-090e96d8bd8f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_tasksequence_capturewindowssettingsaction-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_tasksequence_capturewindowssettingsaction-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_tasksequence_capturewindowssettingsaction-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_tasksequence_capturewindowssettingsaction-server-wmi-class.md
---

# SMS_TaskSequence_CaptureWindowsSettingsAction Class - Configuration Manager

The `SMS_TaskSequence_CaptureWindowsSettingsAction` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a task sequence action that identifies the settings of the Windows operating system to capture from the target computer.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_TaskSequence_CaptureWindowsSettingsAction : SMS_TaskSequence_Action
{
      SMS_TaskSequence_Condition Condition;
      Boolean ContinueOnError;
      String Description;
      Boolean Enabled;
      Boolean MigrateComputerName;
      Boolean MigrateRegistrationInfo;
      Boolean MigrateTimeZone;
      String Name;
      String SupportedEnvironment;
      UInt32 Timeout;
};
```

## Methods

The `SMS_TaskSequence_CaptureWindowsSettingsAction` class does not define any methods.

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

`Enabled` Data type: `Boolean`

Access type: Read/Write

Qualifiers: None

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`MigrateComputerName` Data type: `Boolean`

Access type: Read/Write

Qualifiers: [not\_null, VariableName("OSDMigrateComputerName")]

`true` (default) to migrate the computer name.

The task sequence variable associated with this property is OSDMigrateComputerName. For more information, see [OS deployment task sequence variables](../../../osd/understand/task-sequence-variables).

`MigrateRegistrationInfo` Data type: `Boolean`

Access type: Read/Write

Qualifiers: [not\_null, VariableName("OSDMigrateRegistrationInfo")]

`true` (default) to migrate information about the registered owner or organization.

The task sequence variable associated with this property is OSDMigrateRegistrationInfo. For more information, see [OS deployment task sequence variables](../../../osd/understand/task-sequence-variables).

`MigrateTimeZone` Data type: `Boolean`

Access type: Read/Write

Qualifiers: [not\_null, VariableName("OSDMigrateTimeZone")]

`true` (default) to migrate information about the time zone.

The task sequence variable associated with this property is OSDMigrateTimeZone. For more information, see [OS deployment task sequence variables](../../../osd/understand/task-sequence-variables).

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: [AllowedLen("1-100")]

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`SupportedEnvironment` Data type: `String`

Access type: Read/Write

Qualifiers: [Not\_Null:ToInstance]

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

`Timeout` Data type: `UInt32`

Access type: Read/Write

Qualifiers: None

See [SMS_TaskSequence_Action Server WMI Class](sms_tasksequence_action-server-wmi-class).

## Remarks

Class qualifiers for this class include:

[CommandLine("osdwinsettings.exe /capture /name:%%OSDMigrateComputerName%% /reginfo:%%OSDMigrateRegistrationInfo%% /timezone:%%OSDMigrateTimeZone%%"),

ActionCategory{"Settings,2,7"},ActionUI{"AdminUI.TaskSequenceEditor.dll", "Microsoft.ConfigurationManagement.AdminConsole.TaskSequenceEditor", "CaptureWindowsSettingsControl", "TaskSequenceOptionControl"}]

For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).