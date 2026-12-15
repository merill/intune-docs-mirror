---
title: DDRWrite - Configuration Manager | Microsoft Learn
description: The`DDRWrite function, in Configuration Manager, writes the data discovery records (DDRs) to a file.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/servers/configure/ddrwrite
platformId: cd3c9ebb-1142-4890-7f5f-5726cb993e83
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
document_id: 6357bba4-6cad-ef43-ce2e-b42a8dbd37d0
document_version_independent_id: e044168a-1fb9-751f-dee5-f825f083b861
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/servers/configure/ddrwrite.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/servers/configure/ddrwrite
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/servers/configure/ddrwrite.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/servers/configure/ddrwrite.md
---

# DDRWrite - Configuration Manager

The `DDRWrite` function, in Configuration Manager, writes the data discovery records (DDRs) to a file.

## Syntax

```
[IDL]
HRESULT DDRWrite();
```

#### Parameters

`FileName` Valid Universal Naming Convention (UNC) file name. Use the .ddr file name extension when you specify the file name.

## Return Values

If the function succeeds, the return value is S\_OK.

If the [DDRNew](ddrnew) function hasn't been called or a file error occurs, the return value is S\_FALSE.

## Remarks

Calling `DDRWrite` completes the DDR and writes the record to a binary file. The DDR must be copied to the Data Discovery Manager (DDM) inbox on the site server at a later time (SMS\Inboxes\Auth\Ddm.box).

## Requirements

## Runtime Requirements

smsrsgenctl.dll

smsrsgen.dll

For more information, see [Configuration Manager Server Runtime Requirements](../../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../../core/reqs/server-development-requirements).