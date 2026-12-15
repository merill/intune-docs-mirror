---
title: CCM_PowerManagementClientOptoutSetting Class - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the CCM_PowerManagementClientOptoutSetting Windows Management Instrumentation class is an SMS Provider server class that represents the settings that allow users to exclude their device from power management.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/ccm_powermanagementclientoptoutsetting-client-wmi-class
platformId: 1d658cfe-c814-0e89-74cf-2d0e5d6156a4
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
document_id: 5fddd989-9d0c-8111-df02-9f79c11b3c8d
document_version_independent_id: b52028fd-8255-3e39-4ab8-2a3c95149223
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/ccm_powermanagementclientoptoutsetting-client-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/ccm_powermanagementclientoptoutsetting-client-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/ccm_powermanagementclientoptoutsetting-client-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/ccm_powermanagementclientoptoutsetting-client-wmi-class.md
---

# CCM_PowerManagementClientOptoutSetting Class - Configuration Manager

The `CCM_PowerManagementClientOptoutSetting` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the settings that allow users to exclude their device from power management.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class CCM_PowerManagementClientOptoutSetting :
{
    Boolean AdminAllowOptout;
    Boolean EffectiveClientOptOut;
    Boolean IsClientOptOut;
};
```

## Methods

The `CCM_PowerManagementClientOptoutSetting` class does not define any methods.

## Properties

`AdminAllowOptOut` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if the Admin allows users to exclude their device from power management.

`EffectiveClientOptOut` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if the result of AdminAllowOptOut and IsClientOptOut is ClientOptOut.

`IsClientOptOut` Data type: `Boolean`

Access type: Read/Write

Qualifiers: none

`true` if the user has excluded their device from power management.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).