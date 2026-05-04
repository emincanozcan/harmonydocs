# polygon

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/EGkJ6EzsTxqB376hS06YFQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6D08AC2CBE0841C6703EC138EC019617410B51881C4F3BFEA1CB6A678C54A678)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<polygon>** component is used to draw a polygon.

#### Required Permissions

None

#### Child Components

The following are supported: [<animate>](../animate/document.md), [<animateMotion>](../animatemotion/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| points | string | \- | No | 
Multiple coordinates of the polygon.

The format is \[x1,y1 x2,y2 x3,y3\].

Attribute animations are supported. If the number of coordinates of the animation change value set in the attribute animation is different from the format of the original points, the attribute animation is invalid.

 |

#### Example

<!-- xxx.hml -->
<div class="container">
  <svg fill="white" stroke="blue" width="400" height="400">
    <polygon points="10,110 60,35 60,85 110,10" fill="red"></polygon>
    <polygon points="10,200 60,125 60,175 110,100" stroke-dasharray="10 5" stroke-dashoffset="3"></polygon>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/7OmQg3u5ReimmA4FV0dLJg/en-us_image_0000002537926044.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=020B01E37665DF6DBBAEC4B44B1D26F7AB13D0A93C11F2F351C0D5356F6315BA)
