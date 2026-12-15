---
title: SetSequence Method - Configuration Manager | Microsoft Learn
description: The SetSequence Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the task sequence package with the specified task sequence.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/osd/setsequence-method-in-class-sms_tasksequencepackage
platformId: 2243c872-1e4c-f5cb-0a2e-e321b92f67e2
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
document_id: ed15a70b-31b0-70e8-ec36-b2796a786c64
document_version_independent_id: c309ecbb-aa43-4a40-d6fc-c914629811e6
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/osd/setsequence-method-in-class-sms_tasksequencepackage.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/osd/setsequence-method-in-class-sms_tasksequencepackage
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/osd/setsequence-method-in-class-sms_tasksequencepackage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/osd/setsequence-method-in-class-sms_tasksequencepackage.md
---

# SetSequence Method - Configuration Manager

The `SetSequence` Windows Management Instrumentation (WMI) class method, in Configuration Manager, updates the task sequence package with the specified task sequence.

The following syntax is simplified from Managed Object Format (MOF) code and defines the method.

## Syntax

```
SInt32 SetSequence(
      SMS_TaskSequencePackage TaskSequencePackage,
      SMS_TaskSequence TaskSequence,
      String SavedTaskSequencePackagePath
);
```

#### Parameters

`TaskSequencePackage` Data type: `SMS_TaskSequencePackage`

Qualifiers: [in]

The package that the task sequence `TaskSequence` is added to. See [SMS_TaskSequencePackage Server WMI Class](sms_tasksequencepackage-server-wmi-class).

`TaskSequence` Data type: `SMS_TaskSequence`

Qualifiers: [in]

The [SMS_TaskSequence Server WMI Class](sms_tasksequence-server-wmi-class) object that represents the task sequence that is added to `TaskSequencePackage`.

`SavedTaskSequencePackagePath` Data type: `String`

Qualifiers: [out]

The relative WMI object path for the updated task sequence package.

## Return Values

An `SInt32` data type that is 0 to indicate success or non-zero to indicate failure.

For information about handling returned errors, see [About Configuration Manager Errors](../../core/understand/about-configuration-manager-errors).

## Remarks

`SetSequence` is used to associate a task sequence ([SMS_TaskSequence Server WMI Class](sms_tasksequence-server-wmi-class)) with a task sequence package.

This method also updates other properties of the task sequence package, for example, package references and task sequence type, based on the specified task sequence.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../core/reqs/server-development-requirements).