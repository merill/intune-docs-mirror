---
title: Reporting Status Messages from Clients - Configuration Manager | Microsoft Learn
description: You can raise Configuration Manager client status messages in the Windows event log by using a compiled Managed Object Format (MOF) file on client computers.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/servers/manage/about-reporting-status-messages-from-configuration-manager-clients
platformId: 0f2bcec7-5327-3780-f2b0-12886cf35b19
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
ms.topic: concept-article
ms.collection: tier3
document_id: ede8752b-e513-4542-ff32-b051b19eeea0
document_version_independent_id: 76fdac42-6e24-025d-bf65-51ca7df4fd8f
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/servers/manage/about-reporting-status-messages-from-configuration-manager-clients.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/servers/manage/about-reporting-status-messages-from-configuration-manager-clients
moniker_range_name: ''
source_path: intune/configmgr/develop/core/servers/manage/about-reporting-status-messages-from-configuration-manager-clients.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/servers/manage/about-reporting-status-messages-from-configuration-manager-clients.md
---

# Reporting Status Messages from Clients - Configuration Manager

You can raise Configuration Manager client status messages in the Windows event log by using a compiled Managed Object Format (MOF) file on client computers. This can be useful for administrators who are managing servers with System Center Operations Manager. A Configuration Manager status message that is raised by the Configuration Manager client can be caught by the Operations Manager agent on the same computer, which in turn raises an Operations Manager alert for the Configuration Manager status message.

The following example MOF file shows how to raise Configuration Manager program status messages:

```
#pragma namespace("\\\\.\\root\\ccm\\policy\\machine\\requestedconfig")
instance of CCM_EventForwarder_Configuration
{
    InstanceID = "SmsSoftwareDistribution.EventLog";
    Name = "SmsEventLogForwarder";
    PolicyID = "SomePolicyID";
    PolicyInstanceID = "SomePolicyInstance";
    PolicyRuleID = "SomeRuleID";
    PolicySource = "Local";
    PolicyVersion = "1";
        QueryList           = {
                            "SELECT * FROM SoftDistProgramStartedEvent",
                            "SELECT * FROM SoftDistProgramCompletedSuccessfullyEvent",
                            "SELECT * FROM SoftDistProgramCompletedSuccessfulMIFEvent",
                            "SELECT * FROM SoftDistProgramErrorEvent",
                            "SELECT * FROM SoftDistProgramErrorMIFEvent",
                            "SELECT * FROM SoftDistProgramExceededTime",
                            "SELECT * FROM SoftDistProgramPrelimSuccessEvent",
                            "SELECT * FROM SoftDistProgramUnexpectedRebootEvent",
                            "SELECT * FROM SoftDistWarningProgramErrorEvent"
                            };
};
```