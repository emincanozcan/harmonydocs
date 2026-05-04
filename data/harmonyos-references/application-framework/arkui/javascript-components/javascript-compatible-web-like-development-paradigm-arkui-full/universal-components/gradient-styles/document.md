# Gradient Styles

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Hz5mtxQPT1C1lKz4HQ7Tsg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062253Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B8356427EC037D0E4D2A2A1FC57E159D5EB45232A67D12A2CD644E6FC2062913)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

Gradient styles are commonly supported and can be set in the **style** attribute or a **.css** file. Gradients enable smooth transition between two or more specified colors.

This framework supports two gradient styles: linear gradient and repeating linear gradient.

#### Linear Gradient/Repeating Linear Gradient

To use the gradient style, you need to specify the transition direction and transition color.

#### \[h2\]Transition Direction

The available values are as follows:

-   **direction**: gradient by direction.
    
-   **angle**: gradient by angle.
    

// xxx.js
background: linear-gradient(direction/angle, color, color, ...);
background: repeating-linear-gradient(direction/angle, color, color, ...);

#### \[h2\]Transition Color

The color can be specified in any of the following formats: #ff0000, #ffff0000, rgb (255, 0, 0), and rgba (255, 0, 0, 1). At least two colors must be specified.

**Parameters**

| Style | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| direction | to <side-or-corner> <side-or-corner> = \[left | right\] | \[top | bottom\] | to bottom (gradient from top to bottom) | No | 
Transition direction, for example, **to left** (gradient from right to left) or

**to bottom right** (gradient from the top left to the bottom right).

 |
| angle | <deg> | 180deg | No | Transition direction, which is the angle between the gradient line and the y-axis (in the clockwise direction), with the geometric center of the element being the origin of coordinates and the horizontal axis being the x-axis. |
| color | <color> \[<length>|<percentage>\] | \- | Yes | Colors among which smooth transitions are rendered. |

**Example**

1.  Gradient from top to bottom (default)
    
    #gradient {
      height: 300px;
      width: 600px;
      /\* Gradient starts from red at the top to green at the bottom. \*/
      background: linear-gradient(red, #00ff00);
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/C58enXGkSOOQ5CU7vRHH7w/en-us_image_0000002537766036.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062253Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8364E6E5B48F9BDF108F97B0FDB9979EBB3847B0E023C0CFA7BBD41ACAD7FCDB)
    
2.  Gradient at an angle of 45°
    
    /\* Gradient at an angle of 45°, changing from red to green \*/
    background: linear-gradient(45deg, rgb(255,0,0),rgb(0, 255, 0));
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/rVJN8_2YSa-LCGsyy2uJQw/en-us_image_0000002537925976.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062253Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C6776771D8E3B8F528B2FF9EA0832FE654B8249FE78DCAF6D6B8CFD0C700925C)
    
3.  Gradient from left to right
    
    /\* Gradient from left to right, which is available in the 270 px width between the left 90 px and the left 360 px (600\*0.6) \*/
    background: linear-gradient(to right, rgb(255,0,0) 90px, rgb(0, 255, 0) 60%);
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/UG3wPWMgReO6OqvI4_u-qA/en-us_image_0000002568685753.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062253Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9AFFD43D3C23741B3C0C73A4CD989539226D9E913F6B7233CD7397548D453191)
    
4.  Repeating gradient
    
    /\* Repeating gradient from left to right, the area of which is 30 px (60 – 30) and the opacity is 0.5 \*/
    background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30px,rgba(0, 0, 255, .5) 60px);
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/RaOYUkVfSxOpaYCUW7Uk1w/en-us_image_0000002568765763.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062253Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0DB4363D0ED8F4A202352AD1743CD54704B33876DA6F209BF7CA21BBB1625E8)
