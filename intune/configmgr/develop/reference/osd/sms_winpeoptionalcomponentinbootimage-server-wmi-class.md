---
title: SMS_WinPEOptionalComponentInBootImage Class - Configuration Manager | Microsoft Learn
description: This is an SMS Provider server class in Configuration Manager. It represents the association between a boot image package and a WinPE optional component.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_winpeoptionalcomponentinbootimage-server-wmi-class
platformId: 7af4f40e-a2f2-3905-9c00-a659acae5dc7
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
document_id: c8bc27ac-8615-13c9-3078-9ca144b0e453
document_version_independent_id: f41f6a31-f0de-43b9-0c78-d9a3df89a577
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_winpeoptionalcomponentinbootimage-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_winpeoptionalcomponentinbootimage-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_winpeoptionalcomponentinbootimage-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_winpeoptionalcomponentinbootimage-server-wmi-class.md
---

# SMS_WinPEOptionalComponentInBootImage Class - Configuration Manager

The `SMS_WinPEOptionalComponentInBootImage` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the association between a boot image package and a WinPE optional component.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_WinPEOptionalComponentInBootImage : SMS_BaseClass
{
    String Architecture;
    UInt32 ComponentID;
    String DependentComponentNames[];
    UInt32 DependentIds[];
    Boolean IsRequired;
    String Name;
    String PackageID;
    UInt64 Size;
};
```

## Methods

The `SMS_WinPEOptionalComponentInBootImage` class does not define any methods.

## Properties

`Architecture` Data type: `String`

Access type: Read

Qualifiers: [key]

The architecture of WinPE optional component associated with the SMS\_WinPEOptionalComponentInfo object.

`ComponentID` Data type: `UInt32`

Access type: Read

Qualifiers: [key]

The unique identifier of the WinPE optional component associated with the SMS\_WinPEOptionalComponentInfo object.

`DependentComponentNames` Data type: `String` Array

Access type: Read

Qualifiers: none

The name of dependent WinPE optional components associated with the SMS\_WinPEOptionalComponentInfo object.

`DependentIds` Data type: `UInt32` Array

Access type: Read

Qualifiers: none

The unique identifier of dependent WinPE optional component associated with the SMS\_WinPEOptionalComponentInfo object.

`IsRequired` Data type: `Boolean`

Access type: Read

Qualifiers: none

The required flag of WinPE optional component associated with the SMS\_WinPEOptionalComponentInfo object.

`Name` Data type: `String`

Access type: Read

Qualifiers: none

The name of WinPE optional component associated with the SMS\_WinPEOptionalComponentInfo object.

`PackageID` Data type: `String`

Access type: Read

Qualifiers: [key]

The unique identifier of the boot image associated with the SMS\_BootImagePackage object.

`Size` Data type: `UInt64`

Access type: Read

Qualifiers: none

The size of WinPE optional component associated with the SMS\_WinPEOptionalComponentInfo object.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).