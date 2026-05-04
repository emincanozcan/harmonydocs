# Gradient Styles

Gradient styles are commonly supported and can be set in the **style** attribute or a **.css** file. Gradients enable smooth transition between two or more specified colors.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/TJ51aA77S4C9UogS66LWsw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=54992C8E2149291059A85D52FF7B0BE6E3342756F477DF7E7077D47956F3B8D4)

The APIs of this module are supported since API version 8. Updates will be marked with a superscript to indicate their earliest API version.

The development framework supports two gradient styles: linear gradient and repeating linear gradient.

#### Linear Gradient/Repeating Linear Gradient

To use the gradient style, you must specify the transition direction and transition color.

#### \[h2\]Transition Direction

You can specify the transition direction through **direction** or **angle**.

-   **direction**: gradient by direction.
    
-   **angle**: gradient by angle.
    

background: linear-gradient(direction/angle, color, color, ...);
background: repeating-linear-gradient(direction/angle, color, color, ...);

#### \[h2\]Transition Color

The color can be specified in any of the following formats: #ff0000, #ffff0000, rgb(255, 0, 0), and rgba(255, 0, 0, 1). At least two colors must be specified.

**Parameters**

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| direction | to <side-or-corner> <side-or-corner> = \[left | right\] || \[top | bottom\] | to bottom (gradient from top to bottom) | No | Transition direction. For example, **to left** (gradient from right to left) or **to bottom right** (gradient from upper left corner to lower right corner). |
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
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/kya55chFSAuPEnkBRxQtIA/en-us_image_0000002568685999.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5E943B8203CEE85D61266060F3353D0FD65AC58A300BFEC68306B17E277EB67B)
    
2.  Gradient at an angle of 45°
    
    /\* Gradient at an angle of 45°, changing from red to green \*/
    background: linear-gradient(45deg, rgb(255, 0, 0),rgb(0, 255, 0));
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/xF4QaLCxTV6E47O56sKzww/en-us_image_0000002568766009.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6E7FD26AFD97B30C9F778731E1F439B3982F92C0C8843B10FF3160A2D85FC476)
    
3.  Gradient from left to right
    
    /\* Gradient from left to right, which is available in the 270 px width between the left 90 px and the left 360 px (600\*0.6) \*/
    background: linear-gradient(to right, rgb(255, 0, 0) 90px, rgb(0, 255, 0) 60%);
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/frtHjPbVTBSu6KsUTGcr0Q/en-us_image_0000002537766284.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9A2039B691121A0886586ED3894130150B19AA82AFEEFCD55F189B3D472B1826)
    
4.  Repeating gradient
    
      /\* Repeating gradient from left to right, the area of which is 30 px (60 – 30) and the opacity is 0.5 \*/
    background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30vp,rgba(0, 0, 255, .5) 60vp);
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/LULhmhUETc6OzZiRtaGHsw/en-us_image_0000002537926224.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062300Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BF523908DE6E26E4538FD699A5AE4F85153FF5BC4114A399B8304D139630861)
