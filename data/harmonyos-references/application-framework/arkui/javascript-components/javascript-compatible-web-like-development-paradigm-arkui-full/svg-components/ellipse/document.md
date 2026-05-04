# ellipse

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/QwWZSmUKRY6Ruwrgtv8Wqg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C111AAC43DFCCE2F01051063CD63A70281B6877A85BB41F48A6E5A825DF0E6C1)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<ellipse>** component is used to draw oval shapes.

#### Required Permissions

None

#### Child Components

The following are supported: [<animate>](../animate/document.md), [<animateMotion>](../animatemotion/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| cx | <length>|<percentage> | 0 | No | X-coordinate of the oval shape. Attribute animations are supported. |
| cy | <length>|<percentage> | 0 | No | Y-coordinate of the oval shape. Attribute animations are supported. |
| rx | <length>|<percentage> | 0 | No | Radius of the oval shape on the x-axis. Attribute animations are supported. |
| ry | <length>|<percentage> | 0 | No | Radius of the oval shape on the y-axis. Attribute animations are supported. |

#### Example

<!-- xxx.hml -->
<div class="container">
  <svg fill="white" width="400" height="400">
    <ellipse cx="60" cy="200" rx="50" ry="100" stroke-width="4" fill="red" stroke="blue"></ellipse>
    <ellipse cx="220" cy="200" rx="100" ry="50" stroke-width="5" stroke="red" stroke-dasharray="10 5" stroke-dashoffset="3"></ellipse>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/VqHub3ZAR6GvFV0FU12zNQ/en-us_image_0000002537926042.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=18ACC5E5AABA633EF3D64822CCE07C6C5CE833B7991B198ADDFABE448FB73BE6)
