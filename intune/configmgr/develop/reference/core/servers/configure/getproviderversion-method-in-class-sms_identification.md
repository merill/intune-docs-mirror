---
title: GetProviderVersion Method - Configuration Manager | Microsoft Learn
description: In Configuration Manager, the GetProviderVersion Windows Management Instrumentation class method gets the product version string from the version resources of the SMS Provider DLL.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/getproviderversion-method-in-class-sms_identification
platformId: 58b78108-e7fe-fea7-3c25-8505d8f8bfa0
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
document_id: 6c32a0c4-1bb6-3eb8-ba31-2ecd2f6fcd0e
document_version_independent_id: b0ed8e61-2314-b9dc-707f-e792380251be
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/getproviderversion-method-in-class-sms_identification.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/getproviderversion-method-in-class-sms_identification
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/getproviderversion-method-in-class-sms_identification.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/getproviderversion-method-in-class-sms_identification.md
---

# GetProviderVersion Method - Configuration Manager

The `GetProviderVersion` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the product version string from the version resources of the SMS Provider DLL.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 GetProviderVersion(
      String VersionString
);
```

#### Parameters

`VersionString` Data type: `String`

Qualifiers: [out]

Product version string from the version resources of the Smsprov.dll file.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Remarks

The version that is obtained by this method allows your application to determine whether the SMS Provider has had a hotfix applied.

## Example Code

The following example shows how to call this method to get the version number of the SMS Provider.

```
Dim Identification As SWbemObject
Dim ProviderVersion As String

Set Identification = GetObject("winmgmts:\root\sms\site_<sitecode>:SMS_Identification")
Identification.GetProviderVersion ProviderVersion

MsgBox "Version = " & ProviderVersion
```

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).