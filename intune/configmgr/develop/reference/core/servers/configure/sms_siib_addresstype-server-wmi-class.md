---
title: SMS_SIIB_AddressType Class - Configuration Manager | Microsoft Learn
description: Learn how to represent the sender address type used by the Configuration Manager console with the SMS_SIIB_AddressType class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_siib_addresstype-server-wmi-class
platformId: 36c42be6-9334-ac57-e9e4-28af00fb72e7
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
document_id: 4e88f350-0830-e4b1-e36a-12a1a9782d24
document_version_independent_id: 03dd2278-bbd5-716d-a0bb-dbb4b8274a48
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_siib_addresstype-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_siib_addresstype-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_siib_addresstype-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_siib_addresstype-server-wmi-class.md
---

# SMS_SIIB_AddressType Class - Configuration Manager

The `SMS_SIIB_AddressType` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the Configuration Manager sender address type used by the Configuration Manager console.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_SIIB_AddressType : SMS_SiteInstallItemBase
{
     String AddressType;
     String ChmFile;
     UInt32 DescriptionID;
     UInt32 DispIconID;
     UInt32 DispNameID;
     UInt32 Flags;
     String GUID;
     String HtmFile;
     String ItemName;
     String ItemType;
     String ResDLL;
     String SiteCode;
     String Units[];
};
```

## Methods

The `SMS_SIIB_AddressType` class does not define any methods.

## Properties

`AddressType` Data type: `String`

Access type: Read-only

Qualifiers: None

Address type. See the `AddressType` property of [SMS_SCI_Address Server WMI Class](sms_sci_address-server-wmi-class).

`ChmFile` Data type: `String`

Access type: Read-only

Qualifiers: None

Compressed .chm file containing the .htm file for the address type. See `HtmFile`.

`DescriptionID` Data type: `UInt32`

Access type: Read-only

Qualifiers: None

Resource ID of the description text for the sender.

`DispIconID` Data type: `UInt32`

Access type: Read-only

Qualifiers: None

Resource ID of the display icon for the sender.

`DispNameID` Data type: `UInt32`

Access type: Read-only

Qualifiers: None

Resource ID of the display name for the sender.

`Flags` Data type: `UInt32`

Access type: Read-only

Qualifiers: [bits]

Flags indicating permission status to change Configuration Manager sender address types. Possible values are:

0 ALLOW\_ADD

1 ALLOW\_DELETE

2 ALLOW\_MODIFY

3 ALLOW\_SCHEDULE

4 ALLOW\_RATE\_LIMITING

`GUID` Data type: `String`

Access type: Read-only

Qualifiers: None

GUID representing the Microsoft Management Console node for the property page.

`HtmFile` Data type: `String`

Access type: Read-only

Qualifiers: None

Help file (.htm) for the address type.

`ItemName` Data type: `String`

Access type: Read-only

Qualifiers: [key, read]

See [SMS_SiteInstallItemBase Server WMI Class](sms_siteinstallitembase-server-wmi-class).

`ItemType` Data type: `String`

Access type: Read-only

Qualifiers: [key, read]

See [SMS_SiteInstallItemBase Server WMI Class](sms_siteinstallitembase-server-wmi-class).

`ResDLL` Data type: `String`

Access type: Read-only

Qualifiers: None

Name of the resource DLL containing the resource Strings for `DescriptionID`,`DispIconID`, and `DispNameID`.

`SiteCode` Data type: `String`

Access type: Read-only

Qualifiers: [read]

See [SMS_SiteInstallItemBase Server WMI Class](sms_siteinstallitembase-server-wmi-class).

`Units` Data type: `String`Array

Access type: Read-only

Qualifiers: None

See [SMS_SiteInstallItemBase Server WMI Class](sms_siteinstallitembase-server-wmi-class).

## Remarks

Class qualifiers for this class include:

- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../../../misc/class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).