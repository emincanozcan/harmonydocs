# piece

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/gSTADBecSWWnFCIxYfW2Kg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C260B9C1E866F93DED97A78BAA1E77599FBB08BE7BEB29C9162EB58A57826D90)

This component is supported since API version 5. Updates will be marked with a superscript to indicate their earliest API version.

The **<piece>** component provides an entrance piece that can contain images and text. It is usually used to display receivers, for example, email recipients or message recipients.

#### Child Components

Not supported

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| content | string | Yes | Text content of the operational piece. |
| closable | boolean | No | 
Whether to display the delete icon for the operational piece. When users click the delete icon, it triggers the close event.

Default value: **false**

 |
| icon | string | No | URL of the delete icon for the operational piece. The value can be a local path. |

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/S0VTnScmSKiFfs-KvPzGgA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D2ED648FA4CD45A6145E788D21A07E100FEC477481AAB2AA06DFD32B5FDE331A)

By default, text and images are placed in the middle of the **<piece>** component.

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| close | \- | Triggered when users click the delete icon of the operational piece. You can delete this component by using the **if** directive. |

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

<!-- xxx.hml-->
<div class="container" >
  <piece if="{{first}}" content="example"></piece>
  <piece if="{{second}}" content="example" closable="true" onclose="closeSecond"></piece>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  align-items: center;
  justify-content: center;
}

// xxx.js
export default {
  data: {
    first: true,
    second: true
  },
  closeSecond(e) {
    this.second = false;
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/lrp6GREdQF2_4iPWN6tOZg/en-us_image_0000002568765785.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=42A9270C32A5C27DC06F54417CB101F187899475F4E5DB3B83C533C864D80052)
