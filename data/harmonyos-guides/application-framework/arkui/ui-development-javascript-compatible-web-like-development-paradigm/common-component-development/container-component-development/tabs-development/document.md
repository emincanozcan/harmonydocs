# tabs Development

The **<tabs>** component is a common UI component for navigation. It allows quick access to different functions of an app. For details, see [tabs](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-container-tabs).

#### Creating Tabs

Create a **<tabs>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container">
    <tabs>
        <tab-bar>
            <text>item1</text>
            <text>item2</text>
        </tab-bar>
        <tab-content class="tabContent">
            <div class="text">
                <text>content1</text>
            </div>
            <div class="text">
                <text>content2</text>
            </div>
        </tab-content>
    </tabs>
</div>

/\* xxx.css \*/
.container {
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
.tabContent{
  width: 100%;
  height: 100%;
}
.text{
  width: 100%;
  height: 100%;
  justify-content: center;
  align-items: center;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/0l9xqC7TQiCRobjbcqQtzw/en-us_image_0000002537764914.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B7211D002C4DF7A87BEC823BE49696CFDFA6A222CDE3DE5811B8F409E4B45332)

#### Setting Styles

Set the background color, border, and tab-content layout of the tabs.

<!-- xxx.hml -->
<div class="container">
  <tabs class="tabs">
    <tab-bar class="tabBar">
      <text class="tabBarItem">item1</text>
      <text class="tabBarItem">item2</text>
    </tab-bar>
    <tab-content class="tabContent">
      <div class="tabContent">
        <text>content1</text>
      </div>
      <div class="tabContent" >
        <text>content2</text>
      </div>
    </tab-content>
  </tabs>
</div>

/\* xxx.css \*/
.container {
  flex-direction: column;
  justify-content: flex-start;
  align-items: center;
 background-color:#F1F3F5;
}
.tabs{
  margin-top: 20px;
 border: 1px solid #2262ef;
  width: 99%;
  padding: 10px;
}
.tabBar{
  width: 100%;
  border: 1px solid #78abec;
}
.tabContent{
  width: 100%;
  margin-top: 10px;
  height: 300px;
  color: blue;
  justify-content: center;
  align-items: center;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/jkTwzssnQEqA5TgdVPGfRQ/en-us_image_0000002537924854.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5E92D2178028506D5126EB9725066C9E2C691D0E76DE7B590133A851B817F627)

#### Displaying the Tab Index

Add the **change** event for the **<tabs>** component to display the index of the current tab after tab switching.

<!-- xxx.hml -->
<div class="container" style="background-color:#F1F3F5;">
  <tabs class="tabs" onchange="tabChange">
    <tab-bar class="tabBar">
      <text class="tabBarItem">item1</text>
      <text class="tabBarItem">item2</text>
    </tab-bar>
    <tab-content class="tabContent">
      <div>
        <image src="common/images/bg-tv.jpg" style="object-fit: contain;"> </image>
      </div>
      <div>
        <image src="common/images/img1.jpg" style="object-fit: contain;"> </image>
      </div>
    </tab-content>
  </tabs>
</div>

// xxx.js
import promptAction from '@ohos.promptAction';
export default {
  tabChange(e){
    promptAction.showToast({
      message: "Tab index: " + e.index
    })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/EcsKfi8_S5aOi_Mm3Mxqzg/en-us_image_0000002568684631.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=723A7F04D65C1816E69FF8E62ECECC3386C42098DFE74FC181D810372957BC22)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/XIkzXH16TMqjpE0EMZdC_g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5A23BAD35DA1968E0AFB8111A9DC5ADA826DD2CE20F11366EBB5CCE0C0766640)

The **tabs** child component supports only one [<tab-bar>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-container-tab-bar) and one [<tab-content>](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-container-tab-content).

#### Example Scenario

In this example, you can switch between tabs and the active tab has the title text in red with an underline below.

Use the **<tabs>**, **<tab-bar>**, and **<tab-content>** components to implement tab switching. Then define the arrays and attributes. Add the **change** event to change the attribute values in the arrays so that the active tab has a different font color and an underline.

<!-- xxx.hml -->
<div class="container">
  <tabs onchange="changeTabactive">
    <tab-content>
      <div class="item-container" for="data.list">
        <div if="{{$item.title=='List1'?true:false}}">
          <image src="common/images/bg-tv.jpg" style="object-fit: contain;"> </image>
        </div>
        <div if="{{$item.title=='List2'?true:false}}">
          <image src="common/images/img1.jpg" style="object-fit: none;"> </image>
        </div>
        <div if="{{$item.title=='List3'?true:false}}">
          <image src="common/images/img2.jpg" style="object-fit: contain;"> </image>
        </div>
      </div>
    </tab-content>
    <tab-bar class="tab\_bar mytabs" mode="scrollable">
      <div class="tab\_item" for="data.list">
        <text style="color: {{$item.color}};">{{$item.title}}</text>
        <div class="underline-show" if="{{$item.show}}"></div>
        <div class="underline-hide" if="{{!$item.show}}"></div>
      </div>
    </tab-bar>
  </tabs>
</div>

/\* xxx.css \*/
.container{
width: 100%;
height: 100%;
background-color:#F1F3F5;
}
.tab\_bar {
  width: 100%;
  height: 150px;
}
.tab\_item {
  height: 30%;
  flex-direction: column;
  align-items: center;
}
.tab\_item text {
  font-size: 32px;
}
.item-container {
  justify-content: center;
  flex-direction: column;
}
.underline-show {
  height: 2px;
  width: 160px;
  background-color: #FF4500;
  margin-top: 7.5px;
}
.underline-hide {
  height: 2px;
  margin-top: 7.5px;
  width: 160px;
}

// xxx.js
export default {
  data() {
    return {
      data: {
        color\_normal: '#878787',
        color\_active: '#ff4500',
        show: true,
        list: \[{
          i: 0,
          color: '#ff4500',
          show: true,
          title: 'List1'
        }, {
          i: 1,
          color: '#878787',
          show: false,
          title: 'List2'
        }, {
           i: 2,
           color: '#878787',
           show: false,
           title: 'List3'
        }\]
      }
    }
  },
  changeTabactive (e) {
    for (let i = 0; i < this.data.list.length; i++) {
      let element = this.data.list\[i\];
      element.show = false;
      element.color = this.data.color\_normal;
      if (i === e.index) {
        element.show = true;
        element.color = this.data.color\_active;
      }
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/gAp975IYTTiWEPrZzXdqfg/en-us_image_0000002568764641.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=232A323DA8B5D0C7799A80BEA5BC08A49728168F5368B520F73BC6DB5E7B21E7)
