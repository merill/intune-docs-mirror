---
title: 'Tutorial: Collect and interpret Microsoft Tunnel logs - Microsoft Intune | Microsoft Learn'
description: Collect and interpret Microsoft Tunnel logs. Download server logs, review connection and access fields, and locate rootful or rootless systemd journals.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-14-logging
platformId: 1f0a9c90-c9bb-289c-42c0-d9018065f4a4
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
document_id: f68b8e02-196c-26e1-9f40-f0af33055569
document_version_independent_id: f68b8e02-196c-26e1-9f40-f0af33055569
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-14-logging.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-14-logging
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-14-logging.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-14-logging.md
---

# Tutorial: Collect and interpret Microsoft Tunnel logs - Microsoft Intune

This is part 14 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to collect and interpret Microsoft Tunnel logs. Review the prerequisites before you begin.

In this tutorial, you:

- Generate and download Tunnel logs
- Review connection, access, and TLS log examples
- Collect rootful and rootless journald logs

## Prerequisites

- Review the preceding part: [Tutorial: Monitor Microsoft Tunnel health with Power Automate](tutorial-deployment-13-health-alerts).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Logging

From a logging perspective, server logs can be collected through the Microsoft Intune admin center, directly from the Tunnel server, or by using third-party solutions such as Splunk to ingest and analyze the logs.

This section covers the first two methods, highlights their differences, and provides the log locations that can be used when integrating with third-party logging solutions.

## Collect logs in the Intune admin center

Generate and download the Tunnel server's error-related logs by using the Intune admin center:

1. In the Intune admin center, select **Tenant Administration** &gt; **Microsoft Tunnel Gateway** &gt; **Health Status**. Select the server, then select the **Logs** tab.
2. Select the timeframe for log collection, then select **Generate**. Select **Download** to save the logs to your machine.

    [!\[Screenshot of Logging – Collect server logs via Intune UI.\](media/deployment-guide/source-p102-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p102-image-02.png#lightbox)

    *Figure 142. Logging – Collect server logs via Intune UI.*

This method does not cover verbose logging so you will not see session or connection events. But this will tell you if there are errors related to the server being unable to communicate with the Microsoft Intune endpoint.

Note

Note, you may find some error events that do not necessarily indicate an ongoing issue or impact the user’s ability to connect to the VPN. These events may occur due to the mstunnel-server being restarted, an incompatible TLS cipher used by the probe (in scenarios where a load balancer is in place), or a client that unexpectedly disconnects (e.g., device lost signal, turned off, etc.).

Some of them are:

- GnuTLS internal error.
- A packet with an illegal or unsupported version was received.
- No supported cipher suites have been found.
- The TLS connection was not properly terminated.

[!\[Screenshot of Microsoft Tunnel server logs showing GnuTLS and OpenID configuration errors.\](media/deployment-guide/source-p103-image-01.png)
 The log excerpt shows a GnuTLS internal error followed by two ocserv-oidc errors. The first reports a failed download of an OpenID configuration JSON document with CURLcode 6. The second reports that the OpenID configuration could not be fetched.](media/deployment-guide/source-p103-image-01.png#lightbox)

[!\[Screenshot of Logging – analyzing server logs.\](media/deployment-guide/source-p103-image-02.png)
 Figure 143. Logging – analyzing server logs.](media/deployment-guide/source-p103-image-02.png#lightbox)

*Figure 143. Logging – analyzing server logs.*

Start with the actual problem (e.g., a client unable to connect or a server unable to report its status to the Intune server) to begin troubleshooting. Review the logs that correlate with the issue, focusing on the same timestamp when the problem occurred.

## Collect logs directly from the server

Another option to collect the logs from the server itself is to use a method that offers flexibility. You can define the type of component logs you want to collect, as well as the level of verbosity you wish to specify. To learn more, see [View Microsoft Tunnel logs](/en-us/mem/intune/protect/microsoft-tunnel-monitor#view-microsoft-tunnel-logs) on learn.microsoft.com.

### Connection and disconnection logs

Here are some examples: Ocserv logs the connection/disconnection.

[!\[Screenshot of Logging – OCSERV logs.\](media/deployment-guide/source-p103-image-03.png)
 Figure 144. Logging – OCSERV logs](media/deployment-guide/source-p103-image-03.png#lightbox)

*Figure 144. Logging – OCSERV logs*

#### Field definitions

| **Field** | **Description** |
| --- | --- |
| Event Type | Identifies the action: connect (session start) or disconnect (session end). |
| Session ID | A unique numeric identifier used to track a specific VPN session from start to finish. |
| Source IP | The IP address recorded by the VPN server during the connection handshake.<br><br>\* Direct Connection: This will show the client’s public IP (assigned by their ISP).<br><br>\* Proxied Connection: If an intermediate device (like an Azure Load Balancer or proxy) is configured to terminate the TCP connection and initiate a new one to the VPN server, you will see the IP of that intermediate device. |
| Podman IP | The internal IP address assigned by Podman to the Tunnel-Server container. |
| Azure VPN Gateway IP | The internal IP from the VPN pool used for point-to-point communication between the server and client. |
| Client Virtual IP | The specific internal IP address assigned to the VPN client for the duration of the session. |
| User/Device UID | Unique GUIDs representing the specific user and device hardware establishing the connection. |
| Client Metadata | Details regarding the Operating System and App version. This also indicates if the device is managed via MDM or MAM. |

When a disconnect event occurs, additional fields provide a summary of the session:

- Bytes Received: Total data sent from the client to the server.
- Bytes Sent: Total data sent from the server to the client.
- Duration: The total time (in seconds) the session was active.

### Mstunnel-agent logging TLS certificate maintenance

[!\[Screenshot of Logging – MTG agent logs.\](media/deployment-guide/source-p104-image-01.png)
 Figure 145. Logging – MTG agent logs](media/deployment-guide/source-p104-image-01.png#lightbox)

*Figure 145. Logging – MTG agent logs*

### Resource access logs

Ocserv-access logs track access to resources, which can be further filtered for a specific resource.

[!\[Screenshot of Logging – OCSERV-ACCESS logs.\](media/deployment-guide/source-p104-image-02.png)
 Figure 146. Logging – OCSERV-ACCESS logs](media/deployment-guide/source-p104-image-02.png#lightbox)

*Figure 146. Logging – OCSERV-ACCESS logs*

#### Field definitions

| Field | Description |
| --- | --- |
| Event Type | Identifies the action: access log |
| user ID | Unique GUIDs representing the specific user |
| protocol | TCP or UDP. |
| Client Virtual IP and port | The specific internal IP address assigned to the VPN client for the duration of the session. |
| Target IP and target port | Resource the user is connected to.<br><br>If they connect via a proxy, only the proxy IP and port are logged. |
| Bytes received | Amount of data (in bytes) sent from the client to the destination. |
| Bytes sent | Amount of data (in bytes) sent from the destination back to the client. |
| Duration | The time (in seconds) that this specific flow/connection remained open. |

## Logs location

Microsoft Tunnel logs are written to the systemd journal in a binary format. To make them human-readable, they must be deserialized using the journalctl utility.

For real-time log consumption:

1. journalctl can be used interactively to view and filter logs. (for example: `journalctl -t mstunnel-agent`)
2. Third-party solutions such as Splunk can also be used (for example, through a Splunk Universal Forwarder), depending on your organization's logging architecture.

### Rootful Podman

Assuming the server is using the default journald configuration, logs are typically stored under: **/var/log/journal/&lt;machine-id&gt;/system.journal**

If your goal is to ingest these logs into Splunk, you can work with your Splunk administrators to configure log collection from the journal location or through a Splunk forwarder.

If you would like to confirm this is the correct log location before configuring Splunk ingestion, you can use the following command to retrieve logs related to the mstunnel-agent component: `journalctl --file /var/log/journal/$(cat /etc/machine-id)/system.journal | grep "mstunnel-agent"`

If for some reason the logs are not found in this location, and since Tunnel writes its logs wherever journald is configured to store them, involving the Linux/server administration team to verify the journal storage configuration and retention settings is recommended.

### Rootless Podman

The journal storage location depends on the system journal configuration:

With the default journal.conf setting (Storage=auto) and no /var/log/journal directory, logs are stored in volatile storage: /run/log/journal/&lt;machine-id&gt;/system.journal

In this environment, the journal configuration was set to Storage=persistent, which explicitly instructs the system to retain logs across reboots.

If the storage setting is set to persistent, the rootless user logs are written to: /var/log/journal/&lt;machine-id&gt;/user-&lt;UID&gt;.journal

Where: &lt;UID&gt; is the numeric user ID of the mstunnel account (can be obtained with `id -u mstunnel`).

If logs are not found in this location, this is a Linux journald configuration matter. Since Tunnel writes logs wherever journald is configured to store them, the Linux/server team should be engaged to confirm the journal storage paths.

#### Example: Filtering rootless Tunnel logs

To confirm location, and view logs only for the rootless Tunnel instance, filter by the mstunnel user ID. For example, if the UID is 1001:`journalctl --file /var/log/journal/$(cat /etc/machine-id)/user-1001.journal | grep "OCSERV_TELEMETRY"`

[!\[Screenshot of  Figure 147. Logging – OCSERV logs.\](media/deployment-guide/source-p105-image-01.png)
 Figure 147. Logging – OCSERV logs](media/deployment-guide/source-p105-image-01.png#lightbox)

*Figure 147. Logging – OCSERV logs*

This command can be run as root or under the mstunnel user context.