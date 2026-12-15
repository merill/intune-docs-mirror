---
title: Manage access to Exchange without device management - Microsoft Intune | Microsoft Learn
description: Use Microsoft Intune to give employees access to their Microsoft 365 Exchange Online email without setting up a device management system.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/conditional-access-integration/manage-exchange-access
platformId: 56d7399e-198e-8f2e-4ec6-bdeb273ccaa2
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: c-demello
ms.author: cdemello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- sub-device-compliance
ms.subservice: protect
ms.date: 2024-11-07T00:00:00Z
ms.topic: archived
document_id: 258e33b6-8f5c-115a-e2e9-5830f3698aef
document_version_independent_id: 258e33b6-8f5c-115a-e2e9-5830f3698aef
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/conditional-access-integration/manage-exchange-access.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/conditional-access-integration/manage-exchange-access
moniker_range_name: ''
source_path: intune/device-security/conditional-access-integration/manage-exchange-access.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/conditional-access-integration/manage-exchange-access.md
---

# Manage access to Exchange without device management - Microsoft Intune

When you use Microsoft Intune, you can still manage employee access to their work email through Microsoft 365 Exchange Online without the overhead of enrolling their devices. This limited access through Exchange Online for unenrolled devices can be accomplished using app-based Conditional Access policies.

To complete the necessary steps, confirm you have licenses for Microsoft 365, or Microsoft Entra ID P1 and Intune. Employees need to have a [supported iOS/iPadOS or Android device](../../fundamentals/ref-supported-platforms).

If you decide to set up a device management system, you can, as this type of app protection works independently of device management.

## Action plan

1. [Learn about Conditional Access](overview).
2. [Learn about app-based Conditional Access](app-based-policies).
3. [Set up app-based Conditional Access policies for Exchange Online](create-app-based-policy).
4. [Block apps that can't be managed](block-no-modern-auth). Specifically, block apps that don't use the Microsoft Authentication Library (MSAL).
5. (Optional) [Set up app-based Conditional Access policies for SharePoint Online](create-app-based-policy). These policies block access to your company data from apps that can't be managed and secured. The policies also limit access through SharePoint mobile.

## What to tell employees and students

- Ask your employees and students to download and install Microsoft Outlook or Microsoft SharePoint for iOS/iPadOS from the Apple App Store or for Android from the Google Play Store.
- If you block access to apps that don't use modern authentication, let the employees and students know of this restriction.