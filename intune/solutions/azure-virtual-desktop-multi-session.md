---
layout: Conceptual
title: Using Azure Virtual Desktop Multi-session with Microsoft Intune - Microsoft Intune | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/intune/solutions/azure-virtual-desktop-multi-session
author: madakeva
ms.author: madakeva
breadcrumb_path: /intune/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-Intune
feedback_system: Standard
ms.service: microsoft-intune
description: Secure Azure Virtual Desktop multi-session VMs with Intune compliance and Conditional Access policies. Learn which settings are supported and how to apply them.
ms.date: 2026-11-19T00:00:00.0000000Z
ms.topic: article
ms.collection: M365-identity-device-management
locale: en-us
document_id: 53c6ebc0-5850-6907-0bd1-77516ac574df
document_version_independent_id: 53c6ebc0-5850-6907-0bd1-77516ac574df
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/solutions/azure-virtual-desktop-multi-session.md
site_name: Docs
depot_name: MSDN.memdocs
page_type: conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: solutions/azure-virtual-desktop-multi-session
moniker_range_name: 
monikers: []
item_type: Content
source_path: intune/solutions/azure-virtual-desktop-multi-session.md
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
- https://authoring-docs-microsoft.poolparty.biz/devrel/bcbcbad5-4208-4783-8035-8481272c98b8
- https://authoring-docs-microsoft.poolparty.biz/devrel/7814ca69-56be-4667-8a46-86327796c328
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
- https://authoring-docs-microsoft.poolparty.biz/devrel/43b2e5aa-8a6d-4de2-a252-692232e5edc8
- https://authoring-docs-microsoft.poolparty.biz/devrel/f15dfcd0-2664-48ba-bb88-f1f86eadbfd1
platformId: e500f8db-f1d6-661f-f5e1-3817667ff207
---

# Using Azure Virtual Desktop Multi-session with Microsoft Intune - Microsoft Intune | Microsoft Learn

Azure Virtual Desktop multi-session with Microsoft Intune is now generally available.

You can now use Microsoft Intune to manage Windows Enterprise multi-session remote desktops in the Microsoft Intune admin center just as you can manage a shared Windows client device. When you manage such virtual machines (VMs), you can use device-based configuration targeted to devices or user-based configuration targeted to users.

Windows Enterprise multi-session is a new Remote Desktop Session Host exclusive to [Azure Virtual Desktop](/en-us/azure/virtual-desktop/) on Azure. It provides the following benefits:

- Allows multiple concurrent user sessions.
- Gives users a familiar Windows experience.
- Supports use of existing per-user Microsoft 365 licensing.

You can manage **Windows Enterprise multi-session** VMs created in Azure Government Cloud in US Government Community (GCC), GCC High, and DoD.

Important

Microsoft Intune support for Azure Virtual Desktop multi-session isn't currently available for Citrix DaaS and VMware Horizon Cloud. Because Intune can't offer support for Citrix DaaS, review the Citrix documentation. Be aware of Citrix support options for multi-session support. All questions, concerns, or help should be directed to Citrix for multi-session support. See [Citrix support](https://docs.citrix.com/en-us/citrix-daas/install-configure/machine-identities/microsoft-intune).

## Overview

Device configuration support in Microsoft Intune for Windows Enterprise multi-session is generally available. This support means you can apply [policies defined in the operating system scope](/en-us/windows/client-management/mdm/policy-configuration-service-provider) and apps configured to install in the system context to Azure Virtual Desktop multi-session virtual machines when you assign them to device groups.

Note

You can't assign device-based configuration to users, and you can't assign user-based configuration to devices. The portal reports these assignments as **Error** or **Not applicable**.

User configuration support in Microsoft Intune for Windows Enterprise multi-session VMs is generally available. By using this support, you can:

- Configure user scope policies by using the **Settings catalog** and assign them to groups of users. Use the search bar to search all configurations with scope set to *user*.
- Configure user certificates and assign them to users.
- Configure PowerShell scripts to install in the user context.

## Prerequisites

This feature supports Windows Enterprise multi-session virtual machines, which are:

- Set up as remote desktops in pooled host pools that you deploy through Azure Resource Manager.
- Under the same tenant as Intune.
- Running an Azure Virtual Desktop agent version of 1.0.2944.1400 or later.
- [Microsoft Entra hybrid joined](/en-us/azure/active-directory/devices/hybrid-azuread-join-plan) and enrolled in Microsoft Intune by using one of the following methods:

    - Configured with [Active Directory group policy](/en-us/windows/client-management/mdm/enroll-a-windows-10-device-automatically-using-group-policy), set to use Device credentials, and set to automatically enroll devices that are Microsoft Entra hybrid joined.
    - [Configuration Manager co-management](/en-us/configmgr/comanage/overview).
- Microsoft Entra joined and enrolled in Microsoft Intune by enabling [Enroll the VM with Intune](/en-us/azure/virtual-desktop/deploy-azure-ad-joined-vm#deploy-azure-ad-joined-vms) in the Azure portal.
- Licensing: You need the appropriate Azure Virtual Desktop and Microsoft Intune license if a user or device benefits directly or indirectly from the Microsoft Intune service, including access to the Microsoft Intune service through a Microsoft API. For more information, see [Microsoft Intune licensing](../fundamentals/licensing).
- For more information about Azure Virtual Desktop licensing requirements, see [Licensing Azure Virtual Desktop](/en-us/azure/virtual-desktop/licensing)

## Limitations

Intune doesn't support using a cloned image of a computer that's already enrolled. This limitation applies to both physical and virtual devices, such as Azure Virtual Desktop (AVD). When you replicate device enrollment or identity tokens between devices, Intune device enrollment or synchronization fails.

- For more information, see [Mobile device enrollment - Windows Client Management](/en-us/windows/client-management/mobile-device-enrollment) and [Certificate authentication device enrollment - Windows Client Management](/en-us/windows/client-management/certificate-authentication-device-enrollment).
- For information about troubleshooting issues related to image cloning, see [Error hr 0x8007064c: The machine is already enrolled](/en-us/troubleshoot/mem/intune/troubleshoot-windows-enrollment-errors#error-hr-0x8007064c-the-machine-is-already-enrolled).

Note

If you join session hosts to Microsoft Entra Domain Services, you can't manage them by using Intune.

Important

Intune doesn't currently support token roaming functionality between devices. If you use [FSLogix](/en-us/fslogix) or a similar technology to manage Windows user profiles and settings, ensure that tokens aren't unexpectedly roamed or duplicated across devices. To confirm that you're running a supported version and configuration of FSLogix with token roaming disabled, see [FSLogix RoamIdentity Configuration Settings Reference](/en-us/fslogix/reference-configuration-settings?tabs=profiles#roamidentity).

Windows Enterprise multi-session VMs are treated as a separate operating system edition. Some Windows Enterprise configurations aren't supported for this edition. Using Microsoft Intune doesn't depend on or interfere with Azure Virtual Desktop management of the same VM.

## Create the configuration profile

To configure configuration policies for Windows Enterprise multi-session virtual machines, use the [Settings catalog](../device-configuration/settings-catalog/) in the Microsoft Intune admin center.

Only the following configuration profile templates are supported for Windows Enterprise multi-session VMs:

- [Trusted certificate](../device-configuration/certificates/trusted-root-profiles#create-trusted-certificate-profiles) - Device (machine) when targeting devices and User when targeting users
- [SCEP certificate](../device-configuration/certificates/scep-profiles#create-a-scep-certificate-profile) - Device (machine) when targeting devices and User when targeting users
- [PKCS certificate](../device-configuration/certificates/pkcs-profiles#create-a-pkcs-certificate-profile) - Device (machine) when targeting devices and User when targeting users
- [VPN](../device-configuration/templates/configure-vpn#step-2---create-the-profile) - Device Tunnel only

Microsoft Intune doesn't deliver unsupported templates to multi-session devices, and those policies appear as *Not applicable* in reports.

Note

If you use co-management for Intune and Configuration Manager, in Configuration Manager, [set the workload slider](/en-us/configmgr/comanage/how-to-switch-workloads) for Resource Access Policies to **Intune** or **Pilot Intune**. This setting allows Windows clients to start the process of requesting the certificate.

### To configure policies

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) and select **Devices** &gt; **By platform** &gt; **Windows** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New Policy**.
2. For **Platform**, select **Windows 10 and later**.
3. For **Profile type**, select **Settings catalog**, or to deploy settings by using a Template, select **Templates** and then the name of the supported Template.
4. Select **Create**.
5. On the **Basics** page, provide a **Name** and **Description**. Then select **Next**.
6. On the **Configuration settings** page, select **Add settings**.
7. Under **Settings picker**, select **Add filter** and select the following options:

    - **Key**: **OS edition**
    - **Operator**: **==**
    - **Value**: **Enterprise multi-session**
    - Select **Apply**. The filtered list now shows all configuration profile categories that support Windows Enterprise multi-session. The scope for a policy is shown in parentheses. For user scope it shows as (User) and all the rest are policies with device scope.
8. From the filtered list, pick the categories that you want.

    - For each category you pick, select the settings that you want to apply to your new configuration profile.
    - For each setting, select the value that you want for this configuration profile.
9. Select **Next** when you're done adding settings.
10. On the **Assignments** page, choose the Microsoft Entra groups that contains the devices to which you want this profile assigned, and then select **Next**.
11. On the **Scope tags** page, optionally add the scope tags you want to apply to this profile, and then select **Next**.

    For more information about scope tags, see [Use role-based access control and scope tags for distributed IT](../fundamentals/role-based-access-control/scope-tags).
12. On the **Review + create** page, choose **Create** to create the profile.

### Administrative templates

The [Intune settings catalog](../device-configuration/settings-catalog/) supports Administrative Templates for Windows Enterprise multi-session with some limitations:

- ADMX-backed policies. Some policies aren't available in the settings catalog.
- ADMX-ingested policies. For a complete list of ADMX-ingested policy categories, see [Win32 and Desktop Bridge app policy configuration](/en-us/windows/client-management/mdm/win32-and-centennial-app-policy-configuration#overview). Some ADMX-ingested settings don't apply to Windows Enterprise multi-session.

## Compliance and Conditional Access

You can secure your Windows Enterprise multi-session virtual machines by configuring compliance policies and Conditional Access policies in the Microsoft Intune admin center. The following compliance policies are supported on Windows Enterprise multi-session VMs:

- Minimum OS version
- Maximum OS version
- Valid operating system builds
- Simple passwords
- Password type
- Minimum password length
- Password Complexity
- Password expiration (days)
- Number of previous passwords to prevent reuse
- Microsoft Defender Antimalware
- Microsoft Defender Antimalware security intelligence up-to-date
- Firewall
- Antivirus
- Antispyware
- Real-time protection
- Microsoft Defender Antimalware minimum version
- Defender ATP Risk score

All other policies report as **Not applicable**.

Important

You need to create a new compliance policy and target it to the device group containing your multi-session virtual machines. User-targeted compliance configurations aren't supported.

[Conditional Access policies](../device-security/conditional-access-integration/overview) support both user and device based configurations for Windows Enterprise multi-session.

## Endpoint security

You can configure profiles under Endpoint security for multi-session virtual machines by selecting **Platform Windows**. If that platform isn't available, the profile isn't supported on multi-session VMs.

For more information, see [Manage device security with endpoint security policies in Microsoft Intune](../device-configuration/endpoint-security/manage-policies).

## Application deployment

You can deploy all Windows apps to Windows Enterprise multi-session with the following restrictions:

- Configure all apps to install in the system or device context and target them to devices. Web apps always apply in the user context by default, so they don't apply to multi-session VMs.
- Configure all apps with **Required** or **Uninstall** app assignment intent. The **Available apps** deployment intent isn't supported on multi-session VMs.
- If a Win32 app configured to install in the system context has dependencies or supersedence relationship on any apps configured to install in the user context, the app isn't installed. To apply to a Windows Enterprise multi-session VM, create a separate instance of the system context app or ensure all app dependencies are configured to install in the system context.
- Microsoft Intune doesn't currently support Azure Virtual Desktop RemoteApp and MSIX app attach.

## Script deployment

Target scripts to devices. Under **Script settings**, set **Run this script using the logged on credentials** to **No** to run scripts in the system context, or set to **Yes** to run in the user context.

## Windows Update client policies

Use the [settings catalog](../device-configuration/settings-catalog/) to manage Windows Update settings for quality (security) updates for Windows Enterprise multi-session virtual machines. To find the supported settings in the catalog, configure a settings filter for *Enterprise multi-session* and then expand the **Windows Update for Business** category.

The following settings are available in the catalog, with the links opening the Windows CSP documentation:

- [Active Hours End](/en-us/windows/client-management/mdm/policy-csp-Update#update-activehoursend)
- [Active Hours Max Range](/en-us/windows/client-management/mdm/policy-csp-Update?#update-activehoursmaxrange)
- [Active Hours Start](/en-us/windows/client-management/mdm/policy-csp-Update#update-activehoursstart)
- [Block "Pause Updates" ability](/en-us/windows/client-management/mdm/policy-csp-Update#update-setdisablepauseuxaccess)
- [Configure Deadline Grace Period](/en-us/windows/client-management/mdm/policy-csp-Update#update-configuredeadlinegraceperiod)
- [Defer Quality Updates Period (Days)](/en-us/windows/client-management/mdm/policy-csp-Update#update-deferqualityupdatesperiodindays)
- [Pause Quality Updates Start Time](/en-us/windows/client-management/mdm/policy-csp-Update#update-pausequalityupdatesstarttime)
- [Quality Update Deadline Period (Days)](/en-us/windows/client-management/mdm/policy-csp-Update?#update-configuredeadlineforqualityupdates)

## Remote actions

The following Windows desktop device remote actions aren't supported and are grayed out in the UI and disabled in Graph for Windows Enterprise multi-session virtual machines:

- Windows Autopilot reset
- BitLocker key rotation
- Fresh Start
- Remote lock
- Reset password
- Wipe

## Retirement

When you delete VMs from Azure, the Microsoft Intune admin center retains orphaned device records. Intune tries to permanently delete device records for devices that have been inactive for 60 days or more. This process is separate from admin-configured device cleanup rules. Device record deletion isn't guaranteed at 60 days and can take longer.

## Security baselines

Security baselines are available for Windows Enterprise multi-session. Review the [Available security baselines](../device-security/security-baselines/overview) and configure the recommended policies and values in the [Settings catalog](../device-configuration/settings-catalog/).

## Additional configurations that aren't supported on Windows Enterprise multi-session VMs

Out of Box Experience (OOBE) enrollment isn't supported for Windows Enterprise multi-session. This restriction means that:

- Windows Autopilot and Commercial OOBE aren't supported.
- Enrollment status page isn't supported.

Windows Enterprise multi-session managed by Microsoft Intune isn't currently supported for China Sovereign Cloud.

## Troubleshooting

The following sections provide troubleshooting guidance for common issues.

### Enrollment issues

| Issue | Detail |
| --- | --- |
| Enrollment of Microsoft Entra hybrid joined virtual machine fails | - Auto-enrollment is configured to use user credentials. Windows Enterprise multi-session virtual machines must be enrolled using device credentials.<br>- The Azure Virtual Desktop agent you're using must be version 1.0.2944.1400 or later.<br>- You have more than one MDM provider, which isn't supported.<br>- Windows Enterprise multi-session VM is configured outside of a host pool. Microsoft Intune only supports VMs provisioned as part of a host pool.<br>- The Azure Virtual Desktop host pool wasn't created through the Azure Resource Manager template. |
| Enrollment of Microsoft Entra joined virtual machine fails | - The Azure Virtual Desktop agent you're using isn't updated. The agent must be version 1.0.2944.1400 or above.<br>- Azure Virtual Desktop host pool wasn't created through the Azure Resource Manager template. |

### Configuration issues

| Issue | Detail |
| --- | --- |
| Settings catalog policy fails | Confirm the VM is enrolled using device credentials. Enrollment with user credentials isn't currently supported for Windows Enterprise multi-session. |
| Configuration policy didn't apply | Templates (except for Certificates) aren't supported on Windows Enterprise multi-session. All policies must be created by using the settings catalog. |
| Configuration policy reports as Not applicable | Some policies aren't applicable to Azure Virtual Desktop VMs. |
| Microsoft Edge/Microsoft Office ADMX policy doesn't show up when I apply the filter for Windows Enterprise multi-session edition | Applicability for these settings isn't based on the Windows version or edition but on whether those apps are installed on the device. To add these settings to your policy, you might need to remove any filters applied in the settings picker. |
| App configured to install in system context didn't apply | Confirm the app doesn't have a dependency or supersedence relationship on any apps configured to install in user context. User context apps aren't currently supported on Windows Enterprise multi-session. |
| Update rings for Windows policy didn't apply | Windows update rings policies aren't currently supported. Manage quality updates through settings available in the [settings catalog](../device-configuration/settings-catalog/). |