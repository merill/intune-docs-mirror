---
title: Server Runtime Requirements - Configuration Manager | Microsoft Learn
description: Microsoft Configuration Manager server applications that are developed by using the Configuration Manager SDK, have the following runtime requirements.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/reqs/server-runtime-requirements
platformId: 05104720-1038-7ad3-f2fe-3fd5ae0ef983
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
ms.date: 2017-03-14T00:00:00Z
ms.subservice: sdk
ms.topic: reference
ms.collection: tier3
document_id: de99550e-629d-f151-0817-0c742d5ec167
document_version_independent_id: 322bb4ea-6053-cf53-0d96-cb7fb583c79a
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/reqs/server-runtime-requirements.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/reqs/server-runtime-requirements
moniker_range_name: ''
source_path: intune/configmgr/develop/core/reqs/server-runtime-requirements.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/reqs/server-runtime-requirements.md
---

# Server Runtime Requirements - Configuration Manager

Microsoft Configuration Manager server applications that are developed by using the Configuration Manager SDK, have the following runtime requirements.

## Managed Code

- A supported version of Windows Server as defined in [Supported operating systems for Configuration Manager site system servers](../../../core/plan-design/configs/supported-operating-systems-for-site-system-servers). For more information, see General Requirements.
- Installed Configuration Manager site server
- Microsoft.ConfigurationManagement.ManagementProvider .NET Framework assembly
- Microsoft .NET Framework version 4

## Configuration Manager Console User Interface Extension

Programming Configuration Manager console extensions has the following requirements:

- Installed Configuration Manager site server
- Installed Configuration Manager console
- .NET Framework 4.0

    For more information, see [About console extensions](../servers/console/about-configuration-manager-console-extension).

## VBScript

- Installed Configuration Manager site server
- Windows Script Host

## Windows 64-Bit Support

A 32-bit compiled application that uses Configuration Manager SDK interfaces to access Configuration Manager client or Configuration Manager server functionality works when it runs in 32-bit emulation on a 64-bit Windows operating system. However, a 64-bit compiled application that uses Configuration Manager SDK interfaces that access 32-bit Configuration Manager client or Configuration Manager server functionality does not work. Similarly, Configuration Manager SDK scripts do not work when the scripting host is a native 64-bit application. A Configuration Manager SDK script does work if it is called from within a 32-bit scripting host.

## General Requirements

Important

For more information about general Configuration Manager requirements, see [Supported configurations for Configuration Manager](../../../core/plan-design/configs/supported-configurations).