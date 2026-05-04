# Overview of Starting a Specified Application

This section describes how to start a specified application in linking mode.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/TowBEX3TTSSmpvnb4QGcdQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F5CBDDC999BD30AC49A27B1C0EC260A684E0E99E5E22B3FB831A7B11B0A5D34F)

Starting from API version 12, it is not recommended that third-party applications start other applications by specifying an ability (implicit Want mode). For details about how to switch from the implicit Want mode to the [linking mode](#application-links), see [Switching from Explicit Want Redirection to Linking Redirection](../switching-from-explicit-want-redirection-to-linking-redirection/document.md).

#### Application Links

An application link is a URL that can direct users to a specific location in an application or a web page. For details about the link format and field meanings, see [Application Link Description](../application-link-description/document.md). The common format is as follows:

scheme://host\[:port\]/path

#### Working Principles

1.  The target application registers its URL in the configuration file and provides the URL for external systems.
2.  The caller application passes in information such as the URL of the target application to the redirection APIs.
3.  After receiving the information such as the URL, the system searches for the matching application and redirects to the target application.

#### Linking Category

There are two types of linking: Deep Linking and App Linking, which vary in the scheme configuration and verification mechanism.

-   Deep Linking enables users to jump to a specific page of an application through a link. It allows developers to define schemes in any form. The target applications are easy to be spoofed since there is no domain name verification.
    
-   App Linking stipulates that the scheme must be https and adopts domain name verification to further filter the target application.
    

Compared with Deep Linking, App Linking has higher security, reliability, and user experience. Therefore, App Linking is recommended.

| Item | App Linking (Recommended) | Deep Linking |
| :-- | :-- | :-- |
| Implementation | The target application must declare its link in the **module.json5** file. It must also register a domain name with the system and pass domain name authentication. | The target application must declare its link in the **module.json5** file. |
| Format | The value of **scheme** must be **https**. | **scheme** can be customized. Generally, it cannot be **https**, **http**, or **file**. Otherwise, the default system browser is started. |
| Capable of sharing or directly accessible on web pages | Yes | No. The function must be called in the code. |
| Able to directly start the target application | Yes | Yes. However, this mode is not recommended due to spoofing risks. |

Both Deep Linking and App Linking can be implemented using [openLink](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#openlink12). The redirection effect under different conditions is as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/4GaGpz5tT6O9zm3YS5ntwQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=920373896DA2BD809E926E4B3675A2AF4B20F92187B9F885FA2AC82BB5048D72)

The **appLinkingOnly** field in the API specifies whether to start the UIAbility in App Linking mode. The default value is **false**. Generally, **appLinkingOnly** is set to **true** for browser applications.

| Scenario | App Linking (Recommended) | Deep Linking |
| :-- | :-- | :-- |
| The value of **appLinkingOnly** is **false** and the target application is installed. | Directly redirect to and start the target application. | Redirect to the target application. (If there are multiple applications that meet the conditions, a dialog box for selecting an application is displayed.) |
| The value of **appLinkingOnly** is **false** and the target application is not installed. | Redirect to the default browser to open a web page. | A failure message is returned, no redirection is performed, and the application is responsible for handling the request. Currently, a dialog box is displayed, indicating that the link cannot be opened. |
| The value of **appLinkingOnly** is **true** and the target application is installed. | Directly redirect to and start the target application. | A failure message is returned, no redirection is performed, and the application is responsible for handling the request. |
| The value of **appLinkingOnly** is **true** and the target application is not installed. | A failure message is returned, no redirection is performed, and the application is responsible for handling the request. | A failure message is returned, no redirection is performed, and the application is responsible for handling the request. |

The following figure shows how to start an application through App Linking.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/R73jXh_2RSSiy77tVptDGg/en-us_image_0000002537764358.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B6386B7A4F5B8F52EE8CF0DAFFB7B35F1077B2EA1C4E3EFE1D371E95D73471C6)

When Deep Linking is used to start an application, there may be several applications that meet the requirements. In that case, the user needs to select the one to redirect to. The following figure shows an example.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/RSb-TL5DRoKihZK22MZ0hg/en-us_image_0000002537924298.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C1384D2C7F58BCC224B849EEC2DFE20AF6F65BA1B05A5304E7AEB7BF1561250F)
