---
title: CreateCCR Method - Configuration Manager | Microsoft Learn
description: Learn how to create a client configuration request (CCR) for a particular resource in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/createccr-method-in-class-sms_collection
platformId: 837f40e9-8883-6c0c-ba62-1f86df38bcaa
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
document_id: 0407ce4d-dc6b-a71b-8a45-f7545265f585
document_version_independent_id: f05ca490-8e6e-b667-b0b0-28f932532395
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/createccr-method-in-class-sms_collection.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/createccr-method-in-class-sms_collection
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/createccr-method-in-class-sms_collection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/createccr-method-in-class-sms_collection.md
---

# CreateCCR Method - Configuration Manager

The `CreateCCR` Windows Management Instrumentation (WMI) class method creates a client configuration request (CCR) for a particular resource.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 CreateCCR(
     UInt32 ResourceID,
     Boolean PushOnlyAssignedClients,
     SInt32 ClientType,
     Boolean Forced,
     Boolean ForceReinstall,
     Boolean PushEvenIfDC,
     Boolean InformationOnly,
     Boolean SpecifySiteCode,
     String PushSiteCode)

```

#### Parameters

`ResourceID` Data type: `UInt32`

Qualifiers: [in]

ID of a member resource.

`PushOnlyAssignedClients` Data type: `Boolean`

Qualifiers: [in, optional]

This property is deprecated.

`ClientType` This property is deprecated.

`Forced` Data type: `Boolean`

Qualifiers: [in, optional]

`true` to force installation. This defaults to `false`, if not specified. This is used for force reinstallation, even if the client is already installed. If set to `true`, the operating system is ignored.

`ForceReinstall` Data type: `Boolean`

Qualifiers: [in, optional]

`true` to force reinstallation. The value defaults to false, if not specified.

`PushEvenIfDC` Data type: `Boolean`

Qualifiers: [in, optional]

`true` to push installation on a domain component. The value defaults to false, if not specified.

`InformationOnly` Data type: `Boolean`

Qualifiers: [in, optional]

`true` if the CCR is for information only. This parameter is only used to gather information from the client. The value defaults to false, if not specified.

`SpecifySiteCode` Data type: `Boolean`

Qualifiers: [in, optional]

`SpecifySiteCode` is used to control whether the `PushSiteCode` parameter is used. If `SpecificySiteCode` is set to `true`, `PushSiteCode` is used. If `SpecificySiteCode` isn't set to `true`, `PushSiteCode` won't be used.

`PushSiteCode` Data type: `Boolean`

Qualifiers: [in, optional]

`PushSiteCode` defines which site initiates the actual push. The specified site pushes its client files to the client and do the actual installation.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).