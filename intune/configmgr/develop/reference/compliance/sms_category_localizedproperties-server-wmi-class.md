---
title: SMS_Category_LocalizedProperties Class - Configuration Manager | Microsoft Learn
description: The SMS_Category_LocalizedProperties Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that describes various localized properties for a category, for example, a product or a classification.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/compliance/sms_category_localizedproperties-server-wmi-class
platformId: 50fbc36a-0c7c-5345-96e2-ab3e43198d26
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
document_id: d3b25173-fbbf-38be-3002-b953d1a78bce
document_version_independent_id: d2e9af1a-955a-3044-8b36-17cc27398da6
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/compliance/sms_category_localizedproperties-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/compliance/sms_category_localizedproperties-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/compliance/sms_category_localizedproperties-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/compliance/sms_category_localizedproperties-server-wmi-class.md
---

# SMS_Category_LocalizedProperties Class - Configuration Manager

The `SMS_Category_LocalizedProperties` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that describes various localized properties for a category, for example, a product or a classification.

## Syntax

```
Class SMS_Category_LocalizedProperties
{
      String CategoryInstanceName;
      UInt32 LocaleID;
};
```

## Methods

The `SMS_Category_LocalizedProperties` class doesn't define any methods.

## Properties

`CategoryInstanceName` Data type: `String`

Access type: Read/Write

Qualifiers: None

Display name of the category instance. The default value is "".

`LocaleID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: None

ID for the locale associated with the category instance.

## Remarks

Class qualifiers for this class include:

- Embedded

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

    Your application uses this class to create objects that are embedded by [SMS_CategoryInstance Server WMI Class](sms_categoryinstance-server-wmi-class).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).