# form

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/aLvQ5TVWSECnr2f4tUZmBA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5250F387A4F6D1238C8296E52622B808E49F4D37FDDE30D0780D7E398601FFC6)

This component is supported since API version 6. Updates will be marked with a superscript to indicate their earliest API version.

The **<form>** component allows the content in **input** elements to be submitted and reset.

#### Required Permissions

None

#### Child Components

Supported

#### Attributes

The [universal attributes](../../universal-components/universal-attributes/document.md) are supported.

#### Styles

The [universal styles](../../universal-components/universal-styles/document.md) are supported.

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| submit | FormResult | Triggered when the **Submit** button is touched. |
| reset | \- | Triggered when the **Reset** button is clicked. |

**Table 1** FormResult

| Name | Type | Description |
| :-- | :-- | :-- |
| value | Object | Values of **name** and **value** of the input element. |

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

<!-- xxx.hml -->
<form onsubmit='onSubmit' onreset='onReset'>
  <div style="width: 600px;height: 150px;flex-direction: row;justify-content: space-around;">
    <label>Option 1</label>
    <input type='radio' name='radioGroup' value='radio1'></input>
    <label>Option 2</label>
    <input type='radio' name='radioGroup' value='radio2'></input>
  </div>
  <text style="margin-left: 50px;margin-bottom: 50px;">Enter text</text>
  <input type='text' name='user'></input>
  <div style="width: 600px;height: 150px;margin-top: 50px;flex-direction: row;justify-content: space-around;">
    <input type='submit'>Submit</input>
    <input type='reset'>Reset</input>
  </div>
</form>

// xxx.js
export default{
  onSubmit(result) {
    console.log(result.value.radioGroup) // radio1 or radio2
    console.log(result.value.user) // text input value
  },
  onReset() {
    console.log('reset all value')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/nwDsVIglRBmnJmvsSdHNxQ/en-us_image_0000002537925984.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C0B2532350626467653499F2685722A0199411322D5F2672320F2FE8A8D19B3A)
