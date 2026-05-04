# svg

The **<svg>** component is a basic container. It can be used as the root node of an SVG document or be used to nest an SVG fragment into an SVG document.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/GdlcucALSRyj_zjTMryH1w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A9579EA3973BD4BEEE89AB7C21E8811027E0912C17BAFF19D6FE801430F8DE58)

-   This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.
    
-   The width and height must be defined for the **<svg>** parent component or **<svg>** component. Otherwise, the component is not drawn.
    

#### Required Permissions

None

#### Child Components

The following are supported: [<svg>](#), [<rect>](../rect/document.md), [<circle>](../circle/document.md), [<ellipse>](../ellipse/document.md), [<path>](../path/document.md), [<line](../line/document.md), [<polygon>](../polygon/document.md), [<polyline>](../polyline/document.md), [<text>](../text/document.md), [<animate>](../animate/document.md), and [<animateTransform>](../animatetransform/document.md).

#### Attributes

The [universal attributes](../universal-attributes/document.md) and the attributes listed below are supported. The configured universal attributes are passed to the child components.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| id | string | \- | No | Unique ID of the component. |
| width | <length>|<percentage> | \- | No | Component width. |
| height | <length>|<percentage> | \- | No | Component height. |
| x | <length>|<percentage> | \- | No | X-coordinate of the current **<svg>** component. The settings do not work for the root **<svg>** node. |
| y | <length>|<percentage> | \- | No | Y-coordinate of the current **<svg>** component. The settings do not work for the root **<svg>** node. |
| viewBox | string | \- | No | View box of the current **<svg>** component. The supported format is <number number number number>. The four parameters indicate **min-x**, **min-y**, **width**, and **height**, respectively. The width and height of the view box are different from those of the **<svg>** component. The view box is scaled in center-aligned mode. |

#### Example

<!-- xxx.hml -->
<div class="container">
  <svg width="400" height="400">
    <svg width="200" height="200" viewBox="0 0 100 100">
      <rect x="10" y="10" width="80" height="80" fill="#00FF00"></rect>
    </svg>
    <rect x="10" y="10" width="80" height="80" fill="red" ></rect>
    <svg x="0" y="0" width="200" height="200" viewBox="0 0 200 200">
      <rect x="10" y="10" width="80" height="80" fill="red"></rect>
    </svg>
    <svg x="0" y="0" width="200" height="200" viewBox="0 0 400 400">
      <rect x="10" y="10" width="80" height="80" fill="blue"></rect>
    </svg>
  </svg>
</div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/xTEG34s7Rs6DtSeFrjL1sw/en-us_image_0000002568685817.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F352BE14527BA392A71ECDCE27D8ABE478B52FCA267D1C1EE0DBE45EAEF28843)
