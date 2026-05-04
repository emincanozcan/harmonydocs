# text Development

The **<text>** component is used to display a piece of textual information. For details, see [text](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-basic-text).

#### Creating a <text> Component

Create a **<text>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container" style="text-align: center;justify-content: center; align-items: center;">
  <text>Hello World</text>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/cP5FFXK6SUOA0z_ja8VbSg/en-us_image_0000002537924858.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7BD5942DD161653A433312654D6DC8B32C92D65A5DD65AD7975A39DE9343B8B8)

#### Setting the Text Style and Attributes

-   Adding a text style
    
    Set the **color**, **font-size**, **allow-scale**, **word-spacing**, and **text-align** attributes to add the color, size, zoom, text spacing, and vertical alignment of the text.
    
    <!-- xxx.hml -->
    <div class="container" style="background-color:#F1F3F5;flex-direction: column;justify-content: center; align-items: center;">   
      <text style="color: blueviolet; font-size: 40px; allow-scale:true"> 
        This is a passage
      </text>
      <text style="color: blueviolet; font-size: 40px; margin-top: 20px; allow-scale:true;word-spacing: 20px;text-align: center">
        This is a passage
      </text>
    </div> 
    
    /\* xxx.css \*/
    .container {
      display: flex;
      width: 100%;
      height: 100%;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background-color: #F1F3F5;
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/EFwyw0XvS4uZPSwOhaVIJQ/en-us_image_0000002568684635.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D7877A8B04E8F572087C21DC3793874286EA10B4BEBC47901B95B159BEDC1EEC)
    
-   Adding a text decoration
    
    Set the **text-decoration** attribute to add a decoration line to selected text. Set the **text-decoration-color** attribute to apply specific color to the decoration line. For values of **text-decoration**, see text styles.
    
    <!-- xxx.hml -->
    <div class="container" style="background-color:#F1F3F5;">
      <text style="text-decoration:underline">
        This is a passage
      </text>
      <text style="text-decoration:line-through;text-decoration-color: red">
        This is a passage
       </text>
    </div>
    
    /\* xxx.css \*/
    .container {
      width: 100%;
      height: 100%;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }
    text{
      font-size: 50px;
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/T58SiBknSeqOy_KcsKUEFQ/en-us_image_0000002568764645.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F0EB851E9E83D501CFDD920B852492E0A77208C4A8A6B55BFB7169964377F70E)
    
-   Hiding text content
    
    Set the **text-overflow** attribute to **ellipsis** so that overflowed text is displayed as an ellipsis.
    
    <!-- xxx.hml -->
    <div class="container">
      <text class="text">
        This is a passage
      </text>
    </div>
    
    /\* xxx.css \*/
    .container {
      width: 100%;
      height: 100%;
      flex-direction: column;
      align-items: center;
      background-color: #F1F3F5;
      justify-content: center;
    }
    .text{
      width: 200px;
      max-lines: 1;
      text-overflow:ellipsis;
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/dCpwaqABQMyCK3pCKvKP3A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D1591A96921D11A24629117C51C2FB482D1002FA6F26654188F9E8758DD58A86)
    
    -   **text-overflow** must be used together with **max-lines**.
    -   **max-lines** indicates the maximum number of lines in the text.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/k6k9B1yVRTKUrpX3-VKwIg/en-us_image_0000002537764920.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9BA9917258F5649E1984D7A965D4CF4EF5B3B760C1D591446A8A64CABE9B1D96)
    
-   Setting the [<span>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-basic-span) child component
    
    <!-- xxx.hml -->
    <div class="container" style="justify-content: center; align-items: center;flex-direction: column;background-color: #F1F3F5;  width: 100%;height: 100%;">
      <text style="font-size: 45px;">
        This is a passage
      </text>
      <text style="font-size: 45px;">
        <span style="color: aqua;">This </span><span style="color: #F1F3F5;">      1
        </span>   
        <span style="color: blue;"> is a </span>    <span style="color: #F1F3F5;">      1    </span>    
        <span style="color: red;">  passage </span>
      </text>
    </div>
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/jop0NSL5TgKMaFDWJnyd_w/en-us_image_0000002537924860.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5FF5156611BA5E170EE8EE861B1EBBC8AF6164858D532072E1920E5B9D73A438)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/ZRacMzBJQKKMYlSYtZkwUA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3C4AFA4B38E8DBB0732293A9D87509A0C3EBDD701EFA429E1D691A5204A91837)
    
    -   When the **<span>** child component is used to form a text paragraph, incorrect **<span>** attribute settings (for example, setting of **font-weight** to **1000**) will result in abnormal display of the text paragraph.
        
    -   When the **<span>** child component is being used, do not include any text you want to show in the **<text>** component, as such text will not be displayed if you do so.
        
    

#### Example Scenario

Use the **<text>** component to display text content through data binding. Use the **<span>** child component to hide or display text content by setting the **show** attribute.

<!-- xxx.hml -->
<div class="container">
  <div style="align-items: center;justify-content: center;">
    <text class="title">
      {{ content }}
    </text>
    <switch checked="true" onchange="test"></switch>
  </div>
  <text class="span-container" style="color: #ff00ff;">
    <span show="{{isShow}}">  {{ content  }}  </span>
    <span style="color: white;">
        1
    </span>
    <span style="color: #f76160">Hide clip </span>
  </text>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  align-items: center;
  flex-direction: column;
  justify-content: center;
  background-color: #F1F3F5;
}
.title {
  font-size: 26px;
  text-align:center;
  width: 200px;
  height: 200px;
}

// xxx.js
export default {
  data: {
    isShow:true,
    content: 'Hello World'
  },
  onInit(){    },
  test(e) {
    this.isShow = e.checked
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/vK22Fy_aTluJ7n72c7NCPQ/en-us_image_0000002568684637.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BC21D5E355371FE9EC588B9F1C78903B8E964900F7AF186EB1E7845F5B7D0057)
