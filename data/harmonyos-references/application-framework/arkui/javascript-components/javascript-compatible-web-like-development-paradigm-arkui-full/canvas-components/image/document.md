# Image

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/2TQ63Jq6Qf2yHrK9X_a-GQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=68C626CEBF7FE1F9281A52A3AD74273CC0F91E6EACB50B4FD40BE8E6C9B17FB1)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

The **Image** object is an image on the canvas.

#### Attributes

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| src | string | \- | Yes | Image resource path. |
| width | <length> | 0px | No | Image width. |
| height | <length> | 0px | No | Image height. |
| onload | Function | \- | No | Function called when an image is successfully loaded. This function has no parameter. |
| onerror | Function | \- | No | Function called when an image fails to be loaded. This function has no parameter. |

#### Example

<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
</div>

// xxx.js
export default {
    onShow() {
        const el = this.$refs.canvas;
        var ctx = el.getContext('2d');
        var img = new Image();
        // It is recommended that the image be stored in the common directory.
        img.src = 'common/images/example.jpg';
        img.onload = function () {
            console.log('Image load success');
            ctx.drawImage(img, 0, 0, 360, 250);
        };
        img.onerror = function () {
            console.error('Image load fail');
        };
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/RJeSC4dNTRK970b9Dalgjg/en-us_image_0000002537766092.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9D2D92ED110A65C13F54D7703F0B5215D49561FAFFF6D4E6146AB76CAB4A6253)
