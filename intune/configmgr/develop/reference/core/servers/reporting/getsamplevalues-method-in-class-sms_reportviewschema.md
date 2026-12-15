---
title: GetSampleValues Method - Configuration Manager | Microsoft Learn
description: Learn how to get sample values for a report view schema using GetSampleValues class method Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/reporting/getsamplevalues-method-in-class-sms_reportviewschema
platformId: 94e97d10-569a-7c21-3908-5ab5356bb923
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
document_id: cdf4adfe-f138-f53e-120d-d18c5c79fd48
document_version_independent_id: 0855fa33-7677-b88e-9d73-d97d09dc7177
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/reporting/getsamplevalues-method-in-class-sms_reportviewschema.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/reporting/getsamplevalues-method-in-class-sms_reportviewschema
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/reporting/getsamplevalues-method-in-class-sms_reportviewschema.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/reporting/getsamplevalues-method-in-class-sms_reportviewschema.md
---

# GetSampleValues Method - Configuration Manager

The `GetSampleValues` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets sample values for a report view schema.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
UInt32 GetSampleValues(
   UInt32 RangeBegin,
   UInt32 RangeEnd,
   String Filter,
   UInt32 TotalValuesAvailable,
   String Values[]
);
```

#### Parameters

`RangeBegin` Data type: `UInt32`

Qualifiers: [in]

Value indicating the beginning of the range of sample values.

`RangeEnd` Data type: `UInt32`

Qualifiers: [in]

Value indicating the end of the range of sample values.

`Filter` Data type: `String`

Qualifiers: [in]

Filter to use for retrieval of sample values.

`TotalValuesAvailable` Data type: `UInt32`

Qualifiers: [out]

The number of sample values retrieved in the `Values` parameter.

`Values` Data type: `String` Array

Qualifiers: [out]

The retrieved sample values.

## Return Values

A `UInt32` data type.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).