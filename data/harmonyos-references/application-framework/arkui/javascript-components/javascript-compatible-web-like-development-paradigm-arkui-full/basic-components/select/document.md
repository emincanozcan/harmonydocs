# select

The **<select>** component provides a drop-down list that allows users to select among multiple options.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/iV9PGiqrQJyu2q5x2Rosxw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=91521993C4A9E0CCE17B976092A4E981CEB327CAEA15BED6D58E739A70CAF416)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

#### Child Components

The **[<option>](../option/document.md)** child component is supported.

#### Attributes

The [universal attributes](../../universal-components/universal-attributes/document.md) are supported.

#### Styles

In addition to the [universal styles](../../universal-components/universal-styles/document.md), the following styles are supported.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| font-family | string | No | 
Font family, in which fonts are separated by commas (,). The first font in the family or the specified [custom font](../../universal-components/custom-font-styles/document.md) is used for the text.

Default value: **sans-serif**

 |

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| change | {newValue: newValue} | Triggered when an option is selected from the drop-down list to return an object. The value of **newValue** is the value of the selected option. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/hZt6U8-xQCCBVR6rqWzGWQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=81C7DE9887D4B736C6C8C687B58E2870115B8D39D506DC2770C5DF808E744E9C)

The **<select>** component does not support the **click** event.

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

<!-- xxx.hml -->
<div class="container">
    <select>
        <option for="{{ array }}" value="{{ $item.value }}">
            {{ $item.name }}
        </option>
    </select>
</div>

/\* xxx.css \*/
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    height: 100%;
}

// xxx.js
export default {
    data: {
        array: \[
            {
                "value": "Option 0", "name": "Option 0"
            },
            {
                "value": "Option 1", "name": "Option 1"
            },
            {
                "value": "Option 2", "name": "Option 2"
            },
            {
                "value": "Option 3", "name": "Option 3"
            },
        \]
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/SKD6-euuQUaO_or3OYhy1A/en-us_image_0000002537766062.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=821C1EE12FC5B520451A2E100A615DB7F4073CE9B79BC5CF369EF04CE072E746)
