# tab-bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/WdH9WiE0Q8eoUVHfiv7kow/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=468233C736770AF7D54817E58529811A65865FEE28DF1592E2F8EE738779AF51)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

**<tab-bar>** is a child component of **[<tabs>](../tabs/document.md)** and is used to provide the area to display tab labels. Its child components are horizontally arranged.

#### Required Permissions

None

#### Child Components

Supported

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| mode | string | scrollable | No | 
Extensibility of the component width. Available values are as follows:

\- **scrollable**: The width of a child component is the configured width. When the total width of all child components (including the margins) is greater than the tab-bar width, the child components can scroll horizontally.

\- **fixed**: The width of a child component equals the tab-bar width divided by the number of child components.

 |

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

The [universal events](../../universal-components/universal-events/document.md) are supported.

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

For details, see [Example in tabs](../tabs/document.md#example).
