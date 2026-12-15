---
title: SetMemberOrder Method - Configuration Manager | Microsoft Learn
description: Set the order of the members of a collection. It is used when the members of a server group collection need to be patched in a particular order.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/setmemberorder-method-in-class-sms_collection
platformId: 36437c0e-215b-f85f-e649-3f5dcba62a63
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
document_id: c703e758-7083-40b8-e1f6-80d5072e7076
document_version_independent_id: 6c0af466-856e-547b-afde-9c5918efa647
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/setmemberorder-method-in-class-sms_collection.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/setmemberorder-method-in-class-sms_collection
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/setmemberorder-method-in-class-sms_collection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/setmemberorder-method-in-class-sms_collection.md
---

# SetMemberOrder Method - Configuration Manager

The `SetMemberOrder` Windows Management Instrumentation (WMI) class method, in Configuration Manager, sets the order of the members of a collection. Use this class instance when the members of a server group collection need to be patched in a particular order.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 SetMemberOrder (
    String CollectionID,
    String ResourceIDs
);

```

#### Parameters

`CollectionID` Data type: `String`

Qualifiers: [in]

The ID of a collection.

`ResourceIDs` Data type: `String`

Qualifiers: [in]

A string of resource IDs.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).