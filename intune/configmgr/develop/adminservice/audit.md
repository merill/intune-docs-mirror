---
title: How to view authorization failure message in administration service - Configuration Manager | Microsoft Learn
description: Learn how to audit authorization failure message in administration service.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/adminservice/audit
platformId: 887f50c9-0e78-3f21-a7c5-a517ddd3cd6d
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
ms.date: 2023-03-30T00:00:00Z
ms.topic: how-to
ms.custom: sfi-image-nochange
document_id: d724acdb-91d2-9f81-5aea-fff6a84d34f2
document_version_independent_id: d724acdb-91d2-9f81-5aea-fff6a84d34f2
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/adminservice/audit.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/adminservice/audit
moniker_range_name: ''
source_path: intune/configmgr/develop/adminservice/audit.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/adminservice/audit.md
---

# How to view authorization failure message in administration service - Configuration Manager

*Applies to version 2303 or later.*

You can view audit messages about authorization failure in admin service along with request details and status messages.

These messages are shown in 'All Status Message' at 'Status Message Queries' in 'Monitoring' ribbon. Previously these failures were logged in log files.

With the audit messages we intend to avoid inconvenience of log files rollback. Details about the user, resource access attempts and the number of attempts for all the authorized requests made by user in a day are available. You can also audit read operations for HTTPS requests and for cloud-initiated operations. This is to help admins to scope permission and roles of users while also determining if there are any malicious users.

Note

All unauthorized requests are aggregated for 24 hours before being sent to the status message viewer. The status message viewer includes a count of the total number of unauthorized requests received by administration service a day before.

## Steps to view the audit messages:

1. Navigate to Monitoring on the console.
2. Select Status Message Queries in the System Status Folder.
3. From the list of all queries, right click on the "All Status Messages" query.
4. From the pop up, click on Show Messages.

    ![Screenshot of a pop up with Show messages option.](media/13022894-audit-admin-service-show-messages.png)
5. Select the duration of status messages from the “All Status Messages” pop-up window.

    ![Screenshot of the wizard showing option to select duration of status message.](media/13022894-audit-admin-service-duration-of-status-messages.png)
6. After clicking the OK button all the messages will be shown in Status Messages viewer
7. You can then filter messages related to only Unauthorized Users.
8. Click on funnel icon on top bar to show "Filter Status Message" popup.
9. In Filter Status Messages popup fill Message ID as **11618**

    ![Screenshot of the wizard showing option to filter status messages.](media/13022894-audit-admin-service-filter-status-message.png)
10. All the messages related to unauthorized users request will be filtered out with message description. Details about the user and their action will be shown.

    ![Screenshot of the wizard showing filtered status messages.](media/13022894-audit-admin-service-show-filtered-messages.png)