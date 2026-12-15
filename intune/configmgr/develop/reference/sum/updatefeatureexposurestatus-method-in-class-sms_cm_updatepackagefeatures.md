---
title: UpdateFeatureExposureStatus method in class SMS_CM_UpdatePackageFeatures - Configuration Manager | Microsoft Learn
description: The UpdateFeatureExposureStatus Windows Management Instrumentation class method, in Configuration Manager, updates the feature exposure status for an update package feature extension.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatepackagefeatures
platformId: 84ed30a7-7daa-1dfd-973c-75ca9b6dd3b5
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
document_id: a13d6fe5-e065-d098-df5a-dc7f35ee503c
document_version_independent_id: 01422df6-3a8e-77e4-f64d-1c25e4049c66
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatepackagefeatures.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatepackagefeatures
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatepackagefeatures.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatepackagefeatures.md
---

# UpdateFeatureExposureStatus method in class SMS_CM_UpdatePackageFeatures - Configuration Manager

The `UpdateFeatureExposureStatus` Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the feature exposure status for an update package feature extension.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
 SInt32 UpdateFeatureExposureStatus(  
     UInt32 Status  
);  

```

#### Parameters

`Status` Data type: `uint32`

Qualifiers: [in]

The installation state.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).