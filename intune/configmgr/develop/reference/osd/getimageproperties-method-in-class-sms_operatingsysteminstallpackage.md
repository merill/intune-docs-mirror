---
title: GetImageProperties Method - Configuration Manager | Microsoft Learn
description: Learn how to use Configuration Manager GetImageProperties Windows Management Instrumentation (WMI) class method to read all metadata from the specified.wim source file to an XML string.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/getimageproperties-method-in-class-sms_operatingsysteminstallpackage
platformId: 38c54e1b-f47a-011f-884e-b1364fa8c28a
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
document_id: 43276f43-c2ac-24c5-34fa-357490972e1d
document_version_independent_id: e00f9952-d23a-958b-f7d3-aff492f0afc7
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/getimageproperties-method-in-class-sms_operatingsysteminstallpackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/getimageproperties-method-in-class-sms_operatingsysteminstallpackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/getimageproperties-method-in-class-sms_operatingsysteminstallpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/getimageproperties-method-in-class-sms_operatingsysteminstallpackage.md
---

# GetImageProperties Method - Configuration Manager

The `GetImageProperties` Windows Management Instrumentation (WMI) class method, in Configuration Manager, reads all metadata from the specified .wim source file to an XML string.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 GetImageProperties(
      String SourceImagePath,
      String ImageProperty
);
```

#### Parameters

`SourceImagePath` Data type: `String`

Qualifiers: [in]

The path to the source file to query for metadata.

`ImageProperty` Data type: `String`

Qualifiers: [out]

The XML string defining the metadata.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Remarks

This method accesses the source .wim file metadata by using the `ImageProperty` property of [SMS_OperatingSystemInstallPackage Server WMI Class](sms_operatingsysteminstallpackage-server-wmi-class).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).