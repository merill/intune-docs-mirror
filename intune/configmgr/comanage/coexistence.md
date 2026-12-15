---
title: Third-party MDM coexistence - Configuration Manager | Microsoft Learn
description: Learn about using a third-party MDM service with Configuration Manager
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/comanage/coexistence
platformId: 03552758-1d31-58d5-f487-9819a52c281d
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
ms.date: 2021-10-05T00:00:00Z
ms.subservice: co-management
ms.topic: article
ms.collection: tier3
document_id: c1dd2c27-cc36-fd0f-21f8-09290dadf031
document_version_independent_id: a5458fa2-0fe4-2c4b-11c0-54293fd1f16e
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/comanage/coexistence.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/comanage/coexistence
moniker_range_name: ''
source_path: intune/configmgr/comanage/coexistence.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/comanage/coexistence.md
---

# Third-party MDM coexistence - Configuration Manager

When you concurrently manage Windows 10 or later devices with both Configuration Manager and Microsoft Intune, this functionality is called [co-management](overview). When you manage devices with Configuration Manager and enroll to a third-party MDM service, this functionality is called *coexistence*. Having two management authorities for a single device can be challenging if not properly orchestrated between the two. With co-management, Configuration Manager and Intune balance the [workloads](workloads) to make sure there are no conflicts. This interaction doesn't exist with third-party services, so there are limitations with the management capabilities of coexistence.

The Configuration Manager client can coexist with a third-party MDM service on a device running Windows 10 version 1709 or later, and that's joined to Microsoft Entra ID. The device can be either of the following types:

- [Microsoft Entra joined](/en-us/azure/active-directory/devices/azureadjoin-plan) only. (This type is sometimes referred to as "cloud domain-joined")
- [Hybrid domain-joined](/en-us/azure/active-directory/devices/hybrid-azuread-join-plan), where the device is joined to your on-premises Active Directory and registered with your Microsoft Entra ID.

Note

It doesn't support [personally-owned devices](/en-us/windows/client-management/mdm/mdm-enrollment-of-windows-devices#connecting-personally-owned-devices-bring-your-own-device).

When the Configuration Manager client detects that a third-party MDM service is also managing the device, it automatically deactivates certain workloads in Configuration Manager. This behavior allows the MDM service to take over these functions. It also prevents conflicting settings on the client that could adversely impact the device and user experience. The following workloads in Configuration Manager are deactivated in this case:

- Resource access policies for VPN, Wi-Fi, email, and certificate settings
- Application management, including legacy packages
- Software update scanning and installation
- Endpoint protection, the Windows Defender suite of antimalware protection features
- Compliance policy for Conditional Access
- Device configuration
- Office Click-to-Run management

The Configuration Manager client avoids conflict with the third-party management authority by continuing the following read-only operations:

- Hardware and software inventory
- Asset Intelligence
- Software metering
- Power management reporting

For more information on the benefits of co-management with Configuration Manager and Intune, see [Co-management benefits](overview#benefits).