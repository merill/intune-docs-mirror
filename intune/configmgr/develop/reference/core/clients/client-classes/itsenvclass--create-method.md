---
title: ITSEnvClass::Create - Configuration Manager | Microsoft Learn
description: Learn how the `Create` method creates an operating system deployment task sequence environment in the Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--create-method
platformId: 7ad1b7d5-c07a-40cf-d7ee-5c08c41f5f7a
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
document_id: ef8b7dda-db36-d6be-c922-ac0d6cd13f68
document_version_independent_id: 6b70d771-08fd-77ef-34f1-46fe4410a3ae
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--create-method.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/itsenvclass--create-method
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--create-method.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/itsenvclass--create-method.md
---

# ITSEnvClass::Create - Configuration Manager

In Configuration Manager, the `Create` method creates an operating system deployment task sequence environment.

## Syntax

```
[IDL]
HRESULT Create();
```

#### Parameters

None.

## Return Values

An `HRESULT` code. Possible values include, but are not limited to, the following value.

S\_OK The method succeeded.