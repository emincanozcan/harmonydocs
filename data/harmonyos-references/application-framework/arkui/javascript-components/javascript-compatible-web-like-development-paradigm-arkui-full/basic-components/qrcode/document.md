# qrcode

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/C2ZCd8iFRPW7TkB5d3eLYA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3A0DC6840D13469EDED82FA3EE6B5EB49000839B286D516E06020218C8A98621)

This component is supported since API version 5. Updates will be marked with a superscript to indicate their earliest API version.

The **<qrcode>** component is used to generate and display a QR code.

#### Required Permissions

None

#### Child Components

Not supported

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| value | string | \- | Yes | Content used to generate the QR code. |
| type | string | rect | No | 
QR code type. Available values are as follows:

\- **rect**: rectangular QR code.

\- **circle**: round QR code.

 |

#### Styles

In addition to the [universal styles](../../universal-components/universal-styles/document.md), the following styles are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| color | <color> | #000000 | No | Color of the QR code. |
| background-color | <color> | #ffffff | No | Background color of the QR code. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/o5cF4w2WQDG3udjbGYmULA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2816F07FC0900A2B9629A8C6A274ABA687F614BD14C9E7F2E0E48E53E548AEB6)

-   If the values of **width** and **height** are different, the smaller value is used as the length of the QR code. The generated QR code is centered.
    
-   If either **width** or **height** is set, the value is used as the length of the QR code. If neither of them is set, the default length 200 px is used.
    

#### Events

The [universal events](../../universal-components/universal-events/document.md) are supported.

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

<!-- xxx.hml -->
<div class="container">
  <qrcode value="{{qr\_value}}" type="{{qr\_type}}"
  style="color: {{qr\_col}};background-color: {{qr\_bcol}};width: {{qr\_size}};height: {{qr\_size}};margin-bottom: 70px;"></qrcode>
  <text class="txt">Type</text>
  <switch showtext="true" checked="true" texton="rect" textoff="circle" onchange="setType"></switch>
  <text class="txt">Color</text>
  <select onchange="setCol">
    <option for="{{col\_list}}" value="{{$item}}">{{$item}}</option>
  </select>
  <text class="txt">Background Color</text>
  <select onchange="setBCol">
    <option for="{{bcol\_list}}" value="{{$item}}">{{$item}}</option>
  </select>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.txt {
  margin: 30px;
  color: orangered;
}
select{
  margin-top: 40px;
  margin-bottom: 40px;
}

/\* index.js \*/
export default {
  data: {
    qr\_type: 'rect',
    qr\_size: '300px',
    qr\_col: '#87ceeb',
    col\_list: \['#87ceeb','#fa8072','#da70d6','#80ff00ff','#00ff00ff'\],
    qr\_bcol: '#f0ffff',
    bcol\_list: \['#f0ffff','#ffffe0','#d8bfd8'\]
  },
  setType(e) {
    if (e.checked) {
      this.qr\_type = 'rect'
    } else {
      this.qr\_type = 'circle'
    }
  },
  setCol(e) {
    this.qr\_col = e.newValue
  },
  setBCol(e) {
    this.qr\_bcol = e.newValue
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/iI5PEcdbQ52Z7rrezWwWEA/en-us_image_0000002537926000.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC557E0BA287A1787B810969E853163E633F61FC6C1765C60A9DEF8EBA37C956)
