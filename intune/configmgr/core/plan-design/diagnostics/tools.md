---
title: Diagnostic usage data for tools - Configuration Manager | Microsoft Learn
description: Learn about the diagnostics and usage data that Configuration Manager collects for its tools.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/core/plan-design/diagnostics/tools
platformId: a72086ac-ff14-8831-7f12-44a770388475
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
ms.date: 2021-08-10T00:00:00Z
ms.subservice: core-infra
ms.topic: article
ms.collection: tier3
document_id: 8047e3b4-8310-7a1e-0bbb-13b605312886
document_version_independent_id: 8047e3b4-8310-7a1e-0bbb-13b605312886
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/core/plan-design/diagnostics/tools.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/core/plan-design/diagnostics/tools
moniker_range_name: ''
source_path: intune/configmgr/core/plan-design/diagnostics/tools.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/core/plan-design/diagnostics/tools.md
---

# Diagnostic usage data for tools - Configuration Manager

*Applies to: Configuration Manager (current branch)*

Some of the tools that are included with Configuration Manager collect usage data. Microsoft uses this data to improve the quality of these tools, and better understand customer usage. Microsoft collects data for the following Configuration Manager tools:

- Client tools
- Server tools
- Support Center
- CMTrace

For more general information about these tools, see [Configuration Manager Tools](../../support/tools).

Note

The **ConfigurationManager** PowerShell module also collects usage data. For more information, see [Configuration Manager cmdlet library privacy statement](/en-us/powershell/sccm/privacy-statement).

The following data is collected for these tools:

- Version
- Start and stop times to calculate duration of use

Because these tools can run on any Windows device, they all use the Windows diagnostic data channel. They don't rely on Configuration Manager diagnostic data collection. The device on which the tool runs needs to be configured for at least **Optional** diagnostic data. If you configure the device for any other setting, Windows won't collect data for these Configuration Manager tools. For more information on these Windows diagnostic data levels, see the following articles:

- [Windows 10, version 1709 and newer optional diagnostic data](/en-us/windows/privacy/windows-diagnostic-data)
- [Configure Windows diagnostic data in your organization](/en-us/windows/privacy/configure-windows-diagnostic-data-in-your-organization)

Next, see the frequently asked questions about diagnostic and usage data for Configuration Manager: