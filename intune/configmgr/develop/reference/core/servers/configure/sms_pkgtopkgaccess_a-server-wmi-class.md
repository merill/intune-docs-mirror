---
title: SMS_PkgToPkgAccess_a Class - Configuration Manager | Microsoft Learn
description: Learn how to relate an SMS Package Server class object with the SMS PackageAccessByUsers Server class object used to access its distribution points.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgaccess_a-server-wmi-class
platformId: 9e5025ba-befb-b2cc-7fcf-16396fd88ccc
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
document_id: 328b589d-0039-a0cc-1f89-bd22c951be4a
document_version_independent_id: d3cdfb24-07de-00ef-12e9-36658bd352ef
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgaccess_a-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_pkgtopkgaccess_a-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgaccess_a-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgaccess_a-server-wmi-class.md
---

# SMS_PkgToPkgAccess_a Class - Configuration Manager

The `SMS_PkgToPkgAccess_a` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that uses the `PackageID` property to relate an [SMS_Package Server WMI Class](sms_package-server-wmi-class) object with the [SMS_PackageAccessByUsers Server WMI Class](sms_packageaccessbyusers-server-wmi-class) object used to access the package on its distribution points.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_PkgToPkgAccess_a : SMS_BaseAssociation
{
      ref:SMS_Package package;
      ref:SMS_PackageAccessByUsers pkgAccess;
};
```

## Methods

The `SMS_PkgToPkgAccess_a` class does not define any methods.

## Properties

`package` Data type: `ref:SMS_Package`

Access type: Read/Write

Qualifiers: [key]

Reference to an [SMS_Package Server WMI Class](sms_package-server-wmi-class) object path.

`pkgAccess` Data type: `ref:SMS_PackageAccessByUsers`

Access type: Read/Write

Qualifiers: [key]

Reference to an [SMS_PackageAccessByUsers Server WMI Class](sms_packageaccessbyusers-server-wmi-class) object path.

## Remarks

Class qualifiers for this class include:

- Association: ToInstance
- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../../../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).