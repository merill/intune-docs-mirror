---
title: DistributeDeploymentTypeExtension Method - Configuration Manager | Microsoft Learn
description: The DistributeDeploymentTypeExtension Windows Management Instrumentation (WMI) class method, in Configuration Manager, schedules a Deployment Type Extension to be distributed throughout the hierarchy.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/distributedeploymenttypeextension-method-in-class-sms_deploymenttype
platformId: cb0dbe78-8980-14e9-fe9a-a7eef45de935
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
document_id: cdffd2f0-62f4-bf85-fcfb-2606dd181508
document_version_independent_id: 952369e2-2c9a-9955-a939-ecbc63cc7325
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/distributedeploymenttypeextension-method-in-class-sms_deploymenttype.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/distributedeploymenttypeextension-method-in-class-sms_deploymenttype
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/distributedeploymenttypeextension-method-in-class-sms_deploymenttype.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/distributedeploymenttypeextension-method-in-class-sms_deploymenttype.md
---

# DistributeDeploymentTypeExtension Method - Configuration Manager

The `DistributeDeploymentTypeExtension` Windows Management Instrumentation (WMI) class method, in Configuration Manager, schedules a Deployment Type Extension to be distributed throughout the hierarchy.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 DistributeDeploymentTypeExtension (
     string TechnologyExtensionFileName
);
```

#### Parameters

`TechnologyExtensionFileName` Data type: `String`

Qualifiers: [in]

Filename of the technology extension.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).