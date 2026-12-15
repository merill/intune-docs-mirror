---
title: See a View by Using SQL Server - Configuration Manager | Microsoft Learn
description: The following examples demonstrate various Microsoft Configuration Manager SQL view queries.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/understand/how-to-see-a-configuration-manager-view-by-using-sql-server
platformId: 1dc6bf44-f687-d18b-041a-cc3f473b4f17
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
ms.topic: how-to
ms.collection: tier3
document_id: 36f8ba4d-db9a-d880-89cd-cb626990242b
document_version_independent_id: 02a99fb8-a3bd-cb5a-6ff5-3507c3e41f25
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/understand/how-to-see-a-configuration-manager-view-by-using-sql-server.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/understand/how-to-see-a-configuration-manager-view-by-using-sql-server
moniker_range_name: ''
source_path: intune/configmgr/develop/core/understand/how-to-see-a-configuration-manager-view-by-using-sql-server.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/understand/how-to-see-a-configuration-manager-view-by-using-sql-server.md
---

# See a View by Using SQL Server - Configuration Manager

The following examples demonstrate various Microsoft Configuration Manager SQL view queries.

## Examples

#### To determine the display name of a resource type from the resource type number

- In SQL Server, query the Configuration Manager database with the following SQL statement:

```
select DisplayName from v_ResourceMap where ResourceType=5
```

#### To determine discovery properties for a particular resource type

- In SQL Server, query the Configuration Manager database with the following SQL statement:

```
select * from v_ResourceAttributeMap where ResourceType=5
```

#### To list the inventory groups for a particular resource type

- In SQL Server, query the Configuration Manager database with the following SQL statement:

```
select InvClassName from v_GroupMap where ResourceType = 5
```