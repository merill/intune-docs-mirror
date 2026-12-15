---
title: SetSourceSite method in class SMS_ContentPackage - Configuration Manager | Microsoft Learn
description: Learn how to change the source site code using SetSourceSite Windows Management Instrumentation (WMI) class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/setsourcesite-method-in-class-sms_contentpackage
platformId: 47ce60d8-a0e3-f6be-c0b1-048f7067262f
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
document_id: 57bcfcb5-b41d-7341-044d-761ae002fb52
document_version_independent_id: 70d00f9b-619f-f14f-6185-d759ab1b4a39
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/setsourcesite-method-in-class-sms_contentpackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/setsourcesite-method-in-class-sms_contentpackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/setsourcesite-method-in-class-sms_contentpackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/setsourcesite-method-in-class-sms_contentpackage.md
---

# SetSourceSite method in class SMS_ContentPackage - Configuration Manager

The `SetSourceSite` Windows Management Instrumentation (WMI) class method, in Configuration Manager, changes the source site code.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 SetSourceSite(
     string SourceSite
);
```

#### Parameters

`SourceSite` Data type: `String` Array

Qualifiers: `[in]`

The site code of the source site for the package.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).