# qrcode Development

The **<qrcode>** component is used to generate and display a QR code. For details, see [qrcode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-basic-qrcode).

#### Creating a <qrcode> Component

Create a **<qrcode>** component in the .hml file under **pages/index**.

<!-- xxx.hml-->
<div class="container">
  <qrcode value="Hello"></qrcode>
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/NpcaE9H3S6OBUjVN_DwAHA/en-us_image_0000002568764671.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B965F65184F47188DC118D7469E5A34C35B23598AE32047F06AF4442DE1C380F)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/QaelrDPVTa-sztESKN2nyw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0D81AE99E0D87675D94845EF7D30896A3EA23640C1DCF656B671D3286081CC5B)

The **value** attribute is mandatory and must be specified.

#### Setting the Component Type

Set the **type** attribute to select the QR code type, such as rectangle or circle.

<!-- xxx.hml-->
<div class="container">
  <select onchange="settype">
    <option for="{{bcol\_list}}" value="{{$item}}">{{$item}}</option>
  </select>
  <qrcode value="Hello" type="{{qr\_type}}"></qrcode>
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
select{
  margin-top: 50px;
  margin-bottom: 50px;
}

// index.js
export default {
  data: {
    qr\_type: 'rect',
    bcol\_list: \['rect','circle'\]
  },
  settype(e) {
    this.qr\_type = e.newValue
  },
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/S_4n_UmlQ3yS4BCBYJVGhg/en-us_image_0000002537764946.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0EC05C1A023B02D51C36590F84E8A184588C32E74FAE00983C7608AA1E0221FE)

#### Setting Styles

Set the **color** and **background-color** attributes to set the color and background color of a QR code.

<!-- xxx.hml-->
<div class="container">
  <qrcode value="Hello" type="rect"></qrcode>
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
qrcode{
  width: 300px;
  height: 300px;
 color: blue;  background-color: #ffffff;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/x9ilL_aXQ_OAZ0BuxEZ_QA/en-us_image_0000002537924886.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ED7B677EF870EDFD44C85D873713B8AD9ECE0E36352C7ED043A51DB78EB6AF4A)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/fQe-GfCxQFS4W8wENa7Dmg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E4A256B8A73239CB6C51CFD035D77DA242DB65BC62F5A5A374ED5FAE09654760)

-   If the values of **width** and **height** are different, the smaller value is used as the length of the QR code. The generated QR code is center displayed.
    
-   If either **width** or **height** is set, the value is used as the length of the QR code. If neither of them is set, the default length of 200 px is used.
    

#### Example Scenarios

In this example, you can bind a QR code to a text box, and change the QR code by replacing the content in the text box.

<!-- xxx.hml-->
<div class="container">
  <input style="margin-bottom: 100px;" onchange="change"></input>
  <qrcode value="{{textVal}}"></qrcode>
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
qrcode{
  width: 400px;
  height: 400px;
}

// index.js
export default{
  data: {
    textVal: ''
  },
  change(e){
    this.textVal = e.value
  }
}
