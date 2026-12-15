---
title: Install Method - Configuration Manager | Microsoft Learn
description: Learn how to install an application using the Install Windows Management Instrumentation (WMI) class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/install-method-in-class-ccm_application
platformId: a15c839f-1ad5-56f2-8093-59ba957d68ad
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
document_id: 409f7849-7095-4e5c-f036-19a9c150d4f3
document_version_independent_id: 11439b2b-4771-cdd8-aa43-7d1acc688100
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/install-method-in-class-ccm_application.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/install-method-in-class-ccm_application
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/install-method-in-class-ccm_application.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/install-method-in-class-ccm_application.md
---

# Install Method - Configuration Manager

The `Install` Windows Management Instrumentation (WMI) class method, in Configuration Manager, that installs an application.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 Install
{
    [IN]    String Id
    [IN]    String Revision
    [IN]    Boolean IsMachineTarget
    [IN]    UInt32 EnforcePreference
    [IN]    String Priority
    [IN]    Boolean IsRebootIfNeeded
    [OUT]   String JobId
};
```

## Parameters

`Id` Data type: `String`

Qualifiers: [id("0"), in]

Application identifier.

`Revision` Data type: `String`

Qualifiers: [id("1"), in]

Revision.

`IsMachineTarget` Data type: `Boolean`

Qualifiers: [id("2"), in]

`true` if the application targets a device.

`EnforcePreference` Data type: `UInt32`

Qualifiers: [id("3"), in, values]

Enforce preference. Possible values are:

| Value | Enforce preference |
| --- | --- |
| 0 | Immediate |
| 1 | NonBusinessHours |
| 2 | AdminSchedule |

`Priority` Data type: `String`

Qualifiers: [id("4"), in, valuemap]

Priority. Possible values are:

| Value |
| --- |
| Foreground |
| High |
| Normal |
| Low |

`IsRebootIfNeeded` Data type: `Boolean`

Qualifiers: [id("5"), in]

`true` if a reboot is needed.

`JobId` Data type: `String`

Qualifiers: [id("6"), out]

Job identifier.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).