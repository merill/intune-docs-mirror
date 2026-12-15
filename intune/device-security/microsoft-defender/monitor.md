---
title: Monitor Microsoft Defender for Endpoint with Microsoft Intune - Microsoft Intune | Microsoft Learn
description: Learn how to monitor device compliance and onboarding status for Microsoft Defender for Endpoint with Microsoft Intune in the admin center.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-defender/monitor
platformId: c7330e3a-80bc-4ced-54a2-635aee3f2724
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
- sub-secure-endpoints
ms.reviewer: laarrizz
ms.subservice: protect
ms.date: 2026-04-28T00:00:00Z
ms.topic: how-to
ms.custom: msecd-doc-authoring-1012
document_id: 7d426be6-f36f-841e-85b3-fd94ded2f075
document_version_independent_id: 7d426be6-f36f-841e-85b3-fd94ded2f075
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-defender/monitor.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-defender/monitor
moniker_range_name: ''
source_path: intune/device-security/microsoft-defender/monitor.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-defender/monitor.md
---

# Monitor Microsoft Defender for Endpoint with Microsoft Intune - Microsoft Intune

When you integrate Microsoft Intune and Microsoft Defender for Endpoint, you can monitor device compliance and onboarding status in the Microsoft Intune admin center to verify that devices are protected.

## Monitor device compliance

Monitor the state of devices that have the Microsoft Defender for Endpoint compliance policy.

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Devices** &gt; **Compliance**. On the **Monitor** tab, select **Noncompliant devices**.
3. Find your Microsoft Defender for Endpoint policy in the list, and see which devices are compliant or noncompliant.

For more information about reports, see [Intune reports](../../device-management/reports/overview).

## View onboarding status

To view the onboarding status of your Intune-managed devices:

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Endpoint security** &gt; **Overview**.

    The default *Summary* tab includes a **Windows devices onboarded onto Microsoft Defender for Endpoint** visualization report that displays the count of devices reporting status from the Defender for Endpoint sensor.