---
title: SMS_ClientDataSourcesPolicy Class - Configuration Manager | Microsoft Learn
description: Learn how to represent client policy data sources in Configuration Manager using SMS_ClientDataSourcesPolicy class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/deploy/sms_clientdatasourcespolicy-server-wmi-class
platformId: f9ff826e-a0a6-e22a-d831-b3bc4455bd60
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
document_id: a7627773-15f3-9893-c47d-5b86acb27d5a
document_version_independent_id: 909e36e8-17c9-cce0-d053-b9dc387e1162
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/deploy/sms_clientdatasourcespolicy-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/deploy/sms_clientdatasourcespolicy-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/deploy/sms_clientdatasourcespolicy-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/deploy/sms_clientdatasourcespolicy-server-wmi-class.md
---

# SMS_ClientDataSourcesPolicy Class - Configuration Manager

The `SMS_ClientDataSourcesPolicy` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents client policy data sources.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ClientDataSourcesPolicy : SMS_BaseClass
{
    UInt64 BranchCacheBytes;
    UInt64 ManagementPointBytes;
};

```

## Methods

The `SMS_ClientDataSourcesPolicy` class does not define any methods.

## Properties

`BranchCacheBytes` Data type: `UInt64`

Access type: Read

Qualifiers: none

The number of bytes from the branch cache.

`ManagementPointBytes` Data type: `UInt64`

Access type: Read

Qualifiers: none

The number of bytes from management points.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Read (read-only)
- Singleton
- Secured

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../../../misc/class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).