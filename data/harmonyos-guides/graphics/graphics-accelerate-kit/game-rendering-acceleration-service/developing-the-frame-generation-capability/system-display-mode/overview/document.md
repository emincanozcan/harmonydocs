# Overview

The system display mode function is supported since version 5.1.0 (18).

There are two modes for sending predicted frames for display, that is, system display mode and game display mode. Integrating the system display mode is much simpler. In game display mode, after the system completes frame prediction, the game app needs to proactively call a graphics API to send predicted frames for display. In system display mode, the game app still needs to trigger a frame generation task but no longer needs to send predicted frames for display. Instead, the system will perform this operation. Currently, the system display mode is only supported during frame generation in interpolation mode.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/D0wgYkkgQIicqNFwZqa3BQ/en-us_image_0000002418917117.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062051Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=897F3FBBFF3AA4033AED931FDEFFD5B973E56D8788B3927882358C6CA658AC9B)
