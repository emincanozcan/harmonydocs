# rect

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/AJit0a5HRjetOsQz5VIhvA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=532CC8713BABFB8C3A77BA0B3A3CF41013BE9787BA808A406ACCDAE2A4E05030)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<rect>** component is used to draw rectangles and rounded rectangles.

#### Required Permissions

None

#### Child Components

The following are supported: [<animate>](../animate/document.md), [<animateMotion>](../animatemotion/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| width | <length>|<percentage> | 0 | No | Width of the rectangle. Attribute animations are supported. |
| height | <length>|<percentage> | 0 | No | Height of the rectangle. Attribute animations are supported. |
| x | <length>|<percentage> | 0 | No | X-coordinate of the upper left corner of the rectangle. Attribute animations are supported. |
| y | <length>|<percentage> | 0 | No | Y-coordinate of the upper left corner of the rectangle. Attribute animations are supported. |
| rx | <length>|<percentage> | 0 | No | Radius of the rectangle rounded corner in the x-axis direction. Attribute animations are supported. |
| ry | <length>|<percentage> | 0 | No | Radius of the rectangle rounded corner in the y-axis direction. Attribute animations are supported. |

#### Example

<!-- xxx.hml -->
<div class="container">
  <svg fill="white" width="400" height="400">
    <rect width="100" height="100" x="10" y="20" stroke-width="4" stroke="blue" id="rectId"></rect>
    <rect width="100" height="100" x="150" y="20" stroke-width="4" stroke="blue" rx="10" ry="10"></rect>
    <rect width="100" height="100" x="10" y="130" stroke-width="10" fill="red" stroke="blue" rx="10" ry="10"></rect>
    <rect width="100" height="100" x="150" y="130" stroke-width="10" stroke="red" rx="10" ry="10" stroke-dasharray="5 3" stroke-dashoffset="3"></rect>
    <rect width="100" height="100" x="20" y="270" stroke-width="4" stroke="blue" transform="rotate(-10)"></rect>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/y5S7ya_yRJCpTubna9jFgA/en-us_image_0000002568765827.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=60369EA44A8EA04CDE6A9776B368FB926C2E4168148501592BD44A119C27CBDE)
