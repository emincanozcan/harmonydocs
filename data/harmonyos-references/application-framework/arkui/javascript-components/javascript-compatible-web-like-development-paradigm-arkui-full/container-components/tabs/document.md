# tabs

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/yBF-D7pfRTyd_COVHjREgg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CB66C1AD6167306969CAE56E9F58DB65B576CEB0B890BF96732C238A033D6010)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

The **<tabs>** component provides a tab container.

#### Required Permissions

None

#### Child Components

Only [<tab-bar>](../tab-bar/document.md) and [<tab-content>](../tab-content/document.md) are supported.

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| index | number | 0 | No | Index of the active tab. |
| vertical | boolean | false | No | 
Whether the tab is vertical. Available values are as follows:

\- **false**: The **<tab-bar>** and **<tab-content>** are arranged vertically.

\- **true**: The **<tab-bar>** and **<tab-content>** are arranged horizontally.

 |

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| change | { index: indexValue } | Triggered upon tab switching. This event is not triggered when the **index** value is dynamically changed. |

#### Example

<!-- xxx.hml -->
<div class="container">
  <tabs class = "tabs" index="0" vertical="false" onchange="change">
    <tab-bar class="tab-bar" mode="fixed">
      <text class="tab-text">Home</text>
      <text class="tab-text">Index</text>
      <text class="tab-text">Detail</text>
    </tab-bar>
    <tab-content class="tabcontent" scrollable="true">
      <div class="item-content" >
        <text class="item-title">First screen</text>
      </div>
      <div class="item-content" >
        <text class="item-title">Second screen</text>
      </div>
      <div class="item-content" >
        <text class="item-title">Third screen</text>
      </div>
    </tab-content>
  </tabs>
</div>

/\* xxx.css \*/
.container {
  flex-direction: column;
  justify-content: flex-start;
  align-items: center;
}
.tabs {
  width: 100%;
}
.tabcontent {
  width: 100%;
  height: 80%;
  justify-content: center;
}
.item-content {
  height: 100%;
  justify-content: center;
}
.item-title {
  font-size: 60px;
}
.tab-bar {
  margin: 10px;
  height: 60px;
  border-color: #007dff;
  border-width: 1px;
}
.tab-text {
  width: 300px;
  text-align: center;
}

// xxx.js
export default {
  change: function(e) {
    console.log("Tab index: " + e.index);
  },
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/wzfFR0gvScWJJBrE5MX6qg/en-us_image_0000002568685765.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AAF515D7D027583F6E753DD11EFAC14F9B6801BAFE3C640E4F2AA58BB1DA7FA7)
