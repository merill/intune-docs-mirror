---
title: SyncToken Method - Configuration Manager | Microsoft Learn
description: Initiate a synchronization of the Apple Volume Purchase Program (VPP) token.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/synctoken-method-in-class-sms_mdmapplevpptoken
platformId: f3824c75-25a9-a658-0944-8f16f6d2146b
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
document_id: 04c5dfa2-03f5-a857-fbae-226411880af6
document_version_independent_id: 4568be20-27cc-206d-cfd7-8872dded770e
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/synctoken-method-in-class-sms_mdmapplevpptoken.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/synctoken-method-in-class-sms_mdmapplevpptoken
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/synctoken-method-in-class-sms_mdmapplevpptoken.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/synctoken-method-in-class-sms_mdmapplevpptoken.md
---

# SyncToken Method - Configuration Manager

The `SyncToken` Windows Management Instrumentation (WMI) class method, in Configuration Manager, initiates a synchronization of the Apple Volume Purchase Program (VPP) token.

## Syntax

```
sint32 SyncToken(
     String TokenID
);

```

#### Parameters

`TokenID` Data type: `String`

Qualifiers: [in]

The ID of the Apple VPP token.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).