---
title: TestSmtpConnection Method - Configuration Manager | Microsoft Learn
description: A Windows Management Instrumentation class method that tests the SMTP connection.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/manage/testsmtpconnection-method-in-class-sms_subscription
platformId: 1e673420-7ed3-d2a3-c8c5-e77ddcaa2921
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
document_id: a5b0308c-72f2-1f61-b920-c172d1a26266
document_version_independent_id: c2f7d771-be02-6d59-127e-191416a1905a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/manage/testsmtpconnection-method-in-class-sms_subscription.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/manage/testsmtpconnection-method-in-class-sms_subscription
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/manage/testsmtpconnection-method-in-class-sms_subscription.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/manage/testsmtpconnection-method-in-class-sms_subscription.md
---

# TestSmtpConnection Method - Configuration Manager

The `TestSmtpConnection` Windows Management Instrumentation (WMI) class method, in Configuration Manager, tests the SMTP connection.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
sint32 TestSmtpConnection(
     String ServerFqdn,
     UInt32 Port,
     String Sender,
     String Recipients,
     UInt32 AuthenticationType,
     String UserName,
     String EncryptPassword,
     UInt32 TestID
);
```

#### Parameters

`ServerFqdn` Data type: `String`

Qualifiers: `[in]`

The FQDN of the SMTP server.

`Port` Data type: `UInt32`

Qualifiers: `[in]`

The port for the SMTP server.

`Sender` Data type: `String`

Qualifiers: `[in]`

Email address of the sender.

`Recipients` Data type: `String`

Qualifiers: `[in]`

Email addresses of the recipients.

`AuthenticationType` Data type: `UInt32`

Qualifiers: `[in]`

Authentication type. Possible values are:

| Value | Authentication type |
| --- | --- |
| 0 | Anonymous access. |
| 1 | Use the computer account of the site server. |
| 2 | Use the specified user name and password. |

`UserName` Data type: `String`

Qualifiers: `[in]`

User name of the SMTP server connection account. This is used when `AuthenticationType` is 2.

`EncryptPassword` Data type: `String`

Qualifiers: `[in]`

The encrypted password for the SMTP server connection account. This is used when `AuthenticationType` is 2.

`TestID` Data type: `UInt32`

Qualifiers: `[out]`

Test identifier. Used by `GetTestSmtpConnectionResult` to the test result.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For more information about handling returned errors, see [About Configuration Manager Errors](../../../../core/understand/about-configuration-manager-errors).

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).