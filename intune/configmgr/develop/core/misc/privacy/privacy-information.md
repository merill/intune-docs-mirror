---
title: Privacy Information - Configuration Manager | Microsoft Learn
description: Learn how information is handled by Configuration Manager SDK to better understand how to meet your privacy requirements as you build a program or script.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/misc/privacy/privacy-information
platformId: 6adc929e-a18d-a7de-06d9-1690f1b571a4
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
ms.topic: article
ms.collection: tier3
document_id: c2cc7b6c-5293-69e4-d500-bf86a9357b95
document_version_independent_id: 1eb81e5a-7a14-3738-0205-0deea11ebd60
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/misc/privacy/privacy-information.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/misc/privacy/privacy-information
moniker_range_name: ''
source_path: intune/configmgr/develop/core/misc/privacy/privacy-information.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/misc/privacy/privacy-information.md
---

# Privacy Information - Configuration Manager

The Configuration Manager SDK provides documentation and code samples demonstrating how to programmatically access Configuration Manager features. When you build a program or script by using the Configuration Manager SDK, Configuration Manager does not limit the types of information it transmits. For example, a program that identifies each computer and logon account could be used to transmit information between clients and servers.

No information is sent back to Microsoft by the Configuration Manager SDK unless you choose to send it to Microsoft.

Before writing any scripts or programs that are based on the information in the Configuration Manager SDK, consider your privacy requirements.