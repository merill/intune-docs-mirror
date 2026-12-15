---
title: GetClientInfo Method - Configuration Manager | Microsoft Learn
description: The GetClientInfo Windows Management Instrumentation class method, in Configuration Manager,  gets information about a client.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/getclientinfo-method-in-class-sms_site
platformId: 41f14fac-045b-c8de-24c4-624d3cc605e4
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
document_id: 07e44c03-6d2a-52a5-1d9b-8e39ca0f214e
document_version_independent_id: bdfa68f7-5845-fd03-526b-b9c7ceb870a9
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/getclientinfo-method-in-class-sms_site.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/getclientinfo-method-in-class-sms_site
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/getclientinfo-method-in-class-sms_site.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/getclientinfo-method-in-class-sms_site.md
---

# GetClientInfo Method - Configuration Manager

The `GetClientInfo` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets information about a client.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 GetClientInfo(
     String PublishedClientVersion,
     String AvailableClientVersion
);
```

#### Parameters

`PublishedClientVersion` Data type: `String`

Qualifiers: [out]

The version of the client that has been published.

`AvailableClientVersion` Data type: `String`

Qualifiers: [out]

The version of the client that is available at the site server.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).