# CanvasRenderingContext2D

**CanvasRenderingContext2D** allows you to draw rectangles and text on a canvas.

**Example**

<!-- xxx.hml -->
<div>
    <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
    <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
</div>

// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas1;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.stroke();
  },
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/05FxSjGhSPyd-eUGn2uS-w/en-us_image_0000002568685991.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=07D190E17E51137AB79BA41729ED7E29A442B246F9B78CDEAE985A4BB882D5EE)

#### fillRect()

Fills a rectangle on the canvas.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| x | number | X-coordinate of the upper left corner of the rectangle. |
| y | number | Y-coordinate of the upper left corner of the rectangle. |
| width | number | Width of the rectangle. |
| height | number | Height of the rectangle. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Hwmulgo9TUWG7ORFu2ZVfg/en-us_image_0000002568766001.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ADEBE4AFB2A7B8B514916FA580AF7248FB950BDD0510F781112407E03D01D3C8)

ctx.fillRect(20, 20, 200, 150);

#### fillStyle

Sets the style to fill an area.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| color | <color> | Color used to fill the area |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/YLLZaTmFT5CquGMc6W1r_Q/en-us_image_0000002537766276.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CE6486E576E2A871F701F3DE2A5821E1F17DD53D27C7F10336EB1275111A4E9A)

ctx.fillStyle = '#0000ff';
ctx.fillRect(20, 20, 150, 100);

#### strokeRect()

Draws a rectangle stroke on the canvas.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| x | number | X-coordinate of the upper left corner of the rectangle. |
| y | number | Y-coordinate of the upper left corner of the rectangle. |
| width | number | Width of the rectangle. |
| height | number | Height of the rectangle. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/zASf2a13RC2kgrFMgKStTA/en-us_image_0000002537926216.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E8AEE628B2CFBE2E475BBC292A2C489DED6527BEDDB88DE5774690CD159DF82B)

ctx.strokeRect(30, 30, 200, 150);

#### fillText()

Draws filled text on the canvas.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| text | string | Text to draw. |
| x | number | X-coordinate of the lower left corner of the text. |
| y | number | Y-coordinate of the lower left corner of the text. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/bqdFgOiYRkqPWsciyDObEQ/en-us_image_0000002568685993.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD4172732B968F1940889FF7D1FFD79F2A53774CDD638CB3D10EFAF5CC56558C)

ctx.font = '35px sans-serif';
ctx.fillText("Hello World!", 20, 60);

#### lineWidth

Sets the width of a line.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| lineWidth | number | Line width. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/6C9Nm-DlQ4Sg7Qff4R5-uw/en-us_image_0000002568766003.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F91B7395ED6801C5F8CA2B64FA1DC14CF5945F592F666D72B2CC96FB033E79B0)

ctx.lineWidth = 5;
ctx.strokeRect(25, 25, 85, 105);

#### strokeStyle

Sets the stroke style.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| color | <color> | Color of the stroke. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/2p-aV7wkTt6fMMG-D8_Cmg/en-us_image_0000002537766278.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AD78C80563EBE90FD926C9802F3C2855E9461324CF77E59D9E770AC6C645DA0F)

ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);

#### \[h2\]stroke()5+

Draws a stroke.

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/uXMizROYQGWB-nOtcrDtDg/en-us_image_0000002537926218.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=789EE14BB9D1A0F7B4A4B0FE44758D4BB4EDB4D413383C03FAC25DBC21751A72)

ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();

#### \[h2\]beginPath()5+

Creates a drawing path.

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/EfnkJvc1QSeKvNKZnV3HgA/en-us_image_0000002568685995.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F8CBB94A183EBA22EBA001B1FC2D9D6EEC4D2082F4A202E749780D6C41D92955)

ctx.beginPath();
ctx.lineWidth = '6';
ctx.strokeStyle = '#0000ff';
ctx.moveTo(15, 80);
ctx.lineTo(280, 80);
ctx.stroke();

#### \[h2\]moveTo()5+

Moves a drawing path to a target position on the canvas.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| x | number | X-coordinate of the target position. |
| y | number | Y-coordinate of the target position. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/gVC2AogET2urRZ39x8EWhw/en-us_image_0000002568766005.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=366C871C431A19295E93970DF5C71CB7AC70622ACE86EF31023DFFFD409F4A19)

ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();

#### \[h2\]lineTo()5+

Connects the current point to a target position using a straight line.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| x | number | X-coordinate of the target position. |
| y | number | Y-coordinate of the target position. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/25dBFH57TPiU7zpnCLoadQ/en-us_image_0000002537766280.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=254BA1C8977FC7993C617F9363987E029A86AB64046112AD3B0CD6C992E9FBE8)

ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();

#### \[h2\]closePath()5+

Draws a closed path.

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/PXGUANKMS1mEe3ebgvaRCw/en-us_image_0000002537926220.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B87CB206EE117B61742D7FF527671C1C2F755F6CECCB2BC1AEA9990A5FB37757)

ctx.beginPath();
ctx.moveTo(30, 30);
ctx.lineTo(110, 30);
ctx.lineTo(70, 90);
ctx.closePath();
ctx.stroke();

#### font

Sets the font style.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| value | string | Font style. **sans-serif**, **serif**, and **monospace** are supported. The default value is **30px HYQiHei-65S**. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/VbRAucJNRAeLe055-WVjiw/en-us_image_0000002568685997.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=06299C0BEA4E686A42706313EBC8140A434112975BAEB3256FD98DF743077CB7)

ctx.font = '30px sans-serif';
ctx.fillText("Hello World", 20, 60);

#### textAlign

Sets the text alignment mode.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| align | string | 
Available values are as follows:

\- **left** (default): The text is left-aligned.

\- **right**: The text is right-aligned.

\- **center**: The text is center-aligned.

 |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/DCD-oeIMSsKHdG1xuxh0ZQ/en-us_image_0000002568766007.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D5AB0EFFB020460DAC86C07D75320EE7D8C6E2B68251BABC2CC1BC3ED0B503B2)

ctx.strokeStyle = '#0000ff';
ctx.moveTo(140, 10);
ctx.lineTo(140, 160);
ctx.stroke();

ctx.font = '18px sans-serif';

// Show the different textAlign values
ctx.textAlign = 'left';
ctx.fillText('textAlign=left', 140, 100);
ctx.textAlign = 'center';
ctx.fillText('textAlign=center',140, 120);
ctx.textAlign = 'right';
ctx.fillText('textAlign=right',140, 140);

#### arc()5+

Draws an arc on the canvas.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| x | number | X-coordinate of the center point of the arc. |
| y | number | Y-coordinate of the center point of the arc. |
| radius | number | Radius of the arc. |
| startAngle | number | Start radian of the arc. |
| endAngle | number | End radian of the arc. |
| anticlockwise | boolean | 
Whether to draw the arc counterclockwise.

**true**: Draw the arc in a counterclockwise direction.

**false**: Draw the arc in a clockwise direction.

Default value: **false**.

 |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/INznWzJNQiqrLmpabwyGfg/en-us_image_0000002537766282.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BD81FE57AD4F1F6CB9EE7A05AD7A579291D74204AB7EA9FC49DC8D36CFD2814)

ctx.beginPath();
ctx.arc(100, 75, 50, 0, 6.28);
ctx.stroke();

#### \[h2\]rect()5+

Creates a rectangle on the canvas.

**Parameters**

| Parameter | Type | Description |
| :-- | :-- | :-- |
| x | number | X-coordinate of the upper left corner of the rectangle. |
| y | number | Y-coordinate of the upper left corner of the rectangle. |
| width | number | Width of the rectangle. |
| height | number | Height of the rectangle. |

**Example**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/7qJ4ZThHQIG4Vkr-EyI2NA/en-us_image_0000002537926222.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062259Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1726CAA999FC6F4D97336E156DC5560591E47C24BF05F06C7E94B8DBEA423964)

ctx.rect(20, 20, 100, 100); // Create a 100\*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
