---
title: ActivateHierarchy method - Configuration Manager | Microsoft Learn
description: The technical details of the ActivateHierarchy method in the SMS_MigrationSiteMapping WMI class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/migration/activatehierarchy-method-in-class-sms_migrationsitemapping
platformId: 8f0bb32f-50cd-40da-59ce-77612105e709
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
document_id: 5477e135-d1ee-ec4f-833e-79e7d16db279
document_version_independent_id: f353b5f8-cf13-b764-5cad-c53498c1568a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/migration/activatehierarchy-method-in-class-sms_migrationsitemapping.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/migration/activatehierarchy-method-in-class-sms_migrationsitemapping
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/migration/activatehierarchy-method-in-class-sms_migrationsitemapping.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/migration/activatehierarchy-method-in-class-sms_migrationsitemapping.md
---

# ActivateHierarchy method - Configuration Manager

The `ActivateHierarchy` WMI class method in Configuration Manager activates the hierarchy.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 ActivateHierarchy (  
     String sourceSite,  
     String wmiAccount,  
     String sqlAccount,  
     String destinationSiteCode,  
     String scheduleToken  
);  
```

#### Parameters

`sourceSite` Data type: `String` Array

Qualifiers: [in]

The source site FQDN, netBIOS name or IP address.

`wmiAccount` Data type: `String` Array

Qualifiers: `[in]`

The account name to access the WMI provider on the source site.

`sqlAccount` Data type: `String` Array

Qualifiers: [in]

The account name to access SQL Server on the source site.

`destinationSiteCode` Data type: `String` Array

Qualifiers: `[in]`

The destination site's site code. This should be the top site.

`scheduleToken` Data type: `String` Array

Qualifiers: [in]

The schedule for the data gathering job.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../core/understand/about-configuration-manager-errors).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../core/reqs/server-development-requirements).