---
title: Security and privacy for power management - Configuration Manager | Microsoft Learn
description: Get security and privacy information for power management in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/clients/manage/power/security-and-privacy-for-power-management
platformId: 938a2f55-307c-b62e-d38d-8c4c33d043a0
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
ms.date: 2017-04-23T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: a442a0db-cf7e-b12b-b137-f087672a741a
document_version_independent_id: a65bb76e-0538-7d03-7c5e-ad212cb111da
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/clients/manage/power/security-and-privacy-for-power-management.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/clients/manage/power/security-and-privacy-for-power-management
moniker_range_name: ''
source_path: intune/configmgr/core/clients/manage/power/security-and-privacy-for-power-management.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/clients/manage/power/security-and-privacy-for-power-management.md
---

# Security and privacy for power management - Configuration Manager

*Applies to: Configuration Manager (current branch)*

This section contains security and privacy information for power management in Configuration Manager.

## Security best practices for power management

There are no security-related best practices for power management.

## Privacy information for power management

Power management uses features that are built into Windows to monitor power usage and to apply power settings to computers during business hours and nonbusiness hours. Configuration Manager collects power usage information from computers, which includes data about when a user is using a computer. Although Configuration Manager monitors power usage for a collection rather than for each computer, a collection can contain just one computer. Power management is not enabled by default and must be configured by an administrator.

The power usage information is stored in the Configuration Manager database and is not sent to Microsoft. Detailed information is retained in the database for 31 days and summarized information is retained for 13 months. You cannot configure the deletion interval.

Before you configure power management, consider your privacy requirements.