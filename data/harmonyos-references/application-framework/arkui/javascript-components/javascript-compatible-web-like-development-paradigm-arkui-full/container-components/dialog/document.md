# dialog

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/l6uXCtnJRpWohPgwBC1uLg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=20EB0CE3091486660ECF22D265A2CAF173F7CEB5139E3AC36184F168EAC9EF92)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

The **<dialog>** component is a custom dialog box.

#### Required Permissions

None

#### Child Components

This component supports only one child component.

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| dragable7+ | boolean | false | No | Whether the dialog box can be dragged. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/s8LDU0yHRw-LqNpNxz1AdA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=26B6273B390F5D5CB6BD9679278FF15B213CBF34707130836A3B1CDF2AA55DFB)

The **<dialog>** component does not support the **focusable** and **click-effect** attributes.

#### Styles

Only the **width**, **height**, **margin**, **margin-\[left | top | right | bottom\]**, and **margin-\[start | end\]** styles in [Universal Styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

The following events are supported. The [universal events](../../universal-components/universal-events/document.md) are not supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| cancel | \- | Triggered when a user touches an area outside the dialog box to cancel the dialog box. |
| show7+ | \- | Triggered when the dialog box is displayed. |
| close7+ | \- | Triggered when the dialog box is closed. |

#### Methods

The following methods are supported. The [universal methods](../../universal-components/universal-methods/document.md) are not supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| show | \- | Shows a dialog box. |
| close | \- | Close the dialog box. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/pOcwlCS6R5iqPWyEur12zQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1B1920A33906151123ACBAF732AE9D0A2BCBAD609647966823D50E0AB2FA2703)

Attributes and styles of a **<dialog>** component cannot be dynamically updated.

#### Example

<!-- xxx.hml -->
<div class="doc-page">
  <div class="btn-div">
    <button type="capsule" value="Click here" class="btn" onclick="showDialog"></button>
  </div>
  <dialog id="simpledialog" dragable="true" class="dialog-main" oncancel="cancelDialog">
    <div class="dialog-div">
      <div class="inner-txt">
        <text class="txt" ondoubleclick="doubleclick">Simple dialog</text>
      </div>
      <div class="inner-btn">
        <button type="capsule" value="Cancel" onclick="cancelSchedule" class="btn-txt"></button>
        <button type="capsule" value="Confirm" onclick="setSchedule" class="btn-txt"></button>
      </div>
    </div>
  </dialog>
</div>

/\* xxx.css \*/
.doc-page {
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.btn-div {
  width: 100%;
  height: 200px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.btn {
  background-color: #F2F2F2;
  text-color: #0D81F2;
}
.txt {
  color: #000000;
  font-weight: bold;
  font-size: 39px;
}
.dialog-main {
  width: 500px;
}
.dialog-div {
  flex-direction: column;
  align-items: center;
}
.inner-txt {
  width: 400px;
  height: 160px;
  flex-direction: column;
  align-items: center;
  justify-content: space-around;
}
.inner-btn {
  width: 400px;
  height: 120px;
  justify-content: space-around;
  align-items: center;
}
.btn-txt {
  background-color: #F2F2F2;
  text-color: #0D81F2;
}

// xxx.js
import promptAction from '@ohos.promptAction';
export default {
  showDialog() {
    this.$element('simpledialog').show()
  },
  cancelDialog() {
    promptAction.showToast({
      message: 'Dialog cancelled'
    })
  },
  cancelSchedule() {
    this.$element('simpledialog').close()
    promptAction.showToast({
      message: 'Successfully cancelled'
    })
  },
  setSchedule() {
    this.$element('simpledialog').close()
    promptAction.showToast({
      message: 'Successfully confirmed'
    })
  },
  doubleclick(){
    promptAction.showToast({
      message: 'doubleclick'
    })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/QfrgJvSCQCyrwwtP3M4xug/en-us_image_0000002568685757.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=69A455E7C26B1BE7C3BAAA1168A0D8F264CC982F0560C793C4A5012EAA4854BF)
