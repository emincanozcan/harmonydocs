# Handling Crown Events

The crown event, supported since API version 18, is triggered by the rotation of the watch crown and reports changes in the rotation angle based on the hardware sampling frequency.

Crown events are dispatched according to component focus within an application. Only the focused component can receive these events. Therefore, components that need to handle crown events must manage their focus status and monitor focus changes using the [onFocus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-focus-event#onfocus) and [onBlur](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-focus-event#onblur) APIs. When a component receiving crown events loses focus, subsequent crown events will not be delivered to it.

Some components already support interaction with the watch crown. For example, rotating the crown scrolls the scrollbar.

Currently, the following components support crown events by default: [Slider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-slider), [DatePicker](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-datepicker), [TextPicker](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textpicker), [TimePicker](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-timepicker), [Scroll](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll), [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list), [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid), [WaterFlow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow), [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist), [Refresh](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-refresh), and [Swiper](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-swiper).

Applications can also use the [onDigitalCrown](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-crown#ondigitalcrown) API to detect crown events.

The **event** parameter provides the following information: timestamp, rotation angular velocity, rotation angle, and [crown action](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#crownaction18).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/YWbnQ3GrQAmISb7zZz4WLA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2FBF725C8508408EB7C58B20406DCAEFAE4194A3BCD0864CAFD0B5960AB4F7C0)

-   Currently, only wearables support crown events.
-   A component's capability to receive crown events depends on its focus status. If a component loses focus after receiving BEGIN, it cannot receive UPDATE and END events.

To enable a component to obtain information such as the rotation angle, use the **onDigitalCrown** API for receiving the crown event. The following example uses the **Text** component to illustrate how to develop a crown event and the precautions to take during development.

1.  Ensure the component focus.
    
    Use APIs such as [focusable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-focus#focusable), [defaultFocus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-focus#defaultfocus9), and [focusOnTouch](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-focus#focusontouch9) to ensure that the target component can receive focus. For details about focus control, see [Focus Control](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-focus).
    
    Text(this.message)
      .fontSize(20)
      .fontColor(Color.White)
      .backgroundColor("#262626")
      .textAlign(TextAlign.Center)
      .focusable(true)
      .focusOnTouch(true)
      .defaultFocus(true)
    
2.  Register the crown event callback.
    
    To receive a crown event, you need to register a crown event callback. When a crown event is triggered, the callback function is executed.
    
    .onDigitalCrown((event: CrownEvent) => {
    // ···
    })
    
3.  Understand event fields.
    
    The crown event provides the timestamp, rotation angular velocity, rotation angle, and crown action. To prevent the event from bubbling up, use [stopPropagation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-crown#crownevent).
    
    event.stopPropagation();
    this.message = "CrownEvent\\n\\n" + JSON.stringify(event);
    hilog.debug(0x0000, 'Tag',
      "action:%{public}d, angularVelocity:%{public}f, degree:%{public}f, timestamp:%{public}f",
      event.action, event.angularVelocity, event.degree, event.timestamp);
    

**Example**

// xxx.ets
@Entry
@Component
struct Index {
  @State message: string = 'onDigitalCrown';

  build() {
    Column() {
      Row() {
        Stack() {
          Text(this.message)
            .fontSize(20)
            .fontColor(Color.White)
            .backgroundColor("#262626")
            .textAlign(TextAlign.Center)
            .focusable(true)
            .focusOnTouch(true)
            .defaultFocus(true)
            .borderWidth(2)
            .width(223)
            .height(223)
            .borderRadius(110)
            .onDigitalCrown((event: CrownEvent) => {
              event.stopPropagation();
              this.message = "CrownEvent\\n\\n" + JSON.stringify(event);
              hilog.debug(0x0000, 'Tag',
                "action:%{public}d, angularVelocity:%{public}f, degree:%{public}f, timestamp:%{public}f",
                event.action, event.angularVelocity, event.degree, event.timestamp);
            })
        }.width("100%").height("100%")
      }.width("100%").height("100%")
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/0jz3bcaYQAObAoMpqDYoDw/en-us_image_0000002568764501.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=58A94BEDD1B805B0470C1113150AE56F3A546B3246BE2658C78E37ABCDE10237)
