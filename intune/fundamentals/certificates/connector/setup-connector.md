---
layout: Conceptual
title: Install the Certificate Connector for Microsoft Intune - Microsoft Intune | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/intune/fundamentals/certificates/connector/setup-connector
author: sdeines-msft
ms.author: sdeines
breadcrumb_path: /intune/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-Intune
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- certificates
- sub-certificates
ms.subservice: fundamentals
description: Learn how to install and configure the unified Certificate Connector for Microsoft Intune, which supports SCEP, PKCS, imported PKCS, and certificate revocation.
ms.date: 2026-11-20T00:00:00.0000000Z
ms.topic: how-to
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
locale: en-us
document_id: 20653974-25d2-50fb-fe49-5ef2e7c04ecc
document_version_independent_id: 20653974-25d2-50fb-fe49-5ef2e7c04ecc
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/fundamentals/certificates/connector/setup-connector.md
site_name: Docs
depot_name: MSDN.memdocs
page_type: conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: fundamentals/certificates/connector/setup-connector
moniker_range_name: 
monikers: []
item_type: Content
source_path: intune/fundamentals/certificates/connector/setup-connector.md
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
platformId: e5147d5a-e9d7-fbcb-7d75-9dc8a5f47217
---

# Install the Certificate Connector for Microsoft Intune - Microsoft Intune | Microsoft Learn

To support your use of certificates with Intune, install the Certificate Connector for Microsoft Intune on any Windows Server that meets the [connector prerequisites](prerequisites). The following sections help you install and then configure the connector. This article also explains how to modify a previously installed connector, and how to remove the connector from a server.

## Download and install the connector software

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431).
2. Select **Tenant administration** &gt; **Connectors and tokens** &gt; **Certificate connectors** &gt; **Add**.
3. On the **Install the certificate connector** pane, select the **certificate connector** link to download the connector software. Save the file to a location that's accessible from the server where you want to install the connector.

    [![Screenshot shows the option to download the certificate connector software.](media/setup-connector/download-certificate-connector.png)](media/setup-connector/download-certificate-connector.png#lightbox)
4. Sign in to the Windows Server where you want to host the certificate connector and confirm that the [prerequisites for the certificate connector](prerequisites) are installed.

    To use the Simple Certificate Enrollment Protocol (SCEP) with a Microsoft Certification Authority (CA), confirm that the Network Device Enrollment Service (NDES) role is installed.
5. Use an account with administrator permissions to the server to run the installer (**IntuneCertificateConnector.exe**). The installer also installs the policy module for NDES. The policy module runs as an application in IIS.

    Note

    When **IntuneCertificateConnector.exe** runs to install a new connector or an existing connector auto upgrades while the Windows Event Viewer is open, the installation process logs a message similar to the following with an Event ID 1000 from the source *Microsoft-Intune-CertificateConnectors cannot be found*:

    - Either the component that raises this event isn't installed on your local computer or the installation is corrupted. You can install or repair the component on the local computer.

    You can safely ignore this message. This message displays because the event viewer manifest for the connector couldn't load while the event viewer is open. After the event viewer closes and then reopens, the correct messages display.
6. Review and agree to the license terms and conditions, and then select **Install** to continue. Select **Options** to choose a different installation folder.
7. The connector installation takes only a moment. After installation, the setup presents two options:

    - **Configure Now**. Select this option to close the connector installation and open the *Certificate Connector for Microsoft Intune* wizard, which you use to configure the certificate connector on the local server.
    - **Close**. This option closes the connector installation without configuring the connector. If you choose to *Close* the install at this time, later you can run the **Certificate Connector for Microsoft Intune** wizard to launch the connector configuration program. By default, the wizard is found in *C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Microsoft Intune*.

    After a connector installs, you can run the installation program again to uninstall the connector.

Tip

The installer attempts to install the .NET Framework 4.7.2. If you experience issues during this process you can choose to pre-install the .NET Framework by using the [Microsoft .NET Framework 4.7.2 offline installer for Windows](https://support.microsoft.com/topic/microsoft-net-framework-4-7-2-offline-installer-for-windows-05a72734-2127-a15d-50cf-daf56d5faec2).

## Configure the certificate connector

Note

If the connector is installed on Windows Server 2019 or an earlier version, the Microsoft Edge browser must be manually installed before starting the Certificate Connector for Microsoft Intune wizard.

To configure the certificate connector, use the **Certificate Connector for Microsoft Intune** wizard. The configuration can start automatically when you choose *Configure Now* at the end of a certificate connector install, or manually at an elevated command prompt. An example follows. The command must be run as an administrator.

```cmd
C:\Program Files\Microsoft Intune\PFXCertificateConnector\ConnectorUI\PFXCertificateConnectorUI.exe
```

Each time **Certificate Connector for Microsoft Intune** starts on a server you should see the following *Welcome* page:

[![Screenshot shows the welcome page of the Certificate Connector for Microsoft Intune wizard.](media/setup-connector/begin-connector-configuration.png)](media/setup-connector/begin-connector-configuration.png#lightbox)

Tip

When you run **Certificate Connector for Microsoft Intune** to modify a previously configured connector, you don't see the **Microsoft Entra sign-in** page. This is because the connector has already been authenticated to your Microsoft Entra ID.

Use the following procedure to both configure a new connector and modify a previously configured connector.

1. On the **Welcome** page of **Microsoft Intune Certificate Connector**, select **Next**.
2. On **Features**, select the checkbox for each connector feature you want to install on this server, and then select **Next**. Options include:

    - **SCEP**: Select this option to enable certificate delivery to devices from a Microsoft Active Directory Certification Authority using the SCEP protocol. Devices that submit a certificate request generate a private/public key pair and submit only the public key as part of that request.
    - **PKCS**: Select this option to enable certificate delivery to devices from a Microsoft Active Directory Certification Authority in PKCS #12 format. Ensure you set up all the necessary prerequisites.
    - **PKCS imported certificates**: Select this option to enable certificate delivery to devices for pfx certificates that you import to Intune. Ensure you set up all the necessary prerequisites.
    - **Certificate revocation**: Select this option to enable automatic certificate revocation for certificates issued from a Microsoft Active Directory Certification Authority.
3. On **Service Account**, select the type of account to use for the service account of this connector. The account you select must have the permissions described in prerequisites for the [certificate connector service account](prerequisites#certificate-connector-service-account).

    Options include:

    - **SYSTEM**
    - **Domain user account**. Use any domain user account that is an administrator on the Windows Server.
4. On the **Proxy** page, add details for your proxy server if you require a proxy for internet access. For example, `http://proxy.contoso.com`.

    Important

    Include the HTTP or HTTPS prefix in the proxy address. This requirement differs from previous versions of the connector.

    The proxy settings configured in the Certificate Connector wizard apply to the connector services. They don't configure the system-wide Windows HTTP Services (WinHTTP) proxy.

    If your environment also requires a WinHTTP proxy, configure it separately. Changing the system-wide WinHTTP proxy can affect other applications and services that use the default WinHTTP proxy configuration. Review any changes with your network administrator.

    If your environment requires a system-wide static WinHTTP proxy, use the following procedure:

    1. Open **Command Prompt as administrator**. Before making changes, display and record the existing configuration:

        ```cmd
        netsh winhttp show proxy
        ```
    2. Configure the proxy. The following example sets a static proxy and bypass list. Replace the server, port, and bypass entries with values approved for your environment:

        ```cmd
        netsh winhttp set proxy proxy-server="proxy.contoso.com:8080" bypass-list="<local>;*.contoso.com"
        ```

        The bypass list allows direct connections to short-name hosts and hosts matching `*.contoso.com`.
    3. Verify the resulting configuration:

        ```cmd
        netsh winhttp show proxy
        ```

    To remove the configured proxy and use direct connections, run the following command only if direct connectivity is intended:

    ```cmd
    netsh winhttp reset proxy
    ```

    Resetting the proxy doesn't restore a previous proxy configuration and can interrupt connectivity where a proxy is required.

    For available commands and configuration options, see [netsh winhttp](/en-us/windows-server/administration/windows-commands/netsh-winhttp).
5. On the **Prerequisites** page, the wizard runs several checks on the server before the configuration can begin. Review and resolve any errors or warnings before you continue.
6. On the **Microsoft Entra sign-in** page, which appears as **Azure AD Sign-In**, select the environment that hosts your Microsoft Entra ID, and then select **Sign In**. When prompted, authenticate your access. An Intune license is required for the account that you sign in with, which can be an Intune Administrator.

    Unless you use a government cloud, use the default of **Public Commercial Cloud** for *Environment*.

    [![Screenshot shows the dialog to authenticate to your Microsoft Entra ID.](media/setup-connector/authenticate-to-azure-ad.png)](media/setup-connector/authenticate-to-azure-ad.png#lightbox)

    After you successfully authenticate to your Microsoft Entra ID, select **Next** to continue:

    [![Screenshot shows the successful sign in to Microsoft Entra ID.](media/setup-connector/azure-ad-sign-in-success.png)](media/setup-connector/azure-ad-sign-in-success.png#lightbox)
7. On the *Configure* page, Intune applies your selections to the connector. If successful, the utility continues to the *Finish* page where you select **Exit** to complete configuration of the connector.

    [![Screenshot shows the successful configuration message for the certificate connector.](media/setup-connector/connector-configuration-complete.png)](media/setup-connector/connector-configuration-complete.png#lightbox)

    If configuration isn't successful, the wizard displays details about the errors to help you resolve the problem.

    After the configuration completes successfully and the wizard closes, the Certificate Connector for Microsoft Intune is now ready for use.

Tip

It might be helpful to rename the connector to reference the server the connector is installed on.

To rename the connector, in the Microsoft Intune admin center, select **Tenant administration** &gt; **Connectors and tokens** &gt; **Certificate connectors**. Select the connector you want to rename. In **Name**, enter the name you want to use, and then select **Save**.

## Modify the connector configuration

After you configure a Certificate Connector for Microsoft Intune on a server, you can run the configuration wizard on that server to modify the connector's configuration.

## Remove the connector

To uninstall the Certificate Connector for Microsoft Intune from a Windows Server, on the server run **IntuneCertificateConnector.exe**, which is the same software you use to install the connector. When you run it on a server that has the connector installed, the only available option is to remove the current connector installation.