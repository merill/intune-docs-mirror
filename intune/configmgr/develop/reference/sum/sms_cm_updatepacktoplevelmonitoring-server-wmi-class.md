---
title: SMS_CM_UpdatePackTopLevelMonitoring Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class that gets the top-level installation stages and status per site.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/sms_cm_updatepacktoplevelmonitoring-server-wmi-class
platformId: 4c29cac1-103f-7f68-d578-f9f35bc9c898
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
document_id: 41969dde-d3b2-eaa9-a031-0e4c300a4991
document_version_independent_id: 95a25f0e-057f-5c06-8d45-956dfefce090
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/sms_cm_updatepacktoplevelmonitoring-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/sms_cm_updatepacktoplevelmonitoring-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/sms_cm_updatepacktoplevelmonitoring-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/sms_cm_updatepacktoplevelmonitoring-server-wmi-class.md
---

# SMS_CM_UpdatePackTopLevelMonitoring Class - Configuration Manager

The `SMS_CM_UpdatePackTopLevelMonitoring` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that is used to get the top level installation stages and status per site.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_CM_UpdatePackTopLevelMonitoring: SMS_BaseClass  
{  
    DateTime MessageTime;  
    String PackageGuid;  
    String SiteCode;  
    Sint32 SiteNumber;  
    Sint32 SiteType;  
    Sint32 StageCompleted;  
    Sint32 StageId;  
    String StageName;  
};  

```

## Methods

The `SMS_CM_UpdatePackTopLevelMonitoring` class does not define any methods.

## Properties

`MessageTime` Data type: `DateTime`

Access type: Read-only

Qualifiers: [read]

The time that the message was created.

`PackageGuid` Data type: `String`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the update package.

`SiteCode` Data type: `String`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the site.

`SiteNumber` Data type: `Sint32`

Access type: Read-only

Qualifiers: [read, key, not\_null]

Unique identifier of the site.

`SiteType` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

The type of site to which the `SubStage` applies.

`StageCompleted` Data type: `SInt32`

Access type: Read-only

Qualifiers: [read]

Indicates whether the stage has completed.

`StageId` Data type: `Sint32`

Access type: Read-only

Qualifiers: [read, key, not\_null]

The top-level stage with which the `SubStage` is associated.

`StageName` Data type: `String`

Access type: Read-only

Qualifiers: [read]

The name of the stage.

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