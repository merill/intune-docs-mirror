---
title: SMS Provider Fundamentals - Configuration Manager | Microsoft Learn
description: Use the SMS Provider to access and modify Configuration Manager data. It is a WMI provider that can be accessed through either WMI or managed classes.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/core/understand/sms-provider-fundamentals
platformId: 76c8e996-6aac-0de2-3c21-1c979af645de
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
ms.topic: article
ms.collection: tier3
document_id: 51e06fda-d037-b661-c079-c82dfc0d9586
document_version_independent_id: 49615e49-1448-a011-c2c9-02ed64e92ff5
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/core/understand/sms-provider-fundamentals.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/core/understand/sms-provider-fundamentals
moniker_range_name: ''
source_path: intune/configmgr/develop/core/understand/sms-provider-fundamentals.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/core/understand/sms-provider-fundamentals.md
---

# SMS Provider Fundamentals - Configuration Manager

You use the SMS Provider to access and modify Configuration Manager data. The SMS Provider is a Windows Management Instrumentation (WMI) provider that can be accessed through either WMI or managed classes.

## WMI Architecture

WMI is designed to function as a middle layer, by serving as a standard interface between management applications and the systems that they manage.

### WMI Object Model

Management applications and scripts work with WMI through the WMI Object Model. The object model defines the programming interface to WMI.

For more information about WMI, see [Windows Management Instrumentation](/en-us/windows/win32/wmisdk/wmi-start-page).

The main elements of the WMI Object Model are shown in the following table:

| Element | Description |
| --- | --- |
| Locator | Used to locate a WMI Service that is running on a local or remote computer. |
| Service object | Represents an actual connection to a WMI provider. This is the main point of contact to WMI programs. |
| Objects | A managed object is a logical or physical enterprise component, such as a hard drive, network adapter, database system, operating system, process, or service. A managed object communicates with WMI through a WMI provider. |
| Events | Used to track changes to WMI objects at run time. Events can be captured as objects and then manipulated in the same ways that any other objects, except that they cannot be changed or saved in WMI. |
| Properties | Supplies descriptive or operational information about an object. For example, a `Win32_DiskDrive` object includes a property called `InterfaceType`, which might have the value of IDE for your C: drive. Properties can also be set to particular values, if the property is changeable. Setting `InterfaceType` to SCSI is not appropriate, because the only way to change the actual interface type is to replace the controller card. However, you can set a share name to a different value. |
| Methods | Actions that you can execute on objects. For example, a `Win32_Directory` object includes a method called `Compress()` that allows the contents of a folder to be compressed in the same way as compressing the contents by using the Windows graphical user interface. |
| Qualifiers | Characteristics of objects, properties, and methods. For example, a qualifier for a property might indicate that it is read-only, or it might list the allowable values for the property. A qualifier for an object might be that it is read-only. |

## Schema

WMI objects are described by classes, providing definitions of their properties, attributes, and other information. These classes are organized into an inheritance hierarchy supporting object associations and grouped by areas of interest, such as networking, applications, and systems. Each area of interest represents a schema, which is a subset of the information that is available about the managed environment.

For more information, see the [Schema overview](configuration-manager-schema-overview).

For information about accessing the SMS Provider using WMI, see [WMI Configuration Manager Provider Fundamentals](wmi-configuration-manager-provider-fundamentals)

## WMI and .NET Framework applications

Configuration Manager has a .NET Framework library, Microsoft.ConfigurationManager.ManagementProvider, that wraps WMI and allows you to write managed applications.

For information about accessing the SMS Provider by using .NET Framework, see [.NET Managed Configuration Manager Provider Fundamentals](managed-sms-provider-fundamentals-in-configuration-manager)

You can also use the .NET Framework WMI management namespace System.Management, but this does not provide any Configuration Manager-specific interfaces. It is, however, the recommended way to use managed code on a Configuration Manager client.