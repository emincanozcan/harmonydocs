# slider

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/nDR6fwn2SlShK_E5ORO4Rw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=763BC0ED1AAC6CDB1C7896D2D674AAADC900157C3E40D70A3EE96F404D5EFD1E)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

The **<slider>** component is used to quickly adjust settings, such as the volume and brightness.

#### Child Components

Not supported

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| min | number | 0 | No | Minimum value of the slider. |
| max | number | 100 | No | Maximum value of the slider. |
| step | number | 1 | No | Step of each slide. |
| value | number | 0 | No | Initial value of the slider. |
| mode5+ | string | outset | No | 
Slider style. Available values are as follows:

\- **outset**: The slider is on the slider track.

\- **inset**: The slider is in the slider track.

 |
| showsteps5+ | boolean | false | No | Whether to display slider scales. |
| showtips5+ | boolean | false | No | Whether a tooltip is displayed to show the percentage value on the slider. |

#### Styles

In addition to the [universal styles](../../universal-components/universal-styles/document.md), the following styles are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| color | <color> | #19000000 | No | Background color of the slider. |
| selected-color | <color> | #ff007dff | No | Selected color of the slider. |
| block-color | <color> | #ffffff | No | Slider color. |

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| change | ChangeEvent | Triggered when the value changes. |

**Table 1** ChangeEvent

| Attribute | Type | Description |
| :-- | :-- | :-- |
| value5+ | number | Current value of the slider. |
| mode5+ | string | 
Type of the change event. Available values are as follows:

\- **start**: The **value** starts to change.

\- **move**: The **value** is changing with users' dragging.

\- **end**: The **value** stops changing.

\- **click**: The **value** changes upon a touch on the slider.

 |

#### Example

<!-- xxx.hml -->
<div class="container">
    <slider min="0" max="100" value="{{ value }}" mode="outset" showtips="true"></slider>
    <slider class="slider" min="0" max="100" value="{{ value }}" step="20" mode="inset"  showtips="true"></slider>
    <slider class="slider" min="0" max="100" value="{{ value }}" showsteps="true" step="20" mode="inset"  showtips="false"></slider>
</div>

/\* xxx.css \*/
.container {
    flex-direction: column;
    justify-content: center;
    align-items: center;
}
.slider{
    margin-top: 100px;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/dWAcvR_XSj6avuJHkf9skw/en-us_image_0000002537926002.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062255Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7CE35E64BF30258E4A069EEA9DEAC89605DB8462DDB96235253F2EC956FFFC19)
