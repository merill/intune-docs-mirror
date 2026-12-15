---
title: SMS_PkgToPkgServer_a Class - Configuration Manager | Microsoft Learn
description: Learn how to use the SMS_PkgToPkgServer_a class to use the `PackageID` property to relate an SMS_Package Server WMI class object with its SMS_DistributionPoint Server WMI class objects.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgserver_a-server-wmi-class
platformId: 17d2f51c-bde4-9869-9243-b826ae2c67dc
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
document_id: 3026b437-1fd4-6d23-3e38-6a2f04e7da6c
document_version_independent_id: 2f5ea2ab-aa0a-5ff2-d54f-4d153ae64fde
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgserver_a-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_pkgtopkgserver_a-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgserver_a-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_pkgtopkgserver_a-server-wmi-class.md
---

# SMS_PkgToPkgServer_a Class - Configuration Manager

The `SMS_PkgToPkgServer_a` association Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that uses the `PackageID` property to relate an [SMS_Package Server WMI Class](sms_package-server-wmi-class) object with its [SMS_DistributionPoint Server WMI Class](sms_distributionpoint-server-wmi-class) objects.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_PkgToPkgServer_a : SMS_BaseAssociation
{
      ref:SMS_Package package;
      ref:SMS_DistributionPoint pkgServer;
};
```

## Methods

The `SMS_PkgToPkgServer_a` class does not define any methods.

## Properties

`package` Data type: `ref:SMS_Package`

Access type: Read/Write

Qualifiers: Key

Reference to an [SMS_Package Server WMI Class](sms_package-server-wmi-class) object path.

`pkgServer` Data type: `ref:SMS_DistributionPoint`

Access type: Read/Write

Qualifiers: Key

Reference to an [SMS_DistributionPoint Server WMI Class](sms_distributionpoint-server-wmi-class) object path.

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