# Canvas

The **<canvas>** component provides a canvas for drawing customized graphics. For details, see [CanvasRenderingContext2D](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-canvas-canvasrenderingcontext2d).

#### Creating a <canvas> Component

Create a **<canvas>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container">
  <canvas></canvas>
</div>

/\* xxx.css \*/
.container {
    width: 100%;
    height: 100%;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background-color: #F1F3F5;
}

canvas {
    background-color: #00ff73;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/x3qQxp-nRkCclw8p5ptLow/en-us_image_0000002568764675.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=900A711AB12FC2848229CB05D759DA5CD7046061FCB51CAD519F5E09B4523200)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/ib__ecM4StG3U283KbcdAg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D7A337C05208F7C8B4657DFF435790FDD93F85DE589B9B7C03B57D8C1A07530E)

-   The default background color of the **<canvas>** component is the same as that of the parent component.
    
-   The default width and height of **<canvas>** are 300 px and 150 px, respectively.
    

#### Adding Styles

Set **width**, **height**, **background-color**, and **border** of the **<canvas>** component.

<!-- xxx.hml -->
<div class="container">
  <canvas></canvas>
</div>

/\* xxx.css \*/
.container {
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background-color: #F1F3F5;
    width: 100%;
    height: 100%;
}

canvas {
    width: 500px;
    height: 500px;
    background-color: #fdfdfd;
    border: 5px solid red;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/V720vzBlS2qMhsJze02TpQ/en-us_image_0000002537764950.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2ACAA0B633B5671E3890C6050035C7B7D5815847C290E7A93160B35070310879)

#### Adding Events

Add the long press event to the **<canvas>** component. When the event is triggered, the value of **dataUrl** (image information returned by the **toDataURL** method) of the **<canvas>** component can be obtained and printed in the text area below.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/NiFxjdrpRASAlno-moOrcA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B01C7BC74116B756AFA4934DBD07875AE81217B6F4C8A8F4E4725AB26B698B85)

For details about the APIs related to **promptAction**, see [@ohos.promptAction (Prompt)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-promptaction).

<!-- xxx.hml -->
<div class="container">
    <canvas ref="canvas1" onlongpress="getUrl"></canvas>
    <text>dataURL</text>
    <text class="content">{{ dataURL }}</text>
</div>

/\* xxx.css \*/
.container {
    width: 100%;
    height: 100%;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background-color: #F1F3F5;
}

canvas {
    width: 500px;
    height: 500px;
    background-color: #fdfdfd;
    border: 5px solid red;
    margin-bottom: 50px;
}

.content {
    border: 5px solid blue;
    padding: 10px;
    width: 90%;
    height: 400px;
    overflow: scroll;
}

// xxx.js
import promptAction from '@ohos.promptAction';

export default {
    data: {
        dataURL: null,
    },
    onShow() {
        let el = this.$refs.canvas1;
        let ctx = el.getContext("2d");
        ctx.strokeRect(100, 100, 300, 300);
    },
    getUrl() {
        let el = this.$refs.canvas1
        let dataUrl = el.toDataURL()
        this.dataURL = dataUrl;
        promptAction.showToast({ duration: 2000, message: "long press,get dataURL" })
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/-aFaF-g6S1WEw-XJdjcguw/en-us_image_0000002537924890.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E3003040F0247C0ED05E77637C88FD6D08F6ECCA3E00F9C08DE6738266DEEB08)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/my2LAa7HRXS-P3dkmfFkAw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4080D1E1FBC0E7F0F89ED1BB2346FFF2EB46EA666CDD7A430E5901089858895D)

The **<canvas>** component cannot be created in **onInit** or **onReady**.
