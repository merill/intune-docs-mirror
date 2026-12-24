---
title: 'Tutorial: Plan Microsoft Tunnel servers and certificates - Microsoft Intune | Microsoft Learn'
description: Plan Microsoft Tunnel servers and TLS certificates. Choose a Linux host, create and export a certificate, and review requirements for load-balanced sites.
canonicalUrl: https://learn.microsoft.com/en-us/intune/device-security/microsoft-tunnel/tutorial-deployment-02-planning-certificates
platformId: 7b5eb836-6bbd-0ddd-305a-41b2f0534bd3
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
document_id: 5421dcd9-7da7-29d7-309f-bcad7bccaec3
document_version_independent_id: 5421dcd9-7da7-29d7-309f-bcad7bccaec3
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/device-security/microsoft-tunnel/tutorial-deployment-02-planning-certificates.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: device-security/microsoft-tunnel/tutorial-deployment-02-planning-certificates
moniker_range_name: ''
source_path: intune/device-security/microsoft-tunnel/tutorial-deployment-02-planning-certificates.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/device-security/microsoft-tunnel/tutorial-deployment-02-planning-certificates.md
---

# Tutorial: Plan Microsoft Tunnel servers and certificates - Microsoft Intune

This is part 2 of the Microsoft Tunnel Gateway deployment guide series for IT administrators. Use this part to plan Microsoft Tunnel servers and certificates. Review the prerequisites before you begin.

In this tutorial, you:

- Review Linux distribution and certificate requirements
- Configure a TLS certificate template and request a certificate
- Prepare certificates for load-balanced Tunnel servers

## Prerequisites

- Review the preceding part: [Tutorial: Plan Microsoft Tunnel architecture and proxies](tutorial-deployment-01-architecture-proxies).
- Review the [deployment guide index](./) for the complete tutorial sequence.

## Planning

In preparation for the MTG deployment a few key decisions need to be made:

- Intune Server configuration (split vs forced tunnel).
- Choose the Linux distribution to host MTG:
- Physical vs virtual.
- On-premises vs cloud.
- PKI Certificates (public vs private TLS Certificate).
- Load Balancing strategy and technologies if multiple MTG servers are configured for the site.

This guide covers the essentials with insights and provides a guided set of instructions for:

- Deploying MTG using RHEL 9.4 and Podman hosted on-premises and cloud.
- Deploy Microsoft Defender for Endpoint client on Android and iOS.
- How to load balance multiple MTG servers using Microsoft Azure Network Load Balancer service (this is for scenarios where the MTG servers are hosted in Microsoft Azure).
- Enable server logging.
- Troubleshooting.

## Linux distributions

MTG is a container image that supports Docker (on Ubuntu) and Podman (on RHEL) container engines. The container must be hosted on a physical or virtual server running a supported Linux distribution. For the latest supported Linux versions and container engines, see [Supported Linux distributions](/en-us/mem/intune/protect/microsoft-tunnel-prerequisites#linux-server).

### RHEL and Ubuntu life cycle reference

Refer to the respective Linux distribution life cycles when making your Linux distro version decision:

- Red Hat: [Product Life Cycles | Red Hat Customer Portal](https://access.redhat.com/product-life-cycles?product=Red%20Hat%20Enterprise%20Linux,OpenShift%20Container%20Platform%204)
- Ubuntu: [Ubuntu release cycle | Ubuntu](https://ubuntu.com/about/release-cycle)

## PKI certificates

Each Linux server requires a trusted TLS certificate to secure connections between VPN clients and the Microsoft Tunnel Gateway (MTG) server. In many large organizations, different IT teams are responsible for different parts of the infrastructure. Depending on who is responsible for Public Key Infrastructure (PKI) and certificate issuance in your organization, you might need to work with your PKI or security team to obtain the required certificate.

The TLS certificate can be issued by either a private or public Certificate Authority (CA). The method used to request and issue the certificate depends on your organization's PKI and security practices. For example, the certificate can be issued and exported as a PFX file, or a certificate signing request (CSR) can be generated on a Linux server and submitted to the CA for signing. Regardless of the enrollment method, the certificate must include the required certificate chain and meet the specifications described below. The TLS certificate and required certificate chain are installed on the Linux server during Microsoft Tunnel Gateway setup.

- The TLS certificate used to secure the Tunnel Gateway endpoint must include at least the Fully Qualified Domain Name (FQDN) of the Microsoft Tunnel Gateway server in the Subject Alternative Name (SAN) field. The Subject Name (SN) can be of type "Common Name" or "DNS." We also recommend configuring the FQDN in the Subject Name.
- TLS certificate validity period guidance:

    - For TLS certificates issued by private Cas or administrator-added root CAs, we recommend a validity period of no more than 365 days.
    - For TLS certificates issued by publicly trusted certificates, the validity period is determined by the issuing CA and is subject to the applicable CA/Browser Forum TLS Baseline Requirements. Beginning March 15, 2027, the maximum validity period for this type of certificate is 100 days. For additional information, see https://cabforum.org/working-groups/server/baseline-requirements/documents/
    - Client platforms might impose additional certificate trust and validation requirements, review the applicable Apple and Android requirements to ensure that the TLS certificate is accepted by the devices that connect to Microsoft tunnel.
- Use of wildcards has limited support. For example, **\*.contoso.com** is supported. **cont\*.com** is not supported.
- During installation of the MTG server, **you must copy the entire trusted certificate chain to your Linux server**. The installation script provides the location where you copy the certificate files and prompts you to do so.
- If you use a TLS certificate that is not publicly trusted, i.e., using an on-premises Certificate Authority. You must push the entire trust chain to devices using an Intune Trusted certificate profile.
- Ensure that the CRL Distribution Point (CDP), Authority Information Access (AIA) and Online Certificate Status Protocol (OCSP) locations are accessible by both the MTG server and VPN clients. If the certificate’s configured endpoints are not reachable from the external network, the TLS certificate revocation status will display “Warning” in the Intune portal, and client connections will fail due to inability to validate the TLS certificate status.
- Key size must be 2048 bits or longer.

For demonstration purposes, the following section provides an example of configuring and issuing a TLS certificate using Microsoft Active Directory Certificate Services (AD CS). Other certificate enrollment methods can be used, provided that the resulting certificate meets the Microsoft Tunnel Gateway TLS certificate requirements described above.

## TLS certificate template configuration and issuance by an on-premises enterprise Microsoft CA

### Create a TLS certificate template

Create a template for the TLS certificate that the Tunnel server will use:

1. From a Windows Certification Authority (or a Windows desktop with access to it), run `certsrv.msc` to open the Certification Authority console.
2. Right-click on **Certificate Templates** -&gt; select **Manage**.

    [!\[Screenshot of Microsoft Management Console - Certificate Templates.\](media/deployment-guide/source-p013-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p013-image-01.png#lightbox)

    *Figure 2. Microsoft Management Console - Certificate Templates*
3. The **Certificates Template** console will open. Select a certificate template suitable for server authentication, such as the "Web Server" template. Right-click on the "Web Server" template and select **Duplicate Template**.

    [!\[Screenshot of Certificate Authority - Duplicate Template.\](media/deployment-guide/source-p013-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p013-image-02.png#lightbox)

    *Figure 3. Certificate Authority - Duplicate Template*
4. Under **General** tab, edit the **Template display name**. For easy identification purposes, use “MS Tunnel Gateway”.

    [!\[Screenshot of MTG Cert Template - Display Name.\](media/deployment-guide/source-p013-image-03.png)
 Figure 3. MTG Cert Template - Display Name](media/deployment-guide/source-p013-image-03.png#lightbox)

    *Figure 3. MTG Cert Template - Display Name*

    Note

    We recommend a certificate validity period of no more than 365 days. Additionally, don't publish the certificate to Active Directory because neither VPN clients nor Microsoft Tunnel Gateway servers require it.
5. Select the **Subject Name** tab and ensure **Supply in the request** is enabled. You will provide a custom Subject Name (SN) and Subject Alternative Name (SAN) when requesting the certificate.

    [!\[Screenshot of Certificate Template - Subject Name - Supply in the request.\](media/deployment-guide/source-p014-image-01.png)
 A screenshot of a computer screen](media/deployment-guide/source-p014-image-01.png#lightbox)

    *Figure 4. Certificate Template - Subject Name - Supply in the request*
6. Next, select **Extension** tab and ensure **Application Policies** show “Server Authentication”.

    [!\[Screenshot of Certificate Template – Extensions.\](media/deployment-guide/source-p014-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p014-image-02.png#lightbox)

    *Figure 5. Certificate Template – Extensions*
7. Go to **Request Handling** tab and enable **Allow private key to be exported**.

    [!\[Screenshot of Certificate Template - Request Handling - Allow private key to be exported.\](media/deployment-guide/source-p015-image-01.png)
 A screenshot of a computer screen](media/deployment-guide/source-p015-image-01.png#lightbox)

    *Figure 6. Certificate Template - Request Handling - Allow private key to be exported*
8. Go to the **Security** tab and grant a server or desktop you will use to enroll the certificate and export later to the Linux server.

    To do it, click on **Add**, then **Object Types…**, and enable “Computers”, click **OK** to complete.

    [!\[Screenshot of certificate template security settings with Object Types open and Computers selected.\](media/deployment-guide/source-p015-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p015-image-02.png#lightbox)

    *Figure 7. Certificate template - Security - Object Types - Computers selected*
9. Enter the computer name that will be used to request this certificate. In this example, the computer is named “ms1”. Click **OK** to continue.

    [!\[Screenshot of Certificate Template - Security – ms1.\](media/deployment-guide/source-p016-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p016-image-01.png#lightbox)

    *Figure 8. Certificate Template - Security – ms1*
10. Next grant the **Read** and **Enroll** permissions to the computer. Click **OK** to finish.

    [!\[Screenshot of Certificate Template - Security – ms1 - Enroll.\](media/deployment-guide/source-p016-image-02.png)
 A screenshot of a computer screen](media/deployment-guide/source-p016-image-02.png#lightbox)

    *Figure 9. Certificate Template - Security – ms1 - Enroll*
11. Publish the certificate template to make it available for enrollment. From the **Certificate Authority** console, right-click on **Certificate Templates** -&gt; **New** -&gt; **Certificate Template to Issue**.

    [!\[Screenshot of Certificate Authority - Certificate Template - Certificate Template to Issue.\](media/deployment-guide/source-p016-image-03.png)
 A screenshot of a computer](media/deployment-guide/source-p016-image-03.png#lightbox)

    *Figure 10. Certificate Authority - Certificate Template - Certificate Template to Issue*
12. Locate the “MS Tunnel Gateway” template you created (or the name you chose) in the list of available templates. Select **OK** to publish it.

    [!\[Screenshot of Certificate Authority - Enable Certificate Template.\](media/deployment-guide/source-p017-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p017-image-01.png#lightbox)

    *Figure 11. Certificate Authority - Enable Certificate Template*

### Request the TLS certificate

After creating and publishing the certificate template, request a certificate by using these steps:

1. Go to the computer (in this demo “ms1”) with permissions to request the certificate.
2. Right-click on Windows Start button -&gt; run: `certlm.msc`
3. Go to **Personal** -&gt; **Certificates**. Right-click on **Certificates** -&gt; **All Tasks** -&gt; **Request New Certificate…**”

    [!\[Screenshot of the Certificates console with Personal &gt; Certificates &gt; All Tasks &gt; Request New Certificate selected.\](media/deployment-guide/source-p017-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p017-image-02.png#lightbox)

    *Figure 12. Certificates - Microsoft Management Console - Personal - Certificate - Request New Certificate*
4. Click **Next** to begin certificate enrollment.

    [!\[Screenshot of Certificates - Microsoft Management Console - Certificate Enrollment.\](media/deployment-guide/source-p017-image-03.png)
 A screenshot of a computer screen](media/deployment-guide/source-p017-image-03.png#lightbox)

    *Figure 13. Certificates - Microsoft Management Console - Certificate Enrollment*
5. Leave the certificate enrollment policy at its default value and click **Next**.

    [!\[Screenshot of Certificate Enrollment - Active Directory Enrollment Policy.\](media/deployment-guide/source-p017-image-04.png)
 A screenshot of a computer screen](media/deployment-guide/source-p017-image-04.png#lightbox)

    *Figure 14. Certificate Enrollment - Active Directory Enrollment Policy*
6. Select the **MS Tunnel Gateway** certificate and click on **More information is required to enroll this certificate…**. To define the identity for the certificate. If the certificate is not listed, chances are the security permissions are misconfigured.

    [!\[Screenshot of Certificate Enrollment - MS Tunnel Gateway.\](media/deployment-guide/source-p018-image-01.png)
 Figure 15. Certificate Enrollment - MS Tunnel Gateway](media/deployment-guide/source-p018-image-01.png#lightbox)

    *Figure 15. Certificate Enrollment - MS Tunnel Gateway*
7. On the **Certificate Properties** page, under **Subject** tab, provide the following:

    - **Subject name**, select “common name” and enter the public Linux server name portion of FQDN. In the example below this will simply be “example-tunnel.westus2.cloudapp.azure.com”.
    - **Subject Alternative Name**, select “DNS” and enter the same value: “example-tunnel.westus2.cloudapp.azure.com”

        Be sure to click **Add** after each entry.
8. Click **OK** when it’s finished.

    [!\[Screenshot of Certificate Enrollment - Certificate Properties.\](media/deployment-guide/source-p018-image-02.png)
 A screenshot of a certificate](media/deployment-guide/source-p018-image-02.png#lightbox)

    *Figure 16. Certificate Enrollment - Certificate Properties*
9. This brings us back to the previous page where the available certificates are listed and the “MS Tunnel Gateway” is selected. Click **Enroll**, then **Finish**.

    [!\[Screenshot of Certificate Enrollment - Enroll MS Tunnel Gateway.\](media/deployment-guide/source-p018-image-03.png)
 Figure 17. Certificate Enrollment - Enroll MS Tunnel Gateway](media/deployment-guide/source-p018-image-03.png#lightbox)

    *Figure 17. Certificate Enrollment - Enroll MS Tunnel Gateway*

    [!\[Screenshot of Completed Certificate Enrollment.\](media/deployment-guide/source-p019-image-01.png)
 Figure 18. Completed Certificate Enrollment](media/deployment-guide/source-p019-image-01.png#lightbox)

    *Figure 18. Completed Certificate Enrollment*

### Export the TLS certificate

Export the TLS certificate and its private key for import during Tunnel server installation:

1. Export the certificate and its private key. From the Windows Start menu, select **Run**. Run `certlm.msc`.
2. Go to **Personal** -&gt; **Certificates**. Locate the certificate by its common name, which should be the Linux server name. In this example “example-tunnel.westus2.cloudapp.azure.com”.
3. Right-click on the certificate &gt; **All Tasks** -&gt; **Export…**

    [!\[Screenshot of Certificates - Microsoft Management Console - Certificate Export.\](media/deployment-guide/source-p019-image-02.png)
 A screenshot of a computer](media/deployment-guide/source-p019-image-02.png#lightbox)

    *Figure 19. Certificates - Microsoft Management Console - Certificate Export*
4. When the export wizard opens, click **Next**.

    [!\[Screenshot of Certificate Export Wizard.\](media/deployment-guide/source-p019-image-03.png)
 A screenshot of a certificate](media/deployment-guide/source-p019-image-03.png#lightbox)

    *Figure 20. Certificate Export Wizard*
5. Select “Yes, export the private key” and click **Next**.

    [!\[Screenshot of Certificate Export Wizard - Yes, Export the private key.\](media/deployment-guide/source-p020-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p020-image-01.png#lightbox)

    *Figure 21. Certificate Export Wizard - Yes, Export the private key*
6. Under “Personal Information Exchange – PKCS #12 (.PFX)” select:

    - **Include all certificates in the certification path if possible**
    - **Delete the private key if the export is successful**
    - **Export all extended properties**

    Then click **Next**.

    [!\[Screenshot of Certificate Export Wizard - Personal Information Exchange (PFX).\](media/deployment-guide/source-p020-image-02.png)
 A screenshot of a certificate](media/deployment-guide/source-p020-image-02.png#lightbox)

    *Figure 22. Certificate Export Wizard - Personal Information Exchange (PFX)*
7. Under security section, select “Password” option and enter a password to protect the certificate’s private key. The password entered will be required during the MTG server installation, so make a note of it as it will be needed later. Then click **Next**.

    [!\[Screenshot of Certificate Export Wizard – Password.\](media/deployment-guide/source-p020-image-03.png)
 A screenshot of a login box](media/deployment-guide/source-p020-image-03.png#lightbox)

    *Figure 23. Certificate Export Wizard – Password*
8. Specify the file name and location. While you can save the file with any name you prefer (using the VPN public name can be a good option) it is recommended to save it as “site.pfx”. This is the required name for the TLS certificate pfx file during the certificate import step in the MTG server installation. Then click **Next** to complete the process.

    [!\[Screenshot of Certificate Export Wizard - File Location and Name.\](media/deployment-guide/source-p021-image-01.png)
 A screenshot of a computer](media/deployment-guide/source-p021-image-01.png#lightbox)

    *Figure 24. Certificate Export Wizard - File Location and Name*

Note

When the MTG TLS certificate is issued by a private CA that isn't already trusted by the client device, deploy the trusted root CA certificate to the device using a Microsoft Intune trusted certificate profile. This ensures that client devices can establish trust in the TLS certificate presented by MTG. For more information, see [Create trusted certificate profiles in Microsoft Intune](/en-us/mem/intune/protect/certificates-trusted-root).

## TLS certificate guidance for MTG servers behind a load balancer

The inclusion of a load balancer to distribute traffic among multiple MTG servers does not change the TLS certificate requirements. The same TLS certificate must be installed on each MTG server within the load-balanced site. The Subject and Subject Alternative Name (SAN) must correspond to the public FQDN that VPN clients use to connect to the Microsoft Tunnel site. The TLS certificate does not need to be installed on the load balancer.

### Security considerations

Because the certificate's private key is shared across the MTG servers in the site, protect the private key throughout its lifecycle. Export the private key only when required for deployment, protect exported PFX files with a strong password, use a secure method such as SCP when transferring the certificate to the MTG servers, restrict access to authorized administrators, and remove temporary or staging copies when they're no longer required.

The certificate and private key should be limited to MTG servers that are part of the same Tunnel service and security boundary. Don't reuse the certificate across unrelated Tunnel sites, environments, services, access levels, or data-classification boundaries. If the private key is compromised, replace the certificate on all MTG servers where that certificate and private key are installed.