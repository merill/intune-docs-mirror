---
title: SetPowerManagementSettings Method - Configuration Manager | Microsoft Learn
description: A class method that sets power management settings on a client.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/setpowermanagementsettings-method-in-class-ccm_powermanagementsettings
platformId: 987aec0f-dbff-1abb-d623-6ffbbd552fa2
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
document_id: 5b727267-9bdb-9d1e-5f40-c65836446058
document_version_independent_id: 53385793-bf8b-d266-d19b-7a49892f279e
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/setpowermanagementsettings-method-in-class-ccm_powermanagementsettings.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/setpowermanagementsettings-method-in-class-ccm_powermanagementsettings
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/setpowermanagementsettings-method-in-class-ccm_powermanagementsettings.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/setpowermanagementsettings-method-in-class-ccm_powermanagementsettings.md
---

# SetPowerManagementSettings Method - Configuration Manager

The `SetPowerManagementSettings` Windows Management Instrumentation (WMI) class method, in Configuration Manager, that sets power management settings on a client.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 SetPowerManagementSettings
{
    [IN]  Boolean IsOptOutFromPowerPlan;
    [OUT] UInt32 ReturnValue;
};
```

## Parameters

`IsOptOutFromPowerPlan` Data type: `Boolean`

Qualifiers: [id("0"), in]

`true` to allow users to exclude their device from power management.

`ReturnValue` Data type: `UInt32`

Qualifiers: [out]

Return value.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).