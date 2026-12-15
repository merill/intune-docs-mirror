---
title: CCM_InstalledDeploymentType Class - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the CCM_InstalledDeploymentType Windows Management Instrumentation class is an SMS Provider server class that represents an installed deployment type.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/ccm_installeddeploymenttype-client-wmi-class
platformId: e573c031-76eb-6377-6501-941eb79ee6c3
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
document_id: fda10ae0-5fc8-f1fe-c8fc-560d0f81a8c4
document_version_independent_id: 8d0c1a84-cd0d-7085-7c1e-d55ad2905c60
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/ccm_installeddeploymenttype-client-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/ccm_installeddeploymenttype-client-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/ccm_installeddeploymenttype-client-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/ccm_installeddeploymenttype-client-wmi-class.md
---

# CCM_InstalledDeploymentType Class - Configuration Manager

The `CCM_InstalledDeploymentType` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents an installed deployment type.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class CCM_InstalledDeploymentType :
{
    String Id;
    String Revision;
};
```

## Methods

The `CCM_InstalledDeploymentType` class does not define any methods.

## Properties

`Id` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Identifier.

`Revision` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Revision.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).