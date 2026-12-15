---
title: AddDistributionPoints Method in Class SMS_ContentPackage - Configuration Manager | Microsoft Learn
description: Learn how to add distribution points to the SMS_ContentPackage Server WMI Class content package with AddDistributionPoints.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/adddistributionpoints-method-in-class-sms_contentpackage
platformId: 6ee4f264-ee6e-d41d-1227-501b9913cd0c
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
document_id: 6e57c5c0-19ac-81bd-08d3-b30cccd9d101
document_version_independent_id: ba66c81d-6a64-3401-c154-f90ce4107e4f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/adddistributionpoints-method-in-class-sms_contentpackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/adddistributionpoints-method-in-class-sms_contentpackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/adddistributionpoints-method-in-class-sms_contentpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/adddistributionpoints-method-in-class-sms_contentpackage.md
---

# AddDistributionPoints Method in Class SMS_ContentPackage - Configuration Manager

The `AddDistributionPoints` Windows Management Instrumentation (WMI) class method, in Configuration Manager, adds the distribution points to the [SMS_ContentPackage Server WMI Class](sms_contentpackage-server-wmi-class) content package.

The following syntax is simplified from Managed Object Format (MOF) code and is intended to show the definition of the method.

## Syntax

```
sint32 AddDistributionPoints (
     string SiteCode[],
     string NALPath[]
);
```

#### Parameters

`SiteCode` Data type: `String` Array

Qualifiers: `[in]`

The code for the site to which to add distribution points.

`NALPath` Data type: `String` Array

Qualifiers: `[in]`

Network abstraction layer (NAL) path to the distribution points.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).