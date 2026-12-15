---
title: Data Google sends to Intune - Microsoft Intune | Microsoft Learn
description: List of data that Google sends to Intune when Android enterprise device management is enabled with Intune.
canonicalUrl: https://learn.microsoft.com/en-us/intune/privacy/data-sharing/ref-google-to-intune
platformId: 8a2a85e4-49a0-4348-b19a-a3be0dd5cc71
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
- privacy
- sub-data-privacy
ms.date: 2022-04-08T00:00:00Z
ms.topic: reference
ms.reviewer: ''
document_id: cde3d1ae-e0fb-7412-3e99-b4082250b845
document_version_independent_id: cde3d1ae-e0fb-7412-3e99-b4082250b845
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/privacy/data-sharing/ref-google-to-intune.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: privacy/data-sharing/ref-google-to-intune
moniker_range_name: ''
source_path: intune/privacy/data-sharing/ref-google-to-intune.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/privacy/data-sharing/ref-google-to-intune.md
---

# Data Google sends to Intune - Microsoft Intune

When Android enterprise device management is enabled on a device, Microsoft Intune establishes a connection with Google and user and device information is shared between Intune and Google. Before Microsoft Intune can establish a connection, you must create a Google account.

The following table lists the data that Google sends to Intune when device management is enabled on an Android device:

| Data Google sends to Intune | Details | Used for | Example |
| --- | --- | --- | --- |
| Enterprise data | Customer's enterprise identifiers in Google. | Links the customer's information between Intune and Google. | **enterpriseId** example: LC04eik8a6.**Name**. The Administrator name as entered when configuring Android enterprise. Example: Joe Smith.**Admin email**. YourAdmin@gmail.com that was used when configuring Android enterprise. |
| Application data | Data for managed Play Store applications. | Targeting the application to users or devices as available or required. | **Application Name** example: Contoso Warehouse Inventory Application.**Unique Identifier to represent application** example: app:com.Contoso.Warehouse.InventoryTracking |
| Service account | Unique internal Google service account for use with specific customer calls. | Used for making calls into Google on the customer behalf (to view apps, devices, and more) | **Name** example: InternalAccount@InternalService.com.**Keys** example: ServiceAccountPassword |

To stop using Android enterprise device management with Microsoft Intune and delete the data, you must both disable the Microsoft Intune Android enterprise device management and also delete your Google account. Refer to Google account how to perform account management.