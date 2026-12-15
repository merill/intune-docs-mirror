---
title: FindMachineSite Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the FindMachineSite Windows Management Instrumentation class method gets site code information for a specific resource.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/findmachinesite-method-in-class-sms_collection
platformId: 59ebbcbd-483b-3a75-2d34-1b49aab6815e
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
document_id: 1dbe946e-b7ee-8f19-abf7-c54f07ec496b
document_version_independent_id: d6e36bf1-2487-eca0-b803-4497a136bf90
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/findmachinesite-method-in-class-sms_collection.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/findmachinesite-method-in-class-sms_collection
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/findmachinesite-method-in-class-sms_collection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/findmachinesite-method-in-class-sms_collection.md
---

# FindMachineSite Method - Configuration Manager

The `FindMachineSite` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets site code information for a specific resource.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 FindMachineSite(
        uint32 ResourceID,
        string SiteCode[]
);

```

#### Parameters

`ResourceID` Data type: `UInt32`

Qualifiers: [in]

Configuration Manager supplied ID that uniquely identifies a client resource.

`SiteCode[]` Data type: `String` Array

Qualifiers: [out]

Site code of the site with which the resource is associated.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).