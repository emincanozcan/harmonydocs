# canvas

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/5XTyK0qKRpeM8nuXekAd2g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1E41E717CA3840DC35E8C374E330E0D0237878F3364333583FA665CE502FC700)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

The **<canvas>** component is used for customizing drawings.

#### Required Permissions

None

#### Child Components

Not supported

#### Attributes

The [universal attributes](../../universal-components/universal-attributes/document.md) are supported.

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

The [universal events](../../universal-components/universal-events/document.md) are supported.

#### Method

In addition to the [universal methods](../../universal-components/universal-methods/document.md), the following methods are supported.

#### \[h2\]getContext

getContext(type: '2d', options?: ContextAttrOptions): CanvasRenderingContext2D

Obtains the canvas drawing context. This API cannot be called in **onInit** or **onReady**.

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | The value is set to **'2d'**, indicating that a 2D drawing object is returned. This object can be used to draw rectangles, texts, and images on the canvas component. |
| options6+ | ContextAttrOptions | No | Whether to enable anti-aliasing. By default, anti-aliasing is disabled. |

**Return value**

| Type | Description |
| :-- | :-- |
| [CanvasRenderingContext2D](../canvasrenderingcontext2d/document.md) | 2D drawing object, which can be used to draw rectangles, images, and texts on a canvas component. |

#### \[h2\]toDataURL6+

toDataURL(type?: string, quality?: number): string

Generates a URL containing image display information.

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | No | Image format. The default value is **image/png**. |
| quality | number | No | Image quality, which ranges from 0 to 1, when the image format is **image/jpeg** or **image/webp**. If the set value is beyond the value range, the default value **0.92** is used. |

**Return value**

| Type | Description |
| :-- | :-- |
| string | Image URL. |

#### ContextAttrOptions6+

Option object used to configure the Canvas rendering context attribute.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| antialias | boolean | No | Yes | 
Whether to enable anti-aliasing.

The value true indicates that the anti-aliasing feature is enabled, and the value false indicates the opposite.

Default value: **false**.

 |

#### Example

<!-- xxx.hml -->
<div>
  <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
  <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
</div>

// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas1;
    var dataURL = el.toDataURL();
    console.info(dataURL);
    // "data:image/png;base64,xxxxxxxx..."
  }
}
