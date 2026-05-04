# Overview

In extrapolation mode, frame calculation is performed to generate a future predicted frame based on two adjacent real frames. As shown in the following figure, frame N-1 and frame N are two real frames and frame N+0.5 is a future predicted frame. There is no response latency caused by extrapolation because it does not change the interframe order of the rendering timeline and the display timeline. However, if there is a large difference between the two real frames or the camera/object motion direction changes abruptly, blurring artifacts can easily occur on the image edges and object edges in the predicted frame.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/WY4SHvvyTYuHiuqzt-0gEw/en-us_image_0000002418797361.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9F044DEB51CD67D8D5D48987899A1EA3D4C08B8C7D8B077EF0CA16E02889E977 "Click to enlarge")
