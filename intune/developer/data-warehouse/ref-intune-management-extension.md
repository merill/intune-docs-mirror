---
title: IntuneManagementExtension Entity - Microsoft Intune | Microsoft Learn
description: Reference topic for the IntuneManagementExtension Entity category of entity collections in the Intune Data Warehouse API.
canonicalUrl: https://learn.microsoft.com/en-us/intune/developer/data-warehouse/ref-intune-management-extension
platformId: eae796d3-1509-9c32-dc3f-d320c2674981
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.reviewer: jamiesil
ms.subservice: developer
ms.date: 2024-10-30T00:00:00Z
ms.topic: reference
document_id: a6453b7b-8ca0-12f4-0c6d-608bf6e479d3
document_version_independent_id: a6453b7b-8ca0-12f4-0c6d-608bf6e479d3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/developer/data-warehouse/ref-intune-management-extension.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: developer/data-warehouse/ref-intune-management-extension
moniker_range_name: ''
source_path: intune/developer/data-warehouse/ref-intune-management-extension.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/developer/data-warehouse/ref-intune-management-extension.md
---

# IntuneManagementExtension Entity - Microsoft Intune

The **intuneManagementExtensions** category contains entities for mobile devices that track information such as:

- Versions of an IntuneManagementExtension
- Installation status of an IntuneManagementExtension

## intuneManagementExtensionVersions

The **intuneManagementExtensionVersion** entity lists all the versions used by intuneManagementExtensions.

| Property | Description | Example |
| --- | --- | --- |
| extensionVersionKey | Unique identifier of the intuneManagementExtensions version. | 1 |
| extensionVersion | The 4 digit version number. | 1.0.2.0 |

## intuneManagementExtensionHealthStates

The **intuneManagementExtensionHealthState** lists all possible health states of the intuneManagementExtensions.

| Property | Description | Example |
| --- | --- | --- |
| extensionStateKey | Unique identifier of health state. | 2 |
| extensionState | Health state of a IntuneManagementExtension. | Healthy |

## intuneManagementExtensions

The **intuneManagementExtension** lists the IntuneManagementExtensions health on each Windows 10 device per day. The data is retained for the last 60 days.

| Property | Description | Example |
| --- | --- | --- |
| dateKey | Unique identifier of the Date. | 123 |
| tenantKey | Unique identifier of the Tenant. | 456 |
| deviceKey | Unique identifier of the Device. | 789 |
| extensionVersionKey | Unique identifier of the intuneManagementExtension version. | 1 |
| extensionStateKey | Unique identifier of health state. | 2 |