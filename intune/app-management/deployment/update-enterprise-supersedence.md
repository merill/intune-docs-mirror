---
title: Guided Update Supersedence for Enterprise App Management - Microsoft Intune | Microsoft Learn
description: Learn how to update an Enterprise App Catalog app using supersedence with Microsoft Intune.
canonicalUrl: https://learn.microsoft.com/en-us/intune/app-management/deployment/update-enterprise-supersedence
platformId: a3414d05-c576-a7f2-69ea-20327bb2bf71
locale: en-us
uhfHeaderId: MSDocsHeader-Intune
page_type: conceptual
author: nicolezhao-msftdocs
ms.author: nicolezhao
breadcrumb_path: /intune/breadcrumb/toc.json
feedback_system: Standard
ms.service: microsoft-intune
ms.collection:
- M365-identity-device-management
- FocusArea_Apps_EAM
ms.subservice: apps
ms.date: 2025-11-06T00:00:00Z
ms.topic: how-to
ms.custom: ''
document_id: 34d8a83f-8e3b-3f0f-d911-a5b6275915d9
document_version_independent_id: 34d8a83f-8e3b-3f0f-d911-a5b6275915d9
original_content_git_url: https://github.com/MicrosoftDocs/memdocs-pr/blob/live/intune/app-management/deployment/update-enterprise-supersedence.md
site_name: Docs
depot_name: MSDN.memdocs
schema: Conceptual
toc_rel: ../../toc.json
pdf_url_template: https://learn.microsoft.com/pdfstore/en-us/MSDN.memdocs/{branchName}{pdfName}
feedback_product_url: ''
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: app-management/deployment/update-enterprise-supersedence
moniker_range_name: ''
source_path: intune/app-management/deployment/update-enterprise-supersedence.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/memdocs/blob/main/intune/app-management/deployment/update-enterprise-supersedence.md
---

# Guided Update Supersedence for Enterprise App Management - Microsoft Intune

Guided update supersedence for Enterprise App Management allows you to check for updates of Windows (Win32) Enterprise App Catalog apps. You can view an available update for the app and select the option to create a new app with a supersedence relationship for the app it’s updating. Prepopulated attributes are provided when creating the new app.

## View available updates

In the **Overview** pane for a selected Enterprise App Catalog app, you can view the available updates by selecting the tile **Enterprise App Catalog apps with available updates**.

Note

Microsoft has established Service Level Objectives (SLOs) for app update availability. Most app updates are available within 24 hours of vendor release, while those requiring manual validation typically become available within seven days. For details, see [Enterprise App Management overview](enterprise-app-management).

The **Enterprise App Catalog apps with updates** pane provides a list of Enterprise App Catalog apps that can be updated. This list provides the following app details:

- **App name**: - The name of the app.
- **Publisher**: - The publisher of the app.
- **Provisioned version**: - The currently installed app version.
- **Latest available version**: - The new version that is available.

[![Screenshot the Enterprise App Catalog app list with available updates.](media/update-enterprise-supersedence/apps-eam-supersedence-02.png)](media/update-enterprise-supersedence/apps-eam-supersedence-02.png#lightbox)

## Update an Enterprise App Catalog app

1. To update an Enterprise App Catalog app, select the *app name* to display additional options.

    You can update a specific app. This option allows you to update the app with a newer app version. Intune uses information from the Enterprise App Catalog to define properties and settings. You can review and define custom settings as needed. You should consider downloading and exporting the properties of the app before updated.

    Superseding an app creates a new app with the latest app package and sets up the supersedence relationship. Some settings, such as scope tags and assignments won't be copied to the new app.
2. Select the **Update** option for the specific app. The **Update application** pane is displayed.

    [![Screenshot an Enterprise App Catalog app list the supersedence option.](media/update-enterprise-supersedence/apps-eam-supersedence-04.png)](media/update-enterprise-supersedence/apps-eam-supersedence-04.png#lightbox)
3. Select **Supersede app**.
4. Select your app **Assignments**, then **Review + create** the superseded app.