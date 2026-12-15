---
title: AppDeploymentTypeData Structure - Configuration Manager | Microsoft Learn
description: The AppDeploymentTypeData structure contains detection results for a set of deployment types.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypedata-structure
platformId: 74741df4-5cc7-1c1e-62df-7892d29dbd01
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
document_id: 1d6e4891-9465-88d4-04b7-08b491dce92d
document_version_independent_id: 4cee85a1-c9b5-47d6-85dd-4604be70e05f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypedata-structure.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/appdeploymenttypedata-structure
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypedata-structure.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypedata-structure.md
---

# AppDeploymentTypeData Structure - Configuration Manager

In Configuration Manager, the `AppDeploymentTypeData` structure contains detection results for a set of deployment types.

## Syntax

```
typedef struct tagAppDeploymentTypeData
{
    DWORD cbSize;
    DWORD dwCount;
    PAppDeploymentTypeItem pData;
}AppDeploymentTypeData;
```

## Members

`cbSize` The size of this structure to indicate version.

`dwCount` The number of discovered items.

`PAppDeploymentTypeItem` An array of discovered items.