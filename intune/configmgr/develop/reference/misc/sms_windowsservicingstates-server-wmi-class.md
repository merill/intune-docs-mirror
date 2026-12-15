---
title: SMS_WindowsServicingStates Class - Configuration Manager | Microsoft Learn
description: Describes the SMS_WindowsServicingStates Class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/sms_windowsservicingstates-server-wmi-class
platformId: e7468370-299d-bca9-add3-b735d59557f2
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
document_id: d479863f-7d35-7314-bbb6-bbfb7be4ae9f
document_version_independent_id: da65ad4f-41e2-e484-80a6-d29b120b82cf
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/sms_windowsservicingstates-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/sms_windowsservicingstates-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/sms_windowsservicingstates-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/sms_windowsservicingstates-server-wmi-class.md
---

# SMS_WindowsServicingStates Class - Configuration Manager

For internal use only.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_WindowsServicingStates : SMS_BaseClass
{
    String Branch;
    String Build;
    String Name;
    UInt32 State;
};

```

## Methods

The `SMS_WindowsServicingStates` class does not define any methods.

## Properties

`Branch` Data type: `String`

Access type: Read

Qualifiers: [key, not\_null]

Reserved for internal use.

`Build` Data type: `String`

Access type: Read

Qualifiers: [key, not\_null]

Reserved for internal use.

`Name` Data type: `String`

Access type: Read

Qualifiers: none

Reserved for internal use.

`State` Data type: `UInt32`

Access type: Read

Qualifiers: none

Reserved for internal use.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Read (read-only)
- Secured

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).