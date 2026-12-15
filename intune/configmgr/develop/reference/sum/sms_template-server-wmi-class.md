---
title: SMS_Template Class - Configuration Manager | Microsoft Learn
description: Learn how to create a deployment template available to deploy a software update on the site directly versus using the Configuration Manager console.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/sms_template-server-wmi-class
platformId: af4ce86d-f5b3-ff8b-fb77-23b92df4b58b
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
document_id: f675b67f-0f0f-90d5-01a6-ccc67948e2a2
document_version_independent_id: 393c4d0f-de6e-6523-b19e-340859c81574
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/sms_template-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/sms_template-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/sms_template-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/sms_template-server-wmi-class.md
---

# SMS_Template Class - Configuration Manager

The `SMS_Template` Windows Management Instrumentation (WMI) class is an SMS Provider server class in Configuration Manager that represents a deployment template available on the site that you can use instead of the Configuration Manager console deployment wizard to deploy a software update.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_Template : SMS_BaseClass  
{  
      String Data;  
      String Description;  
      DateTime LastModifiedDate;  
      String Name;  
      String SchemaGUID;  
      String TemplateUniqueID;  
      UInt32 Type;  
};  
```

## Methods

The `SMS_Template` class doesn't define any methods.

## Properties

`Data` Data type: `String`

Access type: Read/Write

Qualifiers: [lazy, large]

Extended data for the template, in XML format.

`Description` Data type: `String`

Access type: Read/Write

Qualifiers: None

A comment describing the template.

`LastModifiedDate` Data type: `DateTime`

Access type: Read-only

Qualifiers: read, not\_null

The last modified date of the template.

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: [not\_null]

User-friendly display name for the template.

`SchemaGUID` Data type: `String`

Access type: Read/Write

Qualifiers: [optional]

GUID that references the template schema.

`TemplateUniqueID` Data type: `String`

Access type: Read/Write

Qualifiers: [key, not\_null]

GUID to represent the template. The default value is "".

`Type` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [Not\_null]

The type of the template. Currently the only possible value is:

| Value | Template type |
| --- | --- |
| 0 | SUM\_DEPLOYMENT |

## Remarks

Class qualifiers for this class include:

- Secured

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

    Use of this class is optional. You can use an `SMS_Template` object instead of the console if necessary. In this case, the properties are populated for you, and you need to change only the ones that reflect information that has changed since the last software update deployment.

Note

`SMS_Template` objects are not replicated to child sites.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).