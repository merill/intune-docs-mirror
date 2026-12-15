---
title: OS Deployment Driver Supported Platforms Schema - Configuration Manager | Microsoft Learn
description: Learn how to use the OS Deployment Driver Supported Platforms Schema to check which operating systems are compatible.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/operating-system-deployment-driver-supported-platforms-schema
platformId: ba931d05-cae0-29cc-75cb-95142386d2d1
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
ms.date: 2016-09-20T00:00:00Z
ms.subservice: sdk
ms.topic: reference
ms.collection: tier3
document_id: 15cb0843-1916-ac12-c69f-9bb997efa7aa
document_version_independent_id: e0f2b787-b828-181d-03d9-4f207e578833
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/operating-system-deployment-driver-supported-platforms-schema.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/operating-system-deployment-driver-supported-platforms-schema
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/operating-system-deployment-driver-supported-platforms-schema.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/operating-system-deployment-driver-supported-platforms-schema.md
---

# OS Deployment Driver Supported Platforms Schema - Configuration Manager

The following reference section documents the XML schema that is used to specify the platforms that are supported by an operating system deployment driver in Microsoft Configuration Manager.

The schema is used in the `SMS_Driver` class `SDMPackageXML` property.

Caution

The supported platforms portion of `SDMPackageXML` is the only part of the Driver XML schema that can be edited. You should not make changes to other parts of the XML.

## Supported Platform XML

&lt;[PlatformApplicabilityConditions](platformapplicabilityconditions)&gt;

&lt;[PlatformApplicabilityCondition](platformapplicabilitycondition)&gt;

&lt;[Query1](query1)&gt;&lt;/Query1&gt;

&lt;[Query2](query2)&gt;&lt;/Query2&gt;

&lt;/PlatformApplicabilityCondition&gt;

&lt;/PlatformApplicabilityConditions&gt;