---
title: IProgressUI::CloseProgressDialog - Configuration Manager | Microsoft Learn
description: IProgressUI::CloseProgressDialog method
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--closeprogressdialog-method
platformId: c69b3021-577c-a0b5-be84-042ff5cacc7c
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
document_id: 4d1e45c8-c30b-0937-b161-763a6294bbdb
document_version_independent_id: 4259c4f6-fd95-81c1-222c-b3fd40ee7fc1
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--closeprogressdialog-method.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/iprogressui--closeprogressdialog-method
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--closeprogressdialog-method.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui--closeprogressdialog-method.md
---

# IProgressUI::CloseProgressDialog - Configuration Manager

In Configuration Manager, the `CloseProgressDialog` method closes open instances of `IProgressUI`.

## Syntax

```
[IDL]
HRESULT CloseProgressDialog();
```

## Parameters

None

## Return values

An `HRESULT` code. Possible values include, but aren't limited to, the following value. There are no `HRESULT` values returned that are specific to this method.

S\_OK The method succeeded.