---
title: SMS_MigrationDashboard Class - Configuration Manager | Microsoft Learn
description: Learn how to represent the migration feature dashboard using SMS_MigrationDashboard class in Configuration Manager.
canonicalUrl: https://learn.microsoft.com/en-us/intune/configmgr/develop/reference/core/migration/sms_migrationdashboard-server-wmi-class
platformId: 9e0ae6d2-c3ed-4363-911a-eb1ab8b555d9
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
document_id: 2926a673-e269-7052-2b3c-f687f348b4ee
document_version_independent_id: 23cfb4df-4596-e676-e04a-0945446a0079
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/configmgr/develop/reference/core/migration/sms_migrationdashboard-server-wmi-class.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configmgr/develop/reference/core/migration/sms_migrationdashboard-server-wmi-class
moniker_range_name: ''
source_path: intune/configmgr/develop/reference/core/migration/sms_migrationdashboard-server-wmi-class.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/configmgr/develop/reference/core/migration/sms_migrationdashboard-server-wmi-class.md
---

# SMS_MigrationDashboard Class - Configuration Manager

The `SMS_MigrationDashboard` Windows Management Instrumentation (WMI) class is an SMS Provider server class, in Configuration Manager, that represents the migration feature dashboard.

The following syntax is simplified from Managed Object Format (MOF) code and includes all inherited properties.

## Syntax

```
Class SMS_MigrationDashboard : SMS_BaseClass
{
    DateTime ClientMigrationLastUpdated;
    DateTime JobStatisticsLastUpdated;
    DateTime LastSuccessfulSynced;
    UInt32 NumOfDestinationSites;
    UInt32 NumOfJobCompleted;
    UInt32 NumOfJobFailed;
    UInt32 NumOfJobInProgress;
    UInt32 NumOfSourceSiteClients;
    UInt32 NumOfSourceSiteClientsExcluded;
    UInt32 NumOfSourceSiteClientsMigrated;
    UInt32 NumOfSourceSiteClientsRemaining;
    UInt32 NumOfSourceSiteObjects;
    UInt32 NumOfSourceSiteObjectsExcluded;
    UInt32 NumOfSourceSiteObjectsMigrated;
    UInt32 NumOfSourceSiteObjectsRemaining;
    UInt32 NumOfSourceSites;
    DateTime ObjectMigrationLastUpdated;
    String SourceCentralSiteFQDN;
    String Version;
};
```

## Methods

The `SMS_MigrationDashboard` class does not define any methods.

## Properties

`ClientMigrationLastUpdated` Data type: `DateTime`

Access type: Read-only

Qualifiers: none

The last time the migration monitored client status changed.

`JobStatisticsLastUpdated` Data type: `DateTime`

Access type: Read-only

Qualifiers: none

Last job statistics update time.

`LastSuccessfulSynced` Data type: `DateTime`

Access type: Read-only

Qualifiers: none

Last time that the data gathering process was performed successfully.

`NumOfDestinationSites` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Number of destination sites.

`NumOfJobCompleted` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Number of jobs completed.

`NumOfJobFailed` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Number of jobs failed.

`NumOfJobInProgress` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Number of jobs in progress.

`NumOfSourceSiteClients` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of clients in the source site hierarchy.

`NumOfSourceSiteClientsExcluded` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of clients excluded from the source site hierarchy.

`NumOfSourceSiteClientsMigrated` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of clients migrated from the source site hierarchy.

`NumOfSourceSiteClientsRemaining` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of clients remaining in the source site hierarchy.

`NumOfSourceSiteObjects` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of objects in the source site hierarchy.

`NumOfSourceSiteObjectsExcluded` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of objects excluded from the source site hierarchy.

`NumOfSourceSiteObjectsMigrated` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of objects migrated from the source site hierarchy.

`NumOfSourceSiteObjectsRemaining` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Total number of objects remaining in the source site hierarchy.

`NumOfSourceSites` Data type: `UInt32`

Access type: Read-only

Qualifiers: none

Number of source sites.

`ObjectMigrationLastUpdated` Data type: `DateTime`

Access type: Read-only

Qualifiers: none

Last object migration update time.

`SourceCentralSiteFQDN` Data type: `String`

Access type: Read-only

Qualifiers: [key]

Source central site FQDN.

`Version` Data type: `String`

Access type: Read-only

Qualifiers: None

The version of the source site.

This information applies to System Center 2012 Configuration Manager SP1 or later, and System Center 2012 R2 Configuration Manager or later.

## Remarks

You can use the migration feature dashboard to get the overall status of migration. For example, you can get the current active source hierarchy, how many objects got migrated, the last successful data gathering, and other status information.

## Requirements

## Runtime Requirements

For more information, see [Configuration Manager Server Runtime Requirements](../../../core/reqs/server-runtime-requirements).

## Development Requirements

For more information, see [Configuration Manager Server Development Requirements](../../../core/reqs/server-development-requirements).