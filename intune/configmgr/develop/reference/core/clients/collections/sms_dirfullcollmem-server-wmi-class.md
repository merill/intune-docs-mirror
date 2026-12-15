---
title: SMS_DirFullCollMem Class - Configuration Manager | Microsoft Learn
description: Learn how to represent the full collection membership of directly assigned collections with SMS_DirFullCollMem.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/sms_dirfullcollmem-server-wmi-class
platformId: 48a24076-174d-7db4-26f8-e76dd0889ba4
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
document_id: 0ce0db31-3b8d-87d5-8c68-81f6819ea170
document_version_independent_id: 02a7ddee-b69b-4d0e-8c19-241eaf815f1c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/sms_dirfullcollmem-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/sms_dirfullcollmem-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/sms_dirfullcollmem-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/sms_dirfullcollmem-server-wmi-class.md
---

# SMS_DirFullCollMem Class - Configuration Manager

The `SMS_DirFullCollMem` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the full collection membership of directly assigned collections.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_DirFullCollMem : SMS_BaseClass
{
    String CollectionID;
    UInt32 ResourceID;
};
```

## Methods

The `SMS_DirFullCollMem` class doesn't define any methods.

## Properties

`CollectionID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Unique auto-generated ID containing eight characters that identifies a collection.

`ResourceID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

Unique Configuration Manager-supplied ID for the resource.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).