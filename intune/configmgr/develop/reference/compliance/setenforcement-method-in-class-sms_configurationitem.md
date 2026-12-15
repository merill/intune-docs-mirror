---
title: SetEnforcement method in class SMS_ConfigurationItem - Configuration Manager | Microsoft Learn
description: Learn how to use the SetEnforcement method in class SMS_ConfigurationItem to set the enforcement and the enforcement date for a configuration item.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/compliance/setenforcement-method-in-class-sms_configurationitem
platformId: c5238ee0-8ea6-d3c3-2f15-e783cc31f9c7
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
document_id: 20003298-e592-8c20-c014-bf30ed7d9580
document_version_independent_id: f5e3b273-e838-bf95-4622-180e9fef8393
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/compliance/setenforcement-method-in-class-sms_configurationitem.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/compliance/setenforcement-method-in-class-sms_configurationitem
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/compliance/setenforcement-method-in-class-sms_configurationitem.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/compliance/setenforcement-method-in-class-sms_configurationitem.md
---

# SetEnforcement method in class SMS_ConfigurationItem - Configuration Manager

The `SetEnforcement` Windows Management Instrumentation (WMI) class method, in Configuration Manager, sets the enforcement and the enforcement date for a configuration item.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 SetEnforcement(
     Boolean Enforced,
     DateTime EffectiveDate
);
```

#### Parameters

`Enforced` Data type: `Boolean`

Qualifiers: [in]

`true` if policy enforcement is enabled.

`EffectiveDate` Data type: `DateTime`

Qualifiers: [in]

The date and time, in Coordinated Universal Time (UTC), when the configuration item is compliant.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).