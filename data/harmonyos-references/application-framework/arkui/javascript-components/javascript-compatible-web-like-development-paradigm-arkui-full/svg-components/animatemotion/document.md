# animateMotion

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/Qs3eRH3SQ-ub7AGXQnSm0Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=18C57D7307640708631234B5FBA7F459478120958957297D08FE44D771B802D6)

This component is supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

The **<animateMotion>** component is used to define the animation along a path.

#### Required Permissions

None.

#### Child Components

Not supported

#### Attributes

The **animate** attributes (**values** does not take effect) and the attributes in the following table are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| keyPoints | string | \- | Yes | Point position of a group of key frames. The value of each frame is the distance proportion of the object along the path. The function is the same as that of **values** in the **animate** attribute. |
| path | string | \- | Yes | Motion path. The syntax is the same as that of the **d** attribute of the **<path>** component. |
| rotate | \[auto | auto-reverse | <number>\] | auto | No | Rotation direction of an animation object. |
