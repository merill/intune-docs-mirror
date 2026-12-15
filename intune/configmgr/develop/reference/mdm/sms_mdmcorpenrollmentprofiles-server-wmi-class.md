---
title: SMS_MDMCorpEnrollmentProfiles Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class, in Configuration Manager, that represents On-premises Mobile Device Management (MDM) corporate enrollment profiles.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/sms_mdmcorpenrollmentprofiles-server-wmi-class
platformId: fd6524b0-c4c2-f78d-d00c-a20f35835eb2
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
document_id: 79ae9f3c-570b-8e93-019e-4be7eb1df8d3
document_version_independent_id: 1d7722eb-e757-6d42-bf8f-e61b01dfab11
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/sms_mdmcorpenrollmentprofiles-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/sms_mdmcorpenrollmentprofiles-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/sms_mdmcorpenrollmentprofiles-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/sms_mdmcorpenrollmentprofiles-server-wmi-class.md
---

# SMS_MDMCorpEnrollmentProfiles Class - Configuration Manager

The `SMS_MDMCorpEnrollmentProfiles` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents On-premises Mobile Device Management (MDM) corporate enrollment profiles.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_MDMCorpEnrollmentProfiles : SMS_BaseClass
{
    String ConfigurationUrl;
    DateTime CreationTime;
    String Department;
    String Description;
    UInt32 DeviceCount;
    UInt32 EnrollmentProgram;
    UInt32 IsDefault;
    UInt32 IsUserChallenge;
    DateTime ModifiedTime;
    String Name;
    UInt32 PlatformType;
    String ProfileId;
    String ProfileSettings;
    UInt32 SupervisionMode;
};

```

## Methods

The `SMS_MDMCorpEnrollmentProfiles` class does not define any methods.

## Properties

`ConfigurationUrl` Data type: `String`

Access type: Read/Write

Qualifiers: none

The configuration URL used for enrollment.

`CreationTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

The time the enrollment profile was created.

`Department` Data type: `String`

Access type: Read/Write

Qualifiers: none

Department.

`Description` Data type: `String`

Access type: Read/Write

Qualifiers: none

Description of the enrollment profile.

`DeviceCount` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

The number of devices associated with the profile.

`EnrollmentProgram` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Enrollment Program.

`IsDefault` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Is the enrollment profile the default.

`IsUserChallenge` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Profile is user challenged.

`ModifiedTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

The time the enrollment profile was modified.

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name of the enrollment profile.

`PlatformType` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Platform Type.

`ProfileId` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Enrollment profile ID.

`ProfileSettings` Data type: `String`

Access type: Read/Write

Qualifiers: none

The enrollment profile settings.

`SupervisionMode` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Profile mode is supervised or not supervised for iOS.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Secured

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).