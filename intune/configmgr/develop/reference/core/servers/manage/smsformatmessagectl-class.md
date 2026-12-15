---
title: SMSFormatMessageCtl Class - Configuration Manager | Microsoft Learn
description: The SMSFormatMessageCtl class supports message formatting for the Configuration Manager status system.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/manage/smsformatmessagectl-class
platformId: 793267ab-5ec3-41cc-8c96-c24f77f6d76c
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
document_id: 7c4d0d6c-581d-efd1-55c3-7d6567b0cc23
document_version_independent_id: 567096ff-22da-2250-3460-f95aebad1b1b
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/manage/smsformatmessagectl-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/manage/smsformatmessagectl-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/manage/smsformatmessagectl-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/manage/smsformatmessagectl-class.md
---

# SMSFormatMessageCtl Class - Configuration Manager

The `SMSFormatMessageCtl` class supports message formatting for the Configuration Manager status system.

## Methods

The following table lists the methods in `SMSFormatMessageCtl`.

| Method | Description |
| --- | --- |
| [FormatModuleMessage Method](formatmodulemessage-method) | Resolves Configuration Manager status messages in Srvmsgs.dll, Provmsgs.dll, and Climmsgs.dll. |
| [FormatModuleString Method](formatmodulestring-method) | Loads string resources out of the resource DLL. |
| [FormatSystemMessage Method](formatsystemmessage-method) | Formats a system error message by using the error code and optional insertion strings. |

## Requirements

FormatMessageCtl.dll.

### Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

### Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).