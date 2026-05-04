# Path Drawing

The [<svg>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-svg) component uses instructions **M** (start point), **H** (horizontal line), and **a** (drawing an arc to a specified position) to control a path and sets the fill colors to create a pie chart.

<!-- xxx.hml -->
<div class="container">
  <svg fill="#00FF00" x="100" y="400">
    <path d="M300,200 h-150 a150 150 0 1 0 150 -150 z" fill="red" stroke="blue" stroke-width="5" >    
    </path> 
    <path d="M275,175 v-150 a150 150 0 0 0 -150 150 z" fill="yellow" stroke="blue" stroke-width="5">    
    </path>
  </svg>
</div>

/\* xxx.css \*/
.container {
  flex-direction: row;
  justify-content: flex-start;
  align-items: flex-start;
  height: 1200px;
  width: 600px;
  background-color: #F1F3F5;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/qPhhxiQtRQqHurLBfd38ZA/en-us_image_0000002568764685.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=33CCFC64C039BD00974AA5D1C7406C340D3ACD3B43905A4D0AC0653D36BAA2D7)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/GDV-RNPuTnG8LN2i_od9jQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B1858D86733E85C72564AA9ED3FB9D78E2F389C5FC14C440B90D1501C236847F)

-   M/m = moveto The **x** and **y** parameters indicate the destination X and Y coordinates of a point. The **M** command only moves the brush, but does not draw a line between two points. Therefore, the **M** command is often used at the beginning of a path to indicate the start point.
    
-   L/l = lineto The **x** and **y** parameters indicate the X and Y coordinates of a point. The **L** command draws a line between the current position and the destination position (the previous point of the brush).
    
-   H/h = horizontal lineto Draws a horizontal line.
    
-   V/v = vertical lineto Draws a vertical line.
    
-   C/c = curveto Draws a cubic Bézier curve. Three groups of coordinate parameters are required: **x1 y1**, **x2 y2**, **x y**.
    
-   S/s = smooth curveto Draws a cubic Bézier curve. Two groups of coordinate parameters are required: **x2 y2**, **x y**.
    
-   Q/q = quadratic Bezier curve Draws a quadratic Bézier curve. Two groups of coordinate parameters are required: **x1 y1**, **x y**.
    
-   T/t = smooth quadratic Bezier curveto Draws a quadratic Bézier curve. One group of coordinate parameters are required: **x y**.
    
-   A/a = elliptical Arc Draws an arc. The following parameters are required: **rx ry x-axis-rotation** (rotation angle), **large-arc-flag** (angle), **sweep-flag** (arc direction), and **x y**. **large-arc-flag** determines whether the arc is less than 180 degrees. **0** indicates yes, and **1** indicates no. **sweep-flag** indicates the direction in which an arc is drawn. **0** indicates that the arc is drawn counterclockwise from the start point to the end point. **1** indicates that the arc is drawn clockwise from the start point to the end point.
    
-   Z/z = closepath Draws a straight line from the current point to the start point of the path.
