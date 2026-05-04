# Overview of Scene-based Widgets

Since API version 20, scene-based widgets support special effects. For example, you can choose to extend the animation beyond the widget rendering area to create an "overflow" effect.

#### Basic Concepts

A scene-based widget can be in either active state or inactive state. The widget animation can be triggered when the widget data is interval-based or time-specific updated, or when users interact with the widget (for instance, by tapping). The widget switches to the active state when the animation starts and reverts to the inactive state once the animation ends.

**Inactive state**: The widget is like a common widget and complies with the existing widget development specifications. The widget UI is carried by the content in **widgetCard.ets** of the widget provider.

**Active state**: The interactive widget is rendered. The widget UI is rendered on the page of the [LiveFormExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-liveformextensionability) developed by the widget provider. For details, see [Developing a Scene-based Widget](../developing-a-scene-based-widget/document.md).

**Figure 1** Switching interactive widget states

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/VkWAMv4-RluJKI3_9q1CFw/en-us_image_0000002568684781.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=46B0A4AB1BA518C3F70EFFBA242B12A0EA28E02800230E6BEBCDFE587D902BED)

**Figure 2** Process of triggering an interactive widget animation

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/EJH2S_-NROWT9xml_h1aFw/en-us_image_0000002568764791.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5CB422356F5743A93F6D6A356FD5D63E0361FC972BEDAACC085E190122506B9A)

#### How to Implement

You can call the [formProvider.requestOverflow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderrequestoverflow20) API to trigger animations on interactive widgets, for example, when a user taps the widget. The typical timing diagram is as follows.

**Figure 3** Timing diagram of animations triggered by a tap

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/goopE4LGTtaim3UjM1krdA/en-us_image_0000002537765066.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=482711EB38F9D7F02E2778981DB91B1087BF2BBDA9A10B35B5BE3D69BC8428CD)

The following figure shows the timing diagram in interval-based and time-specific updates.

**Figure 4** Timing diagram in interval-based and time-specific updates

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/o1z3OMcfTSOYyBXfkslndQ/en-us_image_0000002537925006.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F69F15EE1817AB825D79E7DE5F7B70BF329F0699E0CD9FCBBCC283DE5306E7F7)

#### Constraints

## Supported Scenarios

1.  Currently, the interactive widget animation takes effect only on a single widget with [FormLocation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-forminfo#formlocation20) set to **DESKTOP**.
2.  Due to the impact on performance and power consumption, only some models are supported. If a model is not supported, the error code [801](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-universal#section801-api-not-supported) is reported.

## Parameter Request

1.  The maximum valid duration of the animation is 3500 ms. When the countdown ends, the widget switches back to the inactive state.
2.  A single widget's animation triggered by interval-based and time-specific updates can occur up to 50 times a day.
3.  As illustrated, rectangle ABCD denotes the widget's rendering area, whereas rectangle IJKL indicates the maximum animation area the widget can request. The centers of the two rectangles are aligned. The dimensions meet the requirements described in the following table.

| Dimension | Length of JK | Length of IJ |
| :-- | :-- | :-- |
| 1 \* 2 | No greater than 150% of the length of AD. | No greater than 200% of the length of AB. |
| 2 \* 2 | No greater than 150% of the length of AD. | No greater than 150% of the length of AB. |
| 2 \* 4 | No greater than 125% of the length of AD. | No greater than 150% of the length of AB. |
| 4 \* 4 | No greater than 125% of the length of AD. | No greater than 125% of the length of AB. |
| 6 \* 4 | No greater than 125% of the length of AD. | No greater than 110% of the length of AB. |

**Figure 5** Rules for requesting the animation area

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/tAQyMM3USvSeirOiRvJfgQ/en-us_image_0000002568684783.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061954Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=534ACD8854917508B8FC92D6718D13A4E5881E95B70D31E6D55C688F90B3522F)

Example: On a device, a 2×2 widget measures 158vp × 158vp. Referring to the figure above:

1.  AD = 158vp, AB = 158vp, IJ = 158 × 1.5 = 237vp, IL = 158 × 1.5 = 237vp
    
2.  Points I and A are horizontally 39.5vp apart and vertically 39.5vp apart.
    

Thus, with A as the origin (X-axis positive to the right, Y-axis positive downward), the valid coordinates for point E in Figure 5 can be (-20, -20). The valid lengths for sides EF and EH can both be 200vp.

You can call the [formProvider.getFormRect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidergetformrect20) API to obtain the dimensions and position of the interactive widget in the window. The widget provider calculates the animation request range based on this dimension. For coordinate calculations, point A in the figure is used as the origin (0,0), and the parameters corresponding to rectangle EFGH are calculated, with units in vp.

When [formProvider.requestOverflow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderrequestoverflow20) is called, the animation rendering area (rectangle EFGH) described in [overflowInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-forminfo#overflowinfo20) must meet the following requirements:

1.  It contains the widget (rectangle ABCD).
2.  It does not exceed rectangle IJKL (rectangle IJKL completely contains rectangle EFGH).

For details, see [Developing a Scene-based Widget](../developing-a-scene-based-widget/document.md).

## Power Consumption

1.  When a device enters the power-saving mode, interactive widgets do not respond to animation effect requests.
2.  When the device's thermal level reaches HOT, it no longer responds to animation requests triggered by non-tap operations; when the thermal level reaches OVERHEATED, it no longer responds to any animation requests. For details, see [ThermalLevel](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-thermal#thermallevel).

## Animation Request

1.  At a time, only one widget executes the interactive widget animation.
2.  When a user actively triggers an animation effect for an interactive widget (for example, via a tap), this request takes priority. At this point, the current widget switches to the active state and runs the animation, while other widgets switch to the inactive state.
3.  Other triggering modes, for example, triggering an animation via interval-based or time-specific update, are based on the first-come, first-served principle. The system processes only the first valid animation request. Other requests return failure and no cache is performed.
4.  Other valid operations (such as tapping an application or widget, swiping pages, pulling down to access full search, dual-center, dragging a widget, and long pressing a widget) on the home screen will interrupt the current animation, and the widget will become inactive again.
5.  The interactive widget does not respond to the events that exceed the animation rendering area (rectangle ABCD in Figure 5).
6.  For details about the restrictions on the interactive widget in the active state, see [LiveFormExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-liveformextensionability).
