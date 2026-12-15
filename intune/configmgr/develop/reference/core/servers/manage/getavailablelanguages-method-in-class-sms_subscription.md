---
title: GetAvailableLanguages Method - Configuration Manager | Microsoft Learn
description: Learn how to use the GetAvailableLanguages method on the SMS_Subscription class to obtain a list of available languages.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/manage/getavailablelanguages-method-in-class-sms_subscription
platformId: af52238c-f765-bcfd-1fde-a5baa90436aa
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
document_id: 0c1b78df-9eae-732b-d410-2fda4a46a0b2
document_version_independent_id: 59cf9929-5caa-ef82-c58d-fb4a4a8f3946
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/manage/getavailablelanguages-method-in-class-sms_subscription.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/manage/getavailablelanguages-method-in-class-sms_subscription
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/manage/getavailablelanguages-method-in-class-sms_subscription.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/manage/getavailablelanguages-method-in-class-sms_subscription.md
---

# GetAvailableLanguages Method - Configuration Manager

The `GetAvailableLanguages` Windows Management Instrumentation (WMI) class method, in Configuration Manager, gets the available languages.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 GetAvailableLanguages(
     UInt32 LocaleIDs[]
);
```

#### Parameters

`LocaleIDs` Data type: `UInt32` array

Qualifiers: `[out]`

The identifiers of the locales associated with the localized information.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).