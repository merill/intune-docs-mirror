---
title: SMS_PDFPkgToPDFProgram_a Class - Configuration Manager | Microsoft Learn
description: Learn how to use SMS_PDFPkgToPDFProgram class to relate a SMS PDF Packager Server class object with an SMS PDF Program Server class object.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_pdfpkgtopdfprogram_a-server-wmi-class
platformId: 1a9763b3-d93b-be38-0891-abeeca8d3458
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
document_id: bed91d30-94bd-b388-c11b-cf2ed4cee0b0
document_version_independent_id: 8bb715b5-d6c3-7b98-cfbd-bcfc3e5b433d
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_pdfpkgtopdfprogram_a-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_pdfpkgtopdfprogram_a-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_pdfpkgtopdfprogram_a-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_pdfpkgtopdfprogram_a-server-wmi-class.md
---

# SMS_PDFPkgToPDFProgram_a Class - Configuration Manager

The `SMS_PDFPkgToPDFProgram_a` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that uses the `PDFID` property to relate a [SMS_PDF_Package Server WMI Class](sms_pdf_package-server-wmi-class) object to an [SMS_PDF_Program Server WMI Class](sms_pdf_program-server-wmi-class) object that is part of the package.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_PDFPkgToPDFProgram_a : SMS_BaseAssociation
{
      ref:SMS_PDF_Package PDF_Package;
      ref:SMS_PDF_Program PDF_Program;
};
```

## Methods

The `SMS_PDFPkgToPDFProgram_a` class does not define any methods.

## Properties

`PDF_Package` Data type: `ref:SMS_PDF_Package`

Access type: Read/Write

Qualifiers: [key]

Reference to an [SMS_PDF_Package Server WMI Class](sms_pdf_package-server-wmi-class) object path.

`PDF_Program` Data type: `ref:SMS_PDF_Program`

Access type: Read/Write

Qualifiers: [key]

Reference to an [SMS_PDF_Program Server WMI Class](sms_pdf_program-server-wmi-class) object path.

## Remarks

Class qualifiers for this class include:

- Association: ToInstance
- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../../../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).