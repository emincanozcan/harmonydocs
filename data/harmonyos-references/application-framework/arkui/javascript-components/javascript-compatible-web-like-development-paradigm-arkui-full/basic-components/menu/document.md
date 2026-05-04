# menu

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/_J57supDTjels8lZOLwqbg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=962E119141620DB2DB915461AD1DEB4687ACCAD74C21EE06569AA0A7E5AFC19A)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

The **<menu>** component provides menus as temporary pop-up windows to display operations that can be performed by users.

#### Required Permissions

None

#### Child Components

Only the **[<option>](../option/document.md)** component is supported.

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| target | string | \- | No | Target element to which the menu is attached. When the target element is clicked, the menu is automatically displayed. The menu is preferentially displayed in the lower right corner of the target element. If the visible space on the right is insufficient, the menu is moved leftward. If the visible space in the lower part is insufficient, the menu is moved upward. |
| type | string | click | No | 
Mode in which the target element triggers the pop-up menu. Available values are as follows:

\- **click**: The pop-up menu is triggered by clicking the target element.

\- **longpress**: The pop-up menu is triggered by long pressing the target element.

 |
| title | string | \- | No | Title of the menu. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/CxDskt4RSnW6rtav-GvExA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3D0480E3644065D113CCFE6279DFF2EBAA447D0A986872B74F08E7EF48576FCD)

The **focusable** and **disabled** attributes are not supported.

#### Styles

The following styles are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| text-color | <color> | \- | No | Font color of the menu. |
| font-size | <length> | 30px | No | Font size of the menu. |
| allow-scale | boolean | true | No | 
Whether the font size changes with the system's font size settings.

If the **config-changes** tag of **fontSize** is configured for abilities in the **config.json** file, the setting takes effect without application restart.

 |
| letter-spacing | <length> | 0 | No | Character spacing of the menu. |
| font-style | string | normal | No | Font style of the menu. For details, see **font-weight** of the [**<text>**](../text/document.md#styles) component. |
| font-weight | number | string | normal | No | Font weight of the menu. For details, see **font-weight** of the [**<text>**](../text/document.md#styles) component. |
| font-family | string | sans-serif | No | Font family, in which fonts are separated by commas (,). Each font is set using a font name or font family name. The first font in the family or the specified [custom font](../../universal-components/custom-font-styles/document.md) is used for the text. |

#### Events

The following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| selected | { value:value } | Triggered when a value in the menu is selected. The return value is the **value** attribute of the **<option>** component. |
| cancel | \- | Triggered when an operation is canceled by the user. |

#### Methods

The following methods are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| show | { x:x, y:y } | Displays the menu. **x** and **y** specify the position of the displayed menu. **x** indicates the x coordinate from the left edge of the visible area, and does not include any scrolling offset. **y** indicates the y coordinate from the upper edge of the visible area, and does not include any scrolling offset or a status bar. The menu is preferentially displayed in the lower right corner of the target element. If the visible space on the right is insufficient, the menu is moved leftward. If the visible space in the lower part is insufficient, the menu is moved upward. |

#### Example

<!-- xxx.hml -->
<div class="container">
  <text onclick="onTextClick" class="title-text">Show popup menu.</text>
  <menu id="apiMenu">
    <option value="Item 1">Item 1</option>
    <option value="Item 2">Item 2</option>
    <option value="Item 3">Item 3</option>
  </menu>
</div>

/\* xxx.css \*/
.container {
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
}
.title-text {
  margin: 20px;
}

// xxx.js
export default {
    onTextClick() {
        this.$element("apiMenu").show({ x: 175, y: 50 });
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/51G8hGFERY-PTRi6kRhWBg/en-us_image_0000002537925996.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6164AA20507B97FF7E44D19201EF551A4E70F7854A0CD57C8F29E81B25569E9F)
