---
title: SMS_SCFToSCI_a Class - Configuration Manager | Microsoft Learn
description: The SMS_SCFToSCI_a Windows Management Instrumentation class is an SMS Provider server class, in Configuration Manager, that relates a WMI class object.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_scftosci_a-server-wmi-class
platformId: 6c05cf4f-3653-5be9-8e2e-4e6cce9757b5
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
document_id: 8c623dd6-ca57-e3fd-8305-e819a6207fd8
document_version_independent_id: 489d21e1-b44d-44b9-dfbf-27f692d86a2b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_scftosci_a-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_scftosci_a-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_scftosci_a-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_scftosci_a-server-wmi-class.md
---

# SMS_SCFToSCI_a Class - Configuration Manager

The `SMS_SCFToSCI_a` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that relates an [SMS_SiteControlFile Server WMI Class](sms_sitecontrolfile-server-wmi-class) object with [SMS_SiteControlItem Server WMI Class](sms_sitecontrolitem-server-wmi-class) objects that make up the current site control file.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_SCFToSCI_a : SMS_BaseAssociation
{
      ref:SMS_SiteControlFile SiteControlFile;
      ref:SMS_SiteControlItem SiteControlItem;
};
```

## Properties

`SiteControlFile` Data type: `ref:SMS_SiteControlFile`

Access type: Read/Write

Qualifiers: [key]

Reference to an [SMS_SiteControlFile Server WMI Class](sms_sitecontrolfile-server-wmi-class) object path.

`SiteControlItem` Data type: `ref:SMS_SiteControlItem`

Access type: Read/Write

Qualifiers: [key]

Reference to an [SMS_SiteControlItem Server WMI Class](sms_sitecontrolitem-server-wmi-class) object path.

## Remarks

Class qualifiers for this class include:

- Association: ToInstance
- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../../../misc/class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).