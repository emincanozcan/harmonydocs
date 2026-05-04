# richtext

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/6bDpvm8-SwqNVQVYPutPaA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=57C879FD8ABB06C3F3E40CEA746FC1821B1D1C1BA959935588A448C35BB4508E)

-   This component is supported since API version 6. Updates will be marked with a superscript to indicate their earliest API version.
    
-   The rich text content must be written in the content area.
    

The **<richtext>** component displays rich text information.

#### Required Permissions

None

#### Attributes

Only the **id**, **style**, and **class** attributes in [Universal Attributes](../../universal-components/universal-attributes/document.md) are supported.

#### Styles

Only the **display** and **visibility** styles in [Universal Styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| start | \- | Triggered when the loading starts. |
| complete | \- | Triggered when the loading is complete. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/IPFHfs_ZRzOTwNwx0ntRYw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ECE3C1190A786908CE765898AC8F12851FABB60C2DD86C0A6180A74956AD7086)

-   The **focus**, **blur**, and **key** events are not supported.
    
-   Accessibility events are not supported.
    
-   When a page containing **<richtext>** is returned, the page's transition effect does not apply to the area where the rich text is displayed.
    
-   Make sure the rich text does not go beyond the height of the screen. Otherwise, the excess content will not be displayed.
    
-   The width cannot be set. By default, the rich text is displayed in full screen.
    

#### Methods

Not supported

#### Example

<!-- xxx.hml -->
<div style="flex-direction: column;width: 100%;">
  <richtext @start="onLoadStart" @complete="onLoadEnd">{{content}}</richtext>
</div>

// xxx.js
export default {
  data: {
    content: \`
    <div class="flex-direction: column; background-color: #ffffff; padding: 30px; margin-bottom: 30px;">
      <style>h1{color: yellow;}</style>
      <p class="item-title">h1</p>
      <h1>Text test (h1 test)</h1>
      <p class="item-title">h2</p>
      <h2>Text test (h2 test)</h2>
    </div>
    \`,
  },
  onLoadStart() {
    console.error("start load rich text")
  },
  onLoadEnd() {
    console.error("end load rich text")
  }
}
