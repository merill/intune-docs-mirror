---
title: SMS_LastPXEAdvertisement Class - Configuration Manager | Microsoft Learn
description: Learn how to represent the last PXE advertisement using the SMS_LastPXEAdvertisement class in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_lastpxeadvertisement-server-wmi-class
platformId: b81230af-d384-3964-6295-832c07bc3a4f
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
document_id: 5c39d0ed-55bb-2180-784e-899753dd3388
document_version_independent_id: 4a13c2af-f704-4515-0339-4bb79507433c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_lastpxeadvertisement-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_lastpxeadvertisement-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_lastpxeadvertisement-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_lastpxeadvertisement-server-wmi-class.md
---

# SMS_LastPXEAdvertisement Class - Configuration Manager

The `SMS_LastPXEAdvertisement` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the last PXE advertisement.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_LastPXEAdvertisement : SMS_BaseClass
{
    String AdvertisementID;
    DateTime LastPXEAdvertisementTime;
    String NetbiosName;
    UInt32 ResourceId;
    String SMBIOSGUID;
};
```

## Methods

The `SMS_LastPXEAdvertisement` class does not define any methods.

## Properties

`AdvertisementID` Data type: `String`

Access type: Read/Write

Qualifiers: none

The advertisement ID.

`LastPXEAdvertisementTime` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

The time of last PXE advertisement for this equipment.

`NetbiosName` Data type: `String`

Access type: Read/Write

Qualifiers: none

The NETBIOS name for the resource, which is often the same as the host name.

`ResourceId` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

Key of the item.

`SMBIOSGUID` Data type: `String`

Access type: Read/Write

Qualifiers: none

The GUID of the BIOS.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).