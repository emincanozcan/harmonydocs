# What are the differences in usage between the WaterFlow, Grid, and List containers?

[WaterFlow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow) is suitable for multi-column waterfall layouts with unfixed heights.

[Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid) is suitable for grid layouts. Though a similar grid layout effect can be achieved using the [lanes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list#lanes9) attribute of [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list), the **Grid** component provides better support for item dragging.

**List** is suitable for scenarios where the same column width is required, and content needs to be presented in a continuous, multi-line list layout.

| 
Feature

 | 

Grid

 | 

List lanes

 |
| :-- | :-- | :-- |
| 

Dragging

 | 

Supported

 | 

Not supported

 |
| 

Layout optimization

 | 

Auto-snap

 | 

Manual calculation

 |
