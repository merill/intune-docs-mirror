---
title: SMS_CollectionBucket Class - Configuration Manager | Microsoft Learn
description: Learn how to represent the joining of collection and bucket with the SMS_CollectionBucket class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/collections/sms_collectionbucket-server-wmi-class
platformId: 128d13ea-1895-d167-140b-d07013058b43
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
document_id: 741015e7-b1c9-bb8c-b55b-2dc6fb70c1f4
document_version_independent_id: 7a84e50a-604f-3dac-baa6-e57fc77d11ad
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/collections/sms_collectionbucket-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/collections/sms_collectionbucket-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/collections/sms_collectionbucket-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/collections/sms_collectionbucket-server-wmi-class.md
---

# SMS_CollectionBucket Class - Configuration Manager

The `SMS_CollectionBucket` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents joining of collection and bucket. By default, all collections will have a client health related bucket, while the endpoint protection bucket is only applicable to endpoint protection allowed collections.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_CollectionBucket : SMS_BaseClass
{
    String Bucket;
    String CollectionID;
    String CollectionName;
    UInt32 FeatureType;
};
```

## Methods

The `SMS_CollectionBucket` class does not define any methods.

## Properties

`Bucket` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Bucket summarized.

`CollectionID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

Identifier of collection summarized.

`CollectionName` Data type: `String`

Access type: Read/Write

Qualifiers: none

Name of collection summarized.

`FeatureType` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

Identifier of feature type.

| Value | Feature Type |
| --- | --- |
| 1 | EndPoint Protection |
| 2 | Client Check |

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).