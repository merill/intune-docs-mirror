---
title: GetEvaluationState Method - Configuration Manager | Microsoft Learn
description: The GetEvaluationState Windows Management Instrumentation (WMI) class method in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/sdk/getevaluationstate-method-in-class-ccm_applicationpolicy
platformId: 60483fb6-0da0-b5bf-9775-02abaf612dae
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
document_id: 1606084b-b5b5-f352-a591-3d61be382742
document_version_independent_id: 66f999e7-053d-e086-83a3-9b332df6eaf3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/sdk/getevaluationstate-method-in-class-ccm_applicationpolicy.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/sdk/getevaluationstate-method-in-class-ccm_applicationpolicy
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/sdk/getevaluationstate-method-in-class-ccm_applicationpolicy.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/sdk/getevaluationstate-method-in-class-ccm_applicationpolicy.md
---

# GetEvaluationState Method - Configuration Manager

The `GetEvaluationState` Windows Management Instrumentation (WMI) class method in Configuration Manager.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 GetEvaluationState
{
    [IN]    String PolicyId
    [IN]    String PolicyRevision
    [IN]    Boolean IsMachineTarget
    [OUT]   Object PolicyEvalState
    [OUT]   Object AppEvalState
};
```

## Parameters

`PolicyId` Data type: `String`

Qualifiers: [id("0"), in]

Policy identifier.

`PolicyRevision` Data type: `String`

Qualifiers: [id("1"), in]

Policy revision.

`IsMachineTarget` Data type: `Boolean`

Qualifiers: [id("2"), in]

`true` if it's a device targeted application.

`PolicyEvalState` Data type: `CCM_EvaluationState`

Qualifiers: [id("3"), out]

Policy evaluation state.

`AppEvalState` Data type: `CCM_EvalutationState`

Qualifiers: [id("4"), out]

Application evaluation state.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).