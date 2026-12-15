---
title: Overview of Device Enrollment for Windows - Microsoft Intune | Microsoft Learn
description: Windows device enrollment in Intune gives you secure access to work apps, email, and files. Learn what changes on your PC and what IT support can manage.
canonicalUrl: https://learn.microsoft.com/en-us/intune/user-help/enrollment/overview-windows
platformId: 7edc3307-437e-5643-ac53-b8241b89aa41
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: maholdaa
ms.author: maholdaa
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.subservice: end-user
ms.topic: end-user-help
ms.date: 2026-12-01T00:00:00Z
document_id: dde515a2-5969-99e2-782a-b81ddeb81bdd
document_version_independent_id: dde515a2-5969-99e2-782a-b81ddeb81bdd
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/user-help/enrollment/overview-windows.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: user-help/enrollment/overview-windows
moniker_range_name: ''
source_path: intune/user-help/enrollment/overview-windows.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/user-help/enrollment/overview-windows.md
---

# Overview of Device Enrollment for Windows - Microsoft Intune

**Applies to**

- Windows

By enrolling your device in Intune, you get secure access to work or school apps on your mobile device, and access to apps in Intune Company Portal. The Company Portal app also monitors your device settings to make sure they meet your organization's requirements, and syncs things, such as apps, policies, and updates, from your organization to your device.

This article describes what to expect after you enroll your device for work.

## What happens on all devices after enrollment

After you enroll a device for work or school using Intune Company Portal:

- You can access your organization's network, email, and work files on the device.
- You can install work or school apps from the Company Portal website and app, and access them by signing in to your work or school account.
- Your work or school email is automatically set up.
- You can reset your phone to factory settings if it's lost or stolen.

### What happens on Windows PCs after enrollment

In addition to everything under [What happens on all devices after enrollment](overview-windows#what-happens-on-all-devices-after-enrollment), after you enroll a Windows device in Intune:

- Software installs on the device that enables your organization to manage the device. Your support person can automatically update this software.
- If your organization requires it, anti-malware and antivirus software is installed on the device.
- Intune requires access to the hard drive so that it can verify that the device meets device and security requirements. This requirement is the same kind of access that Intune needs on a mobile device, such as an Android or iOS device. IT support can't view or make changes to anything on your hard drive.
- Your IT support person can install work apps and updates on your device.

## IT support permissions

When you enroll your device, you are giving IT support permission to:

- Reset your device back to the manufacturer's default settings. This is helpful if the device is lost or stolen.
- Remove work-related files and business apps. Personal data and settings aren't removed.
- See the software installed on the device, including software you personally installed.
- Set requirements on your device, like requiring you to have a device password or PIN. Your org could limit how many times a user can enter an incorrect password, and lock the device after too many failed attempts.
- Require you to encrypt the data on your device to help protect company data, in case your device is lost or stolen.
- Require you to accept terms and conditions.
- Block you from using the device camera or screenshot feature. This restriction limits the sharing of work-related data.

## Device syncing for updates

Every eight hours, enrolled devices sync with Intune to get the latest updates and policies from your org. During check-in the device can:

- Download policy or app updates.
- Receive hardware inventory updates.
- Receive app inventory updates.