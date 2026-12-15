---
title: Remote control - Configuration Manager | Microsoft Learn
description: Get an introduction to remote control in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/clients/manage/remote-control/introduction-to-remote-control
platformId: 3798dcec-23d2-d5ed-9b59-c6d41b11c88b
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
ms.date: 2017-04-23T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: ff2a82c7-967e-8bac-e9d5-dcb7712ca996
document_version_independent_id: a16637c3-cebf-2b56-ecbf-b54397480d16
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/clients/manage/remote-control/introduction-to-remote-control.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/clients/manage/remote-control/introduction-to-remote-control
moniker_range_name: ''
source_path: intune/configmgr/core/clients/manage/remote-control/introduction-to-remote-control.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/clients/manage/remote-control/introduction-to-remote-control.md
---

# Remote control - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Use remote control to remotely administer, provide assistance, or view any client computer in the hierarchy. You can use remote control to troubleshoot hardware and software configuration problems on client computers and to provide support. Configuration Manager supports the remote control of all workgroup computers and domain-joined computers that run supported operating systems for the Configuration Manager client. For more information, see [Supported operating systems for clients and devices for Configuration Manager](../../../plan-design/configs/supported-operating-systems-for-clients-and-devices)

Configuration Manager also lets you configure client settings to run Windows Remote Desktop and Remote Assistance from the Configuration Manager console.

Note

You cannot establish a Remote Assistance session from the Configuration Manager console to a client computer that is in a workgroup.

You can start a remote control session in the Configuration Manager console from **Assets and Compliance** &gt; **Devices**, from any device collection, from the Windows Command Prompt window, or from the Windows **Start** menu.