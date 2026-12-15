---
title: Monitor migration - Configuration Manager | Microsoft Learn
description: Learn how to use the Configuration Manager console to monitor the progress and success of migration jobs.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/migration/planning-to-monitor-migration-activity
platformId: 48e22a7f-26b0-d816-8a7f-361c41283767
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
ms.topic: upgrade-and-migration-article
ms.collection: tier3
document_id: d2573b53-0c23-c267-4784-ca966bad8d3b
document_version_independent_id: aeb0d15e-5512-8121-c7a7-1146953a7a3d
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/migration/planning-to-monitor-migration-activity.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/migration/planning-to-monitor-migration-activity
moniker_range_name: ''
source_path: intune/configmgr/core/migration/planning-to-monitor-migration-activity.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/migration/planning-to-monitor-migration-activity.md
---

# Monitor migration - Configuration Manager

*Applies to: Configuration Manager (current branch)*

With Configuration Manager, you can monitor migration in the Configuration Manager console that connects to the destination hierarchy. In the Configuration Manager console in the **Administration** workspace, you can use the **Migration** node to monitor the progress and success of migration jobs. You can view summary information for each migration job that identifies objects that have migrated, those objects that have not yet migrated, and the number of objects that are excluded from a migration job. You will also see details about any migration problems.

## View Migration Progress

To view the progress of a migration job, use any of the following actions:

- In the **Administration** workspace of the Configuration Manager console, expand the **Migration Jobs** node, select a migration job, and then select the **Objects in Job** tab.
- Use the Configuration Manager log files to review the migration progress or to identify any problems. Migration Manager is the Configuration Manager process that tracks migration actions and records these in the migmctrl.log file in the **&lt;InstallationPath&gt;\LOGS** folder on the site server.

    Note

    If a migration job fails, review the details in the migmctrl.log file as soon as possible. The migration log entries are continually added to the file and overwrite old details. If the entries are overwritten, you might not be able to identify whether any problems that you might encounter with the migrated objects relate to migration issues. Migration activity is logged at the top-level site of the hierarchy regardless of the site your Configuration Manager console connects to when you configure migration.
- Use Configuration Manager reporting. Configuration Manager provides several built-in reports for migration, or you can edit those reports to fit your requirements. For more information about Configuration Manager reports, see [Introduction to reporting](../servers/manage/introduction-to-reporting).