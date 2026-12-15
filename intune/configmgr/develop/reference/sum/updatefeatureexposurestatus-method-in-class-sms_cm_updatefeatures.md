---
title: UpdateFeatureExposureStatus method in class SMS_CM_UpdateFeatures - Configuration Manager | Microsoft Learn
description: The UpdateFeatureExposureStatus Windows Management Instrumentation class method, in Configuration Manager, updates the feature exposure status for an update feature extension.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatefeatures
platformId: 13e89423-ff2e-f2fe-b15e-f1a43ad9ed12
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
document_id: e947c79a-9f63-5658-8a3f-514686704f5f
document_version_independent_id: 56a97af4-b9e4-ffe3-5bcb-a1d473727bf5
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatefeatures.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatefeatures
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatefeatures.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/sum/updatefeatureexposurestatus-method-in-class-sms_cm_updatefeatures.md
---

# UpdateFeatureExposureStatus method in class SMS_CM_UpdateFeatures - Configuration Manager

The `UpdateFeatureExposureStatus` Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the feature exposure status for an update feature extension.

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