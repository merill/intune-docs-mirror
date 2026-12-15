---
title: Troubleshoot BitLocker - Configuration Manager | Microsoft Learn
description: Learn how to troubleshoot problems with BitLocker management in Configuration Manager
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/protect/tech-ref/bitlocker/troubleshoot
platformId: 252ff8f1-a98a-64b7-5f23-3df282f1d486
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: aanavath
ms.author: aanavath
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
ms.date: 2019-11-29T00:00:00Z
ms.subservice: protect
ms.topic: troubleshooting
ms.collection: tier3
document_id: 6b5e82cc-d641-a148-6277-ace32bf1fee3
document_version_independent_id: 7dfcf122-da46-eb5f-44f1-6ac2f307e775
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/protect/tech-ref/bitlocker/troubleshoot.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/protect/tech-ref/bitlocker/troubleshoot
moniker_range_name: ''
source_path: intune/configmgr/protect/tech-ref/bitlocker/troubleshoot.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/protect/tech-ref/bitlocker/troubleshoot.md
---

# Troubleshoot BitLocker - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Use the information in this article to help you troubleshoot issues with BitLocker management in Configuration Manager.

## Server error in self-service

When trying to open the self-service portal (`https://webserver.contoso.com/SelfService`) for the first time, you see the following error message:

```error
Configuration Error - Server Error in '/SelfService' Application

Description: An error occurred during the processing of a configuration file required to service this request. Please review the specific error details below and modify your configuration file appropriately.

Parser Error Message: Could not load file or assembly 'System.Web.Mvc, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31bf3856ad364e35' or one of its dependencies. The system cannot find the file specified.
```

To fix this issue, make sure you installed the [prerequisite](../../plan-design/bitlocker-management#prerequisites) for **Microsoft ASP.NET MVC 4.0** on the web server.