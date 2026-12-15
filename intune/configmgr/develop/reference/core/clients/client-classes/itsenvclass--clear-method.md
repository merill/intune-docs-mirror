---
title: ITSEnvClass::Clear - Configuration Manager | Microsoft Learn
description: Learn how to use the ITSEnvClass::Clear to clear an operating system deployment task sequence environment.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--clear-method
platformId: 3a2e233e-b396-6080-23eb-d2e0f8fe1823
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
document_id: d751c5c9-0ed8-7a2d-111b-2336ce77455f
document_version_independent_id: d7ea6e90-abec-679b-52bc-1a2ecb8b9bd3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--clear-method.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/itsenvclass--clear-method
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--clear-method.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--clear-method.md
---

# ITSEnvClass::Clear - Configuration Manager

In Configuration Manager, the `Clear` method clears an operating system deployment task sequence environment.

## Syntax

```
[IDL]
HRESULT Clear();
```

#### Parameters

None.

## Return Values

An `HRESULT` code. Possible values include, but are not limited to, the following value.

S\_OK The method succeeded.