---
title: CancelWipe Method - Configuration Manager | Microsoft Learn
description: The CancelWipe Windows Management Instrumentation (WMI) class method cancels a pending wipe request on mobile devices or Exchange ActiveSync devices.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/cancelwipe-method-in-class-sms_devicemethods
platformId: e8ace1fb-f9b2-3d9a-7c2d-d1b2ae7b3852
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
document_id: 89c69987-b904-236c-649e-d3bbe857c87f
document_version_independent_id: d90d26b6-bae8-842a-d60e-7ff2b25fe1fa
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/cancelwipe-method-in-class-sms_devicemethods.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/cancelwipe-method-in-class-sms_devicemethods
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/cancelwipe-method-in-class-sms_devicemethods.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/cancelwipe-method-in-class-sms_devicemethods.md
---

# CancelWipe Method - Configuration Manager

The `CancelWipe` Windows Management Instrumentation (WMI) class method, in Configuration Manager, cancels a pending wipe request on mobile devices or Exchange ActiveSync devices.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 CancelWipe(
   UInt32 ResourceId
);
```

#### Parameters

`ResourceId` Data type: `UInt32`

Qualifiers: [in]

Identifier of the resource for which to cancel the wipe.

## Return Values

An `SInt32`data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements