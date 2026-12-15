---
title: Embedded Objects - Configuration Manager | Microsoft Learn
description: You cannot use Windows Management Instrumentation (WMI) to enumerate, query, get, or put embedded objects. You can only retrieve and store embedded objects through the parent instance.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/understand/embedded-objects
platformId: e5e14c48-63f7-1930-36d4-4123e18faa94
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
document_id: 2903e1e4-45fd-ea2e-ad47-8ed5fe259e64
document_version_independent_id: 0a1a25f1-fe97-8494-1548-8ee010b83623
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/understand/embedded-objects.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/understand/embedded-objects
moniker_range_name: ''
source_path: intune/configmgr/develop/core/understand/embedded-objects.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/understand/embedded-objects.md
---

# Embedded Objects - Configuration Manager

Configuration Manager embedded objects do not exist by themselves in the Common Information Model (CIM) repository — they exist within other objects. As a result, you cannot use Windows Management Instrumentation (WMI) to enumerate, query, get, or put embedded objects. You can only retrieve and store embedded objects through the parent instance.

Embedded objects are commonly used when accessing the site control file. In this case, special embedded objects, such as properties and property lists are used.

When a class or method contains an embedded object of an abstract type, such as `SMS_ScheduleToken`, you store and retrieve classes that are inherited from it. For example, instead of using `SMS_ScheduleToken`, you use one of the embedded objects inherited from it, such as `SMS_ST_RecurWeekly`.