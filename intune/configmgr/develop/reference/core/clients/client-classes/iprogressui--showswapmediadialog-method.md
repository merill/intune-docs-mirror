---
title: IProgressUI::ShowSwapMediaDialog - Configuration Manager | Microsoft Learn
description: IProgressUI::ShowSwapMediaDialog method
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--showswapmediadialog-method
platformId: 048bcb3f-f36d-e8ea-b33c-bbd98644e2cd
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
ms.date: 2019-04-03T00:00:00Z
ms.subservice: sdk
ms.topic: reference
ms.collection: tier3
document_id: e869b1e5-4998-84b1-44aa-b78a883cd829
document_version_independent_id: d68dceb4-94ae-2800-2d6e-eb7a8f280558
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--showswapmediadialog-method.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/iprogressui--showswapmediadialog-method
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--showswapmediadialog-method.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--showswapmediadialog-method.md
---

# IProgressUI::ShowSwapMediaDialog - Configuration Manager

In Configuration Manager, the `ShowSwapMediaDialog` method displays message box to prompt a user to swap media.

## Syntax

```
[IDL]
HRESULT ShowSwapMediaDialog(
     BSTR pszTaskSequenceName,
     ULONG uMediaNumber
);
```

### Parameters

#### `pszTaskSequenceName`

Data type: `BSTR`

Qualifiers: [in]

Pointer to the name of the task sequence that is currently running. The value can be retrieved from the `_SMSTSPackageName` environment variable.

#### `uMediaNumber`

Data type: `ULONG`

Qualifiers: [in]

The value of the media item to be swapped by the user.

## Return values

An `HRESULT` code. Possible values include, but aren't limited to, the following value. There are no `HRESULT` values returned that are specific to this method.

S\_OK The method succeeded.