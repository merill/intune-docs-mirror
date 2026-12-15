---
title: GetDeviceId Method - Configuration Manager | Microsoft Learn
description: Learn how to use the GetDeviceId method to return the device (client) identifier.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/getdeviceid-method-in-class-ccm_softwarecatalogutilities
platformId: ef776d53-e686-ef55-cd79-29c08ee3e2da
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
document_id: a019dead-8ecb-97d6-8d9a-8e28f73d61b8
document_version_independent_id: 5ae96622-c4ad-fc01-d950-a771ef6f1089
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/getdeviceid-method-in-class-ccm_softwarecatalogutilities.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/getdeviceid-method-in-class-ccm_softwarecatalogutilities
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/getdeviceid-method-in-class-ccm_softwarecatalogutilities.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/getdeviceid-method-in-class-ccm_softwarecatalogutilities.md
---

# GetDeviceId Method - Configuration Manager

The `GetDeviceId` Windows Management Instrumentation (WMI) class method in Configuration Manager that returns the device (client) identifier.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 GetDeviceId
{
    [OUT]   String ClientId
    [OUT]   String SignedClientId
};
```

## Parameters

`ClientId` Data type: `String`

Qualifiers: [id("0"), out]

Client identifier.

`SignedClientId` Data type: `String`

Qualifiers: [id("1"), out]

Signed client identifier.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).