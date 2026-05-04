# text

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Ea1MB4-mTneu0de-hYaOBQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B0CE8F4F37C83057E0002381C9F5AF891B338FA3A55AAEEFCC6F630B65546E8E)

-   This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.
    
-   The text content must be written in the content area. The **tspan** sub-element label can be nested to segment the text content. The **textPath** sub-element label can be nested to draw the text content based on the specified path.
    
-   **<text>** can be nested only by the parent element label **svg**.
    
-   Only the default font **sans-serif** is supported.
    

The **<text>** component is used to display a piece of textual information.

#### Required Permissions

None

#### Child Components

The following are supported: [<tspan>](../tspan/document.md), [<textpath>](../textpath/document.md), [<animate>](../animate/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The attributes in the following table are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| x | <length> | <percentage> | 0 | No | X-coordinate of the upper left corner of the component. |
| y | <length> | <percentage> | 0 | No | Y-coordinate of the upper left corner of the component. |
| dx | <length> | <percentage> | 0 | No | Offset of the text on the x-axis. |
| dy | <length> | <percentage> | 0 | No | Offset of the text on the y-axis. |
| rotate | number | 0 | No | Rotation of the text around its lower left corner. A positive number indicates clockwise rotation, and a negative number indicates counterclockwise rotation. |
| font-size | <length> | 30px | No | Font size. |
| fill | <color> | black | No | Fill color of the text. |
| fill-opacity | number | 1.0 | No | Fill opacity of the text. |
| opacity | number | 1 | No | Opacity of an element. The value ranges from **0** to **1**. The value **1** means opaque, and **0** means completely transparent. Attribute animations are supported. |
| stroke | <color> | black | No | Stroke color. |
| stroke-width | number | 1px | No | Stroke width. |
| stroke-opacity | number | 1.0 | No | Stroke opacity. |

#### Example

/\* xxx.css \*/
.container {
    flex-direction: row;
    justify-content: flex-start;
    align-items: flex-start;
    height: 1000px;
    width: 1080px;
}

<!-- xxx.hml -->
<div class="container">
  <svg>
    <text x="20px" y="0px" font-size="30" fill="blue">test x|y</text>
    <text x="150" y="15" font-size="30" fill="blue">test x|y</text>
    <text x="300" y="30" font-size="30" fill="blue" opacity="0.1">test opacity</text>
    <text dx="20" y="30" dy="50" fill="blue" font-size="30">test dx|dy|fill|font-size</text>
    <text x="20" y="150" fill="blue" font-size="30" fill-opacity="0.2">test fill-opacity</text>
    <text x="20" y="200" fill="red" font-size="40">test 0123456789</text>
    <text x="20" y="250" fill="red" font-size="40" fill-opacity="0.2">Test</text>
    <text x="20" y="300" rotate="30" fill="red" font-size="40">test rotate</text>
    <text x="20" y="350" fill="blue" font-size="40" stroke="red" stroke-width="2">test stroke</text>
    <text x="20" y="400" fill="white" font-size="40" stroke="red" stroke-width="2" stroke-opacity="0.5">test stroke-opacity</text>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/rhCGPnYKQiiHMU_aHDgU8A/en-us_image_0000002568685821.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=36BEECB2B5B22550AA854BAE6AE0943B93B7D03CDA39AC9BFBE632213138691E)

Attribute animation example

/\* xxx.css  \*/
.container {
    flex-direction: row;
    justify-content: flex-start;
    align-items: flex-start;
    height: 3000px;
    width: 1080px;
}

<!-- xxx.hml -->
<div class="container">
  <svg>
    <text y="50" font-size="30" fill="blue">
        text attribute x|opacity|rotate
      <animate attributeName="x" from="100" by="400" dur="3s" repeatCount="indefinite"></animate>
      <animate attributeName="opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
      <animate attributeName="rotate" from="0" to="360" dur="3s" repeatCount="indefinite"></animate>
    </text>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/UZuaDduzTw2z3_2SGi0uWQ/en-us_image_0000002568765831.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DF48328C11BF0115B490CA44613DE21699DC8B4E2A4B3C45F719E12187502706)

<!-- xxx.hml -->
<div class="container">
  <svg>
    <text x="20" y="200" fill="blue">
      text attribute font-size
      <animate attributeName="font-size" from="10" to="50" dur="3s" repeatCount="indefinite">
      </animate>
    </text>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/9CC0fa2TStahfMwZFRSNUg/en-us_image_0000002537766106.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8428C02D4F55EB4E5A6E32DF5CEF01469A3F253D85B3B6FB3FD9FDA884A65B11)

<!-- xxx.hml -->
<div class="container">
  <svg>
    <text x="20" y="250" font-size="25" fill="blue" stroke="red">
      text attribute stroke
      <animate attributeName="stroke" from="red" to="#00FF00" dur="3s" repeatCount="indefinite"></animate>
    </text>
    <text x="300" y="250" font-size="25" fill="white" stroke="red">
      text attribute stroke-width-opacity
      <animate attributeName="stroke-width" from="1" to="5" dur="3s" repeatCount="indefinite"></animate>
      <animate attributeName="stroke-opacity" from="0.01" to="0.99" dur="3s" repeatCount="indefinite"></animate>
    </text>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/25pxrPjPSFCO3QTymvrsJA/en-us_image_0000002537926046.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7115341573379CFE7B8C0641EE66CEEC3DCAFA352C4F2E006D6BCB7596363BC8)
