---
title: Diagnostics and usage data - Configuration Manager | Microsoft Learn
description: Learn about the diagnostics and usage data that Configuration Manager collects about itself.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/plan-design/diagnostics/diagnostics-and-usage-data
platformId: 51262ba7-232e-abf2-33ce-9454c5fe49b5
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
ms.date: 2021-08-10T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: 66697413-ec02-c896-4da0-7ae2a03b22b0
document_version_independent_id: b08e6e09-c609-ee05-9bb0-eed7e3c5dbcd
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/plan-design/diagnostics/diagnostics-and-usage-data.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/plan-design/diagnostics/diagnostics-and-usage-data
moniker_range_name: ''
source_path: intune/configmgr/core/plan-design/diagnostics/diagnostics-and-usage-data.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/plan-design/diagnostics/diagnostics-and-usage-data.md
---

# Diagnostics and usage data - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Configuration Manager collects diagnostics and usage data about itself, which is used by Microsoft to improve the installation experience, quality, and security of future releases. With version 2509, no further changes or updates are planned for diagnostic and usage data collection.

Each Configuration Manager hierarchy enables diagnostics and usage data. It consists of SQL Server queries that run on a weekly basis on each primary site and at the central administration site (CAS). When the hierarchy uses a CAS, child primary sites replicate their data to that CAS. At the top-level site of your hierarchy, the [service connection point](../../servers/deploy/configure/about-the-service-connection-point) submits this information when it checks for updates. If the service connection point is in offline mode, you transfer the information by using the [service connection tool](../../servers/manage/use-the-service-connection-tool).

Note

Configuration Manager collects data only from the site's SQL Server database, and it doesn't collect data directly from clients or site servers.

For more information, see the [Microsoft privacy statement](https://privacy.microsoft.com/privacystatement).

Next, learn about how Microsoft uses the diagnostics and usage data that Configuration Manager collects:

Tip

The **ConfigurationManager** PowerShell module also collects usage data. For more information, see [Configuration Manager cmdlet library privacy statement](/en-us/powershell/sccm/privacy-statement).

Some of the tools that are included with Configuration Manager collect usage data. For more information, see [Diagnostic usage data for tools](tools).