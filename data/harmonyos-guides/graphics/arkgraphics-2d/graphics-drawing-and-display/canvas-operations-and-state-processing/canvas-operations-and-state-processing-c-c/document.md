# Canvas Operations and State Processing (C/C++)

#### Overview

After creating or obtaining a canvas, you can perform graphics operations and status processing based on the canvas. Canvas operations are optional. You need to perform canvas operations before subsequent drawing. Otherwise, the canvas operations do not take effect.

Common canvas operations are as follows:

-   Clipping
    
-   Matrix transformation, such as translation, scaling, and rotation
    
-   Status saving and restoration
    

#### Clipping

Clipping is a common operation in graphics processing. It is performed on the canvas and can be used to restrict the drawing region, confining all drawing operations to the specified area. The corresponding effect is displayed only after the clipping operation is performed before drawing.

The following clipping operations are supported:

-   Clipping a rectangle
    
-   Clipping a rounded rectangle
    
-   Clipping a custom path
    
-   Clipping a region
    

## Available APIs

The following table lists the APIs for clipping. For details, see [drawing\_canvas.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-drawing-canvas-h).

| API | Description |
| :-- | :-- |
| void OH\_Drawing\_CanvasClipRect (OH\_Drawing\_Canvas \*, const OH\_Drawing\_Rect \*, OH\_Drawing\_CanvasClipOp clipOp, bool doAntiAlias) | Clips a rectangle. |
| void OH\_Drawing\_CanvasClipRoundRect (OH\_Drawing\_Canvas \*, const OH\_Drawing\_RoundRect \*, OH\_Drawing\_CanvasClipOp clipOp, bool doAntiAlias) | Clips a rounded rectangle. |
| void OH\_Drawing\_CanvasClipPath (OH\_Drawing\_Canvas \*, const OH\_Drawing\_Path \*, OH\_Drawing\_CanvasClipOp clipOp, bool doAntiAlias) | Clips a path. |
| OH\_Drawing\_ErrorCode OH\_Drawing\_CanvasClipRegion (OH\_Drawing\_Canvas \*canvas, const OH\_Drawing\_Region \*region, OH\_Drawing\_CanvasClipOp clipOp) | Clips a rectangle. |

## How to Develop

The following uses the rectangle clipping on the canvas as an example. The logic of other clipping operations is similar. You only need to call the corresponding API and ensure that the data type to be clipped is correct. For details about the usage and parameters, see [drawing\_canvas.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-drawing-canvas-h).

Use the **OH\_Drawing\_CanvasClipRect** API to clip a rectangle. There are four input parameters:

-   The first parameter is the canvas, on which the clipping operation is performed. Ensure that the canvas has been created or obtained. For details, see [Obtaining a Canvas and Displaying Drawing Results (C/C++)](../../canvas-acquisition-and-display-of-drawing-results/obtaining-a-canvas-and-displaying-drawing-results-c-c/document.md).
    
-   The second parameter is the rectangle region to be clipped.
    
-   The third parameter is the clipping operation type, which can be **INTERSECT** or **DIFFERENCE**.
    
-   The fourth parameter is whether anti-aliasing is required.
    

// Create a brush object.
OH\_Drawing\_Brush \*brush = OH\_Drawing\_BrushCreate();
// Set the brush fill color to blue.
OH\_Drawing\_BrushSetColor(brush, 0xff0000ff);
// Set the brush for the canvas.
OH\_Drawing\_CanvasAttachBrush(canvas, brush);
OH\_Drawing\_Rect \*rect = OH\_Drawing\_RectCreate(value400\_, value400\_, value1200\_, value1200\_);
// Clip the rectangle region.
OH\_Drawing\_CanvasClipRect(canvas, rect, OH\_Drawing\_CanvasClipOp::INTERSECT, true);
OH\_Drawing\_Point \*point = OH\_Drawing\_PointCreate(value600\_, value600\_);
// Draw a circle.
OH\_Drawing\_CanvasDrawCircle(canvas, point, value600\_);
// Remove the brush from the canvas.
OH\_Drawing\_CanvasDetachBrush(canvas);
// Destroy the brush object and reclaim the memory occupied by the object.
OH\_Drawing\_BrushDestroy(brush);

| Original Image | Clipped Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/UfZSnQcuSDOwLu7Qh12DOA/en-us_image_0000002568684915.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3014314321A2B6ECA3C76FD898C6E4423A3ED8D47C71E6E14CE5F1EDAAFE334F) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/B3z76XqzTtWsU92qMZI75w/en-us_image_0000002568764925.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8484E37C0F10FC09B3BCA1F3EDD1E40BA187C5952A67A507C54B0D3E813EF352) |

#### Matrix Transformation

Matrix transformation is a common canvas operation. It is a coordinate system conversion used to change graphics.

The following matrix transformation operations are supported:

-   Translation
    
-   Scaling
    
-   Rotation
    

## Available APIs

The following table lists the APIs for matrix transformation. For details, see [drawing\_matrix.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-drawing-matrix-h).

| API | Description |
| :-- | :-- |
| void OH\_Drawing\_CanvasTranslate (OH\_Drawing\_Canvas \*, float dx, float dy) | Translates a canvas by a given distance. |
| void OH\_Drawing\_CanvasScale (OH\_Drawing\_Canvas \*, float sx, float sy) | Scales a canvas. |
| void OH\_Drawing\_CanvasRotate (OH\_Drawing\_Canvas \*, float degrees, float px, float py) | Rotates a canvas by a given angle. A positive value indicates a clockwise rotation, and a negative value indicates a counterclockwise rotation. |
| void OH\_Drawing\_CanvasSkew (OH\_Drawing\_Canvas \*, float sx, float sy) | Skews a canvas. This function premultiplies the current canvas matrix by a skew transformation matrix and applies the resulting matrix to the canvas. The skew transformation matrix is as follows: |1 sx 0| |sy 1 0| |0 0 1|. |

## Translation

Use the **OH\_Drawing\_MatrixCreateTranslation()** API to translate the canvas. The API takes two parameters, which are the translation amount in the horizontal and vertical directions, respectively. The unit is px.

The following shows the sample code and effect:

// Create a brush object.
OH\_Drawing\_Brush\* brush = OH\_Drawing\_BrushCreate();
// Set the fill color.
OH\_Drawing\_BrushSetColor(brush, OH\_Drawing\_ColorSetArgb(RGBA\_MAX, RGBA\_MAX, RGBA\_MIN, RGBA\_MIN));
// Set the brush of the canvas.
OH\_Drawing\_CanvasAttachBrush(canvas, brush);
// Create a matrix object that is translated by 300 px in the horizontal and vertical directions.
OH\_Drawing\_Matrix \*matrix = OH\_Drawing\_MatrixCreateTranslation(value300\_, value300\_);
// Perform matrix transformation on the canvas.
OH\_Drawing\_CanvasConcatMatrix(canvas, matrix);
// Draw a rectangle.
OH\_Drawing\_Rect \*rect = OH\_Drawing\_RectCreate(value200\_, value300\_, value700\_, value600\_);
OH\_Drawing\_CanvasDrawRect(canvas, rect);
// Remove the brush from the canvas.
OH\_Drawing\_CanvasDetachBrush(canvas);
OH\_Drawing\_RectDestroy(rect);
OH\_Drawing\_MatrixDestroy(matrix);

| Original Image | Translated Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/a2gfb4DUToOictuxLo2z4A/en-us_image_0000002537925142.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=428C75A5EDEFD580E90C083AD684A3F6CBDB382C2CB49223A19A31C4E74F9CEA) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/vsIypz3oQ32H_9GRBfcCrA/en-us_image_0000002568684919.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A587C50970E0D6C8EF665FFDC0B281EE48FBC12385758E9BDBB56BDFC78A94AD) |

## Rotation

Use the **OH\_Drawing\_MatrixCreateRotation()** API to rotate the canvas. The API takes three parameters: rotation angle, and X and Y coordinates of the rotation center.

The following shows the sample code and effect:

// Create a brush object.
OH\_Drawing\_Brush\* brush = OH\_Drawing\_BrushCreate();
// Set the fill color.
OH\_Drawing\_BrushSetColor(brush, OH\_Drawing\_ColorSetArgb(RGBA\_MAX, RGBA\_MAX, RGBA\_MIN, RGBA\_MIN));
// Set the brush of the canvas.
OH\_Drawing\_CanvasAttachBrush(canvas, brush);
// Create a rotation matrix object. The three parameters are the rotation angle and X and Y coordinates of the rotation center.
OH\_Drawing\_Matrix\* matrix = OH\_Drawing\_MatrixCreateRotation(45, value200\_, value300\_);
// Perform matrix transformation on the canvas.
OH\_Drawing\_CanvasConcatMatrix(canvas, matrix);
// Draw a rectangle.
OH\_Drawing\_Rect \*rect = OH\_Drawing\_RectCreate(value200\_, value300\_, value700\_, value600\_);
OH\_Drawing\_CanvasDrawRect(canvas, rect);
// Remove the brush from the canvas.
OH\_Drawing\_CanvasDetachBrush(canvas);
OH\_Drawing\_RectDestroy(rect);
OH\_Drawing\_MatrixDestroy(matrix);

| Original Image | Rotated Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/KsnLZ0VMS8yAHgKUjyPaNg/en-us_image_0000002568764929.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DB27F87842E0E510A4D8D751B45200F8FBA0B1E89F7B2EA4B2F3E86A2D60FCDD) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/e9pG7bJrTw2RYgs_DSH8kg/en-us_image_0000002537765204.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=52C412F2D1D284F79631A9AB1F48521D78AA3F5EC37E2E53B9A3295FF621AD39) |

## Scaling

Use **OH\_Drawing\_MatrixCreateScale()** to scale the canvas. The API takes four parameters, which are the scaling factors along the X and Y axes and the X and Y coordinates of the rotation center.

The following shows the sample code and effect:

// Create a brush object.
OH\_Drawing\_Brush\* brush = OH\_Drawing\_BrushCreate();
// Set the fill color.
OH\_Drawing\_BrushSetColor(brush, OH\_Drawing\_ColorSetArgb(RGBA\_MAX, RGBA\_MAX, RGBA\_MIN, RGBA\_MIN));
// Set the brush of the canvas.
OH\_Drawing\_CanvasAttachBrush(canvas, brush);
// Create a scaling matrix object. The four parameters are the X and Y coordinates of the rotation center and the scaling factors in the horizontal and vertical directions.
OH\_Drawing\_Matrix\* matrix = OH\_Drawing\_MatrixCreateScale(2, 2, value200\_, value300\_);
// Perform matrix transformation on the canvas.
OH\_Drawing\_CanvasConcatMatrix(canvas, matrix);
// Draw a rectangle.
OH\_Drawing\_Rect \*rect = OH\_Drawing\_RectCreate(value200\_, value300\_, value700\_, value600\_);
OH\_Drawing\_CanvasDrawRect(canvas, rect);
// Remove the brush from the canvas.
OH\_Drawing\_CanvasDetachBrush(canvas);
OH\_Drawing\_RectDestroy(rect);

| Original Image | Scaled up Image |
| :-- | :-- |
| ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/-PgSyYdXSoql351PWKrdzg/en-us_image_0000002537925144.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FA8BA2062CE5CD6121E16E9403FE1486F13A3BF2A60673ACEC3D2A16959BF03F) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/s_opEc1eTfuugIJ_XRM1fg/en-us_image_0000002568684921.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4CA4EEE162EF609684C268993B39AC678CDD0E9B66ECAFADD27713FCD8B7DFD5) |

#### Saving and Restoring the Canvas Status

The saving operation is used to save the current canvas status to the top of the stack. The restoration operation is used to restore the canvas status saved at the top of the stack. Once the restoration operation is performed, a series of operations such as translation, scaling, and clipping between the saving and restoration operations are cleared.

## Available APIs

The following table lists the APIs used for saving and restoring the canvas status. For details about the usage and parameters, see [drawing\_canvas.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-drawing-canvas-h).

| API | Description |
| :-- | :-- |
| void OH\_Drawing\_CanvasSave (OH\_Drawing\_Canvas \*) | Saves the current canvas status (canvas matrix) to the top of the stack. |
| void OH\_Drawing\_CanvasRestore (OH\_Drawing\_Canvas \*) | Restores the canvas status (canvas matrix) saved on the top of the stack. |
| void OH\_Drawing\_CanvasRestoreToCount (OH\_Drawing\_Canvas \*, uint32\_t saveCount) | Restores to a given number of canvas statuses (canvas matrices). |

## How to Develop

// Create a pen object.
OH\_Drawing\_Pen\* pen = OH\_Drawing\_PenCreate();
// Set the stroke color of the pen.
OH\_Drawing\_PenSetColor(pen, OH\_Drawing\_ColorSetArgb(RGBA\_MAX, RGBA\_MAX, RGBA\_MIN, RGBA\_MIN));
// Set the pen width to 20.
OH\_Drawing\_PenSetWidth(pen, 20);
// Set the pen for the canvas.
OH\_Drawing\_CanvasAttachPen(canvas, pen);
// Save the current canvas status. Currently, no scale-up operation is performed. The original status is saved.
OH\_Drawing\_CanvasSave(canvas);
OH\_Drawing\_Matrix \*matrix = OH\_Drawing\_MatrixCreateScale(2, 2, 2, 2);
// Scale up the canvas.
OH\_Drawing\_CanvasConcatMatrix(canvas, matrix);
OH\_Drawing\_Point\* point = OH\_Drawing\_PointCreate(value300\_, value300\_);
// Draw a circle. Because the scale-up operation has been performed, a large circle is drawn.
OH\_Drawing\_CanvasDrawCircle(canvas, point, value200\_);
// Restore the canvas to the original status.
OH\_Drawing\_CanvasRestore(canvas);
// Draw a circle. Because the original state is restored, a small circle is drawn.
OH\_Drawing\_CanvasDrawCircle(canvas, point, value200\_);
// Remove the pen from the canvas.
OH\_Drawing\_CanvasDetachPen(canvas);
// Destroy the pen object and reclaim the memory occupied by the object.
OH\_Drawing\_PenDestroy(pen);
OH\_Drawing\_PointDestroy(point);
OH\_Drawing\_MatrixDestroy(matrix);

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/4ioeL7m8Qwu9O_-ueYe_XA/en-us_image_0000002568764931.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062048Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=210525A3D5E85B89C8528E8C583BB828830621761551004B754465852BA9367B)
