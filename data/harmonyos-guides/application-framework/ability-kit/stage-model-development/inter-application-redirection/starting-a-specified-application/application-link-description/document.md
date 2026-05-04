# Application Link Description

#### Description of uris

**uris** declared in [skills](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#skills) of the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) contains the following fields.

-   **scheme**: scheme name, for example, **http**, **https**, **file**, and **ftp**. Custom values are also supported.
    
-   **host**: domain name or IP address, for example, developer.huawei.com or 127.0.0.1.
    
-   **port**: port number, for example, 80 in developer.huawei.com:80.
    
-   **path**: directory or file path on the DNS. It is valid only when the scheme exists. The **path** field does not support wildcards. If wildcards are required, use **pathRegex**.
    
-   **pathStartWith**: prefix of the directory or file path on the DNS. It is used for prefix matching.
    
-   **pathRegex**: regular expression of the directory or file path on the DNS. It is used for regular expression matching. It is valid only when the scheme exists.
    
-   [linkFeature](#description-of-linkfeature): application's function type (such as file opening, sharing, and navigation). The value is a string with a maximum of 127 bytes.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/wU6WywtRRlKNo61HhhccPg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=602AD6365406713C649C178CE65B8C6A44BE023148497FC7E52D4A8A9B8D3B37)

-   When an application page is opened using a browser, the browser automatically converts uppercase letters in **scheme** and **host** in **uris** to lowercase letters, causing a failure to match the application. Therefore, it is recommended that **scheme** and **host** do not contain uppercase letters.
-   Do not add slashes (/) before and after the values of **path**, **pathStartWith**, and **pathRegex**. For example, for the application link https://developer.huawei.com/consumer/en/support, set **path** to consumer/en/support, **pathStartWith** to consumer/en, and **pathRegex** to ^consumer/en/support$.

## Basic URL Format

URIs can be expressed in different formats based on the available fields. Among them, **scheme** is mandatory. Other fields are valid only when **scheme** is configured.

-   Only **scheme** is configured: **scheme://**
    
-   The combination of **scheme** and **host** is configured: **scheme://host**
    
-   The combination of **scheme**, **host**, and **port** is configured: **scheme://host:port**
    
-   When **path**, **pathStartWith**, or **pathRegex** is configured, the formats are as follows.
    
    -   **Full path expression**: scheme://host:port/path
    -   **Prefix expression**: scheme://host:port/pathStartWith
    -   **Regular expression**: scheme://host:port/pathRegex

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/IE3_zWRlSZaqV27C3O_QTw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3985F29C0682E58197E6C3977E006EFA9D91CEB88713F9ABBA52C5BD3D607BB2)

-   The scheme of a third-party application cannot be the same as that of a system application. Otherwise, the third-party application cannot be started using the URI.
-   If multiple applications are configured with the same URLs, these applications will be matched during application redirection, and a dialog box will be displayed for users to select. For better user experience, you can use the **path** field to distinguish the application to start. For example, use **[https://www.example.com/path1](https://www.example.com/path1)** to start target application 1 and use **[https://www.example.com/path2](https://www.example.com/path2)** to start target application 2.

## Description of linkFeature

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/o1qcwOrZQlaiSrgewQJGwQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99150B1D445C65946537E620EF53EBE5E34C76B8DD0A50D6A6D5C208C93C7E67)

The number of **linkFeature** declared in a bundle cannot exceed 150.

The use of the **linkFeature** field enables an application to deliver a more user-friendly redirection experience. (The declaration of the **linkFeature** field must be reviewed by the application market before being released.) The use scenarios are as follows:

1.  Identification of applications of the same type: When the caller starts a vertical application (for example, navigation applications), the system identifies the matched applications based on the **linkFeature** field and displays the applications on the vertical domain panel.
    
    | Value | Description |
    | :-- | :-- |
    | AppStorageMgmt | Clears cache data in the application sandbox directory. For details about the use scenario, see [Clearing Application Sandbox Cache Data](#clearing-application-sandbox-cache-data). |
    | FileOpen | Opens a file. For details about the use scenario, see [Using startAbility to Start a File Application](../../starting-an-application-of-the-specified-type/using-startability-to-start-a-file-application/document.md). |
    | Navigation | Provides navigation. For details about the use scenario, see [Using startAbilityByType to Start a Navigation Application](../../starting-an-application-of-the-specified-type/using-startabilitybytype-to-start-a-navigation-application/document.md). |
    | RoutePlan | Plans a route. For details about the use scenario, see [Using startAbilityByType to Start a Navigation Application](../../starting-an-application-of-the-specified-type/using-startabilitybytype-to-start-a-navigation-application/document.md). |
    | PlaceSearch | Searches a location. For details about the use scenario, see [Using startAbilityByType to Start a Navigation Application](../../starting-an-application-of-the-specified-type/using-startabilitybytype-to-start-a-navigation-application/document.md). |
    | AppNotificationMgmt | Enables notification settings within an application. |
    
2.  One-touch return: When a user switches from application A to application B, application B calls the [quick return API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#backtocallerabilitywithresult12) to return to application A. For example, if application A is redirected to the payment page of application B and application B has applied for the **linkFeature** of payment, the user can return to application A at one touch after finishing the payment in application B.
    
    | Value | Description |
    | :-- | :-- |
    | Login | Common login and authorized login. |
    | Pay | Payment and cashier. |
    | Share | Sharing. |
    

#### Examples

## Authorization Login

"uris": \[
  {
    "scheme": "https",
    "host": "developer.huawei.com",
    "path": "consumer",
    "linkFeature": "Login"
  }
\]

## Clearing Application Sandbox Cache Data

You can go to **Settings > Storage** to access the application details page of a specific application. By default, this page includes a **Clear cache** option to clear all cached data of the current application.

If you have implemented a custom data clearing page and want to provide a redirection entry on the application details page, you can configure the **linkFeature** field.

1.  In the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md), add the following skills configuration to the ability that implements data clearing.
    
    The **linkFeature** field must be set to **AppStorageMgmt**, and other field values should be set based on project requirements.
    
    {
      "name": "ClearAbility",
      "srcEntry": "./ets/clearability/ClearAbility.ets",
      "description": "$string:ClearAbility\_desc",
      "icon": "$media:layered\_image",
      "label": "$string:ClearAbility\_label",
      // ···
      "skills": \[
        {
          "uris": \[
            {
              "scheme": "storage",
              "host": "developer.huawei.com",
              "path": "clearcache",
              "linkFeature": "AppStorageMgmt"
            }
          \]
        }
      \]
    }
    
2.  Verify the function.
    
    1.  On the phone, go to **Settings > Storage**, and select the current application to access the application details page.
    2.  Tap **Clear data in xx** to go to the corresponding cache data clearing page.

The following figures show the effects.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/DmvxLGLiThKSjNRV2m2lwg/en-us_image_0000002568764085.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8D5F59528EB6E620BB3FE8748787B7DC2B4B175C3AA888322775BAAFDFC1F32D)
