---
title: AppDeploymentTypeItem Structure - Configuration Manager | Microsoft Learn
description: Learn about the AppDeploymentTypeItem structure that contains detection results for an individual deployment type.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypeitem-structure
platformId: b74b275a-8463-0963-ddc5-19db48a913d8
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
document_id: 5fbfac3b-ae06-9ea9-db35-1d5aa2493995
document_version_independent_id: e021ad51-3e51-76cc-feb0-e3c4c7f4fa7d
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypeitem-structure.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/appdeploymenttypeitem-structure
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypeitem-structure.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/appdeploymenttypeitem-structure.md
---

# AppDeploymentTypeItem Structure - Configuration Manager

In Configuration Manager, the `AppDeploymentTypeItem` structure contains detection results for an individual deployment type.

## Syntax

```
typedef struct tagAppDeploymentTypeItem
{
    LPWSTR szId;
    DWORD dwRevision;
    AppDetectState eDetectState;
    DWORD dwErrorCode;
}AppDeploymentTypeItem, *PAppDeploymentTypeItem;
```

## Members

`szId` ID of the deployment item.

`dwRevision` Revision.

`eDetectState` Detect state.

dwErrorCode Error code.