# line

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/0tJMRXffRn6mVE1HhwcBhQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1D9A68F071477A6212DB1EEB617741601F2A678C2B140D0A255692D62534D1DA)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<line>** component is used to draw a line.

#### Required Permissions

None

#### Child Components

The following are supported: [animate](../animate/document.md), [animateMotion](../animatemotion/document.md), and [animateTransform](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| x1 | <length>|<percentage> | \- | No | X-coordinate of the start point of the line. Attribute animations are supported. |
| y1 | <length>|<percentage> | \- | No | Y-coordinate of the start point of the line. Attribute animations are supported. |
| x2 | <length>|<percentage> | \- | No | X-coordinate of the end point of the line. Attribute animations are supported. |
| y2 | <length>|<percentage> | \- | No | Y-coordinate of the end point of the line. Attribute animations are supported. |

#### Example

<!-- xxx.hml -->
<div class="container">
    <svg width="400" height="400">
        <line x1="10" x2="300" y1="50" y2="50" stroke-width="4" fill="white" stroke="blue"></line>
        <line x1="10" x2="300" y1="100" y2="100" stroke-width="4" fill="white" stroke="blue"></line>
        <line x1="10" x2="300" y1="150" y2="150" stroke-width="10" stroke="red" stroke-dasharray="5 3"
            stroke-dashoffset="3"></line>
        <!--round: At the end of each path the stroke is extended by a half circle with a diameter equal to the stroke width. -->
        <line x1="10" x2="300" y1="200" y2="200" stroke-width="10" stroke="black" stroke-linecap="round"></line>
        <!--butt: The stroke for each path does not extend beyond its two endpoints. -->
        <line x1="10" x2="300" y1="220" y2="220" stroke-width="10" stroke="black" stroke-linecap="butt"></line>
        <!-- square: At the end of each path the stroke is extended by a half circle, with the width being equal to half of the stroke width, and the height being equal to the stroke width. -->
        <line x1="10" x2="300" y1="240" y2="240" stroke-width="10" stroke="black" stroke-linecap="square"></line>
    </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/6IOizf3DRP6GrSGQxO3eIA/en-us_image_0000002568765829.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4158B29AA0BF3356C8CFE0E4BA1F64A464A98D49A7D1FB0FF61E892419D22DAE)
