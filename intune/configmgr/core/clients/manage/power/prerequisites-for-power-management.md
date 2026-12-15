---
title: Prerequisites for power management - Configuration Manager | Microsoft Learn
description: Get the prerequisites for power management in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/clients/manage/power/prerequisites-for-power-management
platformId: 4e3fbbca-b9db-23a9-371e-1ad736e17fba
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
ms.date: 2016-10-06T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: 72109318-20e3-e05e-5bcf-49039a629107
document_version_independent_id: d292c29b-5dc9-add9-59a0-1350245140d4
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/clients/manage/power/prerequisites-for-power-management.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/clients/manage/power/prerequisites-for-power-management
moniker_range_name: ''
source_path: intune/configmgr/core/clients/manage/power/prerequisites-for-power-management.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/clients/manage/power/prerequisites-for-power-management.md
---

# Prerequisites for power management - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Power management in Configuration Manager has external dependencies and dependencies within the product.

## Dependencies external to Configuration Manager

The following table lists the dependencies external to Configuration Manager for using power management.

| Dependency | More information |
| --- | --- |
| Client computers must be able to support the required power states | To use all features of power management, client computers must be able to support the sleep, hibernate, wake from sleep, and wake from hibernate actions. You can use the **Power Capabilities** report to determine if computers can support these actions. For more information, see [Power Capabilities report](monitor-and-plan-for-power-management#BKMK_Capabilites) in the topic [How to monitor and plan for power management](monitor-and-plan-for-power-management). |

## Configuration Manager dependencies

The following table lists the dependencies within Configuration Manager for using power management.

| Dependency | More Information |
| --- | --- |
| Power management must be enabled before you can create and monitor power plans. | For information about how to enable and configure power management, see [Configuring power management](configuring-power-management). |
| Reporting services point | You must configure a reporting services point before you can view power management reports. For more information, see [Introduction to reporting](../../../servers/manage/introduction-to-reporting). |