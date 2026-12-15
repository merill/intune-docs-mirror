---
title: CheckPackageShareForTaskSequenceDeployment Method - Configuration Manager | Microsoft Learn
description: Learn how to use the Configuration Manager with the CheckPackageShareForTaskSequenceDeployment Windows Management Instrumentation (WMI) class method to verify that the package share type meets the requirements of a task sequence deployment.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/checkpackagesharefortasksequencedeployment-method-in-class-sms_package
platformId: eb893cd6-ad2b-4236-16cc-e2595e58dca5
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
ms.topic: reference
ms.collection: tier3
document_id: 94e0dd58-555f-8a10-23d4-e3bf9a51d4f0
document_version_independent_id: cf40203e-e6c2-7dab-77fa-7e430a90bb34
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/checkpackagesharefortasksequencedeployment-method-in-class-sms_package.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/checkpackagesharefortasksequencedeployment-method-in-class-sms_package
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/checkpackagesharefortasksequencedeployment-method-in-class-sms_package.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/checkpackagesharefortasksequencedeployment-method-in-class-sms_package.md
---

# CheckPackageShareForTaskSequenceDeployment Method - Configuration Manager

The `CheckPackageShareForTaskSequenceDeployment` Windows Management Instrumentation (WMI) class method in Configuration Manager that checks whether the package share type meets the requirements of a task sequence deployment.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
uint32 CheckPackageShareForTaskSequenceDeployment
{
    [IN]    String PackageID
    [OUT]   Boolean IsValid
    [OUT]   String InvalidTaskSequenceDeploymentIDs[]
    [OUT]   String InvalidTaskSequenceDeploymentNames[]
};
```

## Parameters

`PackageID` Data type: `String`

Qualifiers: [id("0"), in]

Package identifier.

`IsValid` Data type: `Boolean`

Qualifiers: [id("1"), out]

`true` if the package is valid for task sequence use. `false` if the package is invalid for task sequence use. If the package is referred to by a run-from-net deployment, the package must be available as a share on a distribution point.

`InvalidTaskSequenceDeploymentIDs` Data type: `String` Array

Qualifiers: [id("2"), out]

Identifiers of task sequence deployments that are invalid because this package isn't valid for task sequence use.

`InvalidTaskSequenceDeploymentNames` Data type: `String Array`

Qualifiers: [id("3"), out]

Names of task sequence deployments that are invalid because this package isn't valid for task sequence use.

## Remarks

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).