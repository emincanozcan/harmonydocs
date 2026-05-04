# Universal Attributes

#### Common Attributes

Common attributes are used to set component identities and appearance.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| id | string | No | Unique ID of the component. |
| style | string | No | Style declaration of the component. |
| class | string | No | Style class of the component, which is used to refer to a style table. |
| ref | string | No | Reference information of child elements, which is registered with the parent component on **$refs**. |

#### Rendering Attributes

Rendering attributes are used to set whether a component is rendered.

| Name | Type | Description |
| :-- | :-- | :-- |
| for | Array | Expands the current element based on the configured data list. |
| if | boolean | Whether the element is added or removed. |
| show | boolean | Whether the element is displayed or hidden. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/nRrkbEKXQ6C6fmFpYPYHxA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=37191A5177003FF133AA8AB6227A61F7C0CF98ADBFB3C77A19BFEEC3EA0DBFB6)

Do not set styles in attribute fields.
