---
title: Data transfers between sites - Configuration Manager | Microsoft Learn
description: Learn how Configuration Manager moves data between sites, and how you can manage the transfer of the data across your network.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/plan-design/hierarchy/data-transfers-between-sites
platformId: a57682d8-b67c-19d2-d462-36d044de978a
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
ms.date: 2019-08-09T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: de5c8ac4-6f6f-fd47-2142-c72301934fcb
document_version_independent_id: c7685237-134f-9b64-3fdf-3d46fb926768
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/plan-design/hierarchy/data-transfers-between-sites.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/plan-design/hierarchy/data-transfers-between-sites
moniker_range_name: ''
source_path: intune/configmgr/core/plan-design/hierarchy/data-transfers-between-sites.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/plan-design/hierarchy/data-transfers-between-sites.md
---

# Data transfers between sites - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Configuration Manager uses *file-based replication* and *database replication* to transfer different types of information between sites. Learn about how Configuration Manager moves data between sites, and how you can manage the transfer of data across your network.

## Types of replication

### File-based replication

Configuration Manager uses file-based replication to transfer file-based data between sites in your hierarchy. This data includes applications and packages that you want to deploy to distribution points in child sites. It also handles unprocessed discovery data records that the site transfers to its parent site and then processes.

For more information, see [File-based replication](file-based-replication).

### Database replication

Configuration Manager database replication uses SQL Server to transfer data. It uses this method to merge changes in its site database with the information from the database at other sites in the hierarchy.

For more information, see [Database replication](database-replication).

For help with troubleshooting SQL Server replication, see [Troubleshoot SQL Server replication](../../servers/manage/replication/overview).