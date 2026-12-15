---
title: UpdateProfileIDForDevices Method - Configuration Manager | Microsoft Learn
description: Update the profile IDs for device serial numbers.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/mdm/updateprofileidfordevices-method-in-class-sms_mdmcorpowneddevices
platformId: 9095c9a1-c53a-1762-253a-8bfe9f94e8b4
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
document_id: 539410fc-5982-6747-6fe8-966b63161035
document_version_independent_id: 70e77e44-1e09-a67f-e274-b957a6d5d08c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/mdm/updateprofileidfordevices-method-in-class-sms_mdmcorpowneddevices.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/mdm/updateprofileidfordevices-method-in-class-sms_mdmcorpowneddevices
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/mdm/updateprofileidfordevices-method-in-class-sms_mdmcorpowneddevices.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/mdm/updateprofileidfordevices-method-in-class-sms_mdmcorpowneddevices.md
---

# UpdateProfileIDForDevices Method - Configuration Manager

The `UpdateProfileIdForDevices` Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the profile IDs for device serial numbers.

## Syntax

```
sint32 UpdateProfileIdForDevices(
     String RequestEnrollmentProfileId,
     String DeviceSerialNumbers
);

```

#### Parameters

`RequestEnrollmentProfileId` Data type: `String`

Qualifiers: [in]

Enrollment profile ID.

`DeviceSerialNumbers` Data type: `String Array`

Qualifiers: [in]

The serial number of the device.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).