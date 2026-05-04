# Overview

In interpolation mode, frame calculation is performed to generate an intermediate predicted frame between two adjacent real frames. As shown in the following figure, frame N-1 and frame N are two real frames and frame N-0.5 is a predicted frame between them. The pixel points of an interpolated predicted frame can usually be found in the previous and next frames, so the frame generation effect in interpolation mode is better than that in extrapolation mode. There may be a response latency of one to two frames because frame N can be displayed only after frame N-0.5 is generated and displayed.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/1RsSc6gERWSH8E7nE2i__A/en-us_image_0000002418797337.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FF3699B1E6639416F534428A3E5056278F72D3B8723CE2526C73228ECDA8F09F "Click to enlarge")
