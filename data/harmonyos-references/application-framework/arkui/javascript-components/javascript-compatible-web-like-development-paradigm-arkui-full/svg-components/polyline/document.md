# polyline

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/AZluZgtBTcGj0J3Aur79XQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C762BF13FCF92E9F16AF0C3FC0AF20C901058E20631476A23D0A15D19EB665C6)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<polyline>** component is used to draw a polyline.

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
Multiple coordinates of the polyline.

The format is \[x1,y1 x2,y2 x3,y3\].

Attribute animations are supported. If the number of coordinates of the animation change value set in the attribute animation is different from the format of the original points, the attribute animation is invalid.

 |

#### Example

<!-- xxx.hml -->
<div class="container">
  <svg fill="white" stroke="blue" width="400" height="400">
    <polyline points="10,110 60,35 60,85 110,10" fill="red"></polyline>
    <polyline points="10,200 60,125 60,175 110,100" stroke-dasharray="10 5" stroke-dashoffset="3"></polyline>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/qKV5IJTtSz-N_Tq4dTuGZg/en-us_image_0000002537766104.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AA9CA66B53CFE7D1435F126D6910065F8B859D8E38C294ACA11B855548F7B9EA)
