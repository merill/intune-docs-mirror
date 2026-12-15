---
title: SMS_EULAContent Class - Configuration Manager | Microsoft Learn
description: SMS_EULAContent WMI class is an SMS Provider server class, in Configuration Manager, that provides information about optional configuration item associated with Microsoft Software License Terms.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/sms_eulacontent-server-wmi-class
platformId: b15b1768-1055-9b63-4cb9-72ce811767e3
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
document_id: 5f7a35bf-86a6-df97-6b52-d048db52aabc
document_version_independent_id: 788b99e0-a0a6-fb4b-dd82-b5f9caccd400
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/sms_eulacontent-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/sms_eulacontent-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/sms_eulacontent-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/sms_eulacontent-server-wmi-class.md
---

# SMS_EULAContent Class - Configuration Manager

The `SMS_EULAContent` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that provides information about optional configuration item content associated with Microsoft Software License Terms.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_EULAContent : SMS_BaseClass  
{  
    UInt32 EULAContentID;  
    String EULAContentUniqueID;  
    String EULAText;  
    String SourceSite;  
};  
```

## Methods

The `SMS_EULAContent` class does not define any methods.

## Properties

`EULAContentID` Data type: `UInt32`

Access type: Read-only

Qualifiers: [key, read]

The unique ID of license terms content. This ID is unique only for the site.

`EULAContentUniqueID` Data type: `String`

Access type: Read/Write

Qualifiers: [unique]

The unique ID of the license terms content. This ID is unique across sites.

`EULAText` Data type: `String`

Access type: Read/Write

Qualifiers: [lazy]

Content of the license terms.

`SourceSite` Data type: `String`

Access type: Read-only

Qualifiers: [read, SizeLimit("3")]

The site code of the site where the license terms originate. The code string can have a maximum of three characters. For more information, see the `UpdateSource_ID` property in [SMS_CIUpdateSources Server WMI Class](sms_ciupdatesources-server-wmi-class).

## Remarks

Class qualifiers for this class include:

- Secured

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

    This class is applicable to all types of configuration items, not just software updates. For a discussion of configuration item types, see the `CIType_ID` property of [SMS_ConfigurationItemBaseClass Server WMI Class](../compliance/sms_configurationitembaseclass-server-wmi-class).

    Your application should use this class only if the `EulaExists` property is set to `true` in the specified configuration item. This property is defined in the [SMS_ConfigurationItemBaseClass Server WMI Class](../compliance/sms_configurationitembaseclass-server-wmi-class).

    To use this class, the application creates an `SMS_EULAContent` object and sets the properties as required for the software update.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).