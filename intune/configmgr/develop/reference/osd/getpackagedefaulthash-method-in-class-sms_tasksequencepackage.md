---
title: GetPackageDefaultHash Method - Configuration Manager | Microsoft Learn
description: The `GetPackageDefaultHash` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the hash of a Configuration Manager package.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/getpackagedefaulthash-method-in-class-sms_tasksequencepackage
platformId: ef8df953-d228-8a4b-12e5-56aee4fcaca0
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
document_id: 88b50ec8-792f-7722-ca64-2751f57ec745
document_version_independent_id: cff24643-8069-e96b-0678-e4c77cde8fd4
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/getpackagedefaulthash-method-in-class-sms_tasksequencepackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/getpackagedefaulthash-method-in-class-sms_tasksequencepackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/getpackagedefaulthash-method-in-class-sms_tasksequencepackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/getpackagedefaulthash-method-in-class-sms_tasksequencepackage.md
---

# GetPackageDefaultHash Method - Configuration Manager

The `GetPackageDefaultHash` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the hash of a Configuration Manager package.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 GetPackageDefaultHash(
      String PackageID,
      UInt32 SourceVersion,
      String Hash,
);
```

#### Parameters

`PackageID` Data type: `String`

Qualifiers: [in]

ID of the task sequence package.

`SourceVersion` Data type: `UInt32`

Qualifiers: [in]

The version of the package available at the site. This version is indicated by the `SourceVersion` property of [SMS_TaskSequencePackage Server WMI Class](sms_tasksequencepackage-server-wmi-class).

`Hash` Data type: `String`

Qualifiers: [out]

The hash for the package content.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).