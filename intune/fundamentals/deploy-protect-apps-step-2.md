---
title: Add, Configure, and Protect Apps with Intune - Microsoft Intune | Microsoft Learn
description: Intune app management helps you add, configure, and protect apps that access organization data. Learn how MAM and app protection policies prevent data loss.
canonicalUrl: https://learn.microsoft.com/en-us/intune/fundamentals/deploy-protect-apps-step-2
platformId: f4c347ca-815a-5559-1570-5dc0dc220e99
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: c-demello
ms.author: cdemello
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection: M365-identity-device-management
ms.subservice: fundamentals
ms.date: 2026-12-03T00:00:00Z
ms.topic: article
document_id: 7bb8aa4f-7231-3bb5-5a55-598cd0991bd9
document_version_independent_id: 7bb8aa4f-7231-3bb5-5a55-598cd0991bd9
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/fundamentals/deploy-protect-apps-step-2.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: fundamentals/deploy-protect-apps-step-2
moniker_range_name: ''
source_path: intune/fundamentals/deploy-protect-apps-step-2.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/fundamentals/deploy-protect-apps-step-2.md
---

# Add, Configure, and Protect Apps with Intune - Microsoft Intune

The next step when deploying Intune is to add and protect apps that access organization data.

![Diagram that shows getting started with Microsoft Intune with step 2, which is adding and protect apps using Microsoft Intune.](media/deploy-protect-apps-step-2/deployment-plan-add-apps.png)

Managing applications on devices in your organization is a central part of a secure and productive enterprise ecosystem. You can use Microsoft Intune to manage the apps that your company's workforce uses. By managing apps, you help control which apps your company uses and the configuration and protection of the apps. This functionality is called *mobile application management* (MAM).

MAM in Intune is designed to protect organization data at the application level, including custom apps and store apps. App management can be used on organization-owned devices and personal devices. When it's used with personal devices, only organization-related access and data is managed. This type of app management is called *MAM without enrollment*, or from an end-user perspective, bring your own device (BYOD).

## MAM configurations

When apps are used without restrictions, company and personal data can get intermingled. Company data can end up in locations like personal storage or transferred to apps beyond your purview and result in data loss. One of the primary reasons to use either *MAM without device enrollment* or *Intune MDM + MAM* is to help protect your organization's data.

Microsoft Intune supports two MAM configurations:

- MAM without device management
- MAM with device management

### MAM without device management

This configuration allows Intune to manage your organization's apps but doesn't enroll the devices. This configuration is commonly referred to as *MAM without device enrollment*. IT administrators can manage apps by using MAM through Intune configuration and protection policies on devices that aren't enrolled with Intune mobile-device management (MDM).

Note

This configuration includes managing apps with Intune on devices enrolled with third-party enterprise mobility management (EMM) providers. You can use Intune app protection policies independent of any MDM solution. This independence helps you protect your company's data with or without enrolling devices in a device management solution. By implementing app-level policies, you can restrict access to company resources and keep data within the purview of your IT department.

Mobile Application Management (MAM) is ideal to help protect organization data on mobile devices that members of your organization use for both personal and work tasks. While ensuring that members of your organization can be productive, you want to prevent data loss, both intentional and unintentional. You also want to protect company data that's accessed from devices that you don't manage. MAM allows you to manage and protect your organization's data within an application.

Tip

Many productivity apps, such as the Microsoft Office apps, can be managed by Intune MAM. See the official list of [Microsoft Intune protected apps](../app-management/ref-protected-apps).

For BYOD devices that you don't enroll in any MDM solution, app protection policies can help protect company data at the app level.

Be aware of some limitations, such as:

- You can't deploy apps to the device. The end user has to get the apps from the store.
- You can't provision certificate profiles on these devices.
- You can't provision company Wi-Fi and VPN settings on these devices.

For more information, see [App protection policies overview](../app-management/protection/overview).

### MAM with device management

This configuration allows your organization to manage both apps and devices. This configuration is commonly referred to as **MAM + MDM**. IT administrators can manage apps by using MAM on devices that are enrolled with Intune MDM.

MDM, in addition to MAM, ensures that the device is protected. For example, you can require a PIN to access the device, or you can deploy managed apps to the device. You can also deploy apps to devices through your MDM solution, which gives you more control over app management.

There are additional benefits to using MDM with app protection policies. Companies can use app protection policies with and without MDM at the same time. For example, a member of your organization could have both a phone issued by the company and their own personal tablet. The company phone could be enrolled in MDM and protected by app protection policies, while the personal device is protected by app protection policies only.

On enrolled devices that use an MDM service, app protection policies can add an extra layer of protection. For example, a user signs in to a device with their organization credentials. As that organization data is used, app protection policies control how the data is saved and shared.

When users sign in by using their personal identity, those same protections (access and restrictions) aren't applied. In this way, IT has control of organization data, while end users maintain control and privacy over their personal data.

The MDM solution adds value by providing the following features:

- Enrolls the device
- Deploys the apps to the device
- Provides ongoing device compliance and management

The app protection policies add value by providing the following features:

- Help protect company data from leaking to consumer apps and services
- Apply restrictions like *save-as*, *clipboard*, or *PIN*, to client apps
- Wipe company data when needed from apps without removing those apps from the device

### Benefits of MAM with Intune

When you manage apps in Intune, you can:

- **Protect company data at the app level.** Add and assign mobile apps to user groups and devices. This approach protects your company data at the app level. You can protect company data on both managed and unmanaged devices because mobile app management doesn't require device management. The management centers on the user identity, which removes the requirement for device management.
- **Configure apps to start or run with specific settings enabled.** You can also update existing apps already on the device.
- **Assign policies to limit access and prevent data from being used outside your organization.** Choose the setting for these policies based on your organization's requirements. For example, you can:

    - Require a PIN to open an app in a work context.
    - Block managed apps from running on jailbroken or rooted devices.
    - Control the sharing of data between apps.
    - Prevent the saving of company app data to a personal storage location by using data relocation policies, like **Save copies of org data**, and **Restrict cut, copy, and paste**.
- **Support apps on a variety of platforms and operating systems.** Each platform is different. Intune provides available settings specifically for each supported platform.
- **See reports about which apps are used, and track their usage.** Intune provides endpoint analytics to help you assess and resolve problems.
- **Do a selective wipe by removing only organization data from apps.**
- **Ensure personal data is kept separate from managed data.** End-user productivity isn't affected and policies don't apply when using the app in a personal context. The policies apply only in a work context, which gives you the ability to protect company data without touching personal data.

## Add apps to Intune

The first step when providing apps to your organization is to add the apps to Intune before assigning them to devices or users from Intune. Although you can work with many different app types, the basic procedures are the same. With Intune, you can add different app types, including apps written in-house (line-of-business), apps from the store, apps that are built in, and apps on the web.

The users of apps and devices at your company might have several app requirements. Before you add apps to Intune and make them available to your workforce, you can assess and understand a few app fundamentals. There are various types of apps that are available for Intune.

Determine app requirements that are needed by the users at your company, such as the platforms and capabilities that your workforce needs. Determine whether to use Intune to manage the devices, including apps, or have Intune manage the apps without managing the devices. Also, determine the apps and capabilities that your workforce needs, and who needs them.

Before you add apps to Intune, consider reviewing the support app types and assess your app requirements. For more information, see [Add apps to Microsoft Intune](../app-management/deployment/).

Tip

To better understand app types, app purchases, and app licenses for Intune, see [Purchase and add apps for Microsoft Intune](/en-us/microsoft-365/solutions/apps-guide-overview). This solution content also provides recommended steps to assess app requirements, create app categories, purchases apps, and add apps. This solution content also explains how to manage apps and app licenses.

### Add Microsoft apps

Intune includes a number of Microsoft apps based on the Microsoft license that you use for Intune. To learn more about the different Microsoft enterprise licenses available that include Intune, see [Microsoft Intune licensing](licensing). To compare the different Microsoft apps that are available with Microsoft 365, see the [licensing options available with Microsoft 365](https://www.microsoft.com/microsoft-365/compare-microsoft-365-enterprise-plans). To see all the options for each plan (including the available Microsoft apps), download the full [Microsoft subscription comparison table](https://go.microsoft.com/fwlink/?linkid=2139145) and locate the plans that include Microsoft Intune.

One of the available app types is Microsoft 365 apps for Windows devices. By selecting this app type in Intune, you can assign and install Microsoft 365 apps to devices you manage that run Windows. You can also assign and install apps for the Microsoft Project Online desktop client and Microsoft Visio Online Plan 2, if you own licenses for them. The available Microsoft 365 apps are displayed as a single entry in the list of apps in the Intune console within Azure.

Add the following core Microsoft apps to Intune:

- Microsoft Edge
- Microsoft Excel
- Microsoft Office
- Microsoft OneDrive
- Microsoft OneNote
- Microsoft Outlook
- Microsoft PowerPoint
- Microsoft SharePoint
- Microsoft Teams
- Microsoft To Do
- Microsoft Word

For more information about adding Microsoft apps to Intune, go to the following articles:

- [Add apps to Microsoft Intune](../app-management/deployment/)
- [Add Microsoft 365 Apps to Windows devices with Microsoft Intune](../app-management/deployment/add-microsoft-365-windows)

### Add store apps (optional)

You can add and deploy many standard Store apps that appear in the Intune console. You can also purchase Store apps for each device platform.

The following table describes the different categories available for Store apps:

| Store app category | Description |
| --- | --- |
| Free store apps | You can freely add these apps to Intune and deploy them to the members of your organization. These apps do not require any additional cost to use. |
| Purchased apps | You must purchase licenses for these apps before adding to Intune. Each device platform (Windows, iOS, Android) offers a standard method to purchase licenses for these apps. Intune provides methods to manage the app license for each end user. |
| Apps requiring an account, subscription, or license from the app developer | You can freely add and deploy these apps from Intune. The app might require an account, subscription, or license from the app vendor. For a list of apps that support Intune management functionality, see [Partner productivity apps](../app-management/ref-protected-apps#partner-productivity-apps) and [Partner UEM apps](../app-management/ref-protected-apps#partner-uem-apps). **NOTE: For apps that require an account, subscription, or license, you must contact the app vendor for specific app details.** |
| Apps included with your Intune license | The license you use with Microsoft Intune might include the app licenses you require. |

Note

In addition to purchasing app licenses, create Intune policies that allow end users to add personal accounts to their devices to purchase unmanaged apps.

For more information about adding Microsoft apps to Intune, see:

- [Add Microsoft Store apps to Microsoft Intune](../app-management/deployment/add-microsoft-store)
- [Add iOS store apps to Microsoft Intune](../app-management/deployment/add-store-ios)
- [Add Android store apps to Microsoft Intune](../app-management/deployment/add-store-android)

## Configure apps using Intune

App configuration policies can help you eliminate app setup problems by letting you select configuration settings for a policy. Assign that policy to end users before they run a specific app. The settings are then supplied automatically when the app is configured on the end user's device. End users don't need to take action. The configuration settings are unique for each app.

Create and use app configuration policies to provide configuration settings for both iOS/iPadOS and Android apps. By using app configuration and management, you can customize an app through these configuration settings. The app uses the configuration policy settings when it checks for them, typically the first time the app runs.

An app configuration setting might require you to specify any of the following details:

- A custom port number
- Language settings
- Security settings
- Branding settings such as a company logo

If end users enter these settings instead, they might enter them incorrectly. App configuration policies can help provide consistency across an enterprise and reduce helpdesk calls from end users trying to configure settings on their own. By using app configuration policies, the adoption of new apps can be easier and quicker.

The developers of the app decide the available configuration parameters. Review documentation from the application vendor to see if an app supports configuration and what configurations are available. For some applications, Intune populates the available configuration settings.

For more information about app configuration, see:

- [App configuration policies for Microsoft Intune](../app-management/configuration/overview)
- [Add app configuration policies for managed iOS/iPadOS devices](../app-management/configuration/configure-managed-ios)
- [Add app configuration policies for managed Android Enterprise devices](../app-management/configuration/configure-managed-android)

### Configure Microsoft Outlook

The Outlook for iOS and Android app is designed to enable users in your organization to do more from their mobile devices, by bringing together email, calendar, contacts, and other files.

The richest and broadest protection capabilities for Microsoft 365 data are available when you subscribe to the Enterprise Mobility + Security suite, which includes Microsoft Intune and Microsoft Entra ID P1 or P2 features, such as Conditional Access. At a minimum, deploy a Conditional Access policy that allows connectivity to Outlook for iOS and Android from mobile devices and an Intune app protection policy that ensures the collaboration experience is protected.

For more information about configuring Microsoft Outlook, see:

- [Manage messaging collaboration access by using Outlook for iOS and Android with Microsoft Intune](../app-management/configuration/configure-outlook)

### Configure Microsoft Edge

Microsoft Edge for iOS and Android is designed to enable users to browse the web and supports multiple identities. Users can add a work account, as well as a personal account, for browsing. There's complete separation between the two identities, which is like what other Microsoft mobile apps offer.

For more information about configuring Microsoft Edge, see:

- [Manage Microsoft Edge on iOS and Android with Intune](../app-management/configuration/configure-edge-ios-android)

### Configure VPN

Virtual private networks (VPN) allow users to access organization resources remotely, including from home, hotels, cafes, and more. In Microsoft Intune, you can configure VPN client apps on Android Enterprise devices using an app configuration policy. Then, deploy this policy with its VPN configuration to devices in your organization.

You can also create VPN policies that specific apps use. This feature is called *per-app VPN*. When the app is active, it can connect to the VPN and access resources through the VPN. When the app isn't active, the VPN isn't used.

For more information about configuring VPN, see:

- [Use a VPN and per-app VPN policy on Android Enterprise devices in Microsoft Intune](../app-management/configuration/configure-vpn-android)

## Protect apps using Intune

App protection policies are rules that ensure an organization's data stays safe or stays within a managed app. A policy can be a rule that the user must follow when they try to access or move *corporate* data, or a set of actions that the user can't do or that the app monitors when the user is inside the app. A managed app is an app that has app protection policies applied to it and that Intune can manage.

By using Mobile Application Management (MAM) app protection policies, you can manage and protect your organization's data in an application. Intune MAM can manage many productivity apps, such as the Office apps. See the official list of Microsoft Intune protected apps available for public use.

One of the primary ways that Intune provides mobile app security is through policies. By using app protection policies, you can:

- Use Microsoft Entra identity to isolate organization data from personal data. Personal information is isolated from organizational IT awareness. Data accessed by using organization credentials gets extra security protection.
- Help secure access on personal devices by restricting actions users can take with organizational data, such as copy-and-paste, save, and view.
- Create and deploy on devices that are enrolled in Intune, enrolled in another mobile device management (MDM) service, or not enrolled in any MDM service.

Note

App protection policies are designed to apply uniformly across a group of apps, such as applying a policy across all Office mobile apps.

Organizations can use app protection policies with and without MDM at the same time. For example, consider an employee who uses both a tablet issued by the company and their own personal phone. The company tablet is enrolled in MDM and protected by app protection policies, while their personal phone is protected by app protection policies only.

For more information about app protection in Intune, see the following articles:

- [App protection policies overview](../app-management/protection/overview)
- [How to create and assign app protection policies](../app-management/protection/create-policy)

### Levels of app protection

As more organizations implement mobile device strategies for accessing work or school data, protecting against data leakage becomes paramount. Intune's mobile application management solution for protecting against data leakage is app protection policies. App protection policies are rules that ensure an organization's data remains safe or contained in a managed app, regardless of whether the device is enrolled.

When you configure app protection policies, the different settings and options available allow you to customize the protection to your needs. Due to this flexibility, it might not be obvious which permutation of policy settings you need to implement a complete scenario. To help you prioritize client endpoint hardening endeavors, Microsoft introduced a new taxonomy for [security configurations in Windows](https://aka.ms/secconframework). Intune uses a similar taxonomy for its APP data protection framework for mobile app management.

The APP data protection configuration framework includes three configuration scenarios:

- Level 1 enterprise basic data protection. We recommend this configuration as the minimum data protection configuration for an enterprise device.
- Level 2 enterprise enhanced data protection. We recommend this configuration for devices where users access sensitive or confidential information. This configuration is applicable to most mobile users who access work or school data. Some of the controls can impact user experience.
- Level 3 enterprise high data protection. We recommend this configuration for devices run by an organization with a larger or more sophisticated security team, or for specific users or groups who are at uniquely high risk. Users at uniquely high risk are those who handle highly sensitive data where unauthorized disclosure causes considerable material loss to the organization. An organization likely to be targeted by well-funded and sophisticated adversaries should consider this configuration.

#### Basic app protection (level 1)

Basic app protection in Intune (level 1) is the minimum data protection configuration for an enterprise mobile device. This configuration replaces the need for basic Exchange Online device access policies by requiring a PIN to access work or school data, encrypting the work or school account data, and providing the capability to selectively wipe the school or work data. Unlike Exchange Online device access policies, the App Protection Policy settings apply to all the apps selected in the policy, thereby ensuring data access is protected beyond mobile messaging scenarios.

The policies in level 1 enforce a reasonable data access level while minimizing the impact to users and mirror the default data protection and access requirements settings when creating an App Protection Policy within Microsoft Intune.

For specific data protection, access requirements, and conditional launch settings for basic app protection, see:

- [Level 1 enterprise basic data protection](../app-management/protection/data-protection-framework#level-1-enterprise-basic-data-protection)

#### Enhanced app protection (level 2)

Enhanced app protection in Intune (level 2) is the data protection configuration recommended as a standard for devices where users access more sensitive information. These devices are a natural target in enterprises today. These recommendations don't assume a large staff of highly skilled security practitioners, and therefore should be accessible to most enterprise organizations. This configuration expands upon the configuration in Level 1 by restricting data transfer scenarios and by requiring a minimum operating system version.

The policy settings enforced in level 2 include all the policy settings recommended for level 1 but only list those settings that you added or changed to implement more controls and a more sophisticated configuration than level 1. While these settings might have a slightly higher impact to users or to applications, they enforce a level of data protection more commensurate with the risks facing users with access to sensitive information on mobile devices.

For specific data protection and conditional launch settings for enhanced app protection, see:

- [Level 2 enterprise enhanced data protection](../app-management/protection/data-protection-framework#level-2-enterprise-enhanced-data-protection)

#### High app protection (level 3)

High app protection for Intune (level 3) is the data protection configuration recommended as a standard for organizations with large and sophisticated security organizations, or for specific users and groups who are uniquely targeted by adversaries. Such organizations are typically targeted by well-funded and sophisticated adversaries, and as such merit the additional constraints and controls described. This configuration expands upon the configuration in Level 2 by restricting additional data transfer scenarios, increasing the complexity of the PIN configuration, and adding mobile threat detection.

The policy settings enforced in level 3 include all the policy settings recommended for level 2 but only list those settings that you added or changed to implement more controls and a more sophisticated configuration than level 2. These policy settings can have a potentially significant impact to users or to applications, enforcing a level of security commensurate with the risks facing targeted organizations.

For specific data protection, access requirements, and conditional launch settings for basic app protection, see:

- [Level 3 enterprise high data protection](../app-management/protection/data-protection-framework#level-3-enterprise-high-data-protection)

### Protect Exchange Online email on managed devices

You can use device compliance policies with Conditional Access to make sure that your organization's devices can access Exchange Online email only if they're managed by Intune and using an approved email app. You can create an Intune device compliance policy to set the conditions that a device must meet to be considered compliant.

You can also create a Microsoft Entra Conditional Access policy that requires devices to enroll in Intune, comply with Intune policies, and use the approved Outlook mobile app to access Exchange Online email.

For more information about protecting Exchange Online, see:

- [Tutorial: Protect Exchange Online email on managed devices](../solutions/tutorials/protect-email-enrolled-devices)

### End-user requirements to use app protection policies

To use app protection policies on apps managed by Intune, end users must meet the following requirements:

- The end user must have a Microsoft Entra account. See [Add users and give administrative permission to Intune](tenant-administration/add-users).
- The end user must have a license for Microsoft Intune assigned to their Microsoft Entra account. See [Manage Intune licenses](assign-licenses).
- The end user must belong to a security group that an app protection policy targets. The same app protection policy must target the specific app the user is using. Create and deploy app protection policies in the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431). Create security groups in the [Microsoft 365 admin center](https://admin.microsoft.com).
- The end user must sign in to the app using their Microsoft Entra account.

## Follow the minimum recommended baseline policies

This article is part of a five-step series that describes how to deploy Microsoft Intune. The series includes the following articles, in order:

1. [Set up Microsoft Intune](deploy-setup-step-1)
2. 🡺 **Add, configure, and protect apps** (this article)
3. [Plan for compliance policies](deploy-compliance-step-3)
4. [Configure device features](deploy-configuration-step-4)
5. [Enroll devices](../device-enrollment/enroll-devices)