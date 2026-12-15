---
title: Client Runtime Requirements - Configuration Manager | Microsoft Learn
description: Learn about the client runtime requirements for applications that run on Microsoft Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/reqs/client-runtime-requirements
platformId: f98dcf34-bece-fe54-cfb4-308b434b2b59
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
document_id: 2d186666-4d6d-9a3d-8e95-a1170af4a680
document_version_independent_id: 3a94f2ec-e85f-6b71-9a3a-09bacbd6238f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/reqs/client-runtime-requirements.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/reqs/client-runtime-requirements
moniker_range_name: ''
source_path: intune/configmgr/develop/core/reqs/client-runtime-requirements.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/reqs/client-runtime-requirements.md
---

# Client Runtime Requirements - Configuration Manager

Applications that run on Microsoft Configuration Manager clients have the following runtime requirements.

## Managed Code

- Configuration Manager client
- Microsoft .NET Framework version 4

## VBScript

- Configuration Manager client
- Windows Script Host

## Windows 64-Bit Support

A 32-bit compiled application that uses Configuration Manager SDK interfaces to access Configuration Manager client or Configuration Manager server functionality works when it runs in 32-bit emulation on a 64-bit Windows operating system. However, a 64-bit compiled application that uses Configuration Manager SDK interfaces that access 32-bit Configuration Manager client or Configuration Manager server functionality does not work. Similarly, Configuration Manager SDK scripts do not work when the scripting host is a native 64-bit application. A Configuration Manager SDK script does work if it is called from within a 32-bit scripting host.

The Configuration Manager client has a native 64-bit version that is installed automatically on Windows 64-bit operating systems. Applications that relied on the 32-bit interfaces to be present may need to be re-compiled in a native 64-bit environment to interact with the Configuration Manager client APIs.

## General Requirements

For more information about Configuration Manager client requirements, see [Supported configurations](../../../core/plan-design/configs/supported-configurations).