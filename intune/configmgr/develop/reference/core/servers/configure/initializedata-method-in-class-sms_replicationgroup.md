---
title: InitializeData Method - Configuration Manager | Microsoft Learn
description: Learn how to reinitialize a specific replication group between two specified sites using InitializeData class method.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/initializedata-method-in-class-sms_replicationgroup
platformId: 10c9029b-9fe4-7959-4cde-df3c9cd7c2db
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
document_id: d8f1100a-243d-aae5-34dd-ecb91d0589bc
document_version_independent_id: 0263c9ec-3da6-1601-f69c-e874e5df8a9a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/initializedata-method-in-class-sms_replicationgroup.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/initializedata-method-in-class-sms_replicationgroup
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/initializedata-method-in-class-sms_replicationgroup.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/initializedata-method-in-class-sms_replicationgroup.md
---

# InitializeData Method - Configuration Manager

The `InitializeData` Windows Management Instrumentation (WMI) class method, in Configuration Manager, reinitializes a specific replication group between two specified sites.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 InitializeData(
     UInt32 ReplicationGroupID,
     String SiteCode1,
     String SiteCode2
);
```

#### Parameters

`ReplicationGroupID` Data type: `UInt32`

Qualifiers: [in]

Unique identifier of the replication group.

`SiteCode1` Data type: `String`

Qualifiers: [in]

Site code 1.

`SiteCode2` Data type: `String`

Qualifiers: [in]

Site code 2.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).