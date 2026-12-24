---
title: 'Tutorial: Collect Microsoft Tunnel logs with Azure Monitor - Microsoft Intune | Microsoft Learn'
description: Collect Microsoft Tunnel logs with Azure Monitor. Configure a workspace, data collection rule, and Syslog collection, then query server logs.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-15-azure-monitor
platformId: f032b77c-aec5-1574-1626-d6f25acfedf2
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: CharlotteChristenson-MSFT
ms.author: cchristenson
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- sub-infrastructure
ms.reviewer: ochukwunyere
ms.subservice: protect
ms.topic: tutorial
ms.date: 2026-12-18T00:00:00Z
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-generated
document_id: df43a040-3e04-6fdf-5b94-58e548a7e950
document_version_independent_id: df43a040-3e04-6fdf-5b94-58e548a7e950
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-15-azure-monitor.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-15-azure-monitor
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-15-azure-monitor.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-15-azure-monitor.md
---

# Tutorial: Collect Microsoft Tunnel logs with Azure Monitor - Microsoft Intune

This is part 15 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to collect Microsoft Tunnel logs with Azure Monitor. Review the prerequisites before you begin.

In this tutorial, you:

- Create the workspace and data collection rule
- Configure Syslog collection and verify the agent
- Run the source Log Analytics query examples

## Prerequisites

- Review the preceding part: [Tutorial: Collect and interpret Microsoft Tunnel logs](tutorial-deployment-14-logging).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Using Azure Monitor

There are scenarios where multiple MTG servers are deployed. Connecting to each server to monitor their status can be time-consuming.

For scenarios requiring a centralized location for log analysis, Microsoft offers the Azure Monitor Agent (AMA), which collects monitoring data from the servers and delivers it to Azure Monitor for further analysis. This approach allows a centralized location for efficient data analysis.

The deployment and configuration of Azure Monitor are beyond the scope of this guide; however, we provide an overview of the basic steps needed for a complete Azure Monitor implementation that enables data collection. Throughout this section, you will find links to the Azure Monitor documentation. Use these as the official source of information for implementing Azure Monitor in your production environment.

Note

This solution does not work on physical machines. At the moment, it must be implemented on virtual machines (on-premises, running on Azure or third-party cloud solution VMs).

## Solution components

At a high level, there are three components needed to implement this solution:

- Log Analytics Workspace: Used to collect data.
- Data Collection Rules (DCR): Define what data to collect, how to collect it, and where to send it.
- Azure Monitor Agent (AMA): The agent running on the VM that collects monitoring data based on the rules defined in its Data Collection Rule (DCR).

## Log Analytics workspace

Create a Log Analytics workspace to collect the data sent by the Azure Monitor agent. For guidance, see [Create a Log Analytics workspace](/en-us/azure/azure-monitor/logs/quick-create-workspace?tabs=azure-portal).

## Deploy Azure Monitor Agent to MTG servers

We will install the agent as part of the DCR creation. When a DCR is created, AMA is automatically installed on any machine that is part of the resources defined in the DCR.

Follow these steps to create a DCR: [Create data collection rule](/en-us/azure/azure-monitor/agents/azure-monitor-agent-data-collection#create-data-collection-rule-dcr).

1. Start by creating a Data Collection Rule.

    [!\[Screenshot of Azure Monitor – DCR creation.\](media/deployment-guide/source-p106-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p106-image-01.png#lightbox)

    *Figure 148. Azure Monitor – DCR creation.*
2. Click **Next: Resources**, where you define the VMs associated with this DCR.

    Select **+Add Resources**, choose the VMs to monitor, and click **Apply**.

    [!\[Screenshot of Azure Monitor – DCR creation.VM selection.\](media/deployment-guide/source-p107-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p107-image-01.png#lightbox)

    *Figure 149. Azure Monitor – DCR creation.VM selection.*

    The resources will be assigned to the DCR.

    [!\[Screenshot of Azure Monitor – DCR creation. - Resource configuration.\](media/deployment-guide/source-p107-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p107-image-02.png#lightbox)

    *Figure 150. Azure Monitor – DCR creation. - Resource configuration.*
3. Click **Next: Collect and deliver** to define the data source type. For this demo, we use **Linux Syslog**. Refer to [Collect Syslog events with Azure Monitor Agent](/en-us/azure/azure-monitor/agents/data-collection-syslog) if you need additional information about the next steps.

    [!\[Screenshot of Azure Monitor – DCR creation - Data Source.\](media/deployment-guide/source-p108-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p108-image-01.png#lightbox)

    *Figure 151. Azure Monitor – DCR creation - Data Source.*
4. Define the Syslog message filters by selecting the facilities you are interested in: LOG\_CRON, LOG\_DAEMON, and LOG\_SYSLOG. Then, click **Next: Destination**.

    [!\[Screenshot of Azure Monitor – DCR creation - Data source Facility section.\](media/deployment-guide/source-p109-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p109-image-01.png#lightbox)

    *Figure 152. Azure Monitor – DCR creation - Data source Facility section.*
5. Click **+Add Destination** and configure Azure Monitor Logs as the destination type.

    Select the subscription and the Log Analytics workspace you created. Then click **Add data source**.

    [!\[Screenshot of Azure Monitor – DCR creation – Configure destination.\](media/deployment-guide/source-p110-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p110-image-01.png#lightbox)

    *Figure 153. Azure Monitor – DCR creation – Configure destination.*
6. Click **Review + create** to complete the configuration.

    [!\[Screenshot of Azure Monitor – DCR creation – review and create.\](media/deployment-guide/source-p110-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p110-image-02.png#lightbox)

    *Figure 154. Azure Monitor – DCR creation – review and create.*
7. Click **Create** to finalize the deployment.

    [!\[Screenshot of Azure Monitor – DCR creation – Configuration completed.\](media/deployment-guide/source-p110-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p110-image-03.png#lightbox)

    *Figure 155. Azure Monitor – DCR creation – Configuration completed.*

## Verify AMA installation

The AMA installation includes default configuration files located at:

“/etc/opt/microsoft/azuremonitoragent/syslog/rsyslogconf/”.

When Syslog is added to a DCR, this configuration is installed under the “/etc/rsyslog.d” system directory, and rsyslog is automatically restarted for the changes to take effect. The following message will appear on the screen:

“Azure Patch Management initiated a reboot after a patch installation run”.

[!\[Screenshot of Azure Monitor – verify AMA installation.\](media/deployment-guide/source-p111-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p111-image-01.png#lightbox)

*Figure 156. Azure Monitor – verify AMA installation.*

Here is an example of an AMA configuration:

[!\[Screenshot of Azure Monitor – AMA configuration.\](media/deployment-guide/source-p111-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p111-image-02.png#lightbox)

*Figure 157. Azure Monitor – AMA configuration.*

After the VM restarts, check whether AMA is reporting to Azure:

In the **Azure portal**, select **Log Analytics Workspace** &gt; **MTG Workspace** &gt; **Logs** and then check the heartbeat table which will show if the agent is reporting to Azure.

[!\[Screenshot of Azure Monitor – query MTG servers via Log Analytics workspace.\](media/deployment-guide/source-p111-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p111-image-03.png#lightbox)

*Figure 158. Azure Monitor – query MTG servers via Log Analytics workspace.*

The following link will provide more information about AMA validation: [Verify operation](/en-us/azure/azure-monitor/agents/azure-monitor-agent-data-collection#verify-agent-operation) on learn.microsoft.com.

## Query MTG processes

Once the agent is confirmed to be working, you can start querying for MTG processes. For example:

- Podman
- ocserv
- mstunnel-agent
- mstunnel-server
- ocserv-access

See [View Microsoft Tunnel logs](/en-us/mem/intune/protect/microsoft-tunnel-monitor#view-microsoft-tunnel-logs) to learn more about MTG logs.

### Query for resource access:

Use this query to find resource-access log entries from the past hour for the MTG-VM2 example server:

```kusto
Syslog
| where TimeGenerated > ago(1h)
| where Computer contains "MTG-VM2"
| where ProcessName contains "ocserv-access"
| project Computer, EventTime, ProcessName, SyslogMessage
```

[!\[Screenshot of Azure Monitor – query ocserv-access logs via Log Analytics workspace.\](media/deployment-guide/source-p112-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p112-image-01.png#lightbox)

*Figure 159. Azure Monitor – query ocserv-access logs via Log Analytics workspace.*

### Query for connection and disconnection events

Use this query to find connection and disconnection log entries from the past hour for the MTG-VM2 example server:

```kusto
Syslog
| where TimeGenerated > ago(1h)
| where Computer contains "MTG-VM2"
| where ProcessName contains "OCSERV_TELEMETRY"
| project Computer, EventTime, ProcessName, SyslogMessage
```

[!\[Screenshot of Azure Monitor – query ocserv-telemetry logs via Log Analytics workspace.\](media/deployment-guide/source-p112-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p112-image-02.png#lightbox)

*Figure 160. Azure Monitor – query ocserv-telemetry logs via Log Analytics workspace.*

### Query agent status

Use this query to review mstunnel-agent log entries from the past hour for the MTG-VM2 example server:

```kusto
Syslog
| where TimeGenerated > ago(1h)
| where Computer contains "MTG-VM2"
| where ProcessName contains "mstunnel-agent"
| project Computer, EventTime, ProcessName, SyslogMessage
```

[!\[Screenshot of Azure Monitor – query mstunnel-agent logs via Log Analytics workspace.\](media/deployment-guide/source-p113-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p113-image-01.png#lightbox)

*Figure 161. Azure Monitor – query mstunnel-agent logs via Log Analytics workspace.*