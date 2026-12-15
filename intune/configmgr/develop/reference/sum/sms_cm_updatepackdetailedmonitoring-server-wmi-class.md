---
title: SMS_CM_UpdatePackDetailedMonitoring Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class, in Configuration Manager. It is used to get the detailed update package installation status per site.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/sms_cm_updatepackdetailedmonitoring-server-wmi-class
platformId: bd8b8e02-a3fb-27d4-5de8-4785621aa84f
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
document_id: 4c14bb37-aeff-3ba3-660a-e49d12e7706e
document_version_independent_id: 1486c533-8564-c9fe-16cd-57e18a9b13b2
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/sms_cm_updatepackdetailedmonitoring-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/sms_cm_updatepackdetailedmonitoring-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/sms_cm_updatepackdetailedmonitoring-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/sms_cm_updatepackdetailedmonitoring-server-wmi-class.md
---

# SMS_CM_UpdatePackDetailedMonitoring Class - Configuration Manager

The `SMS_CM_UpdatePackDetailedMonitoring` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that is used get the detailed update package installation status per site.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_CM_UpdatePackDetailedMonitoring: SMS_BaseClass  
{  
    SInt32 Applicable;  
    String Description;  
    SInt32 IsComplete;  
    DateTime MessageTime;  
    SInt32 OrderId;  
    String PackageGuid;  
    SInt32 Progress;  
    String SiteCode;  
    SInt32 SiteInstallID;  
    SInt32 SiteNumber;  
    SInt32 SiteType;  
    SInt32 StageId;  
    SInt32 SubStageid;  
    String SubStageName;  
};  

```

## Methods

The `SMS_CM_UpdatePackDetailedMonitoring` class does not define any methods.

## Properties

`Applicable` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

Indicates whether the `SubStage` is applicable.

`Description` Data type: `String`

Access type: Read-only

Qualifiers: [read]

A description of the `SubStage`.

`IsComplete` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

Indicates whether the `SubStage` has completed.

`MessageTime` Data type: `DateTime`

Access type: Read-only

Qualifiers: [read]

The time that the message was created.

`OrderId` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

The order in which the `SubStages` are listed in the user interface.

`PackageGuid` Data type: `String`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the update package.

`Progress` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

The progress of the `SubStage`.

`SiteCode` Data type: `String`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the site.

`SiteInstallID` Data type: `SInt32`

Access type: Read-only

Qualifiers: [none]

The number of installation retires.

`SiteNumber` Data type: `Sint32`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the site.

`SiteType` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

The type of site to which the `SubStage` applies.

`StageId` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

The top-level stage with which the `SubStage` is associated.

`SubStageid` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the installation `SubStage`.

`SubStageName` Data type: `String`

Access type: Read-only

Qualifiers: [read]

The name of the `SubStage`.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).