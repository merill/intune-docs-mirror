---
title: Collections prerequisites - Configuration Manager | Microsoft Learn
description: Get prerequisites for using collections in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/clients/manage/collections/prerequisites-for-collections
platformId: baaba477-8879-45ca-3073-cf5c68ae60a8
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
ms.date: 2017-02-22T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: f1248341-eb2c-0c21-a908-fae7d9eae627
document_version_independent_id: 2f586dd3-8c4f-0ad5-9be4-6b17602ac9e6
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/clients/manage/collections/prerequisites-for-collections.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/clients/manage/collections/prerequisites-for-collections
moniker_range_name: ''
source_path: intune/configmgr/core/clients/manage/collections/prerequisites-for-collections.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/clients/manage/collections/prerequisites-for-collections.md
---

# Collections prerequisites - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Collections in Configuration Manager contain only dependencies within the product.

## Configuration Manager dependencies

| Dependency | More information |
| --- | --- |
| Reporting services point | The reporting services point site system role must be installed before you can run reports for collections. For more information, see [Introduction to reporting](../../../servers/manage/introduction-to-reporting). |
| Specific security permissions must have been granted to manage collections | You must have the following security permissions to manage compliance settings: - To create and manage collections: **Create**, **Delete**, **Modify**, **Modify Folder**, **Move Object**, **Read** and **Read Resource** for the **Collection** Object. - To manage collection settings: **Modify Collection Setting** for the **Collection** Object. The **Modify Folder** permission is required for all collection folders, including the root folder. |