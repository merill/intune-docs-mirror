---
title: ImportForProfile Method - Configuration Manager | Microsoft Learn
description: The ImportForProfile Windows Management Instrumentation (WMI) class method, in Configuration Manager, imports an On-Premises Mobile Device Management (MDM) bulk enrollment package for a profile.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/importforprofile-method-in-class-sms_mdmbulkenrollmentpackages
platformId: 36f187cf-f73f-e91e-f004-376d40816e8b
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
document_id: 5c336964-e524-fb05-3854-ccf3fdf238e1
document_version_independent_id: 3c67a2cc-2b08-6032-446e-e12941481a98
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/importforprofile-method-in-class-sms_mdmbulkenrollmentpackages.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/importforprofile-method-in-class-sms_mdmbulkenrollmentpackages
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/importforprofile-method-in-class-sms_mdmbulkenrollmentpackages.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/importforprofile-method-in-class-sms_mdmbulkenrollmentpackages.md
---

# ImportForProfile Method - Configuration Manager

The `ImportForProfile` Windows Management Instrumentation (WMI) class method, in Configuration Manager, imports an On-Premises Mobile Device Management (MDM) bulk enrollment package for a profile.

## Syntax

```
sint32 ImportForProfile(
     String ProfileGUID,
     String CertificateGUID,
     String PackageName,
     String Certificate
);

```

#### Parameters

`ProfileGUID` Data type: `String`

Qualifiers: [in]

The GUID of the profile.

`CertificateGUID` Data type: `String`

Qualifiers: [in]

The GUID of the certificate.

`PackageName` Data type: `String`

Qualifiers: [in]

Package name.

`Certificate` Data type: `String`

Qualifiers: [in]

The root certificate.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).