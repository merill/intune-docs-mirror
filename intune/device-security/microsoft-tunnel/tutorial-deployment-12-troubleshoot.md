---
title: 'Tutorial: Troubleshoot Microsoft Tunnel connections - Microsoft Intune | Microsoft Learn'
description: Troubleshoot Microsoft Tunnel connections by checking Linux host connectivity, validating certificates, and collecting client logs.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-12-troubleshoot
platformId: 3f237fd5-4d57-e360-4cf6-e5960a5098db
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
document_id: 1c0692f8-4bca-b1e6-65d7-b807af09b98c
document_version_independent_id: 1c0692f8-4bca-b1e6-65d7-b807af09b98c
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-12-troubleshoot.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-12-troubleshoot
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-12-troubleshoot.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-12-troubleshoot.md
---

# Tutorial: Troubleshoot Microsoft Tunnel connections - Microsoft Intune

This is part 12 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to troubleshoot Microsoft Tunnel connections. Review the prerequisites before you begin.

In this tutorial, you:

- Check Linux host and network connectivity
- Collect Defender and Edge client logs
- Collect iOS MAM Tunnel crash reports

## Prerequisites

- Review the preceding part: [Tutorial: Configure Microsoft Tunnel client scenarios](tutorial-deployment-11-client-scenarios).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Troubleshooting – networking, client app logs and more

### General Linux server host scenarios

Whether it’s a new installation or a server that was running and suddenly stopped, always start by ensuring the server meets the prerequisites. Verify that the operating system and container management solutions are supported, the firewall and load balancer allow the required traffic, IP forwarding and iptables are enabled, and the TLS certificate is valid. Many issues can be resolved simply by confirming that the server and its configuration meet the prerequisites, including the execution of the readiness script that is available at [Run the readiness tool](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites#run-the-readiness-tool) on learn.microsoft.com

Use the public documentation and this guide as a reference: [Prerequisites for the Microsoft Tunnel in Intune](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites).

Once the MTG server is installed, there is a command that can help you validate the server status: `mst-cli diagnose`.

This command checks that the prerequisites and essential configurations required for the solution to work are in place. The tool generates a report named “diagnosticReport.txt” under “/etc/mstunnel/diagnostic”, which can be shared with support for further analysis.

The following screenshot displays a partial output of the command:

[!\[Screenshot of Troubleshooting – mst-cli diagnose.\](media/deployment-guide/source-p085-image-01.png)
 A screenshot of a computer program](media/deployment-guide/source-p085-image-01.png#lightbox)

*Figure 108. Troubleshooting – mst-cli diagnose*

#### Check connectivity, certificates, and DNS

For connection issues (VPN clients connection issues), start by making sure the server is reachable from the internet. Here is a straightforward way to check it:

In a web browser, open the VPN URL, for example: https://example-tunnel.westus2.cloudapp.azure.com

If you get a response, which includes the message, *I am still alive*. It means the server is reachable from the Internet and the server is up and running.

[!\[Screenshot of Troubleshooting – access via edge.\](media/deployment-guide/source-p085-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p085-image-02.png#lightbox)

*Figure 109. Troubleshooting – access via edge*

If the service is published on a custom port, you will add it at the end of the URL, for example: https://example-tunnel.westus2.cloudapp.azure.com:4343

To inspect the TLS certificate associated with the VPN server, select the lock icon to the left of the URL, then “connection is secure” to view the certificate details.

[!\[Screenshot of Troubleshooting – TLS certificate via Edge.\](media/deployment-guide/source-p086-image-01.png)
 A screenshot of a phone](media/deployment-guide/source-p086-image-01.png#lightbox)

*Figure 110. Troubleshooting – TLS certificate via Edge*

Next, select the certificate icon to view the certificate details.

[!\[Screenshot of Troubleshooting – TLS certificate details via Edge.\](media/deployment-guide/source-p086-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p086-image-02.png#lightbox)

*Figure 111. Troubleshooting – TLS certificate details via Edge*

If there is a certificate issue, it will show that as well, for example, a name mismatch. Fix any issues the TLS certificate may have and then to replace it, follow the steps at [Update the TLS certificate on the Linux server](/en-us/mem/intune/protect/microsoft-tunnel-configure#update-the-tls-certificate-on-the-linux-server) on learn.microsoft.com.

[!\[Screenshot of Troubleshooting – TLS certificate status via Edge.\](media/deployment-guide/source-p086-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p086-image-03.png#lightbox)

*Figure 112. Troubleshooting – TLS certificate status via Edge*

If the website does not load, try again, but this time enter the website's IP address, such as https://*your-vpn-server-public-ipaddress*. If it works (even if you encounter a TLS certificate mismatch warning), this indicates a potential name resolution issue.

You can use PowerShell command `Resolve-DnsName` to evaluate name resolution from the internet. If the name fails, then work with the network team or DNS provider to make sure the name resolution is possible.

[!\[Screenshot of Troubleshooting – Name resolution via PowerShell.\](media/deployment-guide/source-p087-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p087-image-01.png#lightbox)

*Figure 113. Troubleshooting – Name resolution via PowerShell*

#### Check for TLS inspection

In certain environments, the network, server infrastructure, and mobile management teams are not the same. As a result, server installations, and network configurations may not all be on the same page. For example, some companies employ network “break and inspect” technology for all incoming or outgoing traffic. The mobile team installing MS Tunnel may not be aware of this when performing the installation. As mentioned in the Architecture section, “Break and inspect” is not supported. If you’re having trouble with the Tunnel install script, or after the server was installed, it reports offline on the Intune admin center (even if the VPN clients can connect), check to see if packet inspection is taking place. To do this, perform the following:

Connect to the Linux server and run the following curl command:

```bash
	curl -v -s -X POST -F client_id="256e3b6b-55ad-4469-83a2-3c26f4f00270" -F resource="https://manage.microsoft.com/" "https://login.microsoftonline.com/common/oauth2/devicecode"
```

The output will provide connection details related to the TLS handshake, where you can view the certificate. Look for the **Server certificate** section. If you see a self-signed certificate or a private CA issuer, there’s a chance packet inspection is in place. In that situation, engage your networking/security team to exclude “login.microsoftonline.com” from that operation.

[!\[Screenshot of Troubleshooting – SSL inspection via curl.\](media/deployment-guide/source-p087-image-02.png)
 A screenshot of a computer program](media/deployment-guide/source-p087-image-02.png#lightbox)

*Figure 114. Troubleshooting – SSL inspection via curl*

### Client-side logs

There are scenarios where troubleshooting must be performed from the client side, especially for failures to connect to the VPN. A good starting point is by collecting the Microsoft Defender app logs. The steps are the same for Android and iOS:

1. Open **Microsoft Defender** app.
2. Tap on the circle icon located at the top left corner.
3. Tap **Help and Feedback**.

    - Tap **Send logs to Microsoft**. If you are working with Microsoft support, share the Incident ID with the support engineer.
    - Tap **Email Administrator** if you want to get a copy of the logs.

If you receive a copy of these logs, the file will be named “feedbackData.zip”. Extract the contents of the compressed file and look for the client log, which will have a different path depending on the operating system:

- For Android, the path is: “\md\_atp\_logs\_GenericID\scmx0.log”.
- For iOS, the path is: “\logs\tunnel\_genericID.txt”.

The log shows the VPN settings the device is receiving from Intune (the ones defined in the VPN profile) as well as connection and authentication operations and errors that could happen during such operations.

The following example shows a successful connection on an iOS device. We can see the device getting the authentication token, starting the connection, negotiating the TLS handshake, and then presenting the token to the MTG server. Next, it gets the VPN IP address, DNS server to use, split tunnel rules configuration, and the location from where it will get the proxy PAC file.

| ```plaintext<br>[0x1db]	2024-10-09 19:57:19.472913 UTC	475	10976	1.1.57170102 IntuneTunnelModule_packetTunnelProvider:Acquired token. Starting connection.<br>[0x1db]	2024-10-09 19:57:19.474854 UTC	475	10976	1.1.57170102 IntuneTunnelModule_packetTunnelProvider:Configuring vpn to connect to server: tunnel.contoso.com on port: 444<br>[0x1db]	2024-10-09 19:57:19.474868 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:MobileAccessVPN attempting to connect<br>[0x1db]	2024-10-09 19:57:19.474874 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:UserAgent: MobileAccess iOS 1.1.57170102<br>[0x1db]	2024-10-09 19:57:19.474878 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:DeviceId: dddddddd-3333-4444-5555-eeeeeeeeeeee<br>[0x1db]	2024-10-09 19:57:19.533154 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:Establishing TLS connection to tunnel.contoso.com<br>[0x1db]	2024-10-09 19:57:19.612132 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:num certs 3<br>[0x1db]	2024-10-09 19:57:19.612148 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:cert 0: /CN=tunnel.contoso.com<br>[0x1db]	2024-10-09 19:57:19.612158 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:cert 1: /DC=com/DC=contoso/DC=ad/CN=issuingCA<br>[0x1db]	2024-10-09 19:57:19.612167 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:cert 2: /DC=com/DC=contoso/DC=ad/CN=RootCA<br>[0x1db]	2024-10-09 19:57:19.616806 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:Using bearer-token authentication<br>[0x1db]	2024-10-09 19:57:19.627879 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:http status: HTTP/1.1 200 OK<br>[0x1db]	2024-10-09 19:57:19.630314 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:Authentication succeeded<br>[0x1db]	2024-10-09 19:57:19.688693 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:DTLS port 444<br>[0x1db]	2024-10-09 19:57:19.688709 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:Established VPN connection over TLS<br>[0x1db]	2024-10-09 19:57:19.688719 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:Establishing DTLS channel<br>[0x1db]	2024-10-09 19:57:19.708277 UTC	475	10976	1.1.57170102 IntuneTunnelModule_mobileAccessClientCore:MobileAccessVPN connected<br>[0x1db]	2024-10-09 19:57:19.710496 UTC	475	10976	1.1.57170102 IntuneTunnelModule_packetTunnelProvider:Configurating IPv4 address:169.254.115.204, mask: 255.255.0.0<br>[0x1db]	2024-10-09 19:57:19.710568 UTC	475	10976	1.1.57170102 IntuneTunnelModule_packetTunnelProvider:Configurating DNS servers: (<br>    "172.31.191.225"<br>) domain name: , search domains: (<br>), matchDomains: (<br>    ""<br>)<br>[0x1db]	2024-10-09 19:57:19.710636 UTC	475	10976	1.1.57170102 IntuneTunnelModule_packetTunnelProvider:Including IPv4 routes: <br>	address: 172.31.0.0, mask: 255.255.0.0<br>	address: 198.51.100.0, mask: 255.255.255.0<br>[0x1db]	2024-10-09 19:57:19.710669 UTC	475	10976	1.1.57170102 IntuneTunnelModule_packetTunnelProvider:Configuring proxy: pac: http://proxypac.ad.contoso.com:8080/wpad.pac<br>``` |
| --- |

The following example shows a connection issue due to the certificate chain not being validated.

See *“Verification error 21 for cert ‘/CN=tunnel.contoso.com” at depth 0: unable to verify the first certificate”.*

[!\[Screenshot of Troubleshooting - Defender app logs VPN status.\](media/deployment-guide/source-p089-image-01.png)
 Figure 115. Troubleshooting - Defender app logs VPN status](media/deployment-guide/source-p089-image-01.png#lightbox)

*Figure 115. Troubleshooting - Defender app logs VPN status*

#### Collect Microsoft Edge logs

However, there is a scenario where the Defender app is not installed: Tunnel for MAM on iOS devices, where Microsoft Edge is the only required app to install. Microsoft Edge logs can be helpful in troubleshooting iOS MAM Tunnel issues as they provide information about the VPN settings received via the App configuration profile, as well as VPN connection events.

1. On iOS, launch the **Microsoft Edge** app and type edge://flags
2. Search for **Microsoft Edge for Business debug mode** and enable it. (Disable this flag once the troubleshooting is completed.)

    [!\[Screenshot of Troubleshooting – Capture Edge app logs.\](media/deployment-guide/source-p089-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p089-image-02.png#lightbox)

    *Figure 116. Troubleshooting – Capture Edge app logs*
3. Close the app and launch it again.
4. Reproduce the issue.
5. Tap the **three lines icon** under the bottom right corner and then **Help and Support**.
6. Tap **diagnostic data**. Review the following two diagnostic logs:

    - Enterprise Diagnostic Data
    - MAM tunnel Diagnostic Data

    [!\[Screenshot of Troubleshooting – Collect Edge app logs.\](media/deployment-guide/source-p090-image-01.png)
 Screens screenshot of a phone](media/deployment-guide/source-p090-image-01.png#lightbox)

    *Figure 117. Troubleshooting – Collect Edge app logs*

In this example, the log shows a certificate error during VPN connection.

See *“Server certificate verification for Mobile Access connection failed”.*

[!\[Screenshot of Troubleshooting – Analyzing Edge app logs.\](media/deployment-guide/source-p090-image-02.png)
 A black screen with white text](media/deployment-guide/source-p090-image-02.png#lightbox)

*Figure 118. Troubleshooting – Analyzing Edge app logs*

In this screenshot, the Microsoft Edge Enterprise log shows the VPN settings received via Intune.

[!\[Screenshot of Troubleshooting – Analyzing Edge Enterprise log.\](media/deployment-guide/source-p090-image-03.png)
 A black screen with white text](media/deployment-guide/source-p090-image-03.png#lightbox)

*Figure 119. Troubleshooting – Analyzing Edge Enterprise log*

The VPN settings delivered to the device can also be collected via Intune MAM logs, as detailed in [Collect device data with Microsoft Edge](/en-us/troubleshoot/mem/intune/app-protection-policies/troubleshoot-app-protection-policy-deployment#step-6-collect-device-data-with-microsoft-edge) on learn.microsoft.com.

### Collect crash reports for iOS MAM Tunnel

Device crash reports help troubleshoot crashes in iOS Edge or other apps integrated with the MAM Tunnel SDK. To obtain a report, follow [Locate crash reports and memory logs](https://developer.apple.com/documentation/xcode/acquiring-crash-reports-and-diagnostic-logs#Locate-crash-reports-and-memory-logs-on-the-device) in the Apple developer content.