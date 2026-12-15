---
title: SMS_SiteAndSubsites Class - Configuration Manager | Microsoft Learn
description: The SMS_SiteAndSubsites WMI class reads the current site and child site information.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/sms_siteandsubsites-server-wmi-class
platformId: 13393331-37da-9cff-e9ec-9ed935e93db3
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
document_id: 5f60ecab-52f2-5f28-f50a-728f741a97a4
document_version_independent_id: 191ee563-2912-af8e-ad8e-34daa9096faa
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/sms_siteandsubsites-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/sms_siteandsubsites-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/sms_siteandsubsites-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/sms_siteandsubsites-server-wmi-class.md
---

# SMS_SiteAndSubsites Class - Configuration Manager

The `SMS_SiteAndSubsites` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that reads the current site and child site information.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_SiteAndSubsites : SMS_BaseClass
{
    String ServerName;
    String SiteCode;
    String SiteName;
    String Version;
};
```

## Methods

The `SMS_SiteAndSubsites` class does not define any methods.

## Properties

`ServerName` Data type: `String`

Access type: Read

Qualifiers: [none]

The server name of the site Configuration Manager is installed on.

`SiteCode` Data type: `String`

Access type: Read

Qualifiers: [key, sizelimit("3")]

The three letter site code for the site.

`SiteName` Data type: `String`

Access type: Read

Qualifiers: [none]

The name of the site.

`Version` Data type: `String`

Access type: Read

Qualifiers: [none]

The Configuration Manager version of the current site.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).