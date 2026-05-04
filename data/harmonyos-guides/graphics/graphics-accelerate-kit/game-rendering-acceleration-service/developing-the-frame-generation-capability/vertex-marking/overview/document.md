# Overview

Vulkan is supported for vertex marking since version 6.0.0(20).

The frame generation capability provides two motion estimation modes, that is, basic mode and enhanced mode. If you choose the enhanced mode, you need to additionally mark the draw calls for drawing vertices. Compared with the basic mode, the enhanced mode has a better frame generation effect in game scenes where the camera and objects move quickly, with significantly less blurring artifacts. This section describes the motion estimation principles and vertex marking methods of the enhanced mode.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/ke5BnUQUQ8CYYFYCWdUmjw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0700233747913593CB2CDA53BD165C6FD295427EAA865B39D9D2D2A050D07C0D)

Draw calls refer to the draw commands processed in the graphics driver library (providing the OpenGL ES and Vulkan graphics APIs). Examples of draw calls include **glDrawElements**, **glDrawArrays**, **glDrawElementsInstanced**, and **vkCmdDraw**.

| 
Motion Estimation Mode

 | 

Description

 |
| :-- | :-- |
| 

Basic mode

 | 

Motion estimation is performed based on the color, depth, and camera matrix information about historical frames.

 |
| 

Enhanced mode

 | 

The geometric vertex information about historical frames is used for more accurate motion estimation to draw predicted frames with higher quality, but you have to mark the draw calls for drawing vertices. This mode applies only to phones and tablets equipped with Maleoon 910 GPU or later. On an unsupported device, it will switch to the basic mode by default.

 |
