---
title: Manage Intune Company Portal preferences for macOS - Microsoft Intune | Microsoft Learn
description: Choose your preferences for single sign-on and in-app data collection in Company Portal for macOS.
canonicalUrl: https://learn.microsoft.com/en-us/intune/user-help/company-portal/manage-preferences-macos
platformId: 18d2886f-d621-02a1-ee72-6758517aed08
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: rishitasarin-ms
ms.author: rishitasarin
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.subservice: end-user
ms.topic: end-user-help
ms.date: 2024-10-08T00:00:00Z
document_id: a49566cd-4503-e1a3-1c82-597eee39f942
document_version_independent_id: a49566cd-4503-e1a3-1c82-597eee39f942
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/user-help/company-portal/manage-preferences-macos.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: user-help/company-portal/manage-preferences-macos
moniker_range_name: ''
source_path: intune/user-help/company-portal/manage-preferences-macos.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/user-help/company-portal/manage-preferences-macos.md
---

# Manage Intune Company Portal preferences for macOS - Microsoft Intune

Select your preferences for single sign-on and in-app data collection in Company Portal. To access your preferences:

1. Open the Company Portal app.
2. Go to the menu bar and select **Company Portal** &gt; **Preferences**.

## Single sign-on

Single sign-on (SSO) configures your work or school account so that you only have to authenticate once to access all cloud-based work apps and services. Preferences include:

- **Register device**: Register your device to enable SSO and gain access to protected resources. This setting is only available on devices enabled for platform SSO.
- **Deregister**: Remove device registration and disable SSO. To access protected resources again on this device, you must reregister. This setting is only available on devices enabled for platform SSO.
- **Remove account from this device**: Remove your work or school account and any SSO authentication tokens from the device.

To opt out of SSO on your Mac, select the checkbox next to **Don't ask me to sign in with single sign-on for this device**.

## Send usage data to Microsoft

This setting enables Microsoft to collect data about your Intune Company Portal usage. When the checkbox is selected, your in-app performance and usage data are automatically anonymized and shared with Microsoft to help improve the reliability and performance of our products. Your organization doesn't have control over the collection of this data and cannot change your preference.

To turn off data collection in Company Portal, deselect the checkbox next to **Allow Microsoft to collect usage data**.

## Advanced logging

Select the checkbox next to **Turn on advanced logging** to turn on verbose logging, which is used for troubleshooting, for Company Portal and MSAL. Company Portal logs certificate usage and network responses when advanced logging is turned on. Advanced logging is turned off by default. Keep this setting turned off unless otherwise instructed by your organization's IT administrator.