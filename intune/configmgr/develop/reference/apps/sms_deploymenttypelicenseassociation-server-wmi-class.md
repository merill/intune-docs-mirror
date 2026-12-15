---
title: SMS_DeploymentTypeLicenseAssociation Class - Configuration Manager | Microsoft Learn
description: Learn about the simplified syntax, methods, properties, and requirements of the SMS_DeploymentTypeLicenseAssociation server class.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/apps/sms_deploymenttypelicenseassociation-server-wmi-class
platformId: b3d6be29-2e8a-9aa0-bbb2-fc49079ba78d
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
document_id: c92f19dd-ca02-2c66-4463-3b2a45c0a4df
document_version_independent_id: 0b288412-e5d3-045b-37b3-ed564659b9fc
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/apps/sms_deploymenttypelicenseassociation-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/apps/sms_deploymenttypelicenseassociation-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/apps/sms_deploymenttypelicenseassociation-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/apps/sms_deploymenttypelicenseassociation-server-wmi-class.md
---

# SMS_DeploymentTypeLicenseAssociation Class - Configuration Manager

The `SMS_DeploymentTypeLicenseAssociation` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents a license association for a deployment type.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_DeploymentTypeLicenseAssociation : SMS_BaseClass
{
    UInt32 ID;
    String LicenseID;
    String DTModelName;
    Boolean IsEnabled;
};

```

## Methods

The following table lists the methods in the `SMS_DeploymentTypeLicenseAssociation` class.

| Method | Description |
| --- | --- |
| [AddLicense Method in Class SMS_DeploymentTypeLicenseAssociation](addlicense-method-in-class-sms_deploymenttypelicenseassociation) | Adds license information to an application deployment type. |

## Properties

`ID` Data type: `UInt32`

Access type: Read

Qualifiers: [key]

The ID of the deployment type.

`LicenseID` Data type: `String`

Access type: Read

Qualifiers: none

The ID of the license.

`DTModelName` Data type: `String`

Access type: Read

Qualifiers: none

The deployment type model name.

`IsEnabled` Data type: `Boolean`

Access type: Read

Qualifiers: none

Indicates whether the association is enabled.

## Remarks

Class qualifiers for this class include:

- Dynamic
- Read (read-only)

    For more information about both the class qualifiers and the property qualifiers included in the Properties section, see [Configuration Manager Class and Property Qualifiers](../misc/class-and-property-qualifiers).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).