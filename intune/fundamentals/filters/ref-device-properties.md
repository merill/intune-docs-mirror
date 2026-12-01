---
layout: Conceptual
title: Assignment filter properties and operators reference - Microsoft Intune | Microsoft Learn
canonicalUrl: https://learn.microsoft.com/en-us/intune/fundamentals/filters/ref-device-properties
author: wicale
ms.author: wicale
breadcrumb_path: /intune/breadcrumb/toc.json
uhfHeaderId: MSDocsHeader-Intune
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
ms.subservice: fundamentals
description: Reference guide for device and app properties, operators, and rule syntax when creating assignment filters in Microsoft Intune. Includes examples and supported values.
ms.date: 2026-09-23T00:00:00.0000000Z
ms.topic: reference
ms.reviewer: mattcall
locale: en-us
document_id: 182d5154-a9de-60dd-3467-645275b90534
document_version_independent_id: 182d5154-a9de-60dd-3467-645275b90534
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/fundamentals/filters/ref-device-properties.md
site_name: Docs
depot_name: MSDN.memdocs
page_type: conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: fundamentals/filters/ref-device-properties
moniker_range_name: 
monikers: []
item_type: Content
source_path: intune/fundamentals/filters/ref-device-properties.md
cmProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/a72e95ff-4b4f-4cc1-90c6-7dcba67ff05f
- https://authoring-docs-microsoft.poolparty.biz/devrel/e0ffb20c-01c6-407b-a9bd-29111652a1dc
- https://authoring-docs-microsoft.poolparty.biz/devrel/bcbcbad5-4208-4783-8035-8481272c98b8
spProducts:
- https://microsoft-devrel.poolparty.biz/DevRelOfferingOntology/24dc3ccd-591a-4415-a1fe-8759afafcb12
- https://authoring-docs-microsoft.poolparty.biz/devrel/3904bce4-d817-48cf-85fd-b6146fca83b7
- https://authoring-docs-microsoft.poolparty.biz/devrel/43b2e5aa-8a6d-4de2-a252-692232e5edc8
platformId: 0eae639b-f9fa-9d17-3b62-bae1120bb731
---

# Assignment filter properties and operators reference - Microsoft Intune | Microsoft Learn

[Assignment filters in Intune](overview) let you refine app and policy targeting based on device and app properties. This reference article describes the properties, operators, and rule syntax you can use when creating filters for managed devices and managed apps.

When you create an app, compliance policy, or configuration profile, you assign that app or policy to groups (users or devices). Assignment filters allow you to narrow the scope of your assignments based on specific criteria.

You can use assignment filters on **managed devices** (devices enrolled in Intune) and **managed apps** (apps managed by Intune). When creating a filter, you specify properties like device manufacturer, OS version, or enrollment profile, and use operators to build rule expressions, like `startsWith` and `contains`.

This article provides a complete reference for managed device properties, managed app properties, and supported operators you can use in your assignment filters, and includes practical examples.

Important

Android device administrator (DA) management is deprecated. It's no longer available for devices with access to Google Mobile Services (GMS). If you currently use DA management, we recommend switching to another Android management option.

Support and help documentation remain available for some Android 15 and earlier devices without GMS. For more information, see [Ending support for Android device administrator on GMS devices](https://techcommunity.microsoft.com/t5/intune-customer-success/microsoft-intune-ending-support-for-android-device-administrator/ba-p/3915443).

## Available properties

You can use assignment filters on **managed devices** (devices enrolled in Intune) and **managed apps** (apps managed by Intune). This section lists the available properties.

# [Managed device properties](#tab/managed-device)
You can use the following device properties in your managed device filter rules:

- **`cpuArchitecture` (CPU Architecture)**: Create a filter rule based on the Intune device CPU architecture property.

    For Windows, your options are (with `-eq`, `-ne`, `-in`, `-notIn` operators):

    - amd64
    - x86
    - arm64
    - unknown

    For macOS, your options are (with `-eq`, `-ne`, `-in`, `-notIn` operators):

    - x64
    - arm64
    - unknown

    Examples:

    - `(device.cpuArchitecture -eq "arm64")`
    - `(device.cpuArchitecture -in ["x64", "arm64"])`
    - `(device.cpuArchitecture -eq "unknown")`

    This property applies to:

    - macOS
    - Windows

    Note

    Currently, enrollment scenarios don't support the `cpuArchitecture` property. Support will be added in a future update (no ETA).
- **`deviceCategory` (Device Category)**: Create a filter rule based on the Intune device category property. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(device.deviceCategory -eq "Engineering devices")`
    - `(device.deviceCategory -contains "Engineering")`
    - `(device.model -startsWith "E")`

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows
- **`deviceManagementType` (Device Management Type)**: Create a filter rule based on the Intune device management type. Select from the following values using the `-eq` and `-ne` operators:

    | Value | Supported platforms |
    | --- | --- |
    | `Corporate-owned dedicated devices with Entra ID Shared mode` | Android |
    | `Corporate-owned dedicated devices without Entra ID Shared mode` | Android |
    | `Corporate-owned with work profile` | Android |
    | `Corporate-owned fully managed` | Android |
    | `Personally-owned work profile` | Android |
    | `AOSP user-associated devices` | Android |
    | `AOSP userless devices` | Android |

    Example:

    - `(app.deviceManagementType -eq "Corporate-owned dedicated devices without Entra ID Shared mode")`

    This property applies to:

    - Android Enterprise
    - Android (AOSP)
- **`deviceName` (Device Name)**: Create a filter rule based on the Intune device name property. Enter a string value for the device's full name (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(device.deviceName -eq "Scott's Device")`
    - `(device.deviceName -in ["Scott's device", "Sara's device"])`
    - `(device.deviceName -startsWith "S")`

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows
- **`deviceOwnership` (Ownership)**: Create a filter rule based on the device's ownership property in Intune. Select `Personal`, `Corporate`, or unknown values using the `-eq` and `-ne` operators.

    Example:

    - `(device.deviceOwnership -eq "Personal")`

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows
- **`deviceTrustType` (Microsoft Entra join type)**: Create a filter rule based on the device's Microsoft Entra join type. Choose between Azure AD joined, Azure AD registered, Hybrid Azure AD joined, or Unknown values (with `-eq`, `-ne`, `-in`, `-notIn` operators).

    Examples:

    - `(device.deviceTrustType -eq "Azure AD joined")`
    - `(device.deviceTrustType -ne "Azure AD registered")`
    - `(device.deviceTrustType -in ["Hybrid Azure AD joined","Azure AD joined"])`

    This property applies to:

    - Windows

    Note

    The `deviceTrustType` property exists in Microsoft Entra ID and Intune. The values in this Intune assignment filters article apply to Intune. They don't apply to Microsoft Entra ID.
- **`enrollmentProfileName` (Enrollment profile name)**: Create a filter rule based on the enrollment profile name. This property is applied to a device when the device enrolls. It's a string value created by you, and matches the Windows Autopilot, Apple Automated Device Enrollment (ADE), or Google enrollment profile applied to the device. To see your enrollment profile names, sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431), and go to **Devices** &gt; **Enroll devices**.

    Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(device.enrollmentProfileName -eq "DEP iPhones")`
    - `(device.enrollmentProfileName -startsWith "Autopilot Profile")`
    - `(device.enrollmentProfileName -ne $null)`

    This property applies to:

    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - Windows
- **`IsRooted` (Rooted or jailbroken)**: Create a filter rule based on the device's rooted (Android) or jailbroken (iOS/iPadOS) device property. Select `True`, `False`, or unknown values using the `-eq` and `-ne` operators.

    Example:

    - `(device.isRooted -eq "True")`

    This property applies to:

    - Android device administrator
    - Android Enterprise (Work profile only)
    - Android (AOSP)
    - iOS/iPadOS
- **`manufacturer` (Manufacturer)**: Create a filter rule based on the Intune device manufacturer property. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(device.manufacturer -eq "Microsoft")`
    - `(device.manufacturer -startsWith "Micro")`

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows
- **`model` (Model)**: Create a filter rule based on the Intune device model property. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    For iOS/iPadOS and macOS devices, use the model, not the product name. Only the model is recognized for Apple devices. For example, for iPhone 8 devices, enter the model as `iPhone 8`.

    Examples:

    - `(device.model -eq "Surface Book 3")`
    - `(device.model -in ["Surface Book 3", "Surface Book 2"])`
    - `(device.model -startsWith "Surface Book")`
    - `(device.model -startsWith "MacBookPro")`
    - `(device.model -startsWith "iPhone 8")`

    Note

    Older iPad Pro models use the double prime symbol (`"`) instead of inch. If you use full string value operators, this symbol can cause assignment filters to not evaluate correctly. For these models, use partial value operators to ensure that assignment filters evaluate the model as intended. For example, for `iPad Pro (12.9")(2nd generation)` model devices, you can use `(device.model -contains "iPad Pro 12.9")` and `(device.model -contains "(2nd generation)")`.

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows
- **`operatingSystemVersion` (Operating System Version)**: Create a filter rule based on the Intune device operating system (OS) version. Enter a version value (using `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` operators).

    Examples:

    - `(device.operatingSystemVersion -eq 14.2.1)`
    - `(device.operatingSystemVersion -gt 10.0.22000.1000)`
    - `(device.operatingSystemVersion -le 10.0.22631.3235)`

    For a list of supported operators, go to Supported operators for operatingSystemVersion (in this article).

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows
- **`osVersion` (OS Version)**: Create a filter rule based on the Intune device operating system (OS) version. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Tip

    The `osVersion` property is deprecated, use the `operatingSystemVersion` property instead. Existing assignment filters that use `osVersion` will continue to work. The `osVersion` property will be removed in the future.

    Examples:

    - `(device.osVersion -eq "14.2.1")`
    - `(device.osVersion -in ["10.15.3 (19D2064)","10.14.2 (18C54)"])`
    - `(device.osVersion -startsWith "10.0.18362")`

    This property applies to:

    - Android device administrator
    - Android Enterprise
    - Android (AOSP)
    - iOS/iPadOS
    - macOS
    - Windows

    Note

    For Apple devices, the `OSversion` property doesn't include Apple's Security Patch Version (SPV) information. The SPV is the letter after the version number, like `14.1.2a`. When creating assignment filters for Apple devices, don't include the SPV in the `OSversion` rule syntax.
- **`operatingSystemSKU` (Operating System SKU)**: Create a filter rule based on the device's Windows OS SKU. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(device.operatingSystemSKU -eq "Enterprise")`
    - `(device.operatingSystemSKU -in ["Enterprise", "EnterpriseS", "EnterpriseN", "EnterpriseEval"])`
    - `(device.operatingSystemSKU -startsWith "Enterprise")`

    You can use the following supported values for the **Operating System SKU** property. The [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431) doesn't show the SKU names. So, be sure to use the supported values in the following table:

    | Supported value | OS SKU definition |
    | --- | --- |
    | **BusinessN** | Windows 10/11 Professional N (49) |
    | **CloudEdition** | CloudEdition (Windows 11 SE (203)) |
    | **CloudEditionN** | CloudEditionN (Windows 11 SE N (202)) |
    | **Core** | Windows 10/11 Home (10/111) |
    | **CoreCountrySpecific** | Windows 10/11 Home China (99) |
    | **CoreN** | Windows 10/11 Home N (98) |
    | **CoreSingleLanguage** | Windows 10/11 Home single language (100) |
    | **Education** | Windows 10/11 Education (121) |
    | **EducationN** | Windows 10/11 Education (122) |
    | **Enterprise** | Windows 10/11 Enterprise (4) |
    | **EnterpriseEval** | Windows 10/11 Enterprise Evaluation (72) |
    | **EnterpriseG** | Windows 10/11 Enterprise G (171) |
    | **EnterpriseGN** | Windows 10/11 Enterprise G N (172) |
    | **EnterpriseN** | Windows 10/11 Enterprise N (27) |
    | **EnterpriseNEval** | Windows 10/11 Enterprise N Evaluation (84) |
    | **EnterpriseS** | Windows 10 Enterprise LTSC (125) |
    | **EnterpriseSEval** | Windows 10 Enterprise LTSC Evaluation (129) |
    | **EnterpriseSN** | Windows 10 Enterprise LTSC N (126) |
    | **Holographic** | Windows 10 Holographic (136) |
    | **IoTUAP** | Windows 10 IoT Core (123) |
    | **IoTUAPCommercial** | Windows 10 IoT Core Commercial (131) |
    | **IoTEnterprise** | Windows 10/11 IoT Enterprise (188) |
    | **PPIPro** | Windows 10 TeamOS (119) |
    | **Professional** | Windows 10/11 Professional (48) |
    | **ProfessionalEducation** | Windows 10/11 Professional Education (164) |
    | **ProfessionalEducationN** | Windows 10/11 Professional Education N (165) |
    | **ProfessionalWorkstation** | Windows 10/11 Professional for workstation (161) |
    | **ProfessionalN** | Windows 10/11 Professional for workstation N (162) |
    | **ProfessionalSingleLanguage** | Windows 10/11 Professional Single Language (138) |
    | **ServerDatacenter** | Windows Server Datacenter (8) |
    | **ServerDatacenterEval** | Windows Server Datacenter (evaluation installation) (80) |
    | **ServerRdsh** | Windows 10/11 Enterprise multi-session (175) |
    | **ServerStandard** | Windows Server Standard (7) |
    | **ServerStandardEval** | Windows Server Standard (evaluation installation) (79) |
    | **ServerTurbine** | Windows Server Datacenter: Azure Edition (407) |

    This property applies to:

    - Windows

Note

- In Windows PowerShell, use the `Get-WmiObject -Class Win32_OperatingSystem |select operatingsystemSKU` command on a Windows device to return the SKU number.
- On October 14, 2025, [Windows 10 reached end of support](/en-us/lifecycle/announcements/windows-10-end-of-support) and won't receive quality and feature updates. Windows 10 is an **allowed** version in Intune. Devices running this version can still enroll in Intune and use eligible features, but functionality won't be guaranteed and can vary.

# [Managed app properties](#tab/managed-app)
You can use the following app properties in your managed app filter rules:

- **`appVersion` (App Version)**: Create a filter rule based on the client reported application version. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(app.appVersion -eq "14.2.1")`
    - `(app.appVersion -in ["10.15.3","10.14.2"])`
    - `(app.appVersion -startsWith "10.0")`

    This property applies to:

    - Android
    - iOS/iPadOS
    - Windows
- **`deviceManagementType` (Device Management Type)**: Create a filter rule based on the Intune device management type. Select from the following values using the `-eq` and `-ne` operators:

    | Value | Supported platforms |
    | --- | --- |
    | `Unmanaged` | Android iOS/iPadOS |
    | `Android device administrator` | Android |
    | `AOSP userless devices` | Android |
    | `AOSP user-associated devices` | Android |
    | `Corporate-owned dedicated devices with Entra ID Shared mode` | Android |
    | `Corporate-owned dedicated devices without Entra ID Shared mode` | Android |
    | `Corporate-owned with work profile` | Android |
    | `Corporate-owned fully managed` | Android |
    | `Personally-owned work profile` | Android |
    | `Android Enterprise` (being replaced) | Android |
    | `Automated Device Enrollment user-associated devices` | iOS/iPadOS |
    | `Automated Device Enrollment userless devices` | iOS/iPadOS |
    | `Account Driven User Enrollment` | iOS/iPadOS |
    | `Device Enrollment with Company Portal and Web Enrollment` | iOS/iPadOS |
    | `Managed` (being replaced) | iOS/iPadOS |

    Example:

    - `(app.deviceManagementType -eq "Unmanaged")`
    - `(app.deviceManagementType -eq "Corporate-owned dedicated devices without Entra ID Shared mode")`
    - `(app.deviceManagementType -ne "Android device administrator")`

    This property applies to:

    - Android
    - iOS/iPadOS

    **What you need to know**:

    - This feature is rolling out slowly and should be available for all customers by late March 2026.
    - The `Managed` for iOS/iPadOS and the `Android Enterprise` values are being replaced and will be removed in a future update (no ETA). If you have existing assignment filters that use these values, they're automatically mapped to the other values for that platform:

        | Legacy value | New mapped value |
        | --- | --- |
        | Android Enterprise | - Corporate-owned dedicated devices with Entra ID Shared mode- Corporate-owned dedicated devices without Entra ID Shared mode- Corporate-owned with work profile- Corporate-owned fully managed- Personally-owned work profile |
        | Managed | - Automated Device Enrollment user-associated devices- Automated Device Enrollment userless devices- Account Driven User Enrollment- Device Enrollment with Company Portal and Web Enrollment |
    - For the automatic mapping to work correctly, devices must be registered with Microsoft Entra and have a Microsoft Entra Device ID. If the devices don't meet these requirements, the app assignment filters won't match to the more granular management types. You can use an Intune [app configuration policy](../../app-management/configuration/configure-managed-apps#add-an-app-configuration-policy-for-managed-apps-on-iosipados-and-android-devices) to force Microsoft Entra device registration with the `com.microsoft.intune.mam.IntuneMAMOnly.RequireAADRegistration=Enabled` key.
    - If the device is MDM-managed by a third-party or partner service, the managed app assignment filters won't match to the more granular management types.
- **`deviceManufacturer` (Manufacturer)**: Create a filter rule based on the client reported device manufacturer. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(app.deviceManufacturer -eq "Microsoft")`
    - `(app.deviceManufacturer -startsWith "Micro")`

    This property applies to:

    - Android
    - iOS/iPadOS
    - Windows
- **`deviceModel` (Model)**: Create a filter rule based on the client reported device model. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Examples:

    - `(app.deviceModel -eq "Surface Duo")`
    - `(app.deviceModel -in ["Surface Duo", "Surface Duo 2"])`
    - `(app.deviceModel -startsWith "Surface Duo")`
    - `(app.deviceModel -startsWith "RealityDevice")`

    This property applies to:

    - Android
    - iOS/iPadOS/visionOS
    - Windows

    Note

    The `app.deviceModel -startsWith "RealityDevice"` property is in preview and is only supported on the Microsoft Teams app. If your app protection policy is targeted to the iOS/iPadOS platform, it also applies to visionOS. However, when targeting specific conditional launch settings to visionOS, like **Min/Max OS version** or **Min app version**, you can use the app property `app.deviceModel -startsWith "RealityDevice"` in your managed app filter rules.
- **`operatingSystemVersion` (Operating System Version)**: Create a filter rule based on the Intune device operating system (OS) version. Enter a version value (using `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` operators).

    Examples:

    - `(app.operatingSystemVersion -eq 14.2.1)`
    - `(app.operatingSystemVersion -gt 10.0.22000.1000)`
    - `(app.operatingSystemVersion -le 10.0.22631.3235)`

    For a list of supported operators, go to Supported operators for operatingSystemVersion (in this article).

    This property applies to:

    - Android
    - iOS/iPadOS
    - Windows
- **`osVersion` (OS Version)**: Create a filter rule based on the client reported operating system (OS) version. Enter the full string value (using `-eq`, `-ne`, `-in`, `-notIn` operators), or partial value (using `-startswith`, `-contains`, `-notcontains` operators).

    Tip

    The `osVersion` property is deprecated. Use the `operatingSystemVersion` property instead. You can't create new assignment filters that use `osVersion`. Existing assignment filters that use `osVersion` continue to work.

    Examples:

    - `(app.osVersion -eq "14.2.1")`
    - `(app.osVersion -in ["10.15.3","10.14.2"])`
    - `(app.osVersion -startsWith "10.0")`

    This property applies to:

    - Android
    - iOS/iPadOS
    - Windows

---

## Advanced rule editing

When you create a filter, you can manually create simple or complex rules in the rule syntax editor. You can also use common operators, such as `or`, `contains`, and more. The format is similar to Microsoft Entra dynamic groups: `([entity].[property name] [operation] [value])`.

### What you need to know

- The properties, operations, and values are case insensitive.
- Parentheses and nested parentheses are supported.
- You can use `Null` or `$Null` as a value with the `-Equals` and `-NotEquals` operators.
- Some advanced syntax options, such as nested parentheses, are only available in the rule syntax editor. If you use advanced expressions in the rule syntax editor, then the rule builder is disabled.

    For more information on the rule syntax editor and the rule builder, go to [Use filters when assigning your apps, policies, and profiles](overview)

### Supported operators

You can use the following operators in the rule syntax editor:

- **Or**: Use for all value types, especially when grouping simple rules.

    - **Allowed values**: `-or` | `or`
    - **Example**: `(device.manufacturer -eq "Samsung") or (device.model -contains "Galaxy Note")`
- **And**: Use for all value types, especially when grouping simple rules.

    - **Allowed values**: `-and` | `and`
    - **Example**: `(device.manufacturer -eq "Samsung") and (device.model -contains "Galaxy Note")`
- **Equals**: Use for all value types, including simple rules, strings, arrays, and more.

    - **Allowed values**: `-eq` | `eq`
    - **Example**: `(device.manufacturer -eq "Samsung") and (device.model -eq "Galaxy Note")`
- **NotEquals**: Use for all value types, including simple rules, strings, arrays, and more.

    - **Allowed values**: `-ne` | `ne`
    - **Example**: `(device.manufacturer -ne "Samsung") or (device.model -ne "Galaxy Note")`
- **StartsWith**: Use for string value types.

    - **Allowed values**: `-startsWith` | `startsWith`
    - **Example**: `(device.manufacturer -startsWith "Sams")`
- **In**: Use for array value types, such as `["1", "2"]`.

    - **Allowed values**: `-in` | `in`
    - **Example**: `(device.manufacturer -in ["Samsung","Lenovo","Microsoft"])`
- **NotIn**: Use for array value types, such as `["1", "2"]`.

    - **Allowed values**: `-notIn` | `notIn`
    - **Example**: `(device.manufacturer -notIn ["Samsung","Lenovo","Microsoft"])`
- **Contains**: Use for string value types.

    - **Allowed values**: `-contains` | `contains`
    - **Example**: `(device.manufacturer -contains "Samsung")`
- **NotContains**: Use for string value types.

    - **Allowed values**: `-notContains` | `notContains`
    - **Example**: `(device.manufacturer -notContains "Samsung")`

#### Supported operators for operatingSystemVersion

When you use the `operatingSystemVersion (Operating System Version)` property, you can use the following operators in the rule syntax editor:

- **Equals**: Use for all value types, including simple rules, strings, arrays, and more.

    - **Allowed values**: `-eq` | `eq`
    - **Example**: `(device.operatingSystemVersion -eq "10.0.22000.1000")`
- **NotEquals**: Use for all value types, including simple rules, strings, arrays, and more.

    - **Allowed values**: `-ne` | `ne`
    - **Example**: `(device.operatingSystemVersion -ne "10.0.22000.1000")`
- **GreaterThan**: Use for version value types.

    - **Allowed values**: `-gt` | `gt`
    - **Example**: `(device.operatingSystemVersion -gt 10.0.22000.1000)`
- **LessThan**: Use for version value types.

    - **Allowed values**: `-lt` | `lt`
    - **Example**: `(device.operatingSystemVersion -lt 10.0.22000.1000)`
- **GreaterThanOrEquals**: Use for version value types.

    - **Allowed values**: `-ge` | `ge`
    - **Example**: `(device.operatingSystemVersion -ge 10.0.22000.1000)`
- **LessThanOrEquals**: Use for version value types.

    - **Allowed values**: `-le` | `le`
    - **Example**: `(device.operatingSystemVersion -le 10.0.22000.1000)`