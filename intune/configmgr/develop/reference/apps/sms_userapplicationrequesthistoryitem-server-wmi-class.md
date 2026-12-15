---
title: SMS_UserApplicationRequestHistoryItem Class - Configuration Manager | Microsoft Learn
description: Learn how to represent an update to an instance of SMS_UserApplicationRequest using SMS_UserApplicationRequestHistoryItem class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_userapplicationrequesthistoryitem-server-wmi-class
platformId: c9544af3-a720-f6c6-5d18-a6e54576f67b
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
document_id: 2d0ea1d0-b39f-77a2-e270-539cf31bd511
document_version_independent_id: dc5069eb-c8c1-55ee-85e9-d261de9f1245
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_userapplicationrequesthistoryitem-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_userapplicationrequesthistoryitem-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_userapplicationrequesthistoryitem-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_userapplicationrequesthistoryitem-server-wmi-class.md
---

# SMS_UserApplicationRequestHistoryItem Class - Configuration Manager

The `SMS_UserApplicationRequestHistoryItem` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents an update to an instance of `SMS_UserApplicationRequest`.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_UserApplicationRequestHistoryItem :
{
    String Comments;
    String ModifiedBy;
    DateTime ModifiedDate;
    UInt32 State;
};
```

## Methods

The `SMS_UserApplicationRequestHistoryItem` class does not define any methods.

## Properties

`Comments` Data type: `String`

Access type: Read/Write

Qualifiers: none

Comments entered to explain why the change occurred. These could be user's comment explaining why they are requesting the application or approver comments explaining why the application was approved or denied.

`ModifiedBy` Data type: `String`

Access type: Read/Write

Qualifiers: none

The user who made the change to the request.

`ModifiedDate` Data type: `DateTime`

Access type: Read/Write

Qualifiers: none

The date when the change to the request was made.

`State` Data type: `UInt32`

Access type: Read/Write

Qualifiers: none

The state of the request after the change was made. Possible values are:

| Value | State |
| --- | --- |
| 1 | Requested |
| 2 | Canceled |
| 3 | Denied |
| 4 | Approved |

## Remarks

## Requirements

Each time a request is updated, an instance of this class is created to track the history of the request.

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).