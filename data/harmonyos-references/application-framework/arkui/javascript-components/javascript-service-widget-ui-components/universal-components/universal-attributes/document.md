# Universal Attributes

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/odDDtpE4RYeZw5cWZqs0hw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72CB9AAF32082722F44808E67D040225A2270DA61A63B8AEDABFDEB2916EE0FE)

The APIs of this module are supported since API version 8. Updates will be marked with a superscript to indicate their earliest API version.

#### Common Attributes

Common attributes are used to set component identities and appearance.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| style | string | \- | No | Style declaration of the component. |
| class | string | \- | No | Style class of the component, which is used to refer to a style table. |
| ref | string | \- | No | Reference information of child elements or child components, which is registered with the parent component on **$refs**. |
| disabled | boolean | false | No | Whether the component is disabled. If it is disabled, it cannot respond to user interactions. |
| dir | string | auto | No | 
Component layout mode. Available values are as follows:

\- **rtl**: right-to-left layout.

\- **ltr**: left-to-right layout.

\- **auto**: follows the system language environment.

 |

#### Rendering Attributes

Rendering attributes are used to set whether a component is rendered.

| Name | Type | Default Value | Description |
| :-- | :-- | :-- | :-- |
| for | Array | \- | Expands the component based on the configured data list. |
| if | boolean | \- | Whether the component is added or removed. |
| show | boolean | \- | Whether the component is displayed or hidden. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/_MfRMaMwRoa7rEDiRTnhMw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BD2FD3DECB357171E43F619D3373F635050D474CA20F9911088B1FCCB5D2342F)

Do not set styles in attribute fields.
