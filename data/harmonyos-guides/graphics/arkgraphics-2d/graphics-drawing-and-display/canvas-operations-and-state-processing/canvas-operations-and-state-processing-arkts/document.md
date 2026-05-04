# Canvas Operations and State Processing (ArkTS)

#### Overview

After creating or obtaining a canvas, you can perform graphics operations and status processing based on the canvas. Canvas operations are optional. You need to perform canvas operations before subsequent drawing. Otherwise, the canvas operations do not take effect.

Common canvas operations are as follows:

-   Clipping
    
-   Matrix transformation, such as translation, scaling, and rotation
    
-   Status saving and restoration
    

For details about more canvas operations and API parameters, see [drawing.Canvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas).

#### Clipping

Clipping is a common operation in graphics processing. It is performed on the canvas and can be used to restrict the drawing region. The corresponding effect is displayed only after the clipping operation is performed before drawing.

The following clipping operations are supported:

-   Clipping a rectangle
    
-   Clipping a rounded rectangle
    
-   Clipping a custom path
    
-   Clipping a region
    

## Available APIs

The following table lists the APIs for clipping. For details, see [drawing.Canvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas).

| API | Description |
| :-- | :-- |
| clipRect(rect: common2D.Rect, clipOp?: ClipOp, doAntiAlias?: boolean): void | Clips a rectangle. |
| clipRoundRect(roundRect: RoundRect, clipOp?: ClipOp, doAntiAlias?: boolean): void | Clips a rounded rectangle. |
| clipPath(path: Path, clipOp?: ClipOp, doAntiAlias?: boolean): void | Clips a path. |
| clipRegion(region: Region, clipOp?: ClipOp): void | Clips a rectangle. |

## How to Develop

The following uses the rectangle clipping on the canvas as an example. The logic of other clipping operations is similar. You only need to call the corresponding API and ensure that the data type to be clipped is correct. For details about the usage and parameters, see [drawing.Canvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas).

Use the **clipRect()** API to clip a rectangle. There are three input parameters:

-   **rect**: rectangle region to be clipped.
    
-   **clipOp**: clipping mode, including **INTERSECT** and **DIFFERENCE**. For details, see [ClipOp](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-e#clipop12).
    
-   **doAntiAlias**: whether to enable anti-aliasing. If the value is **true**, the anti-aliasing function is enabled, which makes the edge pixels of a graph semi-transparent and blurred. If the value is **false**, the anti-aliasing function is disabled.
    

// Create a brush object.
let brush = new drawing.Brush();
// Set the color to blue.
brush.setColor(0xFF, 0x00,  0x00, 0xFF);
// Set the brush fill effect.
canvas.attachBrush(brush);
// Create a rectangle object.
let rect: common2D.Rect = { left: VALUE\_200, top: VALUE\_200, right: VALUE\_600, bottom: VALUE\_600 };
// Clip the rectangle region.
canvas.clipRect(rect);
// Draw a circle.
canvas.drawCircle(VALUE\_300, VALUE\_300, VALUE\_300);
// Remove the fill effect.
canvas.detachBrush();

| Original Image | Clipped Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/n2boLa85TGyPxcVrMSMY-Q/en-us_image_0000002568684915.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E7F8C6A6C9B0AFC6503DCD20D5A941EF8F8140FD5BD36F59EABDE0BA4F51A300) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/6JvQ0jhUSeC5xoKFV7LyGg/en-us_image_0000002568764925.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5A9E8A25F3EDA2400020A4A90C02F4B41F322E2706BB969F2F45E6D659557601) |

#### Matrix Transformation

Matrix transformation is a common canvas operation. It is a coordinate system conversion used to change graphics.

The following matrix transformation operations are supported:

-   Translation
    
-   Scaling
    
-   Rotation
    

## Available APIs

The following table lists the APIs for matrix transformation. For details, see [drawing.Canvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas).

| API | Description |
| :-- | :-- |
| translate(dx: number, dy: number): void | Translates a canvas by a given distance. |
| scale(sx: number, sy: number): void | Scales a canvas. |
| rotate(degrees: number, sx: number, sy: number): void | Rotates a canvas by a given angle. A positive value indicates a clockwise rotation, and a negative value indicates a counterclockwise rotation. |
| skew(sx: number, sy: number) : void | Skews a canvas in both the horizontal and vertical directions. |

## Translation

Use the **translate()** API to translate the canvas. The API takes two parameters, which are the translation amount in the horizontal and vertical directions, respectively. The unit is px.

The following shows the sample code and effect:

// Create a brush object.
let brush = new drawing.Brush();
// Set the color to red.
brush.setColor(0xFF, 0xFF, 0x00, 0x00);
// Set the brush fill effect.
canvas.attachBrush(brush);
// Perform the translation operation.
canvas.translate(VALUE\_300, VALUE\_300);
// Draw a rectangle.
canvas.drawRect({ left: VALUE\_200, top: VALUE\_200, right: VALUE\_600, bottom: VALUE\_600 });
// Remove the fill effect.
canvas.detachBrush();

| Original Image | Translated Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/EvZIBR-jRjGCqjM1zE88kw/en-us_image_0000002537765200.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2AD6818461E066805275DA9D9C4A7EAD17FC90F3D5B6909DF20DF31DA303055B) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Pnpz2qHRSYC2G9CQjVdsUw/en-us_image_0000002537925140.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0315C0B716ED6FAB385CA043B30FF275B15D20809CAEF8B4E6A248CC266C3FB) |

## Rotation

Use the **rotate()** API to rotate the canvas. The API takes three parameters: rotation angle, and X and Y coordinates of the rotation center.

The following shows the sample code and effect:

// Create a brush object.
let brush = new drawing.Brush();
// Set the color to red.
brush.setColor(0xFF, 0xFF, 0x00, 0x00);
// Set the brush fill effect.
canvas.attachBrush(brush);
// Rotate the image clockwise by 45 degrees.
canvas.rotate(45, VALUE\_200, VALUE\_200);
// Draw a rectangle.
canvas.drawRect({ left: VALUE\_200, top: VALUE\_200, right: VALUE\_600, bottom: VALUE\_600 });
// Remove the fill effect.
canvas.detachBrush();

| Original Image | Rotated Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Enmi_aarRj-G7AGR5SYsFQ/en-us_image_0000002537765200.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0758ABC3E30628E732EEE1144A9071C36C446A4F7035F267AC84E3B2E0988E8A) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/vYNACQgETKeSLZFkGUJiCQ/en-us_image_0000002568684917.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D09749E50DC28D4D432CE57B9B5E88D3027097289759FC28D4FC2C3363D99D19) |

## Scaling

Use the **scale()** API to scale the canvas. The API takes two parameters, which are the scaling factors along the X axis and Y axis, respectively.

The following shows the sample code and effect:

// Create a brush object.
let brush = new drawing.Brush();
// Set the color to red.
brush.setColor({ alpha: 0xFF, red: 0xFF, green: 0x00, blue: 0x00 });
// Set the brush fill effect.
canvas.attachBrush(brush);
// Perform the scale-up operation.
canvas.scale(2, 2);
// Draw a rectangle.
canvas.drawRect({ left: VALUE\_200, top: VALUE\_200, right: VALUE\_600, bottom: VALUE\_600 });
// Remove the fill effect.
canvas.detachBrush();

| Original Image | Scaled up Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/D3vC2w-gRrGVfNYp8PHu2A/en-us_image_0000002537765200.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CFA5FCBAF5DCBA605C6AF417A58AE2D365BC51F596FDE1ABE83120B327C17543) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/fDqhtACjQNSSJjrSUYB9Ng/en-us_image_0000002568764927.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=187955F7474E5620BFA1B898731CFCFEA439F2709E351E7DFA14649D5B364F2C) |

#### Saving and Restoring the Canvas Status

The saving operation is used to save the current canvas status to the top of the stack. The restoration operation is used to restore the canvas status saved at the top of the stack. Once the restoration operation is performed, a series of operations such as translation, scaling, and clipping between the saving and restoration operations are cleared.

## Available APIs

The following table lists the APIs used for saving and restoring the canvas status. For details about the usage and parameters, see [canvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas).

| API | Description |
| :-- | :-- |
| save(): void | Saves the current canvas status (canvas matrix) to the top of the stack. |
| restore(): void | Restores the canvas status (canvas matrix) saved on the top of the stack. |
| restoreToCount(count: number): void | Restores to a given number of canvas statuses (canvas matrices). |

The following shows the sample code and effect:

// Create a pen object.
let pen = new drawing.Pen();
// Set the color to red.
pen.setColor({ alpha: 0xFF, red: 0xFF, green: 0x00, blue: 0x00 });
// Set the stroke width to 20 px.
pen.setStrokeWidth(20);
// Set the stroke effect of the pen.
canvas.attachPen(pen);
// Save the current canvas status. Currently, no scale-up operation is performed. The original status is saved.
canvas.save();
// Scale up the image along the X axis and Y axis by two times.
canvas.scale(2, 2);
// Draw a circle. Because the scale-up operation has been performed, a large circle is drawn.
canvas.drawCircle(VALUE\_300, VALUE\_300, VALUE\_200);
// Restore the canvas to the original status.
canvas.restore();
// Draw a circle. Because the original state is restored, a small circle is drawn.
canvas.drawCircle(VALUE\_300, VALUE\_300, VALUE\_200);
// Remove the stroke effect.
canvas.detachPen();

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/IMfnnuQCTi6z0x8pZ6ksSQ/en-us_image_0000002537765202.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C58D4928BC553BF19BA9B35A107194A7A9A03FB72493222C2E96AC7839214785)
