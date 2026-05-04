# path

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/6ixVNvIWQymBxkCMifVfHw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=06B5A7F175E4580C6FD67DEC8A1768DFC225723D60739DA677D03BD08B87C778)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<path>** component is used to draw a path.

#### Required Permissions

None

#### Child Components

The following are supported: [<animate>](../animate/document.md), [<animateMotion>](../animatemotion/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported. The configured universal attributes are passed to the child components.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| d | string | \- | No | 
Shape of the path. The value contains a group of character instructions. Uppercase letters are absolute paths, and lowercase letters are relative paths.

The meanings of the letters are as follows:

\- M/m = moveto

\- L/l = lineto

\- H/h = horizontal lineto

\- V/v = vertical lineto

\- C/c = curveto

\- S/s = smooth curveto

\- Q/q = quadratic Belzier curve

\- T/t = smooth quadratic Belzier curveto

\- A/a = elliptical Arc

\- Z/z = closepath

 |

#### Example

<!-- xxx.hml -->
<div class="container">
    <svg width="400" height="400">
        <path d="M 10,30 A 20,20 0,0,1 50,30 A 20,20 0,0,1 90,30 Q 90,60 50,90 Q 10,60 10,30 z"
          stroke="blue" stroke-width="3" fill="red">
        </path>
    </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/Rn8ar4ESQWGE1c91opTb_g/en-us_image_0000002568685819.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=703CA119C83B02340766B0E1789F842BD3E30A2CE97A4F82883CA8F8979530D0)
