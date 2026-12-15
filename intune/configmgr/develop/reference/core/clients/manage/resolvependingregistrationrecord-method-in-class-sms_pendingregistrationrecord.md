---
title: ResolvePendingRegistrationRecord Method - Configuration Manager | Microsoft Learn
description: The ResolvePendingRegistrationRecord Windows Management Instrumentation (WMI) class method resolves any conflicts for the pending registration records.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/manage/resolvependingregistrationrecord-method-in-class-sms_pendingregistrationrecord
platformId: e183f489-6db8-a28e-5eb3-f8a8e64854a3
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
document_id: f9d827fc-2546-55ed-2816-49d6501e617b
document_version_independent_id: c911abd9-a913-322c-3dc9-7f712de69cd6
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/manage/resolvependingregistrationrecord-method-in-class-sms_pendingregistrationrecord.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/manage/resolvependingregistrationrecord-method-in-class-sms_pendingregistrationrecord
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/manage/resolvependingregistrationrecord-method-in-class-sms_pendingregistrationrecord.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/manage/resolvependingregistrationrecord-method-in-class-sms_pendingregistrationrecord.md
---

# ResolvePendingRegistrationRecord Method - Configuration Manager

The `ResolvePendingRegistrationRecord` Windows Management Instrumentation (WMI) class method, in Configuration Manager, resolves any conflicts for the pending registration records.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 ResolvePendingRegistrationRecord(
     string SMSID,
     uint32 Action
);
```

#### Parameters

`SMSID` Data type: `String`

Qualifiers: [in]

Pending registration record id to use.

`Action` Data type: `UInt32`

Qualifiers: [in]

Action to execute on the pending registration record. Possible values are:

| Value | Description |
| --- | --- |
| 1 | Merge: Allows the record to take over the existing conflicting record. |
| 2 | New: Creates a new record for the `SMSID` resource. This resource is then issued a new `SMSID` value. |
| 3 | Reject: Creates a new record for the `SMSID` resource. This resource is then issued a new `SMSID` value, but is restricted from communicating with the Configuration Manager site. |

## Return Values

An `SInt32`data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).