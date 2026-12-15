---
title: SMS_WindowsServicingBusinessReadyUpdates Class - Configuration Manager | Microsoft Learn
description: An internal-only Windows Management Instrumentation class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/misc/sms_windowsservicingbusinessreadyupdates-server-wmi-class
platformId: 405a56a8-ff43-89b7-5bd0-add42e32da34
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
document_id: 84dc1ee0-5a18-91ec-7c4c-687f2b8ac959
document_version_independent_id: 0ee8ffbf-d6e0-10b1-1d3b-4b537196e9a7
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/misc/sms_windowsservicingbusinessreadyupdates-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/misc/sms_windowsservicingbusinessreadyupdates-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/misc/sms_windowsservicingbusinessreadyupdates-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/misc/sms_windowsservicingbusinessreadyupdates-server-wmi-class.md
---

# SMS_WindowsServicingBusinessReadyUpdates Class - Configuration Manager

For internal use only.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_WindowsServicingBusinessReadyUpdates : SMS_BaseClass
{
     String UpdateID;
};

```

## Methods

The `SMS_WindowsServicingBusinessReadyUpdates` class does not define any methods.

## Properties

`UpdateID` Data type: `String`

Access type: Read

Qualifiers: [key, not\_null]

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