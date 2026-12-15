---
title: SMS_MAMStoreApplication Class - Configuration Manager | Microsoft Learn
description: The SMS_MAMStoreApplication WMI class is an SMS Provider server class that represents mobile application management store application lists.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_mamstoreapplication-server-wmi-class
platformId: 543e786b-5e4a-d178-25db-5be242d0abf0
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
document_id: 926a8bd7-d48e-fe1a-ec7e-30a1a0a29a8f
document_version_independent_id: 346551d7-9fab-3340-5c26-05cc01fc4554
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_mamstoreapplication-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_mamstoreapplication-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_mamstoreapplication-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_mamstoreapplication-server-wmi-class.md
---

# SMS_MAMStoreApplication Class - Configuration Manager

The `SMS_MAMStoreApplication` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents mobile application management (MAM) store application lists.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_MAMStoreApplication : SMS_BaseClass
{
     String IdentityIdentifier;
     Boolean IsManagedBrowser;
     String MAMSDKVersion;
     Boolean PinToProfile;
     UInt32 StoreIdentifier;
     String StoreApplicationIdentifier;
};

```

## Methods

The `SMS_MAMStoreApplication` class does not define any methods.

## Properties

`IdentityIdentifier` Data type: `String`

Access type: Read-only

Qualifiers: [not\_null, read]

Identity identifier.

`IsManagedBrowser` Data type: `Boolean`

Access type: Read-only

Qualifiers: [read]

True if managed browser MAM application.

`MAMSDKVersion` Data type: `String`

Access type: Read-only

Qualifiers: [not\_null, read]

Version of the MAM SDK.

`PinToProfile` Data type: `Boolean`

Access type: Read-only

Qualifiers: [read]

True if this application pin to profile.

`StoreIdentifier` Data type: `UInt32`

Access type: Read-only

Qualifiers: [not\_null, read]

Store identifier.

`StoreApplicationIdentifier` Data type: `String`

Access type: Read-only

Qualifiers: [not\_null, read]

Store application identifier.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).