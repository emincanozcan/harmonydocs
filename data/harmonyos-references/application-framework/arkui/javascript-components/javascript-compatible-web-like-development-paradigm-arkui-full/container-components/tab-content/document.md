# tab-content

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/jvk_TG6pSWeZZjmib0JiRQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=186830C3953FB437AC99CC1FEAF686590A7878642E1EA025EAF11ECBE9810302)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

**<tab-content>** is a child component of **[<tabs>](../tabs/document.md)** and is used to provide the area for displaying the tab content. By default, its height is such that all the remaining space of the **<tabs>** component is filled. The child components are arranged horizontally. When **<tab-content>** is used as a child element in a container, its length along the main axis must be specified. Otherwise, it cannot be displayed. **<tab-content>** does not support page scrolling. If page scrolling is required, consider nesting a list.

#### Required Permissions

None

#### Child Components

Supported

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| scrollable | boolean | No | Whether the tabs can be switched by swiping left or right. The default value is **true**. If this attribute is set to **false**, tab switching is implemented only through the association with **tab-bar**. |

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

The [universal events](../../universal-components/universal-events/document.md) are supported.

#### Example

For details, see **Example** in [tabs](../tabs/document.md#example).
