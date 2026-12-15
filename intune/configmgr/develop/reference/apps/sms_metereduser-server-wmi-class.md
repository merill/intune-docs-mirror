---
title: SMS_MeteredUser Class - Configuration Manager | Microsoft Learn
description: Learn how to list users that have used metered applications in Configuration Manager with SMS_MeteredUser.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_metereduser-server-wmi-class
platformId: 7a3e68e6-4d49-3170-fa91-af82b019dbc1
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
document_id: 43f11810-4ee0-33ce-c742-aaee661bb440
document_version_independent_id: 37abf37e-3836-df3a-51a5-f6bf8372d2c8
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_metereduser-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_metereduser-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_metereduser-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_metereduser-server-wmi-class.md
---

# SMS_MeteredUser Class - Configuration Manager

The `SMS_MeteredUser` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that lists users that have used metered applications.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_MeteredUser : SMS_BaseClass
{
      String Domain;
      String FullName;
      UInt32 MeteredUserID;
      String UserName;
};
```

## Methods

The `SMS_MeteredUser` class does not define any methods.

## Properties

`Domain` Data type: `String`

Access type: Read/Write

Qualifiers: None

Domain to which the metered user belongs.

`FullName` Data type: `String`

Access type: Read/Write

Qualifiers: None

Fully qualified domain name of the user in domain\user format.

`MeteredUserID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

ID for the metered user.

`UserName` Data type: `String`

Access type: Read/Write

Qualifiers: None

Name of the metered user.

## Remarks

There are no special class qualifiers for this class. For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

This class is the source for the `MeteredUserID` foreign key used in other classes.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).