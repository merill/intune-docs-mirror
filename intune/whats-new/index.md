---
title: What's new in Microsoft Intune - Microsoft Intune | Microsoft Learn
description: Find out what's new in Microsoft Intune.
canonicalUrl: https://learn.microsoft.com/en-us/intune/whats-new/
platformId: 5e3134c1-cb17-d9b3-ea93-be36e43875d6
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: iceorbital
ms.author: acabello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.date: 2026-12-16T00:00:00Z
ms.topic: whats-new
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
ms.collection: M365-identity-device-management
document_id: 215c0d3a-52dc-8b5e-b2cf-b0bc48e4fa30
document_version_independent_id: 215c0d3a-52dc-8b5e-b2cf-b0bc48e4fa30
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/whats-new/index.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: whats-new/index
moniker_range_name: ''
source_path: intune/whats-new/index.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/whats-new/index.md
---

# What's new in Microsoft Intune - Microsoft Intune

Learn what's new each week in Microsoft Intune.

You can also read:

- **Important notices**
- [Past releases](archive) in the What's new archive
- Information about [how Intune service updates are released](../fundamentals/servicing-information)

Note

Each monthly [service update](../fundamentals/servicing-information) is rolled out gradually to help ensure quality and reliability. Updates are first validated in Microsoft internal environments, then to a small set of customer datacenters before expanding worldwide over the course of several days to a week. Some tenants might see changes before other tenants. The rollout is carefully monitored and might be paused or delayed to protect customers, which can affect timing.

Some features may gradually roll out over several weeks.

For a list of upcoming Intune feature releases, see [In development for Microsoft Intune](in-development).

For new information about Windows Autopilot solutions, see:

- [Windows Autopilot device preparation: What's new](/en-us/autopilot/device-preparation/whats-new)
- [Windows Autopilot: What's new](/en-us/autopilot/whats-new)

You can use RSS to be notified when this page is updated. For more information, see [How to use the docs](../fundamentals/use-docs#notifications).

## Week of December 14, 2026

### Device management

#### Report tenant-wide eSIM profile status with Microsoft Graph (beta)

You can use Microsoft Graph beta to retrieve read-only eSIM profile status across your Microsoft Intune tenant for bulk reporting and export. Profile details include identifiers, installation states, and reported download or installation errors.

Use `GET /deviceManagement/deviceESimStatuses` to list device status objects. Each object contains an `eSimProfiles` collection for that device. The API doesn't create, update, or delete eSIM profiles.

Applies to:

- Windows

## Week of December 7, 2026

### Advanced capabilities (formerly "Microsoft Intune Suite")

#### New Remote Help for Windows attended version available

Remote Help for Windows version 5.2.1284.0 for attended support is now available. This release includes stability and user experience improvements.

Applies to:

- Windows

## Week of November 30, 2026

### App management

#### Install available declarative VPP and LOB apps in Company Portal

The iOS/iPadOS Company Portal app now supports apps managed through declarative device management (DDM) and assigned as **Available for enrolled devices**, including both Apple volume-purchased (VPP) apps and line-of-business (LOB) apps. Admins can assign these apps to user groups so users can choose and install them from the **Apps** tab on their enrolled iPhone or iPad.

Important

The iOS/iPadOS Company Portal app itself must be configured as a DDM-managed app to display available DDM app assignments. This requirement applies to both VPP and line-of-business (LOB) apps.

For more information, see [Manage Apple volume-purchased apps](../app-management/deployment/manage-vpp-apple#assign-a-volume-purchased-app) and [Add an iOS/iPadOS line-of-business app](../app-management/deployment/add-lob-ios#step-3---assignments).

Applies to:

- iOS/iPadOS

## Week of November 16, 2026 (Service release 2611)

### Microsoft Intune Suite

#### Share device diagnostics during Remote Help sessions on Windows

Microsoft Intune Remote Help now supports sharing device diagnostics during attended Windows sessions. After the Sharer (end user) consents, helpdesk agents can review system details and resource usage to troubleshoot faster. End users can view the shared data and stop sharing at any time. Declining the request doesn't end the Remote Help session, so assistance can continue without sharing diagnostics. This feature is rolling out.

For more information, see [Use diagnostic data reports in attended Windows sessions](../remote-help/start-session#use-diagnostic-data-reports-in-attended-windows-sessions).

Applies to:

- Windows

### App management

#### Keep work files in OneDrive for Business with Edge for Business on Windows

Microsoft Intune now supports controlling where Microsoft Edge for Business saves downloaded work files on Windows. In your Windows app protection policy, set **Send org data to** to **Selected apps** and select OneDrive for Business as the allowed destination. Downloads from the Edge work profile go to OneDrive for Business instead of the local disk. This capability requires Microsoft Edge version 158 or later.

The new setting is:

- **Allowed data destinations**: Select **OneDrive for Business** to allow work-file downloads to OneDrive for Business.

For more information, see [Data transfer app protection policy settings for Windows](../app-management/protection/ref-settings-windows#data-transfer).

Applies to:

- Windows

#### Newly available protected apps for Intune

The following protected apps are now available for Microsoft Intune:

- EnGlobe Mobile by Corporatek Inc. (iOS)
- Everbridge 360 by Everbridge, Inc. (iOS, Android)
- Hypergate Files for Intune by Hypergate (Android)
- Newcode by Newcode.ai (iOS)
- Ramp by Ramp Business Corporation (iOS)
- Reliaquest GreyMatter by Reliaquest (iOS, Android)
- Rogo AI by Rogo Technologies, Inc. (iOS)
- Rogo AI (Intune Wrapped) by Rogo Technologies, Inc. (iOS)
- ShareCRM by FORSHARE PTE. LTD. (iOS, Android)
- Zoho Mail - Intune by Zoho Corporation (iOS, Android)

For more information about protected apps, see [Microsoft Intune protected apps](/en-us/intune/app-management/ref-protected-apps).

### Device configuration

#### New and updated settings for Windows in the settings catalog

Microsoft Intune now includes updated Microsoft Edge and Google Chrome administrative templates and new Cloud PC device reset settings in the Windows settings catalog. You can configure these policies in a Windows settings catalog profile.

The Microsoft Edge template refresh includes these new settings:

- Microsoft Edge 154: `AutofillSettings`
- Microsoft Edge 156: **Control Remix availability** (`RemixAvailability`), available for devices and users
- Microsoft Edge 157: `AllHttpAuthSchemesAllowedForProxies`
- Microsoft Edge 157: `BlueprintGWAAvailability`
- Microsoft Edge 157: `CloudManagementEnrollmentToken`

Microsoft Edge 155 updates existing policy text without adding settings. The Google Chrome templates are updated to version 153.0.8010.53.

The **CloudPCDevice** policy area includes two device-scoped reset settings:

- `AllowAuthenticatedUserReset` controls refresh or full reset for authenticated users.
- `AllowAnyUserReset` controls refresh or full reset without requiring authentication.

For more information, see [Microsoft Edge policies](/en-us/deployedge/microsoft-edge-policies), [Create a policy using settings catalog](../device-configuration/settings-catalog/), and [CloudPCDevice Policy CSP](/en-us/windows/client-management/mdm/policy-csp-cloudpcdevice).

Applies to:

- Windows, subject to each setting's supported device and OS applicability

#### Automate tasks with local actions on Android Enterprise devices

Microsoft Intune now supports local actions for Android Enterprise fully managed and dedicated devices. You can automate tasks in response to device restarts, Managed Home Screen sign-in or sign-out, power connection changes, and scheduled times. Configure up to five actions for each event, such as launching an app activity, sending a broadcast intent, or signing out of Managed Home Screen.

Applies to:

- Android Enterprise fully managed devices
- Android Enterprise dedicated devices

#### New settings for macOS in the settings catalog

Microsoft Intune now includes new settings for macOS in the settings catalog. You can manage Exchange Web Services (EWS) retirement alerts, configure Microsoft Edge browsing and Copilot experiences, and control AI agent runtime protection with Microsoft Defender for Endpoint. These additions help you tailor device configurations to your organization.

**Declarative Device Management** &gt; **Account** &gt; **Account Settings** (macOS 27.2 and later):

- **Allow EWS Retirement Alerts**

**Microsoft Edge**:

- **Enable clipboard suggestions in the address bar**
- **Allow browsing with Copilot**
- **Allow socket pool size randomization for proxies**
- **Use KDC policy to delegate credentials**
- **Allow Back/Forward Cache for WebSockets**
- **Enforce Edge guest mode**
- **Browsing with Copilot allowed URLs**
- **Browsing with Copilot blocked URLs**
- **Configure Discover/Work feed tab visibility**
- **Enable Copilot address bar suggestions**
- **Allow Cowork to take actions on your behalf**
- **Enable the Copilot new tab page**
- **Enable opaque origins for data URLs in Web Workers**
- **Set default download directory**
- **Enable service-based extraction for Reading Mode**
- **Allow sites to make network requests to the local device**
- **Force foreground priority for specific URLs**
- **Enable saving passkeys to the password manager**
- **Background automatic relaunch when all browser windows are closed**
- **Enable strict MIME type checking for worker scripts**
- **Allow Local Fonts permission on specified sites**
- **Enable extended lifetime for SharedWorkers**
- **Block sites from making requests to local network endpoints**
- **Show a warning before quitting**
- **Enable editing profile in settings**
- **Allow specified sites to access file URLs in the PDF Viewer**
- **Force foreground priority for all tabs**
- **Block Local Fonts permission on specified sites**
- **Set default Copilot new tab feed to Work or Discover**
- **Override IP address space mappings**
- **Default Local Fonts permission**
- **Allow idle detection on specified sites**
- **Allow sites to make requests to local network endpoints**
- **Set IPv6 route-probe address for PAC scripts**
- **Control Microsoft Edge Safe Hosting Extension**
- **Make storage quota APIs return static values**
- **Enable standardized browser zoom behavior**
- **Set IPv4 route-probe address for PAC scripts**
- **Enable user web app installation from the browser**
- **Allow M365 authentication popups in work profiles**
- **Enable Edge sign-in using non-Microsoft accounts**
- **Default idle detection permission**
- **Control availability of XSLT**
- **Allow Local Network Access in subframes without explicit delegation**
- **Block idle detection on specified sites**
- **Block sites from making network requests to the local device**

**Microsoft Defender**:

- **AI Agent Network Inspection**
- **AI Agent Protection**

Applies to:

- macOS

#### Group exclusions and built-in group targeting for PowerShell scripts on Windows

Microsoft Intune now supports group exclusions and the built-in **All Users** and **All Devices** groups for PowerShell script assignments on Windows. You can target scripts broadly, then exclude selected groups to keep the assignment focused on the users or devices that need it. This brings script assignments in line with other Intune workloads and gives you more control over deployment scope.

For more information, see [Use PowerShell scripts on Windows devices in Intune](../device-management/tools/run-powershell-scripts-windows).

Applies to:

- Windows

### Device enrollment

#### Require Google Workspace authentication on Android Enterprise devices

Microsoft Intune supports requiring users to authenticate with a managed Google Account from your organization's Google Workspace domain on supported Android Enterprise devices. This gives users access to the Google apps and services assigned to their organizational account. The policy doesn't change the Microsoft Entra account associated with the Intune-managed device.

This capability was previously available for corporate-owned, fully managed devices and corporate-owned devices with a work profile. It now also supports personally owned devices with a work profile managed through the Android Management API.

Configure **Require users to authenticate with a Google Workspace account** in an Android Enterprise settings catalog policy and set it to **True**. You can assign the policy before enrollment or to devices that are already enrolled. Your organization must have a managed Google domain, a verified Google Workspace domain, and managed Google Accounts for the targeted users.

For more information, see [Require Google Workspace authentication on Android Enterprise devices with Microsoft Intune](https://techcommunity.microsoft.com/blog/intunecustomersuccess/require-google-workspace-authentication-on-android-enterprise-devices-with-micro/4565954).

Applies to:

- Android Enterprise corporate-owned, fully managed devices
- Android Enterprise corporate-owned devices with a work profile
- Android Enterprise personally owned devices with a work profile managed through the Android Management API

#### Increase Intune management agent check-ins on macOS

Microsoft Intune now increases check-in frequency for the Intune management agent on newly enrolled macOS devices. During onboarding, the agent checks every three minutes for 15 minutes and then every 15 minutes for two hours. This helps apps, scripts, and related assignments reach devices sooner without admin or user action.

After enrollment, the regular Intune management agent check-in cadence changes from about eight hours to one hour. Service-controlled hourly check-ins help deliver newly assigned apps, scripts, and dynamic-group updates sooner, without admin or user action.

For more information, see [Common questions, answers, and scenarios with policies and profiles in Microsoft Intune](../device-configuration/troubleshoot-device-profiles#policy-refresh-intervals).

Applies to:

- macOS

### Device management

#### Maintenance windows for operating system and driver updates on Windows

Microsoft Intune now supports maintenance windows for operating system and driver updates on Windows devices. You can choose which update operations run during a window and configure its start date, time, duration, and repeat schedule. To create a profile, go to **Devices** &gt; **Manage devices** &gt; **Maintenance windows** &gt; **Create profile**. These controls help you schedule update activity during planned maintenance periods.

For more information, see [Policy CSP - Update](/en-us/windows/client-management/mdm/policy-csp-update).

Applies to:

- Windows

#### Configure evaluation frequency for custom compliance scripts on Windows

Microsoft Intune now supports configurable evaluation intervals for custom compliance scripts on managed Windows devices. You can choose intervals of 15 minutes, 30 minutes, or one to eight hours to match your compliance and operational requirements. This flexibility helps you balance compliance responsiveness with device resource use.

Applies to:

- Windows

#### Manage Windows Server devices with Microsoft Intune (Insider preview)

Important

Windows Server management in Microsoft Intune is for testing and evaluation in nonproduction environments only. Microsoft doesn't support production use of Windows Server management in Intune.

Microsoft Intune now includes management for eligible [Windows Server Insider preview builds](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewserver). Use familiar Intune workflows to manage Windows Server devices alongside Windows devices.

Note

Only [Windows Server Insider preview builds](/en-us/windows-insider/business/server-get-started) can be enrolled in Microsoft Intune. Server enrollment is not supported in production Intune environments.

Windows Server management in Intune and the Windows Insider Program are available through opt-in. Follow the linked registration and download instructions, then register and sign in before downloading a build.

This is prerelease software. Windows Server Insider Preview builds may be substantially modified before they are commercially released. These builds are for testing purposes only, and not for production use. Microsoft is not obligated to provide any support services for this preview software.

This preview includes persistent physical servers and virtual machines (VMs) running Desktop Experience, including persistent single-session hosts. Server Core, multisession, ephemeral, and nonpersistent hosts aren't included.

Before enabling server enrollment, review existing Windows policy and app assignments. Use dedicated server pilot groups and assignment filters to separate servers from Windows devices.

Server enrollment is blocked by default. To opt in, allow server devices in your enrollment restrictions profile. For details, see [Blocking server devices](../device-enrollment/restrictions#blocking-server-devices).

On enrolled pilot servers, you can:

- Apply supported device configuration and endpoint security policies, including settings catalog policies, custom configuration profiles, and administrative templates.
- Evaluate supported compliance policies and use device compliance with Microsoft Entra Conditional Access.
- Deploy and monitor Win32 apps.
- Configure supported Windows Update ring settings.
- View device inventory and policy, app, and compliance status.
- Use supported remote device actions, such as sync, restart, BitLocker key rotation, and diagnostic collection.

Azure and Azure Arc aren't required to manage Windows Server devices in Intune. Azure Arc provides complementary Azure governance, monitoring, automation, and hybrid or multicloud services.

To learn more about Windows Server management in Intune, see [Get started with Windows Server management in Intune](https://aka.ms/IntuneServerGuide).

**Help shape what's next:** Tell us what works, what's missing, and which server-management scenarios matter most to you. Submit the [Intune Server Management preview feedback form](https://forms.cloud.microsoft/r/ax1xF5ccUC) or visit the [Windows Server Insiders community](https://techcommunity.microsoft.com/category/windows-server/discussions/windowsserverinsiders). For preview issues, use these feedback channels instead of contacting Microsoft support.

Applies to:

- Windows Server

### Device security

#### CIS benchmark auditing for Windows 11 devices (public preview)

Microsoft Intune now supports auditing Windows 11 devices against the Center for Internet Security (CIS) Microsoft Intune for Windows 11 Benchmark in public preview. You can create and assign an audit profile, review per-setting results, and export findings to identify configuration gaps. This audit-only capability doesn't configure settings or remediate findings and requires Microsoft Intune Advanced Analytics.

For more information, see [Audit Windows devices against CIS benchmarks](../device-security/security-baselines/cis-audit-baseline).

Applies to:

- Windows 11

#### Get more remediation guidance in Windows Autopatch reports

Windows Autopatch now provides additional reporting data, remediation guidance, and guardrails for configuration issues. Administrators can use the expanded information to understand configurations that need attention and determine an appropriate next step.

Applies to:

- Windows

## Week of October 26, 2026 (Service release 2610)

### App management

#### Newly available protected apps for Intune

The following protected apps are now available for Microsoft Intune:

- eScription One by DeliverHealth
- Prisma Browser for Intune by Palo Alto Networks, Inc.
- Elevate UC for Intune by Serverdata.net, Inc.

For more information about protected apps, see [Microsoft Intune protected apps](/en-us/intune/app-management/ref-protected-apps).

#### Manage referenced apps on AOSP devices

Microsoft Intune now supports AOSP referenced app type that lets you identify an app by package name instead of uploading an APK on AOSP devices. You can assign Required or Uninstall intent to OEM, preloaded, or externally deployed apps that already exist on supported AOSP devices. Required makes an existing app unhidden, while Uninstall hides it. You'll also be able to target referenced apps with JSON-based app configuration policies; Configuration designer and Connected Apps won't be supported. This capability will help organizations manage device-resident apps without adding a new app distribution path.

Applies to:

- Android

### Device configuration

#### Enforce Routes capability in Apple VPN profiles

Microsoft Intune now supports Apple's Enforce Routes capability in iOS/iPadOS and macOS VPN profiles. Admins define routing behavior with **Include all networks** and **Exclude local networks**, and Intune automatically derives the appropriate Enforce Routes configuration. This helps reduce VPN traffic bypass and de-cloaking risks while keeping routing behavior consistent with Apple's platform semantics.

For more information, see [Add VPN settings to Apple devices in Microsoft Intune](../device-configuration/templates/ref-vpn-settings-apple).

Applies to:

- iOS/iPadOS
- macOS

#### Legacy Apple MDM software update workloads removed from Intune

Microsoft Intune is removing legacy Apple MDM software update workloads after Apple retired the underlying commands and payloads in OS 27. Admins should use Apple declarative device management update policies to continue managing software updates. This keeps Intune UI, Graph, and documentation aligned with supported Apple capabilities and provides a clearer path for future update deployments.

For more information, see [Move to declarative device management for Apple software updates](https://techcommunity.microsoft.com/blog/intunecustomersuccess/support-tip-move-to-declarative-device-management-for-apple-software-updates/4432177).

Applies to:

- iOS/iPadOS
- macOS

#### Add support for the MEFERI OEMConfig app on Android Enterprise

Microsoft Intune now supports the MEFERI OEMConfig app (`com.meferi.oemconfig`) for Android Enterprise devices. Admins can use the existing Intune OEMConfig workflow to deploy settings exposed by MEFERI's OEM-provided schema, expanding supported device management options without custom workarounds. Add the app from Managed Google Play, assign it, and create an OEMConfig profile for the bundle.

For more information, see [Use OEMConfig on Android Enterprise devices in Microsoft Intune](../device-configuration/templates/configure-oemconfig-android).

Applies to:

- Android Enterprise

### Device enrollment

#### Setup Assistant legacy deprecation for Apple enrollment profiles

Intune has ended support for Setup Assistant (legacy) authentication for iOS/iPadOS and macOS automated device enrollment (ADE) with user affinity to align with modern authentication standards. Existing profiles are automatically updated to Setup Assistant with modern authentication, and the legacy option is no longer available when creating or editing profiles; already-enrolled devices remain enrolled and aren't affected.

Applies to:

- iOS/iPadOS
- macOS

### Device management

#### Administrator protection settings in Account protection policies

Microsoft Intune now includes two Administrator protection settings in endpoint security Account protection policies. On supported Windows 11 versions, admins can configure the Administrator Approval Mode type and choose the elevation prompt behavior for Administrator protection.

For more information, see [Account protection policy](../device-configuration/endpoint-security/account-protection#account-protection-profiles).

Applies to:

- Windows 11

#### Push notification support update for Windows devices

We've improved connectivity for scenarios that rely on push notifications including [Device actions](../device-management/actions/?tabs=windows), [Win32 apps](../app-management/deployment/add-win32), [PowerShell scripts](../device-management/tools/run-powershell-scripts-windows) and [Remediations](../device-management/tools/deploy-remediations). For the best experience, we recommend updating firewall rules to include this new endpoint:

- `*.trouter.communications.svc.cloud.microsoft`

For the current list of required network endpoints, see [Network requirements for PowerShell scripts and Win32 apps](../fundamentals/endpoints?tabs=north-america#network-requirements-for-powershell-scripts-and-win32-apps) and [Windows Push Notification Services (WNS) dependencies](../fundamentals/endpoints?tabs=north-america#windows-push-notification-services-wns-dependencies) in the Intune endpoints documentation.

Applies to:

- Windows

#### Apple OS 27 DDM status data added to device inventory

Microsoft Intune now adds Apple OS 27 declarative device management status data to device inventory. Admins can review new inventory for: device health for hardware components, enhanced logging sessions, content cache status, and Apple MDM and security states such as enrollment type, awaiting configuration, and lockdown mode. Values depend on supported OS, hardware, enrollment, and DDM capabilities.

Applies to:

- Apple devices running OS 27

### Device security

#### STIG audit baselines for Windows devices in commercial tenants

Microsoft Intune commercial tenants can now audit Windows devices against Security Technical Implementation Guide (STIG) recommendations. Review per-setting and per-device audit results to identify configuration gaps and prioritize remediation. The baseline evaluates supported automated checks without changing device settings.

This feature requires Intune Advanced Analytics. Assess rules that require manual verification separately.

For more information, see [Use STIG audit baselines to assess Windows device compliance](../device-security/security-baselines/stig-audit-baseline).

Applies to:

- Windows

#### Updated Windows support for Administrator protection settings

Microsoft Intune now supports two Administrator protection settings in the settings catalog on Windows 11 versions 24H2 and 25H2. Admins can configure the Administrator Approval Mode type and choose the elevation prompt behavior used with Administrator protection.

For more information, see [Settings catalog](../device-configuration/settings-catalog/).

Applies to:

- Windows 11

#### Agent runtime protection settings are generally available

Microsoft Intune's endpoint security template for Microsoft Defender for Endpoint agent runtime protection settings is now generally available. Administrators can use the template to manage supported runtime protection settings for Windows devices without the preview designation, aligning Intune policy management with the Microsoft Defender for Endpoint general availability release. We have also added a new setting called AI agent runtime inspection to be configured in the template.

Applies to:

- Windows

### Monitor and troubleshoot

#### Certificate connector health monitoring in the Microsoft Intune admin center

The Certificate Connector for Microsoft Intune now surfaces health and status signals in the Microsoft Intune admin center, so you can spot certificate-issuance problems early. Clear indicators call out common failure conditions — such as the connector being unable to reach the certification authority (CA), the connector's service account lacking permission to issue or revoke certificates, or certificate requests being rejected because of a template mismatch with your PKCS profile. Each signal includes guidance to help you investigate and remediate before devices relying on certificate-based authentication hit access, sign-in, or compliance issues.

For more information, see [Certificate Connector for Microsoft Intune](../fundamentals/certificates/connector/overview).

Applies to:

- Certificate Connector for Microsoft Intune

### Scripts

#### Faster delivery of Windows scripts

Microsoft Intune now uses push notifications for admin-initiated and service-side changes to Windows scripts. Managed devices can check in sooner after script changes, reducing delivery and refresh delays compared with waiting for the normal polling interval. This update improves script deployment responsiveness without requiring a new admin workflow.

Applies to:

- Windows

## Week of October 26, 2026

### Device management

#### Bulk manage eSIMs on corporate-owned Android Enterprise devices

Microsoft Intune now supports bulk eSIM actions for corporate-owned Android Enterprise devices. From **Devices** &gt; **All devices** &gt; **Bulk device actions**, you can activate eSIMs on up to 100 selected devices running Android 15 or later by using a carrier activation server URL. Bulk eSIM activation is available only in the updated bulk device actions experience.

When you bulk wipe supported devices, Intune preserves eSIM data plans by default. You can select the option to remove eSIMs when the wipe should also remove the data plans. Personally owned Android Enterprise work profile devices aren't supported.

For more information, see [Activate eSIMs on multiple Android Enterprise devices](../device-management/actions/update-cellular-data-plan#activate-esims-on-multiple-android-enterprise-devices) and [Wipe multiple Android Enterprise devices](../device-management/actions/wipe#wipe-multiple-android-enterprise-devices).

Applies to:

- Android Enterprise corporate-owned fully managed devices (COBO)
- Android Enterprise corporate-owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

## Week of October 19, 2026

### App management

#### Unlimited licenses for Apple volume purchase program (VPP) apps

You can now assign VPP apps with unlimited licenses from Apple Business and Apple School Manager, making it easier to deploy apps across your organization without managing license quantities.

Applies to:

- iOS/iPadOS
- macOS

## Week of October 12, 2026

### Advanced capabilities (formerly "Microsoft Intune Suite")

#### New Remote Help for Windows version available

Remote Help for Windows version 5.2.1210.0 is now available. This release includes stability and observability improvements.

Applies to:

- Windows

## Week of October 5, 2026

### Device security

#### Intune security baseline for Windows 11, version 26H2

The Windows security baseline for Windows 11, version 26H2 is now available in Microsoft Intune. This baseline reflects current Microsoft security recommendations and is the latest available Windows security baseline in Intune.

The Windows 11, version 26H2 security baseline includes new settings, updated default values, and revised security guidance. Existing security baseline profiles don't automatically update to the new version.

To use the Windows 11, version 26H2 security baseline, Intune admins can [create a new baseline profile](../device-security/security-baselines/configure-baselines#create-a-profile-for-a-security-baseline) or [update an existing profile to the latest version](../device-security/security-baselines/configure-baselines#update-a-baseline-profile-to-the-latest-version). Review the settings before moving from a previous baseline version, especially if existing profiles include customizations.

The **Configure NetBIOS settings** policy isn't included in this baseline release because it's currently supported only on Windows Insider builds. We plan to add the setting in a future baseline update after it becomes available for supported, in-market Windows versions and through the Intune Settings Catalog. This change will be communicated when available.

For a detailed breakdown of setting changes, see the Windows blog post [Windows 11, version 26H2 security baseline](https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-26h2-security-baseline/4560382).

To view the default configuration of the Intune baseline for Windows 11, version 26H2, see [Windows MDM baseline settings](../device-security/security-baselines/ref-windows-mdm-settings?pivots=mdm-26h2#security-baseline-for-windows-version-26h2).

Applies to:

- Windows 11

## Week of September 28, 2026 (Service release 2609)

### Advanced capabilities (formerly "Microsoft Intune Suite")

#### Microsoft Cloud PKI support for US Government GCC High

Microsoft Cloud PKI is now available for Microsoft Intune tenants in the Microsoft Government Community Cloud High (GCC High) environment. You can create and manage a cloud-based public key infrastructure that automates certificate issuance, renewal, and revocation for Intune-managed devices without deploying an on-premises certification authority, Network Device Enrollment Service, or Intune Certificate Connector for device certificate delivery. Use these certificates for certificate-based authentication to organizational resources such as Wi-Fi, VPN, and applications. Support includes managed Windows, Android, iOS/iPadOS, and macOS devices. Cloud PKI isn't currently supported in the Department of Defense environment.

For more information, see [Overview of Microsoft Cloud PKI for Microsoft Intune](../cloud-pki/).

Applies to:

- Windows
- Android
- iOS/iPadOS
- macOS

#### Remote Help support for GCCH environments

Remote Help is now available in US Government Community Cloud High (GCCH) environments. This expansion extends the same secure, cloud-based remote assistance capabilities currently available in GCC to GCCH tenants.

IT support staff can establish Remote Help sessions with users on enrolled devices to provide real-time troubleshooting. Remote Help uses role-based access controls through Intune, and both helpers and sharers must sign in with their organization's Microsoft Entra ID accounts. DoD environments aren't supported.

For more information, see [Planning for Remote Help](../remote-help/plan).

Applies to:

- Android
- macOS
- Windows

### App management

#### Faster delivery of Win32 apps

Microsoft Intune now uses push notifications for admin-initiated and service-side changes to Win32 apps. Managed devices can check in sooner after app changes, reducing delivery and refresh delays compared with waiting for normal polling intervals. This update improves Win32 app deployment responsiveness without requiring a new admin workflow.

Applies to:

- Windows

#### Newly available protected app for Intune

Microsoft Dragon Copilot by Microsoft Corporation is now available as a protected app for Microsoft Intune. You can apply Intune app protection policies to the app on supported Android and iOS/iPadOS devices, helping protect organizational data while clinicians use its AI-assisted documentation capabilities.

For more information, see [Microsoft Intune protected apps](../app-management/ref-protected-apps).

Applies to:

- Android
- iOS/iPadOS

#### Require Managed Home Screen authentication for protected app activities

Microsoft Intune now helps prevent users from bypassing Managed Home Screen (MHS) authentication when they access protected activities in MAM-integrated apps. If MHS requires sign-in or a session PIN, the app redirects the user to MHS before allowing access to protected content. Assign an Intune app protection policy to both the app and the signed-in user; no specific app protection policy setting is required.

For more information, see [Configure the Microsoft Managed Home Screen app for Android Enterprise](../app-management/configuration/configure-managed-home-screen).

Applies to:

- Android Enterprise corporate-owned dedicated devices using Managed Home Screen with Microsoft Entra shared device mode

#### Faster Win32 app delivery after Windows enrollment

Microsoft Intune Management Extension now checks for Windows app assignments immediately after the Enrollment Status Page (ESP) completes. This reduces the delay before required Win32 apps that weren't installed during ESP begin installing on newly enrolled devices.

For more information, see [Intune Management Extension for Windows](../device-management/tools/management-extension-windows).

Applies to:

- Windows

### Device configuration

#### New Apple settings in the Settings Catalog for iOS/iPadOS and macOS

Microsoft Intune now includes new Apple Settings Catalog options for supported iOS/iPadOS and macOS devices. You can configure additional controls for areas such as app settings, Apple Intelligence, network and web-content filtering, and the macOS login window by using the same Settings Catalog policy workflow in the Microsoft Intune admin center.

For more information, see [Create a policy using settings catalog](../device-configuration/settings-catalog/).

Applies to:

- iOS/iPadOS
- macOS

#### Assignment filters for Android Settings Catalog policies

Microsoft Intune now supports assignment filters for Android Enterprise and Android Open Source Project (AOSP) Settings Catalog policies. You can include or exclude specific devices based on device properties, giving you more granular control over policy deployments and helping apply the right settings to the right Android devices.

For more information, see [Use assignment filters in Microsoft Intune](../fundamentals/filters/overview).

Applies to:

- Android Enterprise
- Android (AOSP)

#### Windows 11, version 26H2 Settings Catalog update

Microsoft Intune provides day-zero support for validated Windows policy settings introduced with Windows 11, version 26H2 in the Settings Catalog. Admins can use the new and updated settings to manage Windows endpoints with the latest 26H2 capabilities.

For more information, see [Microsoft Intune Settings Catalog updated to support Windows 11, version 26H2](https://techcommunity.microsoft.com/blog/IntuneCustomerSuccess/microsoft-intune-settings-catalog-updated-to-support-windows-11-version-26h2/4560815).

Applies to:

- Windows 11

### Device enrollment

#### Automatically launch Microsoft Defender for Endpoint during Android Enterprise device setup

Microsoft Intune now supports automatically opening Microsoft Defender for Endpoint during out-of-box setup for supported corporate-owned Android Enterprise devices. After you configure the Defender for Endpoint connector, turn on **Grant MTD role permissions**, and assign the Defender app as required, enable the experience from **Endpoint security** &gt; **Defender for Endpoint**. Intune opens Defender during enrollment so users can complete its initial configuration as part of device setup. If configuration isn't completed, the Intune setup step remains available so users can open Defender again.

For setup-time availability, assign Defender for Endpoint to user groups or all devices before enrollment. Assignment processing for a specific device group might not complete early enough for Defender to be available during setup.

Applies to:

- Android Enterprise corporate-owned fully managed devices (COBO)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Skip the Device Features Tour during Apple enrollment

Microsoft Intune now includes the **Device features tour** Apple OS 27 Setup Assistant skip key in Automated Device Enrollment profiles. You can hide this pane to reduce setup interactions and provide a more streamlined enrollment experience on supported iPhone and iPad devices.

For more information, see [Set up automated device enrollment for iOS/iPadOS](../device-enrollment/apple/setup-automated-ios#setup-assistant-screen-reference).

Applies to:

- iOS/iPadOS

#### Upgrade an existing Android Enterprise connection to a managed Google domain

Microsoft Intune now supports an optional upgrade for tenants that connected Android Enterprise with a Gmail account. You can link the enterprise to a managed Google domain and manage the Google-Intune connection with your Microsoft Entra work account instead. Start at **Devices** &gt; **Enrollment**, select **Android**, and under **Prerequisites**, select **Managed Google Play**.

For more information, see [Connect your Intune account to your managed Google Play account](../device-enrollment/android/connect-managed-google-play#upgrade-to-a-managed-google-domain).

Applies to:

- Android Enterprise

### Device management

#### Updated minimum supported version for iOS and iPadOS

Microsoft Intune now requires iOS/iPadOS 18 or later for standard device-management, Company Portal, and app-protection scenarios. Administrators should identify and upgrade affected devices. Userless devices enrolled through Automated Device Enrollment have a separate support statement.

Applies to:

- iOS/iPadOS

#### New single device page becomes the default experience in the Intune admin center

Microsoft Intune now uses the new single device page as the default experience for all admins, and the previous device page is no longer available. In **Devices** &gt; **All devices**, select a device to view details and properties, monitor activity, access tools and reports, and perform supported actions from a consistent layout across platforms. Existing device-management capabilities remain available.

For more information, see [See device details in Microsoft Intune](../device-management/inventory-and-status/device-details).

Applies to:

- All platforms

### Device security

#### Configure MDE AI agent runtime protection for Windows

Microsoft Intune now includes Microsoft Defender for Endpoint AI agent runtime protection settings in the new endpoint security template for Windows. You can use **Audit** mode to detect and alert on unsafe AI agent activity without blocking it, or **Block** mode to stop threats before they execute. These settings support Windows devices managed through Intune or MDE security settings management.

For more information, see [AI agent runtime protection with Microsoft Defender for Endpoint](/en-us/defender-endpoint/ai-agent-runtime-protection-overview).

Applies to:

- Windows

#### Onboard MDM compliance partners with new self-service functionality

Microsoft Intune now supports bring-your-own connector functionality for MDM compliance partners. Partners can build, test, and onboard compliance connectors using Intune documentation, contracts, and validation hooks. As an admin, you can opt in to a partner connector by providing the vendor's information in the Microsoft Intune admin center, speeding partner onboarding and expanding the compliance solutions available to your organization.

For more information, see [Self-service onboarding for compliance partners](../device-security/compliance/third-party-partners#self-service-onboarding-for-compliance-partners).

Applies to:

- All supported platforms

## Week of September 21, 2026

### Device management

#### Stage app and policy rollout with deployment plans

Microsoft Intune now supports deployment plans, a new way to roll out apps and configuration policies in stages instead of all at once. From the new **Deployments** experience in the Intune admin center, you can stage a rollout across multiple rings, control rollout timing, and integrate with Multiple Admin Approval to reduce risk when deploying changes to large device fleets.

For more information, see [Deployment plans and deployments in Microsoft Intune](../device-management/deployments/overview).

Applies to:

- Windows
- Win32 and Enterprise app catalog apps
- Settings catalog and Endpoint security policies

## Week of September 14, 2026

### Device security

#### Faster compliance updates for Windows devices

Microsoft Intune now supports client-driven compliance evaluation for Windows devices. Supported devices can detect changes to compliance signals, including firewall, antivirus, BitLocker, Microsoft Defender status, operating system build, real-time protection, and Secure Boot, and proactively request reevaluation rather than waiting for a scheduled check-in. This provides faster compliance updates for remediation, reporting, and access decisions. Evaluation of compliance policies during check-in also occurs when a calculation is triggered.

For more information, see [Create a compliance policy in Microsoft Intune](../device-security/compliance/create-policy#client-driven-compliance-evaluation-preview).

Applies to:

- Windows

## Week of September 7, 2026

### Advanced capabilities (formerly "Microsoft Intune Suite")

#### New Remote Help for Windows version available

Remote Help for Windows version 5.2.1040.0 is now available. This release updates subscription metadata for E3, E5, and E7 licenses. Remote Help features are unchanged from version 5.2.1037.0.

Applies to:

- Windows

## Week of August 25, 2026 (Service release 2608)

### Advanced capabilities (formerly "Microsoft Intune Suite")

#### Unattended Remote Help sessions for Windows devices

Microsoft Intune now supports unattended Remote Help sessions on physical Windows devices. Authorized helpdesk agents can sign in to a remote device with their own credentials without requiring the user to be present or take action. Helpers can view and control the device to troubleshoot issues and complete support tasks remotely.

For more information, see [Planning for Remote Help](../remote-help/plan).

Applies to:

- Windows

### App management

#### Newly available protected apps for Intune

The following protected apps are now available for Microsoft Intune:

- Notion by Notion Labs
- Superhuman Mail by Superhuman Labs
- Calven by Calven Pty Limited
- Heijmans by Heijmans
- Notability by Ginger Labs, Inc. (iOS)
- Ben for Intune by Thanks Ben Ltd
- SDP - On Premises | Intune by Zoho Corporation

For more information about protected apps, see [Microsoft Intune protected apps](../app-management/ref-protected-apps).

#### Declarative Device Management for Apple volume purchase program apps

Microsoft Intune now supports Apple Declarative Device Management (DDM) for required volume purchase program (VPP) apps on devices running iOS/iPadOS 17.2 and later and macOS 26 and later. By changing the management type to DDM when you upload a new VPP token, you can deploy and configure apps using Apple's policy-based model, which improves delivery efficiency, provides real-time app status, and adds new per-app settings such as automatic app updates.

Applies to:

- iOS/iPadOS
- macOS

### Device configuration

#### Configure screen timeout for corporate Android devices

Microsoft Intune now supports a **Screen timeout** setting in the Android Enterprise settings catalog, letting you specify how many seconds pass before the screen turns off. Configure it under **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Android Enterprise** &gt; **Settings catalog**. The value must stay at or below **Time to lock screen** and applies to fully managed and dedicated devices on Android 9 and later, and corporate-owned work profile devices on Android 15 and later.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Separate device and work profile passwords on Android Enterprise devices

Microsoft Intune now supports the **Block one lock for device and work profile** setting in the Android Enterprise settings catalog, letting you require separate locks for the device and work profile instead of a shared one. Set it to **True** after configuring a work profile password requirement. The default, **False**, allows a common lock. The setting supports Android 9 and later.

Applies to:

- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Limit how long an Android work profile can stay off

Microsoft Intune now supports the **Number of days work profile is allowed to be switched off** setting in the Android Enterprise settings catalog, so you can limit how long a work profile stays turned off. Enter the maximum number of days, with a minimum of three, or enter **0** to disable the restriction. There's no documented upper limit, giving you flexibility for your organization's needs.

Applies to:

- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Remove eSIMs during a device wipe with a settings catalog policy

Microsoft Intune now supports the **Remove all eSIMs during a device wipe** setting in the Android Enterprise settings catalog. Set it to **True** to request removal of all eSIMs when a corporate-owned device is wiped while the policy applies. The default, **False**, doesn't request removal, although the operating system might still remove eSIMs when required. The setting supports Android 15 and later.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### New updates to the Apple settings catalog

Microsoft Intune now supports new Settings Catalog options for testing on the OS 27 betas, covering Declarative Device Management areas such as **App Settings**, **Web Content Filter**, and **Siri Settings** for iOS/iPadOS and macOS. Configure them under **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **iOS/iPadOS** or **macOS** &gt; **Settings catalog**. This lets you test upcoming Apple management controls ahead of general availability.

For more information, see [Create a policy using settings catalog](../device-configuration/settings-catalog/).

Applies to:

- iOS/iPadOS
- macOS

#### Keep Android device screens on while charging

Microsoft Intune now includes a settings catalog option for keeping fully managed and dedicated Android device screens on while charging. Select one or more modes - **AC**, **USB**, or **Wireless** - to control when the screen stays on. AC and USB support Android 6.0 and later; wireless charging requires Android 8.1 and later. No modes are selected by default.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)

#### New policy settings for Windows

Microsoft Intune now includes new Windows settings catalog options across several administrative template refreshes. Highlights include **Turn on Protected Mode** controls for Internet Explorer security zones, new Microsoft Edge policies from the Edge 150 template refresh, and a **Disconnect if a Remote Desktop Services session when no smart card is present** option for interactive logon. The Microsoft Office templates also gained new settings. Create a Windows settings catalog profile to configure them.

Applies to:

- Windows

### Device enrollment

#### Skip new Apple Setup Assistant panes during enrollment

Microsoft Intune now includes Apple OS 27 Setup Assistant skip keys for Liquid Glass and Accessibility Appearance in Automated Device Enrollment profiles. You can hide these panes to reduce setup interactions and provide a more consistent enrollment experience on supported iPhone, iPad, and Mac devices.

Applies to:

- iOS/iPadOS
- macOS

### Device management

#### New single device page in the Intune admin center

The new single device page is turned on by default for all customers. You can use the **Preview new device view** toggle to turn it off and return to the original device page.

In the Intune admin center, when you go to **Devices** &gt; **All devices** and select a device, you can see device-specific information, including device properties, device activity, tools, and reports.

**Where to find common device information and actions in the new single device view:**

- Change the management name, primary user, or device category: Go to **Devices** &gt; **All devices** &gt; select a device &gt; **Properties** &gt; **Edit**.
- View hardware and operating system information: Go to **Devices** &gt; **All devices** &gt; select a device &gt; **Device details**. The **Device details** tab was previously called **Hardware**.
- Perform device actions: Go to **Devices** &gt; **All devices** and select a device. Some actions are organized in the **Remote actions**, **Secure**, and **Remove data** menus on the device command bar. The available actions depend on the device platform, management type, ownership, permissions, and supported capabilities.
- View the status of device actions: Go to **Devices** &gt; **All devices** &gt; select a device &gt; **Device action status**.
- View the status of Remediations: Go to **Devices** &gt; **All devices** &gt; select a device &gt; **Tools** &gt; **Remediations**.
- View scope tags: Go to **Devices** &gt; **All devices** &gt; select a device &gt; **Properties**.

**Return to the original device page:**

If you prefer to use the original device page, you can turn off the new experience:

1. In the Intune admin center, go to **Devices** &gt; **All devices**.
2. Move the **Preview new device view** toggle to **Off**.

Applies to:

- Android
- iOS/iPadOS
- macOS
- Windows

#### Operating system version property in assignment filters is generally available

The `operatingSystemVersion` property in assignment filters is now generally available for managed devices and managed apps. Use this property to create filter rules that scope your app and policy assignments to devices running a specific OS version or build range. For example, create an assignment filter that pilots a configuration on a newer build before rolling it out broadly or excludes devices that haven't yet updated.

You can build rules using the rule editor or the rule syntax text box, with the same operators available for other filter properties. Existing assignments continue to work without changes.

For more information, see:

- [Use assignment filters to assign apps, policies, and profiles](../fundamentals/filters/overview)
- [App and device properties, operators, and rule editing when creating assignment filters](../fundamentals/filters/ref-device-properties)

#### Collect enhanced diagnostic logs from supervised Apple devices

Microsoft Intune now supports Apple's Enhanced Logging device action on supported supervised devices running a compatible OS release. Administrators can start an AppleCare diagnostic-log collection session using an AppleCare-provided token and monitor device-reported status through Declarative Device Management, reducing the need to coordinate manual log collection with the device user.

Applies to:

- iOS/iPadOS
- macOS

#### View expanded SIM inventory for corporate-owned Android devices

Microsoft Intune now surfaces expanded SIM inventory for corporate-owned Android Enterprise devices, including EIDs, multiple ICCIDs, and activation state. View these details under **Devices** &gt; **All devices** &gt; select a device &gt; **Hardware**, and use the reported ICCID to identify the correct eSIM for a removal action. EID reporting requires Android 13 and later; full inventory requires Android 15 and later.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Activate an eSIM on a corporate-owned Android device

Microsoft Intune now supports single-device eSIM activation for corporate-owned Android Enterprise devices running Android 15 and later. Turn on **Preview new device view**, select the device, then select **Update cellular data plan** and enter the carrier activation code in GSMA SGP.22 format. Intune sends the request without first blocking it based on reported eSIM slot capacity and surfaces errors returned by Google. Personally owned work profile devices aren't supported.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Remove an individual eSIM from a corporate-owned Android device

Microsoft Intune now lets you remove a single eSIM from a corporate-owned Android Enterprise device without wiping it. Turn on **Preview new device view**, select the device, copy the eSIM's ICCID from device inventory, then select **Remove eSIM** and enter the ICCID. The action supports fully managed and dedicated devices on Android 15 and later, and work profile devices on Android 17 and later.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Choose whether to remove eSIMs when wiping one corporate-owned Android device

Microsoft Intune now lets you choose whether to preserve or remove eSIMs when wiping one corporate-owned Android Enterprise device. Turn on **Preview new device view**, select the device, then select **Wipe**. By default, the wipe preserves eSIMs; select the eSIM removal option only when you want the wipe to remove them. Personally owned work profile devices aren't supported.

Applies to:

- Android Enterprise corporate owned fully managed (COBO)
- Android Enterprise corporate owned dedicated devices (COSU)
- Android Enterprise corporate-owned devices with a work profile (COPE)

#### Device inventory for personally owned devices on Android Enterprise

Microsoft Intune now supports device inventory for personally owned Android Enterprise devices with a work profile managed by Android Management API. View these devices from the device's **Inventory** page alongside corporate-owned devices in Resource Explorer, and query them with Multi-Device Query. Inventory data is a subset of corporate-owned data; properties such as IMEI, ICCID, and MAC address aren't available. This gives you more consistent analytics across mixed corporate and BYOD environments.

Applies to:

- Android Enterprise personally owned devices with a work profile using Android Management API

### Device security

#### Audit mode for the Microsoft Defender Antivirus template for Linux

The Microsoft Defender Antivirus template for Linux, which is part of Intune's Endpoint Security Antivirus policy, now includes a new **Audit** value for the **Enforcement level** setting. When you set **Enforcement level** to **Audit**, the antivirus engine detects threats in real time but doesn't automatically remediate them. Malware detections are reported as alerts in the Microsoft Defender portal through real-time scanning, without quarantining the malicious files. Audit mode gives you visibility into the threat landscape before you turn on full protection.

The Microsoft Defender Antivirus template for Linux is supported for devices [managed by Intune](../device-configuration/endpoint-security/antivirus), and for devices managed only by Defender through the [Microsoft Defender for Endpoint security settings management](../device-security/microsoft-defender/security-settings-management) scenario (MDE attach).

Applies to:

- Linux

#### Windows 365 for Agents security baseline

Microsoft Intune now includes a security baseline for Windows 365 for Agents Cloud PCs. Administrators can deploy and customize recommended, device-scoped settings for Windows 11, Microsoft Edge, and Microsoft Defender for Endpoint to establish a consistent security posture for agentic workloads.

For more information, see [Manage security baseline profiles in Microsoft Intune](../device-security/security-baselines/configure-baselines) and [What is Windows 365 for Agents?](/en-us/windows-365/agents/introduction-windows-365-for-agents).

Applies to:

- Windows 365 for Agents Cloud PCs running Windows 11 and later

#### Memory scan setting for Microsoft Defender Antivirus on Linux

Microsoft Intune now supports a memory scan setting in the Microsoft Defender Antivirus template for Linux endpoint security antivirus policies. You can manage memory scan behavior on Linux devices managed through Microsoft Defender for Endpoint security settings management, giving you finer control over how Defender inspects memory on your Linux endpoints.

Applies to:

- Linux

## Week of July 27, 2026 (Service release 2607)

### Device configuration

#### Samsung Knox E-FOTA firmware update management for Android Enterprise devices

Microsoft Intune now integrates with Samsung Knox E-FOTA (Firmware Over-The-Air), so you can manage firmware updates for corporate-owned Samsung devices directly in the Microsoft Intune admin center. Control which firmware version each device receives, deploy updates without user interaction, and schedule downloads and installations to reduce downtime.

For more information, see [Samsung Knox E-FOTA integration with Microsoft Intune](../device-updates/android/setup-samsung-knox).

Applies to:

- Android Enterprise corporate-owned dedicated (COSU)
- Android Enterprise corporate-owned fully managed (COBO)
- Android Enterprise corporate-owned with a work profile (COPE)

#### New settings available in the Windows settings catalog

Microsoft Intune now includes new settings in the Windows settings catalog for Windows devices. You can configure options for camera behavior, Keyboard Filter controls (for Windows Insider devices), and Windows Subsystem for Linux (WSL). To find them, go to **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Windows 10 and later** &gt; **Settings catalog**.

Applies to:

- Windows 11
- Windows 10

#### New Microsoft Edge settings in the Windows settings catalog

The Microsoft Edge administrative templates were refreshed to Microsoft Edge 149 (version 149.0.4022.21), which adds the latest Microsoft Edge 148 and 149 policy settings to the Windows settings catalog. The new settings are:

- **[Allow Local Fonts permission on these sites](/en-us/deployedge/microsoft-edge-policies/localfontsallowedforurls)** (LocalFontsAllowedForUrls)
- **[Allow M365 authentication popups in work profiles](/en-us/deployedge/microsoft-edge-policies/m365authpopupsinworkenabled)** (M365AuthPopupsInWorkEnabled)
- **[Allow MAM enrollment when managed device has Purview DLP policy configured](/en-us/deployedge/microsoft-edge-policies/mamwithdevicedlpenabled)** (MAMWithDeviceDLP)
- **[Automatically open Copilot side pane with contextual insights for links opened from Outlook](/en-us/deployedge/microsoft-edge-policies/m365linksautoopencopilotenabled)** (M365LinksAutoOpenCopilotEnabled)
- **[Block Local Fonts permission on these sites](/en-us/deployedge/microsoft-edge-policies/localfontsblockedforurls)** (LocalFontsBlockedForUrls)
- **[Browsing with Copilot Allowed URLs](/en-us/deployedge/microsoft-edge-policies/browsingwithcopilotallowlist)** (BrowsingWithCopilotAllowList)
- **[Browsing with Copilot Blocked URLs](/en-us/deployedge/microsoft-edge-policies/browsingwithcopilotblocklist)** (BrowsingWithCopilotBlockList)
- **[Configure whether the Discover or Work feed tabs are shown on the Copilot new tab page](/en-us/deployedge/microsoft-edge-policies/configurentpfeedtabvisibility)** (ConfigureNTPFeedTabVisibility)
- **[Controls the availability of browsing with Copilot in Microsoft Edge](/en-us/deployedge/microsoft-edge-policies/allowbrowsingwithcopilot)** (AllowBrowsingWithCopilot)
- **[Default Local Fonts permission setting](/en-us/deployedge/microsoft-edge-policies/defaultlocalfontssetting)** (DefaultLocalFontsSetting)
- **[Enable Copilot address bar suggestions](/en-us/deployedge/microsoft-edge-policies/copilotaddressbarsuggestionsenabled)** (CopilotAddressBarSuggestionsEnabled)
- **[Enable opaque origins for data URLs in Web Workers](/en-us/deployedge/microsoft-edge-policies/dataurlinwebworkeropaqueoriginenabled)** (DataUrlInWebWorkerOpaqueOriginEnabled)
- **[Enable the Copilot new tab page](/en-us/deployedge/microsoft-edge-policies/copilotnewtabpageenabled)** (CopilotNewTabPageEnabled)
- **[Enable the extended lifetime option for SharedWorkers](/en-us/deployedge/microsoft-edge-policies/sharedworkerextendedlifetimeenabled)** (SharedWorkerExtendedLifetimeEnabled)
- **[Force foreground priority for specific URLs](/en-us/deployedge/microsoft-edge-policies/forceforegroundpriorityforurls)** (ForceForegroundPriorityForUrls)
- **[List of URL patterns for which developer tools are allowed to be opened](/en-us/deployedge/microsoft-edge-policies/developertoolsavailabilityallowlist)** (DeveloperToolsAvailabilityAllowlist)
- **[List of URL patterns for which developer tools are blocked](/en-us/deployedge/microsoft-edge-policies/developertoolsavailabilityblocklist)** (DeveloperToolsAvailabilityBlocklist)
- **[Maximum number of concurrent connections to the proxy server for WebSocket requests](/en-us/deployedge/microsoft-edge-policies/maxconnectionsperproxyforwebsocket)** (MaxConnectionsPerProxyForWebSocket)
- **[Override for the CPU performance tier](/en-us/deployedge/microsoft-edge-policies/cpuperformancetieroverride)** (CpuPerformanceTierOverride)
- **[Set the default Copilot new tab page feed tab to Work or Discover](/en-us/deployedge/microsoft-edge-policies/setntpdefaultfeedtab)** (SetNTPDefaultFeedTab)

For the full list of policies, see the [Microsoft Edge policies reference](/en-us/deployedge/microsoft-edge-policies).

Applies to:

- Windows

#### New Windows App (Azure Virtual Desktop) settings in the Windows settings catalog

There are new Windows App settings in the Windows settings catalog. To see and configure them in Intune, create a Windows settings catalog profile (**Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Windows 10 and later** &gt; **Settings catalog**). The new settings are:

- **Turn off automatic updates for Windows App** – controls whether Windows App automatically checks for and installs updates.
- **Automatically log off users after inactive interval** – signs users out of Windows App after a set period of inactivity.
- **Skip First Run Experience (FRE)** – skips the first-run experience so users go straight to their resources.
- **Admin Release Ring Policy** – sets the update release ring (channel) that Windows App follows.
- **Automatically create Windows App shortcuts to desktop** – creates desktop shortcuts for published Windows App resources. For more information, see [Configure updates for Windows App](/en-us/windows-app/configure-updates-windows).

Applies to:

- Windows

#### New option for the Remove Default Microsoft Store packages setting

The existing **Remove Default Microsoft Store packages** setting in the ApplicationManagement area has a new subsetting, **Specify additional package family names to remove**. It lets you provide a custom list of package family names (PFNs) to remove, in addition to the built-in default set of Microsoft Store packages. For more information, see the [ApplicationManagement policy CSP](/en-us/windows/client-management/mdm/policy-csp-applicationmanagement).

Applies to:

- Windows

#### New setting to disable the Get Started app

The new **Disable Get Started** setting prevents the Windows Get Started app from being available to users. For more information, see the [Experience policy CSP](/en-us/windows/client-management/mdm/policy-csp-experience).

Applies to:

- Windows

#### New OneDrive settings in the Windows settings catalog

There are new OneDrive settings in the Windows settings catalog:

- **Set a custom name for the OneDrive folder** – sets a custom name for the synced OneDrive folder on the user's device.
- **Enable OpenID Connect (OIDC) authentication for syncing content from an on-prem SharePoint Server using the OneDrive sync app** – lets the OneDrive sync app authenticate to an on-premises SharePoint Server using OpenID Connect when the server supports it.
- **Specify the Application ID URI for your Entra application for OIDC** – specifies the Application ID URI for your Microsoft Entra application used for OIDC when it differs from your SharePoint Server URL.
- **Prevent users at your organization from enabling offline mode in OneDrive on the web** – blocks users from turning on offline mode for OneDrive on the web.
- **Prevent users at your organization from enabling offline mode in OneDrive on the web for libraries and folders that are shared from other organizations** – blocks offline mode for libraries and folders shared from other organizations.
- **Hard-delete the contents of a folder shortcut when unmounted** – permanently deletes the contents of a folder shortcut when it is unmounted instead of moving them to the Recycle Bin.
- **Hard-delete contents of a folder shortcut when a user loses permissions to the folder** – permanently deletes the contents of a folder shortcut when the user loses permissions to that folder. For more information, see [Use Group Policy to control OneDrive sync app settings](/en-us/sharepoint/use-group-policy).

Applies to:

- Windows

#### Updated Visual Studio administrative templates in the Windows settings catalog

The Visual Studio administrative templates were refreshed to version 1.0.184.40051, which adds the latest Visual Studio policy settings to the Windows settings catalog. The new setting is:

- **[Disable Model Context Protocol (MCP)](/en-us/visualstudio/ide/visual-studio-github-copilot-admin#configure-copilot-group-policy)** (DisableMCP) For more information, see the [Visual Studio administrative templates documentation](/en-us/visualstudio/install/administrative-templates).

Applies to:

- Windows

### Device enrollment

#### Skip Setup Assistant screens for tvOS and visionOS enrollment

Microsoft Intune now supports hiding or showing new Setup Assistant screens during automated device enrollment (ADE) for tvOS and visionOS devices. When you configure an enrollment profile, you can choose which screens, such as **Apple ID**, **Diagnostics Data**, and **Location Services**, appear during setup. By default, these screens are shown.

For more information, see [Set up ADE for tvOS](../device-enrollment/apple/setup-automated-tv-os) and [Set up ADE for visionOS](../device-enrollment/apple/setup-automated-vision-os).

Applies to:

- tvOS
- visionOS

#### Dedicated RBAC permission for zero-touch enrollment

Microsoft Intune now provides a dedicated role-based access control (RBAC) permission for Google zero-touch enrollment portal access. Previously, the zero-touch enrollment iframe in the Microsoft Intune admin center required the **Update app sync** permission, which also grants rights to manage Managed Google Play app sync. With the dedicated permission, you can grant zero-touch enrollment portal access independently from app management permissions.

For more information, see [Enroll by using Google Zero Touch](../device-enrollment/android/ref-corporate-methods#enroll-by-using-google-zero-touch).

Applies to:

- Android Enterprise

### Device management

#### Collect Windows registry data with the properties catalog

Microsoft Intune now lets you collect Windows registry data through the properties catalog. When you create a device inventory policy, you can define specific registry keys and values to collect from enrolled Windows devices, including a single value, all values directly under a key, or the same value across subkeys under **HKEY\_LOCAL\_MACHINE**. This gives you richer device state visibility and advanced querying without custom scripts.

For more information, see [Use the Intune properties catalog to get device hardware properties](../device-configuration/collect-device-properties).

Applies to:

- Windows

#### Improved on-demand device sync for Windows & iOS/iPadOS devices

Microsoft Intune now supports a more comprehensive on-demand sync for Windows and iOS/iPadOS devices. When you select the **Sync** device action in the Microsoft Intune admin center, Intune initiates a full synchronization across key workloads, including configuration policies, apps, and scripts, so devices reflect your latest changes faster. This capability is especially useful during troubleshooting, incident response, and high-priority rollouts.

For more information, see [Device action: sync](../device-management/actions/sync).

Applies to:

- Windows
- iOS/iPadOS

### Device security

#### Custom compliance settings for macOS

Microsoft Intune now supports custom compliance settings for macOS. As an admin, you can define compliance checks using scripts and JSON rules, similar to existing support for Windows and Linux. This capability lets you evaluate device configuration, security posture, and other custom attributes not covered by built-in settings. Results appear alongside standard compliance reporting in the Intune admin center.

For more information, see [Custom compliance settings in Microsoft Intune](../device-security/compliance/custom-settings).

Applies to:

- macOS

#### Controlled Configuration for Microsoft Defender antivirus settings (preview)

In preview, Microsoft Intune now supports Controlled Configuration for Microsoft Defender antivirus settings. When you enable it, the Defender antivirus settings delivered by Intune or Microsoft Defender for Endpoint security settings management become authoritative and override configurations from other channels, such as Group Policy, Configuration Manager, and local scripts. Extending Tamper Protection, this capability locks settings to your defined values for consistent and predictable device states.

For more information, see [Controlled configuration for Microsoft Defender settings](../device-configuration/endpoint-security/antivirus#controlled-configuration-for-microsoft-defender-settings-preview).

Applies to:

- Windows

### Intune apps

#### Regional support for Microsoft Store apps

Microsoft Intune now supports regional selection for Microsoft Store apps. When you add a Microsoft Store app, you can choose the region (market) whose Store catalog to search and deploy from. Previously, Intune searched only the United States catalog. Now you can deploy apps published for specific markets, such as Japan or Spain, that aren't available in the US catalog.

For more information, see [Add Microsoft Store apps to Microsoft Intune](../app-management/deployment/add-microsoft-store).

Applies to:

- Windows

## Week of July 13, 2026

### App management

#### APP Multiple Managed Accounts

Microsoft Intune mobile application management now extends support for Multiple Managed Accounts to Microsoft Outlook on iOS/iPadOS (v5.2626.0 or later), letting users add and manage more than one managed account within the same app.

Note

This feature is gradually rolling out and may not yet be available in your tenant.

To learn more, see [Multiple managed accounts for app protection policies](../app-management/protection/multiple-managed-accounts).

Applies to:

- iOS/iPadOS

## Week of June 29, 2026 (Service release 2606)

### App management

#### Available macOS PKG apps update automatically when you upload a new version

For available macOS PKG apps, updates now deploy to devices automatically when the same app policy was updated with a new app version, so users no longer need to select **Install** or **Reinstall** in Company Portal to get the latest version. When you edit an existing available app policy with a newer version of the app that uses the same bundle ID, Intune deploys the update to the device automatically.

Automatic updates apply when both of the following are true:

- You upload an updated version of the app to Intune.
- The user already installed the app on the device.

This behavior requires the Microsoft Intune management agent for macOS version `2606.013` or later.

For more information, see [Add an unmanaged macOS PKG app to Microsoft Intune](../app-management/deployment/add-unmanaged-pkg-macos).

Applies to:

- macOS

#### Newly available protected app for Intune

ChatGPT is now available as a protected app for Microsoft Intune.

For more information about protected apps, see [Microsoft Intune protected apps](../app-management/ref-protected-apps).

#### Enterprise App Management support for GCC High and DoD

Microsoft Intune now extends Enterprise App Management (EAM) to the GCC High (GCCH) and DoD cloud environments. Government organizations can use the EAM enterprise catalog to discover, deploy, and keep prepackaged Microsoft and third-party apps up to date without manual repackaging. A secure cross-cloud integration model maintains the compliance boundaries and authentication requirements expected for government tenants.

For more information, see [Microsoft Intune Enterprise Application Management](../app-management/deployment/enterprise-app-management).

Applies to:

- Windows

#### Auto-update for Enterprise App Management applications

Microsoft Intune now supports automatic updates for Enterprise App Management (EAM) applications. When you enable auto-update for an EAM app with a required assignment, Intune detects when a newer version is available in the EAM catalog and automatically updates the app on targeted devices. This eliminates manual packaging and supersedence workflows, reduces update maintenance at scale, and helps keep devices secure with timely updates.

For more information, see [Microsoft Intune Enterprise Application Management](../app-management/deployment/enterprise-app-management).

Applies to:

- Windows

### Device configuration

#### New Android Enterprise settings in the Intune settings catalog

The settings catalog lists all the settings you can configure in a device policy, and all in one place. The following new Android Enterprise settings are available in the Microsoft Intune settings catalog (**Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Android Enterprise** for platform &gt; **Settings catalog** for profile type).

##### Applications

| Setting | Description | Applies to |
| --- | --- | --- |
| **Block apps from exposing app functions** | This setting controls whether managed apps can expose app functions — programmatic actions that other apps and on-device assistants or AI agents can invoke inside the app. If **True**, apps on fully managed devices and apps in the work profile on corporate-owned devices are blocked from exposing app functions. If **False** (default OS behavior), apps are allowed to expose app functions. | COBO, COSU, COPE |
| **Block widgets from work profile apps** | If **True**, allows users to access widgets exposed by apps in the work profile on the device's home screen. If **False**, prevents access to these widgets. By default, the OS might allow widget access. | COPE |

##### Connectivity

| Setting | Description | Applies to |
| --- | --- | --- |
| **Allow selection of a preferential network service** | If **True**, the device gives priority to the specified network service over other available options, such as an enterprise slice on 5G networks. If **False**, the device connects using its default network selection process. | COBO, COSU, COPE |
| **Block airplane mode** | If **True**, the device is prevented from enabling airplane mode. If **False**, the device follows the default airplane mode behavior of the OS. | COBO, COSU, COPE |
| **Block cellular 2G** | If **True**, the device prevents cellular 2G functionality, restricting user access to the setting. If **False** (default), the device follows the default cellular 2G behavior of the OS. Supported on Android 14 and later. | COBO, COSU, COPE |
| **Block configuring cell broadcasts** | If **True**, the device is prevented from receiving cell broadcast messages, such as emergency alerts. If **False** (default), Intune doesn't change or update this setting, and the OS might allow the reception of cell broadcast messages. | COBO, COSU, COPE |
| **Block configuring mobile networks** | **True** prevents users from configuring or modifying mobile network settings on the device. If **False** (default), Intune doesn't change or update this setting and the OS might allow users to adjust mobile network settings. | COBO, COSU, COPE |
| **Block configuring VPN** | If **True**, users can't add, edit, or remove VPN configurations on the device. If **False** or not configured, the device follows the default VPN configuration behavior of the OS. | COBO, COSU, COPE |
| **Block network reset** | If **True**, the device won't reset network settings even if a reset is attempted. If **False** (default), the device follows the default network reset behavior of the OS. | COBO, COSU, COPE |
| **Block outgoing calls** | If **True**, users are prevented from making outgoing calls on the device. If **False** (default), Intune doesn't change or update this setting, and the OS might allow outgoing calls. | COBO, COSU, COPE |
| **Block SMS** | If **True**, the device is prevented from sending or receiving SMS messages, restricting text communication. If **False** (default), the device follows the default SMS behavior of the OS. | COBO, COSU, COPE |
| **Block ultra wideband** | If **True**, the device prevents ultra wideband functionality, restricting user access to the setting. If **False** (default), the device follows the default ultra wideband behavior of the OS. Supported on Android 14 and later. | COBO, COSU, COPE |
| **Select minimum Wi-Fi security level** | Select the minimum Wi-Fi security level required for the device to connect to Wi-Fi networks. Options are **Open network security**, **Personal network security**, **Enterprise network security**, and **Enterprise 192-bit network security**. The default is **Open network security**, which allows the device to connect to all types of Wi-Fi networks. Supported on Android 13 and later. | COBO, COSU, COPE |

##### General

| Setting | Description | Applies to |
| --- | --- | --- |
| **Block printing** | If **True**, the device is prevented from printing documents. If **False** (default), the device follows the default printing behavior of the OS. | COBO, COSU, COPE |
| **Block setting user icon** | If **True**, users are prevented from changing their user icon or profile image on the device. If **False** (default), Intune doesn't change or update this setting, and the OS might allow users to modify their user icon. | COBO, COSU, COPE |
| **Block setting wallpaper** | If **True**, users are prevented from changing the wallpaper on the device. If **False** (default), Intune doesn't change or update this setting, and the OS might allow users to change the wallpaper. | COBO, COSU, COPE |
| **Block users from adding eSIM profiles** | If **True**, users can't add eSIM profiles to the device. If **False** (default), users can add eSIM profiles based on the default behavior of the OS. | COBO, COSU, COPE |

**Platform key:**

- **COBO** — Android Enterprise corporate-owned fully managed
- **COSU** — Android Enterprise corporate-owned dedicated devices
- **COPE** — Android Enterprise corporate-owned devices with a work profile (at work profile level)

For a list of all settings you can currently configure, see [Android Enterprise device settings list in the Intune settings catalog](../device-configuration/settings-catalog/ref-android-settings).

Applies to:

- Android Enterprise

#### Support for WPA3-Personal in iOS/iPadOS Wi-Fi profiles

Intune supports **WPA3-Personal** as a security-type option when configuring Wi-Fi device configuration profiles for iOS/iPadOS. Admins can now select WPA3-Personal alongside existing options such as WPA2-Personal.

This feature:

- Allows managed iOS/iPadOS devices to connect to networks that require the stronger WPA3 protocol.
- Brings iOS/iPadOS in line with the latest Wi-Fi Alliance security standards and helps organizations meet evolving network-security requirements.

Support for WPA3 on Windows, Android, and macOS platforms and for WPA3-Enterprise will be available in a future release (no ETA).

To learn more about the settings you can currently configure, see [Add Wi-Fi settings to Apple devices in Microsoft Intune](../device-configuration/templates/ref-wifi-settings-apple).

Applies to:

- iOS/iPadOS

#### New supported OEMConfig apps for Android Enterprise

The following OEMConfig apps are available in Intune for Android Enterprise:

- FCNT | com.fcnt.arrowsconfig
- FCNT | com.fcnt.arrowsconfig\_test

For more information about OEMConfig, see [Use and manage Android Enterprise devices with OEMConfig in Microsoft Intune](../device-configuration/templates/configure-oemconfig-android).

Applies to:

- Android Enterprise

### Device management

#### Advanced Intune capabilities are being added to Microsoft 365 E3 and E5

Microsoft is adding several Intune Suite capabilities to Microsoft 365 E3 and Microsoft 365 E5 to enable more organizations to use advanced endpoint management and security without a separate add-on.

The following capabilities are added to Microsoft Enterprise Mobility + Security E3 (EMS E3), which is included with Microsoft 365 E3:

- Remote Help
- Advanced Analytics
- Intune Plan 2, which includes Microsoft Tunnel for mobile application management (MAM), specialty device management, and firmware over-the-air (FOTA) updates for supported devices

Microsoft 365 E5 includes all Microsoft 365 E3 capabilities, plus:

- Endpoint Privilege Management
- Enterprise Application Management
- Microsoft Cloud PKI

These capabilities are gradually rolling out. Eligible tenants are automatically provisioned, and no action is required. Before the change takes effect in your tenant, Microsoft posts a notification in the Microsoft 365 admin center 30 days in advance.

This update applies to commercial Microsoft 365 E3 and E5. There are no changes to the Education (EDU) or frontline worker (FLW) plans at this time. For Government plans, Intune Suite packaging is planned to align with the equivalent enterprise plans, subject to compliance and regulatory requirements. For the capabilities currently supported in GCC High and DoD, see [Supported Intune features in GCC High and DoD](../fundamentals/government-service#supported-intune-features-in-gcc-high-and-dod).

For more information, see [Microsoft Intune advanced capabilities](../fundamentals/advanced-capabilities) and the blog post [Microsoft 365 adds advanced Microsoft Intune solutions at scale](https://techcommunity.microsoft.com/blog/microsoftintuneblog/microsoft-365-adds-advanced-microsoft-intune-solutions-at-scale/4474272).

#### Intune support for Trustd Mobile as a mobile threat defense partner

You can now use Trustd Mobile as a mobile threat defense partner (MTD) for enrolled devices that run the following platforms:

- Android 9.0 and later
- iOS/iPadOS 15.0 and later

To learn more about this support, see [Use Trustd Mobile with Microsoft Intune](../device-security/mobile-threat-defense/trustd-mobile).

#### Remote Help support for RemoteApp in Azure Virtual Desktop

Remote Help supports RemoteApp in Azure Virtual Desktop (AVD), enabling help desk agents to securely view and control apps running within RemoteApp sessions. For more information, see [Launch Remote Help](../remote-help/start-session?tabs=windows,windowsnative#provide-help-in-azure-virtual-desktop-desktop-and-remoteapp-sessions).

### Device security

#### Microsoft Tunnel adds support for Red Hat Enterprise Linux 9.7

Microsoft Tunnel Gateway now supports Red Hat Enterprise Linux (RHEL) 9.7 as a Linux server distribution.

- This support requires the use of Podman 5.8.2 as its default container engine. Customers upgrading from environments using Podman v3 containers should recreate containers and reinstall Microsoft Tunnel, as those containers aren't compatible with newer Podman versions.
- Like other RHEL 9.x versions, RHEL 9.7 doesn't automatically load the *ip\_tables* module into the Linux kernel. When you use this version, plan to manually load *ip\_tables* before you install Tunnel.

For the full list of supported distributions and their container requirements, see [Prerequisites for the Microsoft Tunnel in Intune](../device-security/microsoft-tunnel/prerequisites#linux-server).

#### Updated security baseline for Microsoft 365 Apps for Enterprise

An updated security baseline for **Microsoft 365 Apps for Enterprise** is now available in Microsoft Intune. This baseline aligns with the most recent Microsoft 365 Apps security guidance and includes updated policy recommendations to help protect against evolving threats.

This release is version **v2512**, which skips the previously published version found in the Security Compliance Toolkit (v2412). Review the new baseline carefully before you adopt it.

The following three settings aren't available in this baseline release and are expected to be added in a future update. The parent setting to these three, (**VBA Macro Notification Settings** set to *Disable all except digitally signed macros*) is still included in the v2512 release:

- **Require macros to be signed by a trusted publisher**: Pending availability in the Settings Catalog.
- **Block certificates originating from the current user store only**: Pending availability in the Settings Catalog.
- **Require Extended Key Usage (EKU) for code signing**: Pending availability in the Settings Catalog.

Existing profiles don't automatically upgrade. To use the latest version, [create a new baseline profile](../device-security/security-baselines/configure-baselines#create-a-profile-for-a-security-baseline) or [update an existing profile to the latest version](../device-security/security-baselines/configure-baselines#update-a-baseline-profile-to-the-latest-version).

To view the full list of settings and their default values, see [Microsoft 365 Apps for Enterprise security baseline version 2512](../device-security/security-baselines/ref-v2-office-settings?pivots=v2512). For a detailed breakdown of setting changes, see the blog post [Security baseline for M365 Apps for enterprise v2512](https://techcommunity.microsoft.com/blog/Microsoft-Security-Baselines/security-baseline-for-m365-apps-for-enterprise-v2512/4487213).

Applies to:

- Windows

#### New Microsoft Defender Antivirus settings for Linux Server devices

The existing endpoint security [Antivirus](../device-configuration/endpoint-security/antivirus) policy for the **Microsoft Defender Antivirus** profile on Linux Server now includes new settings you can configure and deploy to your managed Linux devices:

- **Offline security intelligence update** - Manage how Microsoft Defender Antivirus keeps its security intelligence current on Linux Server devices, including updates while the device is offline.
- **Scheduled scan** - Manage when Microsoft Defender Antivirus runs scheduled scans on Linux devices.

These settings:

- Are added to the existing endpoint security **Antivirus** policy for the **Microsoft Defender Antivirus** profile on Linux. No new profile is required. By default, they're set to *Not configured*.
- Are supported for Linux Server devices enrolled with Intune, and for Linux devices managed through the [Microsoft Defender for Endpoint security settings management](../device-security/microsoft-defender/security-settings-management) scenario, which supports devices that are managed by Defender for Endpoint but not enrolled with Intune.

For details about the available Defender settings, see [Set preferences for Microsoft Defender for Endpoint on Linux](/en-us/defender-endpoint/linux-preferences) in the Microsoft Defender for Endpoint documentation.

Applies to:

- Linux

#### New setting added to the Windows security baseline version 25H2

The Intune security baseline for Windows, version 25H2, is updated to include one new setting, **Disable Internet Explorer 11 Launch Via COM Automation**, with a baseline default of **Enabled**.

This setting was excluded from the version 25H2 baseline at its initial release due to a known issue, which is now resolved. When enabled, the setting prevents Internet Explorer 11 from being launched through COM automation, which reduces the attack surface on managed devices.

This change is an update to an existing baseline version, not a new baseline version. The new setting isn't visible in a baseline profile's properties until you edit and save the profile:

- **Pre-existing baseline profiles**: To add the new setting to a profile you created before this update, select and then **Edit** the profile, and then **Save** it. When you open the profile for editing, the new setting appears with its baseline default configuration. You can reconfigure the setting before you save, or save with no changes to apply the baseline default. After you save, Intune deploys the setting to the assigned groups at the next device check-in. If you don't edit and save the profile, the setting doesn't take effect.
- **New baseline profiles**: When you create a profile that uses the Windows security baseline version 25H2, or update an existing profile to version 25H2, that profile includes the new setting along with all the previously available settings.

To view the setting and its baseline default, see [Windows MDM baseline settings](../device-security/security-baselines/ref-windows-mdm-settings?pivots=mdm-25h2).

Applies to:

- Windows 11

## Week of June 22, 2026

### App management

#### Microsoft Intune app for Android requires version 2025.11.01 or later

The minimum supported version of the Microsoft Intune app for Android is now version `2025.11.01`. This change took effect on May 1, 2026. Users running an older version might experience sign-in failures.

Most users have app updates set to automatic and receive the updated app without taking any action. Users not running a supported version should update the Microsoft Intune app to the latest version to resolve any sign-in issues.

To check which devices are affected, go to **Apps** &gt; **Monitor** &gt; **Discovered apps** and find the Microsoft Intune app to identify devices running older versions.

Applies to:

- Android

## Tenant administration

#### Multi Admin Approval now enforces on API calls made by automation

Multi Admin Approval (MAA) now applies to API calls made by automation through the Microsoft Graph API, not just interactive admin actions. If your tenant has MAA access policies configured and you use service principals, automation scripts, or third-party applications to modify protected Intune resources, those calls are now subject to the same approval workflow as interactive operations.

Calls that don't include the required approval headers return an HTTP 403 error. To maintain your automation, update your scripts to follow the MAA approval workflow. If an immediate code change isn't feasible for applications that use app-auth tokens, you can exclude specific applications from enforcement using the new Exclusions tab in the access policy wizard.

For more information, see [Use Multi Admin Approval with the Microsoft Graph API](../fundamentals/role-based-access-control/multi-admin-approval-graph-api).

## Week of June 15, 2026

### App management

#### Managed Win32 app content now requires HTTPS delivery

Intune now requires HTTPS delivery for managed Win32 app content. This change primarily affects organizations that use Microsoft Connected Cache and haven't configured their cache nodes for HTTPS delivery. Clients that previously pulled content from Connected Cache can still download Intune Win32 apps, but those requests bypass the cache nodes and fall back to the content delivery network (CDN). This behavior can increase internet traffic and bandwidth usage.

For more information, see the blog post [How to enable HTTPS support for Microsoft Connected Cache for Enterprise and Education](https://techcommunity.microsoft.com/blog/intunecustomersuccess/how-to-enable-https-support-for-microsoft-connected-cache-for-enterprise-and-edu/4496173).

For setup and validation guidance, see:

- [HTTPS support for Microsoft Connected Cache overview](/en-us/windows/deployment/do/mcc-ent-https-overview)
- [HTTPS setup on Windows](/en-us/windows/deployment/do/mcc-ent-https-windows-guide)
- [HTTPS setup on Linux](/en-us/windows/deployment/do/mcc-ent-https-linux-guide)

### Device enrollment

#### Enrollment time grouping for new Apple ADE enrollment policies generally available

Enrollment time grouping is now generally available for Apple automated device enrollment (ADE) on iOS/iPadOS and macOS. With enrollment time grouping, you can identify a device's Microsoft Entra security group during enrollment, so policies, apps, and settings can be applied earlier in the setup process.

Enrollment time grouping is supported in new Apple ADE enrollment policies. For requirements and setup details, see [Set up enrollment time grouping](../device-enrollment/setup-time-grouping). With the enrollment time grouping availability to iOS/iPadOS and macOS, we're also making the new Apple enrollment policies experience avaialble. Please check our previous blog post to learn more. (https://techcommunity.microsoft.com/blog/intunecustomersuccess/new-iosipados-visionos-tvos-and-macos-ade-enrollment-policies-experience/4393531)

### Device management

#### Android Enterprise personally owned devices with a work profile uses Android Management API (AMAPI)

When users enroll their personally owned Android devices in Intune, a work profile is created with a separate partition on the device for the user's work account. These devices are referred to as *personally owned devices with a work profile*.

As part of the Intune move to the [Android Management API](https://developers.google.com/android/management) (opens Android's web site), there are some updates for personally owned devices that enroll in Intune:

- Web based enrollment for an improved enrollment flow and experience - Users don't have to install an app to enroll in Intune. Web enrollment is tenant wide.
- New implementation for how Intune delivers policies - Modern update on how Intune delivers and monitors policies on Android personally owned devices with a work profile. This change also aligns with how Intune manages policies on corporate owned devices with a work profile, fully managed, and dedicated devices. You can scale your migration to targeted groups.

To use these features, opt in through the Microsoft Intune admin center:

- Web based enrollment: **Devices** &gt; **Device Onboarding** &gt; **Enrollment** &gt; **Android**&gt; **Personally owned devices with a work profile** &gt; **Use web enrollment for all users enrolling into Android personally-owned work profile management**
- Policy: **Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Android Enterprise** &gt; **Move to Android Management API**

To learn more, see:

- [New policy implementation and web enrollment for Android personally owned work profile blog](https://techcommunity.microsoft.com/blog/intunecustomersuccess/new-policy-implementation-and-web-enrollment-for-android-personally-owned-work-p/4370417)
- [Use Android Management API for personally owned devices with work profiles](../device-enrollment/android/android-management-api-overview)

Applies to:

- Android Enterprise personally owned devices with a work profile

#### Improvements to the new Intune single device page (preview)

In the Intune admin center, the **Devices** &gt; **All Devices** &gt; select a device page is redesigned and available for you to preview. This feature was available in the [2604 service release](archive#preview-the-new-device-page-in-the-intune-admin-center-preview).

After the initial 2604 release, we made the following improvements:

- After you select one of the following device actions, you can temporarily view passcodes and PINs in the **Device action status** table:

    - Reset passcode
    - Recover passcode
    - Remote Lock
    - Rotate BitLocker Keys
- Updates to Device actions:

    - Device actions work as expected when [multi admin approval](../fundamentals/role-based-access-control/multi-admin-approval) policies are enabled.
    - Device actions for supervised iOS devices are available when the action is supported.
    - Admins can enable and disable **Lost mode**.
- Updates to navigation:

    - Tools and reports have been moved to the left navigation menu.
    - The monitor tab is now the default landing tab.
- In the **Essentials** section:

    - The **Copy** button and the **User** and **Compliance** links are available.
    - Supervised iOS devices show a badge to help identify these devices.
- When preview is disabled, the feedback pane shows the correct text.
- Comanagement information is available.
- Admins can remove the primary user from an Azure domain joined device.

### Device security

#### Microsoft Windows 11 STIG SCAP Benchmark audit baseline

Intune now includes a STIG audit baseline that assesses Windows devices against the recommended configurations defined in the Security Technical Implementation Guides (STIGs) published by the Defense Information Systems Agency (DISA). The initial baseline audits against the **Microsoft Windows 11 STIG SCAP Benchmark***Version 2, Release 7 (benchmark date: January 5, 2026)*.

Unlike other Intune security baselines that configure and enforce settings, the STIG audit baseline is audit-only. It evaluates the current state of a device's configuration and generates detailed audit reports without changing any configured settings, helping organizations demonstrate compliance with DoD security recommendations. Audit results have a documented mapping to NIST XCCDF result categories for formal DISA compliance reporting, and Graph API support enables programmatic data retrieval and cross-tenant assessment aggregation.

The STIG audit baseline is available for [US Government Community Cloud High (GCC High)](../fundamentals/government-service) tenants and requires [Advanced Analytics](../advanced-analytics/) licensing.

For more information, see [Use STIG audit baselines to assess Windows device compliance](../device-security/security-baselines/stig-audit-baseline).

Applies to:

- Windows 10
- Windows 11

## Week of June 8, 2026 (Service release 2605)

### App management

#### Newly available protected apps for Intune

The following protected apps are now available for Microsoft Intune:

- Caju AI by Caju AI
- eYACHO for Biz 7 Intune by MetaMoJi Corporation (iOS)
- eYACHO Viewer 7 Intune by MetaMoJi Corporation (iOS)
- Harvey AI by Harvey AI (Android)
- Notta for Intune by Notta
- SwiftConnect Mobile by SwiftConnect

For more information about protected apps, see [Microsoft Intune protected apps](../app-management/ref-protected-apps).

#### APP Multiple Managed Accounts

Microsoft Intune mobile application management now supports Multiple Managed Accounts, letting users add and manage more than one managed account within the same app. App protection policies apply separately to each account, so you can tailor protection based on the account's organization or tenant. This capability helps consultants, acquisition teams, or users with multiple mailboxes stay productive without switching devices.

Currently we support Multiple Managed Accounts in Microsoft Teams on iOS/iPadOS (v8.10.0 or later). Support for additional apps and platforms is coming soon.

Note

This feature is gradually rolling out and may not yet be available in your tenant.

To learn more, see [Multiple managed accounts for app protection policies](../app-management/protection/multiple-managed-accounts).

Applies to:

- iOS/iPadOS

### Device configuration

### Custom top bar elements on Managed Home Screen

You have the option to display custom text in the top bar of the Managed Home Screen (MHS). In addition to the existing choices (serial number, device name, tenant name), you can now select **Custom** and enter a free-text string of up to 63 characters. Custom strings support dynamic variables: `{{SerialNumber}}`, `{{DeviceName}}`, and `{{TenantName}}`. This is useful for kiosk scenarios such as checkout devices, departmental tagging, or any case where staff need a quick visual identifier.

Applies to:

- Android Enterprise dedicated devices (COSU)
- Android Enterprise fully managed devices (COBO)

#### Managed Home Screen exit lock task mode password now requires a device configuration profile

You can no longer configure the Managed Home Screen exit lock task mode password by using an app configuration policy. To set or update the lock task mode password for Managed Home Screen, create or update a device configuration profile that defines the lock task mode password policy.

For more information, see [Configure the Microsoft Managed Home Screen app for Android Enterprise](../app-management/configuration/configure-managed-home-screen).

Applies to:

- Android Enterprise corporate-owned Fully Managed (COBO)
- Android Enterprise corporate-owned Dedicated (COSU)

#### New Block Bluetooth sharing setting in the Android Enterprise settings catalog

There's a new **Block Bluetooth sharing** setting in the [settings catalog](../device-configuration/settings-catalog/) (**Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Android Enterprise** for platform &gt; **Settings catalog** for profile type &gt; **General**). When set to **True**, the device can't share content over Bluetooth. When set to **False**, Intune doesn't change or update this setting. By default, the OS has the following behavior:

- Fully managed and dedicated devices allow Bluetooth sharing.
- Corporate-owned devices with a work profile block Bluetooth sharing.

For a list of existing settings you can configure in the settings catalog, see [Android Enterprise device settings list in the Intune settings catalog](../device-configuration/settings-catalog/ref-android-settings).

Applies to:

- Android Enterprise corporate-owned devices with a work profile (COPE)
- Android Enterprise corporate-owned fully managed (COBO)
- Android Enterprise corporate-owned dedicated devices (COSU)

#### Use DDM to manage Apple Intelligence settings on devices running 26.4 and later

With the release of 26.4, Apple deprecated several intelligence-related settings in the MDM restrictions payload. To manage these settings, use the [DDM configurations released in March 2026](archive#new-updates-to-the-apple-settings-catalog) instead.

In the [settings catalog](../device-configuration/settings-catalog/), the following **Restrictions** are now deprecated:

- Allow Apple Intelligence Report
- Allow Assistant
- Allow Assistant User Generated Content
- Allow Assistant While Locked
- Allow Auto Correction
- Allow Continuous Path Keyboard
- Allow Definition Lookup
- Allow Dictation
- Allowed External Intelligence Workspace IDs
- Allow External Intelligence Integrations
- Allow External Intelligence Integrations Sign In
- Allow Genmoji
- Allow Image Playground
- Allow Image Wand
- Allow Keyboard Shortcuts
- Allow Mail Smart Replies
- Allow Mail Summary
- Allow Notes Transcription
- Allow Notes Transcription Summary
- Allow Personalized Handwriting Results
- Allow Predictive Keyboard
- Allow Safari Summary
- Allow Spell Check
- Allow Visual Intelligence Summary
- Allow Writing Tools
- Force Assistant Profanity Filter
- Force On Device Only Dictation
- Force On Device Only Translation

In the [device restrictions template](../device-configuration/templates/ref-device-restrictions-apple), the following settings are deprecated.

**Built-in apps**:

- Block Siri
- Block Siri while device is locked
- Block Siri for dictation
- Block Siri for translation
- Require Siri profanity filters
- Block user-generated content in Siri

**Keyboard and dictionary**:

- Block word definition lookup
- Block predictive keyboards
- Block auto-correction
- Block spell check
- Block keyboard shortcuts
- Block dictation

Applies to:

- iOS/iPadOS
- macOS

#### Silence apps on Managed Home Screen to prevent session PIN bypass

For devices using Managed Home Screen (MHS), you can now silence apps whenever MHS prompts the user for authentication, such as during sign-in or at the session PIN screen. When silenced, apps can't start activities, display notifications, appear in recent apps, or trigger toasts, dialogs, or device ringing. You can configure an allowlist of apps that remain unsilenced during the locked state, ensuring that critical communications like calls aren't interrupted. This feature is opt-in and configurable, allowing your organization to tailor the experience to its operational needs. Once the device is unlocked, all apps automatically return to their normal state.

For more information, see [Configure the Microsoft Managed Home Screen app for Android Enterprise](../app-management/configuration/configure-managed-home-screen).

Applies to:

- Android Enterprise

#### New Microsoft Edge settings in the Windows settings catalog

There are new Microsoft Edge 148 settings in the Windows settings catalog. To see and configure these settings in Intune, create a Windows settings catalog profile (**Devices** &gt; **Manage devices** &gt; **Configuration** &gt; **Create** &gt; **New policy** &gt; **Windows 10 and later** for platform &gt; **Settings catalog** for profile type).

The new policies include:

- **Microsoft Edge &gt; Startup, home page and new tab page &gt; Configure whether the Discover or Work feed tabs are shown on the New Tab Page**

    This policy configures whether the Discover or Work feed tabs are shown on the New Tab Page. By default, both Work and Discover tabs are enabled. Your options:

    - `EnableBothWorkDiscover`: If you set this value or don't configure this policy, Microsoft Edge shows both the Work and Discover feed tabs on the new tab page.
    - `EnableOnlyWork`: Microsoft Edge shows only the Work feed tab on the new tab page.
    - `EnableOnlyDiscover`: Microsoft Edge shows only the Discover feed tab on the new tab page.

    This policy works with the **[Set the default New Tab Page feed tab to Work or Discover](/en-us/deployedge/microsoft-edge-policies/SetNTPDefaultFeedTab)** policy, which controls which feed tab is selected by default when both tabs are available.

    [ConfigureNTPFeedTabVisibility](/en-us/deployedge/microsoft-edge-policies/ConfigureNTPFeedTabVisibility)
- **Microsoft Edge - Default Settings (users can override) &gt; Set the default New Tab Page feed tab to Work or Discover**

    This policy sets the default feed tab on the New Tab Page to Work or Discover. Your options:

    - `Work`: If you set this value or don't configure this policy, Microsoft Edge sets the default feed tab to Work.
    - `Discover`: Microsoft Edge sets the default feed tab to Discover.

    This policy only takes effect when **[Configure whether the Discover or Work feed tabs are shown on the New Tab Page](/en-us/deployedge/microsoft-edge-policies/ConfigureNTPFeedTabVisibility)** is set to `EnableBothWorkDiscover` or is not configured. If only one tab is visible, this policy has no effect.

    [SetNTPDefaultFeedTab](/en-us/deployedge/microsoft-edge-policies/SetNTPDefaultFeedTab)
- **Microsoft Edge &gt; Identity and sign-in &gt; Allow M365 authentication popups in work profiles**

    This policy controls whether Microsoft Edge allows Microsoft 365 authentication pop-ups to bypass the pop-up blocker in work profiles. When users are signed in with a work account, some Microsoft 365 sites, like `microsoft.com`, `cloud.microsoft.com`, and `visualstudio.com`, might open authentication pop-ups to `login.microsoftonline.com`, `login.live.com`, or `login.microsoft.com`. These pop-ups are required to complete sign-in.

    Your options:

    - If you enable this policy or don't configure it, Microsoft 365 authentication pop-ups are allowed in work profiles.
    - If you disable this policy, Microsoft 365 authentication pop-ups follow the default settings like other pop-ups. Users can choose to allow or block them, but they aren't automatically allowed.

    This policy only applies to work profiles. In personal profiles, Microsoft 365 authentication pop-ups are always allowed regardless of this policy's configuration.

    [M365AuthPopupsInWorkEnabled](/en-us/deployedge/microsoft-edge-policies/m365authpopupsinworkenabled)
- **Microsoft Edge &gt; Automatically open Copilot side pane with contextual insights for links opened from Outlook**

    This policy controls whether Microsoft Edge automatically opens the Microsoft Copilot side pane when users open web links from Outlook emails sent from the same tenant. Starting in Microsoft Edge version 148, when users open eligible links from Outlook emails sent from the same tenant, Microsoft Edge automatically opens the Copilot side pane with contextual insights. Copilot can use the originating Outlook email as context to surface relevant insights and suggested next steps alongside the web content.

    Your options:

    - If you enable this policy or don't configure it, the Copilot side pane opens automatically when users open links from Outlook emails sent from the same tenant.
    - If you disable this policy, the Copilot side pane doesn't open automatically when users open links from Outlook emails sent from the same tenant.

    This feature applies only to links opened from Outlook emails sent from the same tenant and requires Microsoft Copilot to be available for the user in Microsoft Edge. This feature is disabled if the **[Control Copilot access to page context for Microsoft Entra ID profiles](/en-us/deployedge/microsoft-edge-policies/CopilotPageContext)** policy or the **[Control Copilot access to Microsoft Edge page content for Entra account user profiles when using Copilot in the Microsoft Edge sidepane](/en-us/deployedge/microsoft-edge-policies/EdgeEntraCopilotPageContext)** policy is disabled, regardless of this policy's configuration. Copilot requires access to page content to provide contextual insights.

    [M365LinksAutoOpenCopilotEnabled](/en-us/deployedge/microsoft-edge-policies/M365LinksAutoOpenCopilotEnabled)
- **Microsoft Edge &gt; Enable the extended lifetime option for SharedWorkers**

    Controls whether Microsoft Edge keeps a SharedWorker running briefly after all tabs using it are closed, allowing background tasks to finish.

    Your options:

    - If you enable or don't configure this policy, SharedWorkers can use the extended lifetime option.
    - If you disable this policy, the extended lifetime option is ignored, even if it is requested by the page.

    This policy is temporary and will be removed in a future release.

    [SharedWorkerExtendedLifetimeEnabled](/en-us/deployedge/microsoft-edge-policies/sharedworkerextendedlifetimeenabled)
- **Microsoft Edge &gt; List of URL patterns for which developer tools are allowed to be opened**

    This policy controls where developer tools can be used in Microsoft Edge by specifying an allowlist of URL patterns. URL patterns are matched against the URL of every frame on the page being inspected.

    Your options:

    - If you configure this policy and don't configure the **[List of URL patterns for which developer tools are blocked](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailabilityBlocklist)** policy, developer tools are available only when every frame on the page matches a pattern in this allowlist. If any frame doesn't match, developer tools are blocked for the entire page. For information on the URL format, see [Filter formats for URL list-based policies](https://go.microsoft.com/fwlink/?linkid=2095322).
    - If you configure both this policy and the **[List of URL patterns for which developer tools are blocked](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailabilityBlocklist)** policy, this allowlist takes precedence. URLs that match this allowlist are allowed even if they also match the blocklist. URLs that match the blocklist but not this allowlist are blocked. URLs that match neither are governed by the **[Control where developer tools can be used](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailability)** policy.
    - If you disable or don't configure this policy, developer tools availability is determined by the **[List of URL patterns for which developer tools are blocked](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailabilityBlocklist)** and **[Control where developer tools can be used](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailability)** policies.

    This policy applies to developer tools opened for websites, extensions, and web applications. It supports up to 1,000 entries. Example value:

    ```text
    contoso.com
    https://ssl.server.com
    contoso.com/good_path
    https://server.contoso.com:8080/path
    .exact.hostname.com
    file://*
    ```

    [DeveloperToolsAvailabilityAllowlist](/en-us/deployedge/microsoft-edge-policies/developertoolsavailabilityallowlist)
- **Microsoft Edge &gt; List of URL patterns for which developer tools are blocked**

    This policy specifies URL patterns where developer tools are blocked. For information on the URL format, see [Filter formats for URL list-based policies](https://go.microsoft.com/fwlink/?linkid=2095322). URL patterns are evaluated against the URL of every frame on the page being inspected. If any frame matches a pattern in this policy, developer tools are blocked for the entire page.

    Your options:

    - If you configure this policy and don't configure the **[List of URL patterns for which developer tools are allowed to be opened](/en-us/deployedge/microsoft-edge-policies/developertoolsavailabilityallowlist)** policy, developer tools are blocked when any frame matches a pattern in this policy. If no frames match, availability is determined by the **[Control where developer tools can be used](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailability)** policy.
    - If you configure both this policy and the **[List of URL patterns for which developer tools are allowed to be opened](/en-us/deployedge/microsoft-edge-policies/developertoolsavailabilityallowlist)** policy, the allowlist takes precedence. URLs that match the allowlist are allowed, even if they also match this policy. URLs that match this policy (but not the allowlist) are blocked. If a URL matches neither, the **[Control where developer tools can be used](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailability)** policy determines availability.
    - If you disable or don't configure this policy, developer tools availability is determined by the **[List of URL patterns for which developer tools are allowed to be opened](/en-us/deployedge/microsoft-edge-policies/developertoolsavailabilityallowlist)** and **[Control where developer tools can be used](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailability)** policies.

    This policy supports up to 1,000 entries. Example value:

    ```text
    https://contoso.com
    contoso.com
    https://ssl.server.com
    contoso.com/bad_path
    https://server.contoso.com:8080/path
    .exact.hostname.com
    *
    file://*
    ```

    [DeveloperToolsAvailabilityBlocklist](/en-us/deployedge/microsoft-edge-policies/DeveloperToolsAvailabilityBlocklist)
- **Microsoft Edge &gt; Maximum number of concurrent connections to the proxy server for WebSocket requests**

    Specifies the maximum number of simultaneous connections to a proxy server for WebSocket requests. To configure limits for non-WebSocket requests, see the **[MaxConnectionsPerProxy](/en-us/deployedge/microsoft-edge-policies/MaxConnectionsPerProxy)** policy.

    If you don't configure this policy, the default value of 32 is used. Some web applications maintain multiple concurrent connections, like long-lived or hanging requests. Setting a value lower than the default may cause networking delays when many such applications are open. Some proxy servers can't handle a high number of concurrent connections per client. In these cases, reducing the value of this policy might improve reliability. The supported range is 6 to 256:

    - Values less than 6 are treated as 6.
    - Values greater than 256 are treated as 256.

    Modify this value only if required by your proxy server configuration or network environment.

    [MaxConnectionsPerProxyForWebSocket](/en-us/deployedge/microsoft-edge-policies/MaxConnectionsPerProxyForWebSocket)
- **Microsoft Edge &gt; Controls the availability of browsing with Copilot in Microsoft Edge**

    When browsing with Copilot is enabled, users can explicitly invoke it for a query. It isn't invoked automatically. Browsing with Copilot is available only on domains specified in the **[Browsing with Copilot Allowed URLs](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotAllowList)** policy and is blocked on domains specified in the **[Browsing with Copilot Blocked URLs](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotBlockList)** policy. If no domains are configured in the allow list, browsing with Copilot is effectively disabled.

    This feature is available only to users with an active Microsoft 365 Copilot subscription. For more information about configuring browsing with Copilot, see [Configure browsing with Copilot](https://go.microsoft.com/fwlink/?LinkId=2341535).

    Your options:

    - If you enable this policy, browsing with Copilot is turned on for all users who receive the policy, and users can't turn it off.
    - If you disable this policy, browsing with Copilot is turned off for all users who receive the policy, and users can't turn it on.
    - If you don't configure this policy, browsing with Copilot is off by default, and users can turn it on.

    [AllowBrowsingWithCopilot policy](/en-us/deployedge/microsoft-edge-policies/allowbrowsingwithcopilot)
- **Microsoft Edge &gt; Browsing with Copilot Allowed URLs**

    Allows you to define a list of URLs where browsing with Copilot is available. Users can't modify this list.

    Your options:

    - If you enable this policy, browsing with Copilot is available only on the sites specified in the list. To allow a broader set of sites while blocking specific exceptions, configure this policy together with the **[Browsing with Copilot Blocked URLs](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotBlockList)** policy. For example, you can include `*` to allow all sites, and then use the block list to restrict access to specific URLs. You can define exceptions based on schemes, subdomains, ports, or origins. When multiple filters apply, the most specific match determines whether a URL is allowed or blocked. The block list takes precedence over the allow list.
    - If you disable or don't configure this policy, browsing with Copilot is unavailable on all sites, even if the **[Controls the availability of browsing with Copilot in Microsoft Edge](/en-us/deployedge/microsoft-edge-policies/allowbrowsingwithcopilot)** policy is enabled.

    Browsing with Copilot supports only HTTP and HTTPS protocols. Wildcards (`*`) are supported, and subdomains are matched even without wildcards. This policy applies only to the site origin; any path specified in the URL pattern is ignored. For guidance on formatting URL patterns, see [Filter formats for URL list-based policies](https://go.microsoft.com/fwlink/?linkid=2095322). Example value:

    ```text
    https://www.contoso.com
    [*.]contoso.edu
    contoso.net
    login.contoso.us
    ```

    [BrowsingWithCopilotAllowList](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotAllowList)
- **Microsoft Edge &gt; Browsing with Copilot Blocked URLs**

    Controls the list of URLs where browsing with Copilot is blocked. Users can't modify this list. Use this policy to define exceptions to broader allowlists. For example, you can set **[Browsing with Copilot Allowed URLs](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotAllowList)** to `*` to allow all sites, and then use this policy to block access to specific URLs. This policy supports blocking by scheme, subdomain, or port. When multiple URL patterns apply, the most specific match determines whether access is allowed or blocked. Blocklist entries take precedence over allowlist entries.

    If you don't configure this policy, no exceptions are applied to **[Browsing with Copilot Allowed URLs](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotAllowList)**. Browsing with Copilot supports only HTTP and HTTPS protocols. Wildcards (`*`) are supported, and subdomains are matched even without wildcards. URL matching is based on the site origin only; any path specified in the pattern is ignored. For information about URL pattern format, see [Filter formats for URL list-based policies](https://go.microsoft.com/fwlink/?linkid=2095322). Example value:

    ```text
    https://www.contoso.com
    [*.]contoso.edu
    contoso.net
    login.contoso.us
    ```

    [BrowsingWithCopilotBlockList](/en-us/deployedge/microsoft-edge-policies/BrowsingWithCopilotBlockList)
- **Microsoft Edge &gt; Enable the Copilot new tab page**

    This policy configures the availability of the Copilot new tab page in Microsoft Edge for Business. The Copilot new tab page combines search and chat into a single input box and includes personalized cards that provide quick access to relevant files, calendar events, and suggested Copilot prompts. Users who don't have a Microsoft 365 Copilot license might experience limited relevance in Copilot prompt card content.

    Most policies that customize the New Tab Page are supported on the Copilot new tab page. For a complete list of supported and unsupported policies, see [Configure the Copilot new tab page](https://go.microsoft.com/fwlink/?linkid=2330462). This policy applies only to Microsoft Entra ID profiles and controls the Copilot new tab page experience in Microsoft Edge for Business. This policy doesn't apply to the Copilot new tab page on personal Microsoft account profiles.

    Your options:

    - If you enable this policy, the Copilot new tab page is turned on.
    - If you disable or don't configure this policy, the Copilot new tab page is turned off. When the policy isn't configured, users can turn it on via user settings.

    [CopilotNewTabPageEnabled](/en-us/deployedge/microsoft-edge-policies/CopilotNewTabPageEnabled)
- **Microsoft Edge &gt; Manageability &gt; Allow MAM enrollment when managed device has Purview DLP policy configured**

    Controls whether Microsoft Edge allows Mobile Application Management (MAM) enrollment on managed devices when Microsoft Purview Data Loss Prevention (DLP) is configured.

    Your options:

    - If you enable this policy, MAM enrollment is allowed even when Purview DLP is detected on the device.
    - If you disable or don't configure this policy, MAM enrollment is blocked when Purview DLP is detected on the device.

    [MAMWithDeviceDLPEnabled](/en-us/deployedge/microsoft-edge-policies/MAMWithDeviceDLPEnabled)

To learn more about the settings catalog, see [Use the Intune settings catalog to configure settings](../device-configuration/settings-catalog/).

Applies to:

- Windows

#### New Wired Networks device configuration profile for iOS/iPadOS

There's a new **802.1x Wired Networks** device configuration profile for iOS/iPadOS devices. The feature supports 802.1x Ethernet access controls, which is ideal for M-series iPads that support native resolution screen extension. It allows iPads to securely connect to hot desk docks and monitors using wired access.

This profile:

- Supports EAP protocols, like TLS, PEAP, and TTLS
- Is similar to the macOS wired network profile experience

This feature helps with secure enterprise deployments for iPads in education, finance, and other regulated industries.

To learn more about wired networks, see [Add and use wired networks settings on your devices](../device-configuration/templates/configure-wired-networks).

Applies to:

- iOS/iPadOS 17 and newer

### Device management

#### Detect and block Shadow AI using the properties catalog, device query, and a security baseline (preview)

Using Intune, you can detect and block a Local AI Agent, like OpenClaw, on Windows devices enrolled in Intune. Specifically, you can:

- Use a [Properties catalog](../device-configuration/collect-device-properties) policy to collect the Local AI Agent entity. Admins can use this information to identify devices where OpenClaw is present or active.
- Use [Device Query](../advanced-analytics/device-query-multiple-devices) to view devices with a Local AI Agent, like OpenClaw.
- Use the [Local AI Agent Baseline - OpenClaw (Preview)](../device-security/security-baselines/ref-openclaw-settings) to block users from using OpenClaw.

This feature is in [preview](../fundamentals/public-preview).

Applies to:

- Windows

### Device security

#### In-place renewal of Cloud PKI issuing certification authorities (CAs)

Microsoft Intune now supports in-place renewal of eligible Cloud PKI issuing certification authorities (CAs). Previously, renewing an issuing CA required creating a new CA and manually updating dependent SCEP certificate profiles, which increased operational overhead and configuration risk. With in-place renewal, certificate issuance continues uninterrupted for scenarios such as Wi-Fi, VPN, and email, without changes to existing SCEP profiles or device assignments.

For more information, see [Renew a certification authority in Cloud PKI](../cloud-pki/renew-ca).

#### Strict Tunnel Mode for Microsoft Tunnel on Android

Microsoft Tunnel now supports Strict Tunnel Mode on Android Enterprise devices. When Strict Tunnel Mode is enabled, all network traffic is forced through the VPN tunnel. If the VPN connection is unavailable or drops, all network traffic on the device is blocked until the VPN reconnects, preventing apps from accessing the public internet outside of the tunnel.

Strict Tunnel Mode is available when a Microsoft Tunnel VPN profile is configured with Always-on VPN. Admins can configure an app exclusion list to allow specific apps to bypass the tunnel and connect directly to the network, regardless of VPN connection status.

Strict Tunnel Mode requires devices enrolled through Android Management API (AM API). For unenrolled devices using Microsoft Tunnel for Mobile Application Management (MAM), Strict Tunnel Mode is available through the Microsoft Edge app configuration policy.

For more information about Microsoft Tunnel capabilities, see [Overview of Microsoft Tunnel](../device-security/microsoft-tunnel/overview#capabilities).

Applies to:

- Android Enterprise corporate-owned fully managed
- Android Enterprise corporate-owned work profile
- Android Enterprise personally owned work profile
- Android (MAM, unenrolled devices)

#### Grant enhanced security permissions to a Mobile Threat Defense app on Android

A new **Mobile Threat Defense role** category is available on the Mobile Threat Defense connector configuration page in the Microsoft Intune admin center. The **Grant MTD role permissions to *&lt;MTD partner name&gt;* on enrolled Android COBO and COPE devices** toggle lets you grant enhanced security permissions to one Mobile Threat Defense partner app, such as Microsoft Defender for Endpoint or a supported third-party partner, on enrolled Android Enterprise corporate-owned fully managed (COBO) and Android Enterprise corporate-owned work profile (COPE) devices.

When you turn on this toggle, the selected MTD app receives the following exemptions on targeted devices:

- **Suspension** — The app is prevented from being suspended.
- **Hibernation** — The app is prevented from entering hibernation.
- **Power restrictions** — The app is exempt from power-related restrictions such as app standby, and can start foreground services from the background.
- **User controls** — Users can't clear app data or force-stop the app.

These exemptions help the MTD app maintain continuous threat protection without interruption from system or user actions. Only one MTD partner can hold these permissions per tenant.

For Microsoft Defender for Endpoint, a second toggle is also available: **Automatically launch Microsoft Defender for Endpoint during setup on Android COBO and COPE devices**. When enabled, the Defender for Endpoint app automatically launches during device setup, allowing it to complete its initial configuration without requiring the user to manually open it.

For more information, see [Mobile Threat Defense role](../device-security/mobile-threat-defense/enable-connector#mobile-threat-defense-toggle-options).

Applies to:

- Android Enterprise corporate-owned fully managed
- Android Enterprise corporate-owned work profile

#### Vulnerability Remediation Agent now uses Microsoft Entra agentic identity (preview)

*This feature is rolling out to tenants gradually and may take several weeks to become available in your environment.*

**The Vulnerability Remediation Agent is now available to all customers in preview.** Previously, the agent was available only to a select group of customers in a limited preview.

The [Vulnerability Remediation Agent](../copilot/agents/vulnerability-remediation-agent) now uses [Microsoft Entra agentic identity](/en-us/entra/agent-id/) instead of a human user identity. When you set up a new agent instance, the setup process automatically provisions an agentic identity in your tenant's Entra directory. The agent runs under the permissions delegated to this agentic user, providing a more secure and scalable identity model.

**What this means for existing agents:** If you already have a Vulnerability Remediation Agent instance that uses a human user identity, your agent continues to work as-is for now. Human user identity support expires 90 days after this release, after which you must transition to an agentic identity. A banner on the agent page notifies you when agentic identity is available for your agent. For transition steps and details, see [Transition existing agents to agentic identity](../copilot/agents/vulnerability-remediation-agent#transition-existing-agents-to-agentic-identity).

**What's new for agentic identity:**

- New agent instances are provisioned with an agentic identity during setup.
- After setup, you must delegate the required permissions to the agentic user in the Microsoft Entra and Microsoft Defender admin centers.
- Use the **Run Readiness Check** button to verify that all required permissions are in place before running the agent.

For more information, see [Agent identity](../copilot/agents/vulnerability-remediation-agent#agent-identity).

## Week of June 1, 2026

### Device management

#### Remote Help for Windows updated with performance improvements

The latest version of Remote Help for Windows (version 5.2.1037.0) includes general bug fixes and performance improvements to enhance reliability.

## Week of May 26, 2026

### Role-based access control

#### Intune RBAC roles have access to Copilot in Intune

When Microsoft Intune is enabled as a data source in Security Copilot, by default:

- The Microsoft Entra ID **Intune Administrator** role automatically inherits **Security Copilot owner** access to Copilot in Intune.
- All the other built-in and custom Intune role-based access (RBAC) roles automatically inherit **Security Copilot contributor** access to Copilot in Intune.

Intune admins can use Security Copilot capabilities in Intune without requiring more role assignments.

Previously, access to Copilot in Intune required a separate role assignment in Security Copilot or a Microsoft Entra ID role, like the Intune Administrator role.

This update reduces access friction and simplifies Copilot onboarding for organizations.

To learn more, see:

- [Microsoft Copilot in Intune](../copilot/)
- [Roles and authentication in Microsoft Security Copilot](/en-us/copilot/security/authentication)

## Week of May 18, 2026

### Device security

#### Guidance for device-reported values in compliance reports

We updated documentation to clarify how to interpret device-reported values in compliance reports. Some compliance reports include a **Setting** column with values reported directly by the device, providing additional context for noncompliance in scenarios such as custom compliance and Android app configuration reporting. This update adds guidance on treating these values as informational only and highlights security considerations for reviewing device-reported data. For more information, see [Device-reported values in compliance reports](../device-security/compliance/monitor-policy#device-reported-values-in-compliance-reports).

For previous months, see the [What's new archive](archive).

## Notices

These notices provide important information that can help you prepare for future Intune changes and features.

### Plan for Change: Intune is moving to support iOS/iPadOS 18 and later

Later in calendar year 2026, we expect iOS 27 and iPadOS 27 to be released by Apple. Microsoft Intune, including the Intune Company Portal and Intune app protection policies (APP, also known as MAM), requires [iOS 17/iPadOS 17 and higher](../fundamentals/ref-supported-platforms) shortly after the iOS/iPadOS 27 release.

#### How does this change affect you or your users?

If you're managing iOS/iPadOS devices, you might have devices that won't be able to upgrade to the minimum supported version (iOS 18/iPadOS 18).

Given that Microsoft 365 mobile apps are supported on iOS 18/iPadOS 18 and higher, this change might not affect you. You likely already upgraded your OS or devices.

To check which devices support iOS 18 or iPadOS 18 (if applicable), see the following Apple documentation:

- [Supported iPhone models](https://support.apple.com/guide/iphone/iphone-models-compatible-with-ios-18-iphe3fa5df43/18.0/ios/18.0)
- [Supported iPad models](https://support.apple.com/guide/ipad/ipad-models-compatible-with-ipados-18-ipad213a25b2/18.0/ipados/18.0)

Note

Userless iOS and iPadOS devices enrolled through Automated Device Enrollment (ADE) have a slightly nuanced support statement due to their shared usage. The minimum supported OS version changes to iOS 18/iPadOS 18 while the allowed OS version changes to iOS 16/iPadOS 16 and later. For more information, see [this statement about ADE Userless support](https://aka.ms/ADE_userless_support).

#### How can you prepare?

Check your Intune reporting to see what devices or users might be affected. For devices with mobile device management (MDM), go to **Devices** &gt; **All devices** and filter by OS. For devices with app protection policies, go to **Apps** &gt; **Monitor** &gt; **App protection status** and use the *Platform* and *Platform version* columns to filter.

To manage the supported OS version in your organization, you can use Microsoft Intune controls for both MDM and APP. For more information, see [Manage operating system versions with Intune](../device-updates/manage-os-versions).

### Plan for change: Intune is moving to support macOS 15 and higher later this year

Later in calendar year 2026, we expect macOS Golden Gate 27 to be released by Apple. Microsoft Intune, the Company Portal app, and the Intune mobile device management agent support macOS 15 and later. Since the Company Portal app for iOS and macOS are a unified app, this change will occur shortly after the release of macOS 27. This change doesn't affect existing enrolled devices.

#### How does this change affect you or your users?

This change only affects you if you currently manage, or plan to manage, macOS devices with Intune. If your users have likely already upgraded their macOS devices, then this change might not affect you. For a list of supported devices, refer to [macOS Sequoia is compatible with these computers](https://support.apple.com/120282).

Note

Devices that are currently enrolled on macOS 14.x or below will continue to remain enrolled even when those versions are no longer supported. New devices are unable to enroll if they're running macOS 14.x or below.

#### How can you prepare?

Check your Intune reporting to see what devices or users might be affected. Go to **Devices** &gt; **All devices** and filter by macOS. You can add more columns to help identify who in your organization has devices running macOS 14.x or earlier. Ask your users to upgrade their devices to a supported OS version.

### Warning notifications for iOS apps running unsupported SDK versions

We're continuing improvements to the Microsoft Intune mobile application management (MAM) service to ensure applications remain secure, reliable, and aligned with the latest platform capabilities.

Starting in late June 2026, users opening iOS apps built with an Intune MAM SDK version earlier than 20.8.0 will see a warning message recommending they update to a supported app version for the best experience and continued compatibility.

#### How does this change affect you or your users?

Users running iOS apps with an Intune MAM SDK version lower than 20.8.0 will see a warning message. The warning will appear in iOS apps such as Microsoft Teams, Outlook, Edge and OneDrive. Note that this notification is non-blocking, users can dismiss the message and continue using the app.

#### How can you prepare?

Notify users to update to the latest versions of Microsoft and third-party apps as soon as possible. The latest versions are available in Apple's [App store](https://www.apple.com/app-store/). For example, you can find the latest version of Microsoft Teams [here](https://apps.apple.com/app/microsoft-teams/id1113153706) and Microsoft Outlook [here](https://apps.apple.com/app/microsoft-outlook/id951937596).

If applicable, notify your helpdesk and support teams about the warning message. Additionally, as an IT admin you can use [Conditional Launch](../app-management/protection/ref-settings-ios#conditional-launch) settings to block unsupported app or SDK versions that are still in use:

- The **Min SDK version** setting to block users if the app is using Intune SDK for iOS older than 20.8.0.
- The **Min app version** setting to warn or block users on older Microsoft apps. Note, this setting must be in a policy targeted to only the targeted app.

### Update to the latest Intune Company Portal for Android, Intune App SDK for iOS, and Intune App Wrapper for iOS

Starting **January 19, 2026**, or soon after, we're making updates to improve the Intune mobile application management (MAM) service. To stay secure and run smoothly, this update will require iOS wrapped apps, iOS SDK integrated apps, and the Intune Company Portal for Android to be updated to the latest versions.

Important

If you don't update to the latest versions, users will be blocked from launching your app.

The way Android updates, once one Microsoft application with the updated SDK is on the device and the Company Portal is updated to the latest version, Android apps will update, so this message is focused on iOS SDK/app wrapper updates. We recommend to always update your Android and iOS apps to the latest SDK or app wrapper to ensure that your app continues to run smoothly. Review the following GitHub announcements for more details on the specific effect:

- SDK for iOS: [Action Required: Update the MAM SDK in your application to avoid end user impact - microsoftconnect/ms-intune-app-sdk-ios Discussion #598 | GitHub](https://github.com/microsoftconnect/ms-intune-app-sdk-ios/discussions/598)
- Wrapper for iOS: [Action Required: Wrap your application with version 20.8.1+ to avoid end user impact - microsoftconnect/intune-app-wrapping-tool-ios Discussion #143 | GitHub](https://github.com/microsoftconnect/intune-app-wrapping-tool-ios/discussions/143)

If you have questions, leave a comment on the applicable GitHub announcement.

#### How does this change affect you or your users?

If your users haven't updated to the latest Microsoft or third-party app protection supported apps, they'll be blocked from launching their apps. If you have iOS line-of-business (LOB) applications that are using the Intune wrapper or Intune SDK, you must be on Wrapper/SDK version **20.8.0** or later for apps compiled with Xcode 16 and version **21.1.0** or later for apps compiled with Xcode 26 to avoid your users being blocked.

#### How can you prepare?

Plan to make the following changes before **January 19, 2026**:

- For apps using the Intune App SDK, you must update to the new version of the Intune App SDK for iOS:

    - For apps built with XCode 16 use [v20.8.0 - Release 20.8.0 - microsoftconnect/ms-intune-app-sdk-ios | GitHub](https://github.com/microsoftconnect/ms-intune-app-sdk-ios/releases/tag/20.8.0)
    - For apps built with XCode 26 use [v21.1.0 - Release 21.1.0 - microsoftconnect/ms-intune-app-sdk-ios | GitHub](https://github.com/microsoftconnect/ms-intune-app-sdk-ios/releases/tag/21.1.0)
- For apps using the wrapper, you must update to the new version of the Intune App Wrapping Tool for iOS:

    - For apps built with XCode 16 use [v20.8.1 - Release 20.8.1 - microsoftconnect/intune-app-wrapping-tool-ios | GitHub](https://github.com/microsoftconnect/intune-app-wrapping-tool-ios/releases/tag/20.8.1)
    - For apps built with XCode 26 use [v21.1.0 - Release 21.1.0 - microsoftconnect/intune-app-wrapping-tool-ios | GitHub](https://github.com/microsoftconnect/intune-app-wrapping-tool-ios/releases/tag/21.1.0)
- For tenants with policies targeted to iOS apps:

    - Notify your users that they need to upgrade to the latest version of the Microsoft apps. You can find the latest version of the apps in the [App store](https://www.apple.com/app-store/). For example, you can find the latest version of Microsoft Teams [here](https://apps.apple.com/app/microsoft-teams/id1113153706) and Microsoft Outlook [here](https://apps.apple.com/app/microsoft-outlook/id951937596).
    - Additionally, you can enable the following [conditional launch](../app-management/protection/ref-settings-ios#conditional-launch)settings:
        - The **Min SDK version** setting to block users if the app is using Intune SDK for iOS older than 20.8.0.
        - The **Min app version** setting to warn users on older Microsoft apps. Note, this setting must be in a policy targeted to only the targeted app.
- For tenants with policies targeted to Android apps:

    - Notify your users that they need to upgrade to the latest version (v5.0.6726.0) of the [Intune Company Portal](https://play.google.com/store/apps/details?id=com.microsoft.windowsintune.companyportal) app.
    - Additionally, you can enable the following [conditional launch](../app-management/protection/ref-settings-ios#conditional-launch) device condition setting:

        - The **Min Company Portal version** setting to warn users using a Company Portal app version older than 5.0.6726.0.

Note

Use Conditional Access policy to ensure that only apps with app protection policies can access corporate resources. For more information, see the [Require approved client apps or app protection policy with mobile devices](/en-us/entra/identity/conditional-access/policy-all-users-approved-app-or-app-protection#require-approved-client-apps-or-app-protection-policy-with-mobile-devices) on creating Conditional Access policies.

### Update firewall configurations to include new Intune network endpoints

As part of Microsoft's ongoing [Secure Future Initiative (SFI)](https://www.microsoft.com/trust-center/security/secure-future-initiative), starting on or shortly after **December 2, 2025**, the network service endpoints for Microsoft Intune will also use the Azure Front Door IP addresses. This improvement supports better alignment with modern security practices and over time will make it easier for organizations using multiple Microsoft products to manage and maintain their firewall configurations. As a result, customers might be required to add these network (firewall) configurations in third-party applications to enable proper function of Intune device and app management. This change will affect customers using a firewall allowlist that allows outbound traffic based on IP addresses or Azure service tags.

Don't remove any existing network endpoints required for Microsoft Intune. More network endpoints are documented as part of the Azure Front Door and service tags information referenced in the following files:

- Public clouds: Download Azure IP Ranges and Service Tags – [Public Cloud from Official Microsoft Download Center](https://www.microsoft.com/download/details.aspx?id=56519)
- Government clouds: Download Azure IP Ranges and Service Tags – [US Government Cloud from Official Microsoft Download Center](https://www.microsoft.com/download/details.aspx?id=57063)

The other ranges are in the JSON files linked above and can be found by searching for "AzureFrontDoor.MicrosoftSecurity".

#### How does this change affect you or your users?

If you've configured an outbound traffic policy for Intune IP address ranges or Azure service tags for your firewalls, routers, proxy servers, client-based firewalls, VPN, or network security groups, you'll need to update them to include the new Azure Front Door ranges with the "AzureFrontDoor.MicrosoftSecurity" tag.

Intune requires internet access for devices under Intune management, whether for mobile device management or mobile application management. If your outbound traffic policy doesn't include the new Azure Front Door IP address ranges, users can face sign-in issues, devices might lose connectivity with Intune, and access to apps like the Intune Company Portal or the apps protected by app protection policies could be disrupted.

#### How can you prepare?

Ensure that your firewall rules are updated and added to your firewall's allowlist with the other IP addresses documented under Azure Front Door by **December 2, 2025**.

Alternatively, you can add the `AzureFrontDoor.MicrosoftSecurity` service tag to your firewall rules to allow outbound traffic on port 443 for the addresses in the tag.

If you aren't the IT admin who can make this change, notify your networking team. If you're responsible for configuring internet traffic, see the following documentation for more details:

- [Azure Front Door](/en-us/azure/frontdoor/origin-security?tabs=app-service-functions&amp;pivots=front-door-classic)
- [Azure service tags](/en-us/azure/virtual-network/service-tags-overview)
- [Intune network endpoints](../fundamentals/endpoints#intune-core-service)
- [US government network endpoints for Intune](../fundamentals/endpoints-us-government)

If you have a helpdesk, inform them about this upcoming change.

### Update to support statement for Windows 10 in Intune

Windows 10 has reached end of support on **October 14, 2025**. Windows 10 no longer receives quality or feature updates. Security updates are only available to commercial customers who have enrolled devices into the Extended Security Updates (ESU) program. For more details, review the following additional information.

#### How does this change affect you or your users?

Microsoft Intune continues to maintain core management functionality for Windows 10, including:

- Continuity of device management.
- Support for updates and migration workflows to Windows 11.
- Ability for ESU customers to deploy Windows security updates and maintain secure patch levels.

The final release of Windows 10 (version 22H2) is designated as an "allowed" version in Intune. While updates and new features are not available, devices running this version can still enroll in Intune and use eligible features, but functionality is not guaranteed and can vary.

#### How can you prepare?

Use the **All devices** report in the Intune admin center to identify devices still running Windows 10 and upgrade eligible devices to Windows 11.

If devices cannot be upgraded in time, consider enrolling eligible devices in the Windows 10 ESU program to continue receiving critical security updates.

#### Additional information

- [Stay secure with Windows 11, Copilot+ PCs, and Windows 365 before support ends for Windows 10](https://blogs.windows.com/windowsexperience/2025/06/24/stay-secure-with-windows-11-copilot-pcs-and-windows-365-before-support-ends-for-windows-10/)
- [Windows 10 reaching end of support](/en-us/lifecycle/announcements/windows-10-end-of-support)
- [Enable Extended Security Updates (ESU)](/en-us/windows/whats-new/enable-extended-security-updates)
- [Windows 10 release information](/en-us/windows/release-health/release-information)
- [Windows 11 release information](/en-us/windows/release-health/windows11-release-information)
- [Lifecycle FAQ - Windows](/en-us/lifecycle/faq/windows)

### Plan for Change: Google Play strong integrity definition update for Android 13 or above

Google recently updated the definition of "Strong Integrity" for devices running Android 13 or above, requiring hardware-backed security signals and recent security updates. For more information, see the [Android Developers Blog: Making the Play Integrity API faster, more resilient, and more private](https://android-developers.googleblog.com/2024/12/making-play-integrity-api-faster-resilient-private.html). Microsoft Intune will enforce this change by **October 31, 2026**. Until then, we've adjusted app protection policy and compliance policy behavior to align with Google's recommended backward compatibility guidance to minimize disruption as detailed in [Improved verdicts in Android 13 and later devices | Google Play | Android Developers](https://developer.android.com/google/play/integrity/improvements#how_can_i_use_the_old_meets-strong-integrity_label_definition_across_all_android_sdk_versions).

#### How does this change affect you or your users?

If you have targeted users with app protection policies and/or compliance policies that are using devices running Android 13 or above without a security update in the past 12 months, these devices will no longer meet the "Strong Integrity" standard.

**User impact** - For users running devices on Android 13 or above after this change:

- Devices without the latest security updates might be downgraded from "Strong Integrity" to "Device Integrity", which could result in conditional launch blocks for affected devices.
- Devices without the latest security updates might see their devices become noncompliant in the Intune Company Portal app and could lose access to company resources based on your organization's Conditional Access policies.

Devices running Android versions 12 or below aren't affected by this change.

#### How can you prepare?

Review and update your policies as needed. Ensure users with devices running Android 13 or above are receiving timely security updates. You can use the [app protection status report](../app-management/protection/monitor-policies#view-the-app-protection-status-report) to monitor the date of the last Android Security Patch received by the device and notify users to update as needed. The following admin options are available to help warn or block users:

- For app protection policies, configure the **Min OS version** and **Min patch version** conditional launch settings. For more details, review [Android app protection policy settings in Microsoft Intune | Microsoft Learn](../app-management/protection/ref-settings-android#conditional-launch)
- For compliance policies, configure the **Minimum security patch level** compliance setting. For more details, review: [Device compliance settings for Android Enterprise in Intune](../device-security/compliance/ref-android-enterprise-settings)

### Plan for Change: New Intune connector for deploying Microsoft Entra hybrid joined devices using Windows Autopilot

As part of Microsoft's Secure Future Initiative, we recently released an update to the Intune Connector for Active Directory to use a Managed Service Account instead of a local SYSTEM account for deploying Microsoft Entra hybrid joined devices with Windows Autopilot. The new connector aims to enhance security by reducing unnecessary privileges and permissions associated with the local SYSTEM account.

Important

At the end of June 2025, we'll remove the old connector that uses the local SYSTEM account. At that point, we will stop accepting enrollments from the old connector. For more information, see the [Microsoft Intune Connector for Active Directory security update](https://aka.ms/Intune-connector-blog) blog.

#### How does this change affect you or your users?

If you have Microsoft Entra hybrid joined devices using Windows Autopilot, you need to transition to the new connector to continue deploying and managing devices effectively. If you don't update to the new connector, you won't be able to enroll new devices using the old connector.

#### How can you prepare?

Update your environment to the new connector by following these steps:

1. Download and install the new connector in the Intune admin center.
2. Sign in to set up the Managed Service Account (MSA).
3. Update the ODJConnectorEnrollmentWizard.exe.config file to include the required Organizational Units (OUs) for domain join.

For more detailed instructions, review: [Microsoft Intune Connector for Active Directory security update](https://aka.ms/Intune-connector-blog) and [Deploy Microsoft Entra hybrid joined devices by using Intune and Windows Autopilot](/en-us/autopilot/windows-autopilot-hybrid).

### Plan for Change: New settings for Apple AI features; Genmojis, Writing tools, Screen capture

Today, the Apple AI features for Genmojis, Writing tools, and screen capture are blocked when the app protection policy (APP) "Send Org data to other apps" setting is configured to a value other than "All apps". For more details on the current configuration, app requirements, and the list of current Apple AI controls review the blog: [Microsoft Intune support for Apple Intelligence](https://techcommunity.microsoft.com/blog/intunecustomersuccess/microsoft-intune-support-for-apple-intelligence/4254037)

In an upcoming release, Intune app protection policies have new standalone settings for blocking screen capture, Genmojis, and Writing tools. These standalone settings are supported by apps that have updated to version 19.7.12 or later for Xcode 15 and 20.4.0 or later for Xcode 16 of the Intune App SDK and App Wrapping Tool.

#### How does this change affect you or your users?

If you configured the APP "Send Org data to other apps" setting to a value other than "All apps", then the new "Genmoji", "Writing Tools" and "Screen capture" settings are set to **Block** in your app protection policy to prevent changes to your current user experience.

Note

If you configured an app configuration policy (ACP) to allow for screen capture, it overrides the APP setting. We recommend updating the new APP setting to **Allow** and removing the ACP setting. For more information about the screen capture control, review [iOS/iPadOS app protection policy settings | Microsoft Learn](../app-management/protection/ref-settings-ios#data-protection).

#### How can you prepare?

Review and update your app protection policies if you'd like more granular controls for blocking or allowing specific AI features. (**Apps** &gt; **Protection** &gt; *select a policy* &gt; **Properties** &gt; **Basics** &gt; **Apps** &gt; **Data protection**)

### Plan for change: User alerts on iOS for when screen capture actions are blocked

In an upcoming version (20.3.0) of the Intune App SDK and Intune App Wrapping Tool for iOS, support is added to alert users when a screen capture action (including recording and mirroring) is detected in a managed app. The alert is only visible to users if you have configured an app protection policy (APP) to block screen capture.

#### How does this change affect you or your users?

If APP has been configured to block screen capturing, users see an alert indicating that screen capture actions are blocked by their organization when they attempt to screenshot, screen record, or screen mirror.

For apps that have updated to the latest Intune App SDK or Intune App Wrapping Tool versions, screen capture is blocked if you configured "Send Org data to other apps" to a value other than "All apps". To allow screen capture for your iOS/iPadOS devices, configure the Managed apps app configuration policy setting "com.microsoft.intune.mam.screencapturecontrol" to **Disabled**.

#### How can you prepare?

Update your IT admin documentation and notify your helpdesk or users as needed. You can learn more about blocking screen capture in the blog: [New block screen capture for iOS/iPadOS MAM protected apps](https://aka.ms/Intune/iOS-screen-capture)

### Plan for Change: Blocking screen capture in the latest Intune App SDK for iOS and Intune App Wrapping Tool for iOS

We recently released updated versions of the Intune App SDK and the Intune App Wrapping Tool. Included in these releases (v19.7.5+ for Xcode 15 and v20.2.0+ for Xcode 16) is the support for blocking screen capture, Genmojis, and writing tools in response to the new AI features in iOS/iPadOS 18.2.

#### How does this change affect you or your users?

For apps that have updated to the latest Intune App SDK or Intune App Wrapping Tool versions screen capture will be blocked if you configured "Send Org data to other apps" to a value other than "All apps". To allow screen capture for your iOS/iPadOS devices, configure the [Managed apps app configuration policy](../app-management/configuration/configure-managed-apps) setting "com.microsoft.intune.mam.screencapturecontrol" to **Disabled**.

#### How can you prepare?

Review your app protection policies and if needed, create a [Managed apps app configuration policy](../app-management/configuration/configure-managed-apps) to allow screen capture by configuring the above setting *(Apps &gt; App configuration policies &gt; Create &gt; Managed apps &gt; Step 3 'Settings' under General configuration)*. For more information review, [iOS app protection policy settings – Data protection](../app-management/protection/ref-settings-ios#data-protection) and [App configuration policies - Managed apps](../app-management/configuration/overview#managed-apps).

### Plan for Change: Implement strong mapping for SCEP and PKCS certificates

With the May 10, 2022, Windows update ([KB5014754](https://support.microsoft.com/topic/kb5014754-certificate-based-authentication-changes-on-windows-domain-controllers-ad2c23b0-15d8-4340-a468-4d4f3b188f16)), changes were made to the Active Directory Kerberos Key Distribution (KDC) behavior in Windows Server 2008 and later versions to mitigate elevation of privilege vulnerabilities associated with certificate spoofing. Windows enforces these changes on **February 11, 2025**.

To prepare for this change, Intune has released the ability to include the security identifier to strongly map SCEP and PKCS certificates. For more information, review the blog: [Support tip: Implementing strong mapping in Microsoft Intune certificates](https://techcommunity.microsoft.com/blog/intunecustomersuccess/support-tip-implementing-strong-mapping-in-microsoft-intune-certificates/4053376).

#### How does this change affect you or your users?

These changes will affect SCEP and PKCS certificates delivered by Intune for Microsoft Entra hybrid joined users or devices. If a certificate can't be strongly mapped, authentication will be denied. To enable strong mapping:

- SCEP certificates: Add the security identifier to your SCEP profile. We strongly recommend testing with a small group of devices and then slowly rollout updated certificates to minimize disruptions to your users.
- PKCS certificates: Update to the latest version of the Certificate Connector, change the registry key to enable the security identifier, and then restart the connector service. **Important:** Before you modify the registry key, review how to change the registry key and how to back up and restore the registry.

For detailed steps and more guidance, review the [Support tip: Implementing strong mapping in Microsoft Intune certificates](https://techcommunity.microsoft.com/blog/intunecustomersuccess/support-tip-implementing-strong-mapping-in-microsoft-intune-certificates/4053376) blog.

#### How can you prepare?

If you use SCEP or PKCS certificates for Microsoft Entra Hybrid joined users or devices, you'll need to take action before February 11, 2025 to either:

- **(Recommended)** Enable strong mapping by reviewing the steps described in the blog: [Support tip: Implementing strong mapping in Microsoft Intune certificates](https://techcommunity.microsoft.com/blog/intunecustomersuccess/support-tip-implementing-strong-mapping-in-microsoft-intune-certificates/4053376)
- Alternatively, if all certificates can't be renewed before February 11, 2025, with the SID included, enable Compatibility mode by adjusting the registry settings as described in [KB5014754](https://support.microsoft.com/topic/kb5014754-certificate-based-authentication-changes-on-windows-domain-controllers-ad2c23b0-15d8-4340-a468-4d4f3b188f16). Compatibility mode is valid until September 2025.

### Update to the latest Intune App SDK and Intune App Wrapper for Android 15 support

We've recently released new versions of the Intune App SDK and Intune App Wrapping Tool for Android to support Android 15. We recommend upgrading your app to the latest SDK or wrapper versions to ensure applications stay secure and run smoothly.

#### How does this change affect you or your users?

If you have applications using the Intune App SDK or Intune App Wrapping Tool for Android, it's recommended that you update your app to the latest version to support Android 15.

#### How can you prepare?

If you choose to build apps targeting Android API 35, you need to adopt the new version of the Intune App SDK for Android (v11.0.0). If you wrapped your app and are targeting API 35, you need to use the new version of the App wrapper (v1.0.4549.6).

Note

As a reminder, while apps must update to the latest SDK if targeting Android 15, apps don't need to update the SDK to run on Android 15.

You should also plan to update your documentation or developer guidance if applicable to include this change in support for the SDK.

Here are the public repositories:

- [Intune App SDK for Android](https://github.com/microsoftconnect/ms-intune-app-sdk-android)
- [Intune App Wrapping Tool for Android](https://github.com/microsoftconnect/intune-app-wrapping-tool-android)

### Intune moving to support Android 10 and later for user-based management methods in October 2024

In October 2024, Intune supports Android 10 and later for user-based management methods, which includes:

- Android Enterprise personally owned work profile
- Android Enterprise corporate owned work profile
- Android Enterprise fully managed
- Android Open Source Project (AOSP) user-based
- Android device administrator
- App protection policies
- App configuration policies (ACP) for managed apps

Moving forward, we'll end support for one or two versions annually in October until we only support the latest four major versions of Android. You can learn more about this change by reading the blog: [Intune moving to support Android 10 and later for user-based management methods in October 2024](https://aka.ms/Intune/Android-10-support).

Note

Userless methods of Android device management (Dedicated and AOSP userless) and Microsoft Teams certified Android devices aren't affected by this change.

#### How does this change affect you or your users?

For user-based management methods (as listed above), Android devices running Android 9 or earlier won't be supported. For devices on unsupported Android OS versions:

- Intune technical support won't be provided.
- Intune won't make changes to address bugs or issues.
- New and existing features aren't guaranteed to work.

While Intune won't prevent enrollment or management of devices on unsupported Android OS versions, functionality isn't guaranteed, and use isn't recommended.

#### How can you prepare?

Notify your helpdesk, if applicable, about this updated support statement. The following admin options are available to help warn or block users:

- Configure a [conditional launch](../app-management/protection/ref-settings-android#conditional-launch) setting for APP with a minimum OS version requirement to warn and/or block users.
- Use a device compliance policy and set the action for noncompliance to send a message to users before marking them as noncompliant.
- Set [enrollment restrictions](../device-updates/manage-os-versions) to prevent enrollment on devices running older versions.

For more information, review: [Manage operating system versions with Microsoft Intune](../device-updates/manage-os-versions).