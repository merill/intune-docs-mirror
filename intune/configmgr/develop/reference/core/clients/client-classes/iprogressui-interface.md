---
title: IProgressUI interface - Configuration Manager | Microsoft Learn
description: IProgressUI represents the user interface that allows custom actions to report progress to the OS deployment task sequencing environment.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui-interface
platformId: b8f29872-0402-10e9-efe4-4ea2317820b8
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
ms.date: 2019-04-03T00:00:00Z
ms.subservice: sdk
ms.topic: reference
ms.collection: tier3
document_id: d0e72b6d-eb7a-54d3-77ed-de72874dbd47
document_version_independent_id: a9f73167-9808-7e9b-5d52-52a887c7af42
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui-interface.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/clients/client-classes/iprogressui-interface
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/clients/client-classes/iprogressui-interface.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/clients/client-classes/iprogressui-interface.md
---

# IProgressUI interface - Configuration Manager

The `IProgressUI` automation interface in Configuration Manager represents the user interface that allows custom actions to report progress to the OS deployment task sequencing environment.

## Methods for this interface

| Term | Definition |
| --- | --- |
| [IProgressUI::CloseProgressDialog](iprogressui--closeprogressdialog-method) | Closes open instances of `IProgressUI` |
| [IProgressUI::ShowActionProgress](iprogressui--showactionprogress-method) | Displays custom action progress information in a dialog box while the custom action is running. |
| [IProgressUI::ShowErrorDialog](iprogressui--showerrordialog-method) | Displays customizable error information in a dialog box. |
| [IProgressUI::ShowMessage](iprogressui--showmessage-method) | Displays customizable dialog box. |
| [IProgressUI::ShowMessageEx](iprogressui--showmessageex-method) | Displays customizable dialog box and captures an integer result variable. |
| [IProgressUI::ShowRebootDialog](iprogressui--showrebootdialog-method) | Displays customizable reboot warning dialog box. |
| [IProgressUI::ShowSwapMediaDialog](iprogressui--showswapmediadialog-method) | Displays message box to prompt a user to swap media. |
| [IProgressUI::ShowTSProgress](iprogressui--showtsprogress-method) | Displays custom task sequence progress information in a dialog box. |

## Remarks

The GUID for `IProgressUI` is B64D758A-01C2-4bf0-9F17-621EFB9CF697.