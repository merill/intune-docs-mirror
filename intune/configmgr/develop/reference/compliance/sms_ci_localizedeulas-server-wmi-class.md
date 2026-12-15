---
title: SMS_CI_LocalizedEulas Class - Configuration Manager | Microsoft Learn
description: An SMS Provider server class in Configuration Manager. It contains the localized Microsoft Software License Terms information for a configuration item.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/compliance/sms_ci_localizedeulas-server-wmi-class
platformId: b068744e-9fb7-fe57-953e-0461c9628505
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
document_id: 95337aef-869b-88f0-00e1-6ddb9d739913
document_version_independent_id: 17b5689a-cbf9-62bf-d326-b6865e1a5bb7
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/compliance/sms_ci_localizedeulas-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/compliance/sms_ci_localizedeulas-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/compliance/sms_ci_localizedeulas-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/compliance/sms_ci_localizedeulas-server-wmi-class.md
---

# SMS_CI_LocalizedEulas Class - Configuration Manager

The `SMS_CI_LocalizedEulas` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that contains the localized Microsoft Software License Terms information for a configuration item.

## Syntax

```
Class SMS_CI_LocalizedEulas
{
      String EULAContentUniqueID;
      UInt32 LocaleID;
};
```

## Methods

The `SMS_CI_LocalizedEulas` class does not define any methods.

## Properties

`EULAContentUniqueID` Data type: `String`

Access type: `Read/Write`

Qualifiers: `None`

Unique ID of the Microsoft Software License Terms content.

`LocaleID` Data type: `UInt32`

Access type: `Read/Write`

Qualifiers: `None`

The ID of the locale associated with the localized information.

## Remarks

Class qualifiers for this class include:

- Embedded

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

    This class is embedded by the following classes, through the `LocalizedEulas` property:
- [SMS_ConfigurationItem Server WMI Class](sms_configurationitem-server-wmi-class)
- [SMS_Driver Server WMI Class](../osd/sms_driver-server-wmi-class)
- [SMS_SoftwareUpdate Server WMI Class](../sum/sms_softwareupdate-server-wmi-class)

    Your application uses this class only if the `EULAExists` property of the configuration item is set to `true`.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).