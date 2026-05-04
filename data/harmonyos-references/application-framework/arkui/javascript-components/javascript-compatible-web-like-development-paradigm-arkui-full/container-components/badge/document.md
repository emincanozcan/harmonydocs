# badge

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Sdjpyvu7QLmxvcVt3NMJTg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BAE87ECD7DB27AA0C5AA4ACC4474F250C5CE150C3B367B4B3F065B4A5507D456)

This component is supported since API version 5. Updates will be marked with a superscript to indicate their earliest API version.

The **<badge>** component is used to mark new events that require user attention in your application.

#### Required Permissions

None

#### Child Components

This component supports only one child component.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/79q9GAksQYGrhR3-5PLSig/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=805702987F0E78FABD6A005ABF83C6A7C668A21D449FF4F155B917B9F6D9A659)

If multiple child components are used, only the first one takes effect by default.

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| placement | string | rightTop | No | 
Position of a number or dot badge. Available values are as follows:

\- **right**: on the right border of the component.

\- **rightTop**: in the upper right corner of the component border.

\- **left**: on the left border of the component.

 |
| count | number | 0 | No | 

Number of notifications displayed via the badge. If the value is 0 (default value), the badge is not displayed. If the value is greater than 0, the badge is a number badge.

When the **count** value is greater than the **maxcount** value, maxcount**+** is displayed. The largest integer value supported for **count** is **2147483647**.

 |
| visible | boolean | false | No | Whether to display the badge. The value **true** means that the badge shows up when a new notification is received. To use a number badge, also set the **count** attribute. |
| maxcount | number | 99 | No | 

Maximum number of notifications. When the number of new notifications exceeds the value of this attribute, maxcount**+** is displayed, for example, **99+**.

The largest integer value supported for **maxcount** is **2147483647**.

 |
| config | BadgeConfig | \- | No | Configuration of the badge. |
| label6+ | string | \- | No | 

Text of the new notification displayed via the badge.

When this attribute is set, attributes **count** and **maxcount** do not take effect.

 |

**Table 1** BadgeConfig

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| badgeColor | <color> | #fa2a2d | No | Background color of the badge. |
| textColor | <color> | #ffffff | No | Text color of the number badge. |
| textSize | <length> | 10px | No | Text size of the number badge. |
| badgeSize | <length> | 6px | No | Default size of the dot badge. |

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/l3esY7qZTHOyQSJ9a43ikg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AD6FDFD4162118BE0F5A65C926B7E6FBFF3625CA811E37FD5F8D229EBD2AF25F)

The total size of child components must be smaller than or equal to that of the **<badge>** component. Otherwise, the child components cannot be displayed.

#### Events

The [universal events](../../universal-components/universal-events/document.md) are supported.

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

<!-- xxx.hml -->
<div class="container">
  <badge class="badge" config="{{badgeconfig}}" visible="true" count="100" maxcount="99">
    <text class="text1">example</text>
  </badge>
  <badge class="badge" visible="true" count="0">
    <text class="text2">example</text>
  </badge>
</div>

/\* xxx.css \*/
.container {
  flex-direction: column;
  width: 100%;
  align-items: center;
}
.badge {
  width: 50%;
  margin-top: 100px;
}
.text1 {
  background-color: #f9a01e;
  font-size: 50px;
}
.text2 {
  background-color: #46b1e3;
  font-size: 50px;
}

// xxx.js
export default {
  data:{
    badgeconfig:{
      badgeColor:"#0a59f7",
      textColor:"#ffffff",
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/Qlu6y75wSqK0Q_tuC5Ldgw/en-us_image_0000002537925980.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B880B3EE917297BCC3D1BE25F3583A0F9D869482EFB2560212F6F1C90C11F9F1)
