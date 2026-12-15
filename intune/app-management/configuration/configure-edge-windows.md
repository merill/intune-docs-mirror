---
title: Configure Microsoft Edge for Windows with Intune - Microsoft Intune | Microsoft Learn
description: Use Intune configuration policies with Edge for Windows to ensure corporate websites are always accessed with safeguards in place.
canonicalUrl: https://learn.microsoft.com/en-us/intune/app-management/configuration/configure-edge-windows
platformId: 30e74378-90f8-870b-e7d0-7326dd671733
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
- Windows
ms.subservice: apps
ms.date: 2024-08-08T00:00:00Z
ms.topic: how-to
ms.reviewer: demerson
document_id: ab768b84-b8e0-7d18-e194-bb902509c3bf
document_version_independent_id: ab768b84-b8e0-7d18-e194-bb902509c3bf
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/app-management/configuration/configure-edge-windows.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: app-management/configuration/configure-edge-windows
moniker_range_name: ''
source_path: intune/app-management/configuration/configure-edge-windows.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/app-management/configuration/configure-edge-windows.md
---

# Configure Microsoft Edge for Windows with Intune - Microsoft Intune

Edge for Windows is designed to enable users to browse the web and supports multi-identity. Users can add a work account, as well as a personal account, for browsing. There is complete separation between the two identities, which is also offered in other Microsoft mobile apps.

This feature applies to:

- Applies to Windows 11 22H2

Note

Edge for Windows doesn't consume settings that users set for the native browser on their devices, because Edge for Windows can't access these settings.

The richest and broadest protection capabilities for Microsoft 365 data are available when you subscribe to the Enterprise Mobility + Security suite, which includes Microsoft Intune and Microsoft Entra ID P1 or P2 features.

## Add an app configuration policy for Edge as a managed app on Windows devices

To create a **Managed apps** app configuration policy for Microsoft Edge on Windows, see [Add an app configuration policy for managed apps on Windows devices](configure-managed-apps#add-an-app-configuration-policy-for-managed-apps-on-windows-devices). Select the **Microsoft Edge for Windows** application when creating the app configuration policy. After the configuration is created, you can assign the policy to groups of users.

Note

For more information about policies for Microsoft Edge for Windows, see [Microsoft Edge - Policies](/en-us/deployedge/microsoft-edge-policies).