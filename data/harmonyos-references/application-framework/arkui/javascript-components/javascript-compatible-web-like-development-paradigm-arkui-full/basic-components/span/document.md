# span

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/134vxjjSR02jC7QJsD4JQg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D3A6039E746E7C46088D713EF4D7AE6B8D75AC904FE0650327BBCCDE5390C2D5)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

As a child component of **[<text>](../text/document.md)**, the **<span>** component is used as a text modifier.

#### Required Permissions

None

#### Child Components

Not supported

#### Attributes

The [universal attributes](../../universal-components/universal-attributes/document.md) are supported.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/OgF8M3JpRbSKr1xB2-UgAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=54631A9A11F5EB776CF3A59D3CC7D74259701570559239FC9BD9A2BA2ABCCF0D)

The **focusable** and **disabled** attributes are not supported.

#### Styles

Only the following styles are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| color | <color> | \- | No | Font color of the modified text. |
| font-size | <length> | 30px | No | Font size of the modified text. |
| allow-scale | boolean | true | No | 
Whether the font size of the modified text changes with the system's font size settings.

If the **config-changes** tag of **fontSize** is configured for abilities in the **config.json** file, the setting takes effect without application restart.

 |
| font-style | string | normal | No | Font style of the modified text. For details, see **font-style** of the [**<text>**](../text/document.md#styles) component. |
| font-weight | number | string | normal | No | Font weight of the modified text. For details, see **font-weight** of the [**<text>**](../text/document.md#styles) component. |
| text-decoration | string | none | No | Text decoration of the modified text. For details, see **text-decoration** of the [**<text>**](../text/document.md#styles) component. |
| font-family | string | sans-serif | No | Font family, in which fonts are separated by commas (,). Each font is set using a font name or font family name. The first font in the family or the specified [custom font](../../universal-components/custom-font-styles/document.md) is used for the text. |

#### Events

Only the click event in [Universal Events](../../universal-components/universal-events/document.md) is supported.

#### Methods

Not supported

#### Example

<!-- xxx.hml -->
<div class="container">
  <text class="title">
    <span class="spanTxt">span</span>
  </text>
</div>

/\* xxx.css \*/
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
.title {
  font-size: 30px;
  text-align: center;
  width: 100%;
  height: 100px;
}
.spanTxt{
  color: chartreuse;
  font-size: 80px;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/JcZ-ILH_Ssi5OuT7KNRgnA/en-us_image_0000002568685779.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=695E21C61E8ECE33BC5D1A669CBCEC91842DB7B6F7916F5A514B89E2E976EE18)
