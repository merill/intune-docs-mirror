---
title: Check device status on Intune Company Portal website - Microsoft Intune | Microsoft Learn
description: Check device status to verify whether or not your device has access to work resources.
canonicalUrl: https://learn.microsoft.com/en-us/intune/user-help/compliance/validate-status-company-portal-website
platformId: 540d338f-9d04-409d-4de9-1be1911300fe
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: madakeva
ms.author: madakeva
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.subservice: end-user
ms.topic: end-user-help
ms.date: 2024-11-08T00:00:00Z
document_id: 2199c85c-fea4-1593-ded4-d258959ad18b
document_version_independent_id: 2199c85c-fea4-1593-ded4-d258959ad18b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/user-help/compliance/validate-status-company-portal-website.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: user-help/compliance/validate-status-company-portal-website
moniker_range_name: ''
source_path: intune/user-help/compliance/validate-status-company-portal-website.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/user-help/compliance/validate-status-company-portal-website.md
---

# Check device status on Intune Company Portal website - Microsoft Intune

**Applies to:**

- Android
- iOS/iPadOS
- macOS
- Windows

Remotely check the status of a device from the Company Portal website. During a status check, Company Portal assesses the selected device to determine whether or not it has work access.

## Check status

To check the status of a device:

1. Sign in to the [Company Portal website](https://go.microsoft.com/fwlink/?linkid=2010980).
2. Go to **Devices**, and then select your device.
3. Under **Status**, select **Check status**. Wait while Company Portal checks your device.

## Device status

After the check, the status updates to show the most current state of your device.

- **Can access**: Your device is allowed to access work or school resources.
- **Out of compliance - can still access company resources**: Your device is allowed to access work or school resources, but one or more settings don't meet your organization's requirements. Update your device settings by the date shown to keep your access.
- **Cannot access company resources**: Your device isn't allowed to access work or school resources. Make the required changes to gain access.

The specific requirements and next steps are determined by your organization's policies. If you're required to make any changes to your device, Company Portal will include that information next to the device status.