# Configuring the Application Starting Window

#### Classification and Implementation of Starting Windows

Starting windows are divided into two categories: simple starting windows and enhanced starting windows. You can configure starting window resources through the [abilities tag](../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#abilities) in the **module.json5** file. The following table describes the involved fields.

| Field | Type | Optional | Description |
| :-- | :-- | :-- | :-- |
| startWindowIcon | string | No | 
Index of the icon resource file for the simple starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.

This icon is displayed at its actual size at the center of the starting window.

This field is invalid when **startWindow** is configured.

 |
| startWindowBackground | string | No | 

Index of the background color resource file for the simple starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.

Considering the display effects of the starting window in various scenarios and the continuity of system animations, a transparent color is not recommended.

This field is invalid when **startWindow** is configured.

 |
| startWindow | string | Yes | 

Index of the JSON file for the enhanced starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.

This field points to a level-2 JSON file. When your application needs to configure an enhanced starting window, set this field to provide more resource configurations.

Starting from API version 19, this field can be used to configure enhanced starting windows.

 |

#### Configuring a Simple Starting Window

A simple starting window is mandatory for every UIAbility. You can set the **startWindowIcon** and **startWindowBackground** fields in the [abilities tag](../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#abilities) of the **module.json5** file to configure a simple starting window.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/_wW0UjO4S-i3PDq9vCUAhQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ADF674636B5362046EF848505EE18A8B6DF42852CBEC1AD3156C6218804BDB56)

-   **startWindowIcon** is used to display the application icon, which is not scaled with the window size. You should avoid configuring **startWindowIcon** tailored to the full-screen size of a single device, as this can lead to improper display on devices of other sizes.
    
-   For details about full-screen resource display, see [Configuring an Enhanced Starting Window](#configuring-an-enhanced-starting-window).
    

In the created UIAbility template, the default configuration for the simple starting window fields is as follows:

"startWindowIcon": "$media:startIcon",
"startWindowBackground": "$color:start\_window\_background",

The following figure shows the default starting window.

**Figure 1** Default starting window

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/XQ-OhQcZSK2atcUo33XjqQ/en-us_image_0000002537764990.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=87D8B61B3431257F41567F324636C6780588F53E0387916F431E721C8DD96126)

You can customize the icon and color resources as required.

#### Configuring an Enhanced Starting Window

Starting from API version 19, this field can be used to configure enhanced starting windows.

The **startWindow** field provides enhanced capabilities for configuring starting windows with more complex elements. In addition, the corresponding resources can be scaled based on the window size, which facilitates multi-device deployment with a set of code.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/WP2Dc-SZQa2aziTQ1l-mvQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72C8970967B5F07DFE9B585A50ECAF707311580E7DB0234E300FB9CE3A43A853)

-   The creation of the application process includes decoding of the starting window image resources. Therefore, using images with appropriate resolution is key to reduce the application startup latency. If you have high requirements on the startup experience, you are advised to use image resources with a resolution of no more than 256\*256.
    
-   The image resources on the starting window support the same file formats as the [Image](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-image) component. To ensure decoding performance and display quality, you are advised to use JPG or PNG images.
    

1.  In the created UIAbility template, add the **startWindow** field to point to a level-2 JSON file to enable enhanced configuration for the starting window.
    
    You are advised to create a JSON file named **start\_window.json** and place it in the **resources/base/profile** directory. In this case, configure the following field in the **abilities** tag of the **module.json5** file:
    
    "startWindow": "$profile:start\_window"
    
2.  Configure the fields in the level-2 JSON file. The starting window resources are mainly displayed in the upper and lower areas on the screen. If the resources for the corresponding areas are not configured, they will be left blank, and the positions and sizes of other areas will not be affected.
    
    The following describes the fields that can be configured and shows the final effect of the enhanced starting window.
    
    | Field | Type | Optional | Description |
    | :-- | :-- | :-- | :-- |
    | startWindowType | string | Yes | 
    Whether the current UIAbility component hides the starting window.
    
    This field is supported only on 2-in-1 devices or tablets in free windows mode.
    
    The options are as follows:
    
    \- **REQUIRED\_SHOW**: The starting window is always displayed. This setting is not affected by the setting of the **hideStartWindow** field in [StartOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-startoptions#startoptions).
    
    \- **REQUIRED\_HIDE**: The starting window is always hidden. This setting is not affected by the setting of the **hideStartWindow** field in [StartOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-startoptions#startoptions).
    
    \- **OPTIONAL\_SHOW**: The starting window is displayed by default, but it can be hidden if the **hideStartWindow** field in [StartOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-startoptions#startoptions) is set to hide it.
    
    \- The default value is **REQUIRED\_SHOW**.
    
    This field is supported since API version 20.
    
     |
    | startWindowAppIcon | string | Yes | 
    
    Index of the icon resource file for the enhanced starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.
    
    The icon is displayed in the upper part of the window and is scaled by the system to fit the display area while maintaining its aspect ratio.
    
    The size of the display area for the icon is determined by the system based on the window size. The value can be 128vp\*128vp, 192vp\*192vp, or 256vp\*256vp.
    
    When this field and **startWindowIllustration** are both configured, only the icon is displayed.
    
    Starting from API version 19, this field is supported.
    
     |
    | startWindowIllustration | string | Yes | 
    
    Index of the illustration resource file for the enhanced starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.
    
    The illustration is displayed in the upper part of the window. If the resource size exceeds the display area, the illustration is scaled down by the system while maintaining its aspect ratio to fit the display area; otherwise, its size remains unchanged.
    
    The aspect ratio of the display area for the illustration is 1:1.
    
    When this field and **startWindowAppIcon** are both configured, only the icon is displayed.
    
    Starting from API version 19, this field is supported.
    
     |
    | startWindowBrandingImage | string | Yes | 
    
    Index of the branding image file for the enhanced starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.
    
    The branding image is displayed in the lower part of the window. If the resource size exceeds the display area, the branding image is scaled down by the system while maintaining its aspect ratio to fit the display area; otherwise, its size remains unchanged.
    
    If the window height is less than 300 vp, this resource will be hidden.
    
    Starting from API version 19, this field is supported.
    
     |
    | startWindowBackgroundColor | string | No | 
    
    Index of the background color resource file for the enhanced starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.
    
    The background color fills the entire window and is displayed at the lowest layer. Therefore, you are not advised to use a transparent color.
    
    If this field is not set, the configuration file of the enhanced starting window does not take effect, and the simple starting window is used.
    
    Starting from API version 19, this field is supported.
    
     |
    | startWindowBackgroundImage | string | Yes | 
    
    Index of the background image resource file for the enhanced starting window of the current UIAbility. The value is a string with a maximum of 255 bytes.
    
    The background image fills the entire window, and the fill mode is specified by **startWindowBackgroundImageFit**.
    
    Starting from API version 19, this field is supported.
    
     |
    | startWindowBackgroundImageFit | string | Yes | 
    
    Filling mode of the background image used in the enhanced starting window of the current UIAbility. The options are as follows:
    
    \- **Contain**: maintains the aspect ratio and scales down or up the image to fit within the display boundaries.
    
    \- **Cover**: maintains the aspect ratio and scales down or up the image so that both sides are greater than or equal to the display boundaries.
    
    \- **Auto**: scales down or up the image based on its own size and fills the display boundaries while maintaining the aspect ratio.
    
    \- **Fill**: scales down or up the image to fill the display boundaries without maintaining the aspect ratio.
    
    \- **ScaleDown**: displays the image with its aspect ratio retained, in a size smaller than or equal to the original size.
    
    \- **None**: displays the image in its original size.
    
    The default value is **Cover**.
    
    Starting from API version 19, this field is supported.
    
     |
    

| startWindowColorModeType | string | Yes | Dark and light mode of the starting window of the current UIAbility. It applies only for launching within the same process.

The options are as follows:

\- FOLLOW\_SYSTEM: The dark and light color mode of the starting window follows the system's color scheme.

\- FOLLOW\_APPLICATION: The dark and light mode of the starting window follows the application's color scheme.

\- The default value is FOLLOW\_SYSTEM.

This field is supported since API version 20. |

**Figure 2** Enhanced starting window

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/NmVZrf9UTICK0QNwfVml8w/en-us_image_0000002537924930.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F6D06689BB80159F9D673ABCAA5687C567BDEDBF08393A01E7279203019E2116)

Example:

{
  "startWindowType": "REQUIRED\_SHOW",
  "startWindowColorModeType": "FOLLOW\_SYSTEM",
  "startWindowAppIcon": "$media:icon",
  "startWindowIllustration": "$media:illustration",
  "startWindowBrandingImage": "$media:brand",
  "startWindowBackgroundColor": "$color:start\_window\_background",
  "startWindowBackgroundImage": "$media:bgImage",
  "startWindowBackgroundImageFit": "Contain"
}
