# Event Monopolization

Event monopolization determines whether a component exclusively handles events, including built-in events and custom click, touch, or gesture events.

When a component with event monopolization is the first to respond to an interaction, only the events defined on this component will be triggered, and other components within the same window will not respond to the interaction.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/QLc5jPd7TB-iPitNv_RIbg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062235Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AEF0534279E50DF52C3EC8040362EEC5C8F923C16335EA98F819AE5C0F86882C)

The initial APIs of this module are supported since API version 11. Updates will be marked with a superscript to indicate their earliest API version.

#### monopolizeEvents

monopolizeEvents(monopolize: boolean): T

Sets whether the component exclusively handles events.

**Atomic service API**: This API can be used in atomic services since API version 12.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| monopolize | boolean | Yes | 
Whether the component exclusively handles events. **true**: The component exclusively handles events. **false**: The component does not exclusively handle events.

Default value: **false**.

**NOTE**

1\. If a component is exclusively handling events after a finger is pressed on it, and another finger is pressed before the first finger is lifted, the component continues to exclusively handle events while interacting with the second finger. The same case applies to a third and more fingers.

2\. If a component is bound through [parallelGesture](../../../../gesture-handling/gesture-binding/gesture-binding/document.md#parallelgesture) to a gesture, for example, [pan gesture](../../../../gesture-handling/basic-gestures/pangesture/document.md), that can also be triggered by its child component, and the child component has event monopolization and is the first to respond, then the parent will not respond to the gesture.

 |

**Return value**

| Type | Description |
| :-- | :-- |
| T | Current component. |

#### Example

This example demonstrates how to set **monopolizeEvents** to determine whether a component exclusively handles events.

// xxx.ets
@Entry
@Component
struct Index {
  @State message: string = 'set monopolizeEvents false';
  @State messageOut: string = ' ';
  @State messageInner: string = ' ';
  @State monopolize: boolean = false;

  build() {
    Column() {
      Text(this.message)
        .fontSize(22)
        .margin(10)
      Text(this.messageOut)
        .fontSize(22)
        .margin(10)
      Text(this.messageInner)
        .fontSize(22)
        .margin(10)
      Button('clean')
        .fontSize(22)
        .margin(10)
        // Change the value of the column's monopolizeEvents attribute through the button's click event.
        .onClick(() => {
          this.messageOut = " "
          this.messageInner = " "
        })
      Button('change monopolizeEvents')
        .fontSize(22)
        .margin(10)
        // Change the value of the column's monopolizeEvents attribute through the button's click event.
        .onClick(() => {
          this.monopolize = !this.monopolize
          if (!this.monopolize) {
            this.message = "set monopolizeEvents false"
          } else {
            this.message = "set monopolizeEvents true"
          }
        })
      Column() {
        Column() {
        }
        // When this.monopolize is true, clicking the inner column triggers only a touch event on it, but not on the outer column.
        // When this.monopolize is false, clicking the inner column triggers a touch event on it and the outer column.
        .monopolizeEvents(this.monopolize)
        .width('100%')
        .height('40%')
        .backgroundColor(Color.Blue)
        // Bind the inner column to the touch event.
        .onTouch((event: TouchEvent) => {
          if (event.type == TouchType.Down) {
            console.info("inner column touch down")
            this.messageInner = "inner column touch down"
          }
        })
      }
      .backgroundColor(Color.Gray)
      .height('100%')
      .width('100%')
      // Bind the outer column to the touch event.
      .onTouch((event) => {
        if (event.type == TouchType.Down) {
          console.info("outside column touch down")
          this.messageOut = "outside column touch down"
        }
      })
    }
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/kDnZmPwuSiyKqVUi6wH5Fw/en-us_image_0000002568765181.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062235Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=15D78AB42F879F7A58B8FBBBB14A534A0493B40B6ECD1DA080A5A364F3B0F256)
