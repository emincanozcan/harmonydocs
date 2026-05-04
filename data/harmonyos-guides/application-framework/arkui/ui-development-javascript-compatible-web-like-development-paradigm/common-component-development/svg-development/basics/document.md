# Basics

The **<svg>** component is used as the root node of the SVG canvas and can be nested in the SVG. For details, see [svg](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-svg).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/bwOhAHHESRa5uy3PZnzR8A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0835439CE1B15D0D325544942132BB451C03C5D73564AF14C0AD7F17A975181C)

The width and height must be defined for the **<svg>** parent component or **<svg>** component. Otherwise, the component is not drawn.

#### Creating an <svg> Component

Create an **<svg>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container">
  <svg width="400" height="400">  </svg>
</div>

/\* xxx.css \*/
.container{
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
svg{
  background-color: blue;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/fRAZyyRAR4Gy7mxzDMrPWA/en-us_image_0000002537764958.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=011B8A5E943CD869DEB4038BAB4C3EFDC1CA01A3A615F3A09736C1DBF604C3EE)

#### Setting Attributes

Set the **width**, **height**, **x**, **y**, and **viewBox** attributes to define the width, height, x-coordinate, y-coordinate, and SVG viewport of the **<svg>** component.

<!-- xxx.hml -->
<div class="container">
  <svg width="400" height="400" viewBox="0 0 100 100">    
    <svg class="rect" width="100" height="100" x="20" y="10">    
    </svg>  
  </svg>
</div>

/\* xxx.css \*/
.container{
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
svg{
  background-color: yellow;
}
.rect{
  background-color: red;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/o34OMNLWSBCbSYgyS9pjEQ/en-us_image_0000002537924898.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=49AF91AD4396F38B89BC7364BB19DBADE7B1EC615AF69A32492CE9CA3E5CF5A2)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/1IBIbRdfR6abhAydGzXTFw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BC7B2F1D21539138AF56D841D12B735CB5FD0FA961EFA78F688FECD3C84CD446)

-   If the **<svg>** component is the root node, the x-axis and y-axis attributes are invalid.
    
-   If the width and height of **viewBox** are inconsistent with those of the **<svg>** component, the view box will be scaled in center-aligned mode.
