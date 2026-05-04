# OffscreenCanvas

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/4rS-SMWYQ7SqQuspTqxoLg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ADB03C1A7FC3C02A35B937F0D71C732751A3DEE2CEE2B74BF8CD3F7EF93A426C)

The APIs of this component are supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

**OffscreenCanvas** defines a canvas object that can be rendered off the screen.

#### Attributes

| Name | Type | Description |
| :-- | :-- | :-- |
| width | number | Width of the **OffscreenCanvas** object. |
| height | number | Height of the **OffscreenCanvas** object. |

#### Methods

#### \[h2\]getContext

getContext(type: string, options?: CanvasRenderingContext2DSettings): OffscreenCanvasRenderingContext2D

Obtains the **OffscreenCanvas** context. This API returns a 2D drawing object.

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| contextId | string | Yes | Context ID. The value can only be **"2d"**. |
| options | [CanvasRenderingContext2DSettings](#canvasrenderingcontext2dsettings) | No | Whether to enable anti-aliasing. By default, anti-aliasing is disabled. |

**Return value**

| Type | Description |
| :-- | :-- |
| [OffscreenCanvasRenderingContext2D](../offscreencanvasrenderingcontext2d/document.md) | 2D drawing object, which can be used to draw rectangles, images, and texts, on the **OffscreenCanvas**. |

#### \[h2\]CanvasRenderingContext2DSettings

CanvasRenderingContext2DSettings(antialias?: boolean)

Configures the settings of an **OffscreenCanvasRenderingContext2D** object, including whether to enable antialiasing.

| Name | Type | Description |
| :-- | :-- | :-- |
| antialias | boolean | Whether to enable anti-aliasing. The default value is **false**. |

#### \[h2\]toDataURL

toDataURL(type?: string, quality?:number): string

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

#### \[h2\]transferToImageBitmap

transferToImageBitmap(): ImageBitmap

Creates an **ImageBitmap** object on the most recently rendered image of the **OffscreenCanvas**.

**Return value**

| Type | Description |
| :-- | :-- |
| [ImageBitmap](../imagebitmap/document.md) | Pixel data rendered on the **OffscreenCanvas**. |

#### Example

<!-- xxx.hml -->
<div>
  <canvas ref="canvasId" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
</div>

//xxx.js
export default {
  onShow() {
    var canvas = this.$refs.canvasId.getContext('2d');
    var offscreen = new OffscreenCanvas(500,500);
    var offscreenCanvasCtx = offscreen.getContext("2d");

    // ... some drawing for the canvas using the offscreenCanvasCtx ...

    var dataURL = offscreen.toDataURL();
    console.info(dataURL); //data:image/png;base64,xxxxxx

    var bitmap = offscreen.transferToImageBitmap();
    canvas.transferFromImageBitmap(bitmap);
  }
}
