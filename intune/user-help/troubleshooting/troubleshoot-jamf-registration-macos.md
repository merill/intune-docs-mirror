---
title: Resolve Enrollment Issues on Macs Integrated with Jamf - Microsoft Intune | Microsoft Learn
description: Fix Company Portal device registration errors on Macs managed by Jamf Pro. Learn how to resolve Account not onboarded and Device is already enrolled issues.
canonicalUrl: https://learn.microsoft.com/en-us/intune/user-help/troubleshooting/troubleshoot-jamf-registration-macos
platformId: 82a6d539-7eec-5c2d-9bf4-7f8f479651a1
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.subservice: end-user
ms.topic: end-user-help
ms.date: 2026-12-01T00:00:00Z
ms.reviewer: beflamm
document_id: 9195c6c1-6575-f013-f14f-b3a8f70ec9e0
document_version_independent_id: 9195c6c1-6575-f013-f14f-b3a8f70ec9e0
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/user-help/troubleshooting/troubleshoot-jamf-registration-macos.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: user-help/troubleshooting/troubleshoot-jamf-registration-macos
moniker_range_name: ''
source_path: intune/user-help/troubleshooting/troubleshoot-jamf-registration-macos.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/user-help/troubleshooting/troubleshoot-jamf-registration-macos.md
---

# Resolve Enrollment Issues on Macs Integrated with Jamf - Microsoft Intune

**Applies to macOS**

This article is for employees and students setting up a Mac for work or school access using Intune Company Portal. It describes how to resolve device registration issues on Macs managed by Jamf Pro. The Intune Company Portal app flags Jamf Pro-managed devices for the following device registration issues:

- Account not onboarded.
- Device is already enrolled.

## Account not onboarded

For a device to successfully enroll and register for work, use Jamf Self Service to open the Intune Company Portal. If you open the Company Portal app any other way, the device enrolls and registers without its connection to Jamf, which results in the *Account not onboarded* message.

To resolve this issue, exit Company Portal. Then open the Jamf Self Service app and select the Company Portal app that's available there to begin device registration.

## Device is already enrolled

The following actions can result in multiple instances of your device showing up in the Intune Company Portal and failed enrollment:

- The device you're using was previously enrolled, and it unenrolled from the Jamf service correctly but didn't successfully unenroll from the Microsoft Intune service.
- Several attempts to register the device were made.

Contact your support person for help with unenrolling your device, or see [Troubleshoot Jamf Pro integration- The device was previously enrolled in Intune](/en-us/troubleshoot/mem/intune/device-protection/troubleshoot-jamf#cause-6---the-device-was-previously-enrolled-in-intune) for steps to properly unenroll the device. Sign in to the Intune Company Portal app or [Company Portal website](https://go.microsoft.com/fwlink/?linkid=2010980) and go to **Help & support** for your organization's support information.