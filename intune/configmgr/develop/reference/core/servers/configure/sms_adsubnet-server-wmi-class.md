---
title: SMS_ADSubnet Class - Configuration Manager | Microsoft Learn
description: Learn how to use SMS_ADSubnet class as an SMS Provider server class that contains Active Directory subnets discovered by CM Forest Discovery.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_adsubnet-server-wmi-class
platformId: 8efc8e26-8b18-b2cb-17a6-658d342b2163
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
document_id: 3d80664d-c370-10fb-03d0-04278819654f
document_version_independent_id: d25995b2-1b48-670d-fec9-ad50918ea295
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_adsubnet-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_adsubnet-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_adsubnet-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_adsubnet-server-wmi-class.md
---

# SMS_ADSubnet Class - Configuration Manager

The `SMS_ADSubnet` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that contains Active Directory subnets discovered by Configuration Manager Forest Discovery.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_ADSubnet : SMS_BaseClass
{
    String ADSubnetDescription;
    String ADSubnetLocation;
    String ADSubnetName;
    UInt32 Flags;
    UInt32 ForestID;
    DateTime LastDiscoveryTime;
    UInt32 SiteID;
    UInt32 SubnetID;
};
```

## Methods

The `SMS_ADSubnet` class does not define any methods.

## Properties

`ADSubnetDescription` Data type: `String`

Access type: Read-only

Qualifiers: [read]

Description of the Active Directory subnet.

`ADSubnetLocation` Data type: `String`

Access type: Read-only

Qualifiers: [read]

Location of the Active Directory subnet.

`ADSubnetName` Data type: `String`

Access type: Read-only

Qualifiers: [read]

Name of the Active Directory subnet.

`Flags` Data type: `UInt32`

Access type: Read-only

Qualifiers: [read]

Flags.

`ForestID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

Identifier of the Active Directory forest.

`LastDiscoveryTime` Data type: `DateTime`

Access type: Read-only

Qualifiers: [read]

The last time this Active Directory subnet was discovered by Active Directory discovery.

`SiteID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

Reference to the `SMS_ADSite SiteID` value.

`SubnetID` Data type: `UInt32`

Access type: Read/Write

Qualifiers: [key]

The subnet ID.

## Requirements

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).