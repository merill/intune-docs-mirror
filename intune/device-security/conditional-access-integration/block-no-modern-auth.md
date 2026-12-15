---
title: Block Apps with No Modern Authentication on Intune - Microsoft Intune | Microsoft Learn
description: Learn about applications and modern authentication (MSAL) using Microsoft Intune.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/conditional-access-integration/block-no-modern-auth
platformId: 967d3ee6-3848-7d0e-ba0e-d587f0f55f11
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- sub-device-compliance
ms.subservice: protect
ms.date: 2024-03-28T00:00:00Z
ms.topic: article
ms.reviewer: beflamm
document_id: 40f57625-acdd-8750-9496-9dae360d8dd1
document_version_independent_id: 40f57625-acdd-8750-9496-9dae360d8dd1
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/conditional-access-integration/block-no-modern-auth.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/conditional-access-integration/block-no-modern-auth
moniker_range_name: ''
source_path: intune/device-security/conditional-access-integration/block-no-modern-auth.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/conditional-access-integration/block-no-modern-auth.md
---

# Block Apps with No Modern Authentication on Intune - Microsoft Intune

App-based Conditional Access with app protection policies rely on applications using [modern authentication](https://support.office.com/article/Using-Office-365-modern-authentication-with-Office-clients-776c0036-66fd-41cb-8928-5495c0f9168a), which is an implementation of OAuth2. Most current Office mobile and desktop applications use modern authentication. However, there are third-party apps and older Office apps that use other authentication methods, like basic authentication and forms-based authentication.

## Block access to apps

To block access to apps that don't use modern authentication, use Intune app protection policies to implement Conditional Access. For more information, see [App-based Conditional Access with Intune](app-based-policies).

## Additional information

For more information about Microsoft Entra Conditional Access, see the following topics:

- [What is Conditional Access in Microsoft Entra ID?](/en-us/entra/identity/conditional-access/overview)
- [How app-based Conditional Access works](app-based-policies#how-app-based-conditional-access-works)