---
title: SMS_PXECertificateInfo Class - Configuration Manager | Microsoft Learn
description: Learn how to define a media certificate that is registered by Configuration Manager and used by PXE clients to communicate with a management point.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/sms_pxecertificateinfo-server-wmi-class
platformId: da7fa720-67d2-d079-c17d-5cc99a099005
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
document_id: aa42911e-95c0-b677-37a7-608f721a8dbe
document_version_independent_id: e1d27eee-86cd-5efb-e75d-25955d570a54
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/sms_pxecertificateinfo-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/sms_pxecertificateinfo-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/sms_pxecertificateinfo-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/sms_pxecertificateinfo-server-wmi-class.md
---

# SMS_PXECertificateInfo Class - Configuration Manager

The `SMS_PXECertificateInfo` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that defines a media certificate that is registered by Configuration Manager and used by PXE clients to communicate with a management point.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_PXECertificateInfo : SMS_CertificateInfo
{
      String Certificate;
      Boolean IsApproved;
      Boolean IsBlocked;
      String IssuedTo;
      SInt32 KeyType;
      String PublicKey;
      String PXEServerName;
      String SMSID;
      String Thumbprint;
      UInt32 Type;
      DateTime ValidFrom;
      DateTime ValidUntil;
};
```

## Methods

The `SMS_PXECertificateInfo` class does not define any methods.

## Properties

`Certificate` Data type: `String`

Access type: Read/Write

Qualifiers: [large, lazy]

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`IsApproved` Data type: `Boolean`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`IsBlocked` Data type: `Boolean`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`IssuedTo` Data type: `String`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`KeyType` Data type: `SInt32`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`PublicKey` Data type: `String`

Access type: Read/Write

Qualifiers: [lazy]

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`PXEServerName` Data type: `String`

Access type: Read/Write

Qualifiers: None

The name of the PXE server to which the PXE certificate belongs.

`SMSID` Data type: `String`

Access type: Read/Write

Qualifiers: [key]

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`Thumbprint` Data type: `String`

Access type: Read/Write

Qualifiers: [Lazy]

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`Type` Data type: `UInt32`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`ValidFrom` Data type: `DateTime`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

`ValidUntil` Data type: `DateTime`

Access type: Read/Write

Qualifiers: None

See [SMS_CertificateInfo Server WMI Class](sms_certificateinfo-server-wmi-class).

## Remarks

Class qualifiers for this class include:

- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).