---
title: SetBusinessHours Method - Configuration Manager | Microsoft Learn
description: Learn how the SetBusinessHours Windows Management Instrumentation (WMI) class method in Configuration Manager that sets the values for business hours.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/setbusinesshours-method-in-class-ccm_clientuxsettings
platformId: 4909a9b5-b350-6d0d-388d-74f6644bf283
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
document_id: 0eb37dfc-26ae-1b91-4589-f55fc6f4db87
document_version_independent_id: f0d59d6d-d537-68d1-cd84-914af5d0f991
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/setbusinesshours-method-in-class-ccm_clientuxsettings.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/setbusinesshours-method-in-class-ccm_clientuxsettings
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/setbusinesshours-method-in-class-ccm_clientuxsettings.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/setbusinesshours-method-in-class-ccm_clientuxsettings.md
---

# SetBusinessHours Method - Configuration Manager

The `SetBusinessHours` Windows Management Instrumentation (WMI) class method in Configuration Manager that sets the values for business hours.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 SetBusinessHours
{
    [IN]    UInt32 WorkingDays
    [IN]    UInt32 StartTime
    [IN]    UInt32 EndTime
};
```

## Parameters

`WorkingDays` Data type: `UInt32`

Qualifiers: [id("0"), in]

Working days.

`StartTime` Data type: `UInt32`

Qualifiers: [id("1"), in]

Start time.

`EndTime` Data type: `UInt32`

Qualifiers: [id("2"), in]

End time.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).