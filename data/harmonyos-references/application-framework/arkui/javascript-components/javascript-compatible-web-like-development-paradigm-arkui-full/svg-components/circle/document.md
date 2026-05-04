# circle

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/j1YUmJrrTF-BBPkR6tNY-Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C40F52C4EC83C55F2BBD32F17D9BC5CFBB4BD3F6C73D2F5B169DF98AFE8B562F)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<circle>** component is used to draw circles.

#### Required Permissions

None

#### Child Components

The following are supported: [<animate>](../animate/document.md), [<animateMotion>](../animatemotion/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| cx | <length>|<percentage> | 0 | No | X-coordinate of the circle center. Attribute animations are supported. |
| cy | <length>|<percentage> | 0 | No | Y-coordinate of the circle center. Attribute animations are supported. |
| r | <length>|<percentage> | 0 | No | Radius of the circle. Attribute animations are supported. |

#### Example

<!-- xxx.hml -->
<div class="container">
  <svg fill="white" width="400" height="400">
    <circle cx="60" cy="200" r="50" stroke-width="4" fill="red" stroke="blue"></circle>
    <circle cx="180" cy="200" r="50" stroke-width="10" stroke="red" stroke-dasharray="10 5" stroke-dashoffset="3"></circle>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/_D0FW8wrSS2w3mk6EdUD3A/en-us_image_0000002537766102.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6B874F5B6D80D0FD719410A24B2D04ED34FEACA182E2704CFB578173E5311A28)
