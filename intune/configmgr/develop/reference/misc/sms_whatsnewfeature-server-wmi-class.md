---
title: SMS_WhatsNewFeature Class - Configuration Manager | Microsoft Learn
description: The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/sms_whatsnewfeature-server-wmi-class
platformId: 5bca8243-049f-8d4b-2ca9-732f7c42e845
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
document_id: c8f94c79-da88-e07f-a86b-2a1e0fc1056a
document_version_independent_id: 08ffa157-eaaa-27a4-1c2b-8b999fea6629
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/sms_whatsnewfeature-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/sms_whatsnewfeature-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/sms_whatsnewfeature-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/sms_whatsnewfeature-server-wmi-class.md
---

# SMS_WhatsNewFeature Class - Configuration Manager

For internal use only.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_WhatsNewFeature : SMS_BaseClass
{
    String Description;
    UInt32 Milestone;
    String Name;
    SMS_WhatsNewScenario Scenarios[];
};

```

## Methods

The following table lists the methods in the `SMS_WhatsNewFeature` class.

| Method | Description |
| --- | --- |
| [GetFeatures Method in Class SMS_WhatsNewFeature](getfeatures-method-in-class-sms_whatsnewfeature) | Reserved for internal use. |

## Properties

`Description` Data type: `String`

Access type: Read/Write

Qualifiers: none

Reserved for internal use.

`Milestone` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

Reserved for internal use.

`Name` Data type: `String`

Access type: Read/Write

Qualifiers: none

Reserved for internal use.

`Scenarios` Data type: `SMS_WhatsNewScenario Array`

Access type: Read/Write

Qualifiers: none

Reserved for internal use.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Secured

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).