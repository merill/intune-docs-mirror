---
title: SMS_Windows10Dashboard Class - Configuration Manager | Microsoft Learn
description: The SMS_Windows10Dashboard Server WMI class is available for internal use only.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/sms_windows10dashboard-server-wmi-class
platformId: 5977ada7-8089-13b2-f6c1-f7fbfcfd532a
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
document_id: 00b032c6-b22e-2629-5f48-02d88cc3d9be
document_version_independent_id: 1e544d36-b02d-8008-96b1-71be9864a464
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/sms_windows10dashboard-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/sms_windows10dashboard-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/sms_windows10dashboard-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/sms_windows10dashboard-server-wmi-class.md
---

# SMS_Windows10Dashboard Class - Configuration Manager

For internal use only.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_Windows10Dashboard : SMS_BaseClass
{
    String Branch;
    String Build;
    String Name;
    UInt32 NumClients;
    UInt32 State;
};

```

## Methods

The `SMS_Windows10Dashboard` class does not define any methods.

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

`NumClients` Data type: `UInt32`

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