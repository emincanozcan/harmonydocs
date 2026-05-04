# Handling Mouse Input Events

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/apsyuZaDSUW4DbFkqNRmpg/en-us_image_0000002568684483.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=79BEE8E68F41EF512FB523174DFDB623AECF4AD8B28C75757CBACBD8D19395E3)

The mouse is a key input device, especially for 2-in-1 devices. It can perform actions such as tapping or swiping via button clicks and trigger scrolling gestures using the wheel. Additional mouse buttons generate events that are delivered to applications through **MouseEvent** and **AxisEvent**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/J-CnVwcyRjay2dPbV3AC0A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4E8ACB08A87A1CE7A0A51CA70A3771A037B14F449F4908594A1D645EDF8DFEC6)

All single-finger touch events and gesture events can be triggered and responded to using a left mouse click.

-   For example, to implement page redirection invoked by clicking a button with support for finger touches and left mouse clicks, you only need to bind an **onClick** event to the button.
-   If you want to implement different effects for the finger touch and the left mouse click, use the **source** parameter in the **onClick** callback to determine whether the current event is triggered by a finger touch or a mouse device.

#### Processing Mouse Movement

Mouse events are handled by registering a callback using the [onMouse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-mouse-key#onmouse) API. When a mouse action occurs, the event is dispatched to the component located beneath the cursor. This dispatch process adheres to the event bubbling mechanism.

## onMouse

onMouse(event: (event?: MouseEvent) => void)

Triggered when a mouse event occurs. If the mouse pointer performs an action (**MouseAction**) on a component bound to this API, the corresponding callback is triggered and receives a [MouseEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-mouse-key#mouseevent) object as its parameter. Event bubbling is supported and can be customized; by default, events bubble between parent and child components. This API is typically used to implement custom mouse interaction logic.

The **MouseEvent** object in the callback provides the following information: coordinates (displayX, displayY, windowX, windowY, x, y), button ([MouseButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#mousebutton8)), action ([MouseAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#mouseaction8)), timestamp ([timestamp](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-customize-judge#baseevent8)), target area ([EventTarget](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-click#eventtarget8)), and event source ([SourceType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-settings#sourcetype8)). The **stopPropagation** callback of **MouseEvent** can be used to prevent the event from bubbling up.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/E_c0NjlpQumXGlMqhSl3_g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B6A23F44B772FD55A5BE16EAB9156D338C31CFF8181CFA604DB11EFEB5B9E79E)

**MouseButton** indicates the physical mouse button (pressed or released) that triggers the mouse event. The values are **Left**, **Right**, **Middle**, **Back**, **Forward**, and **None**. **None** indicates that the event is triggered only when the mouse is moved without any mouse button pressed or released.

@Entry
@Component
struct MouseMove {
  @State buttonText: string = '';
  @State columnText: string = '';
  @State text: string = 'OnMouse Sample Button';
  @State color: Color = Color.Gray;

  build() {
    Column() {
      Button(this.text, { type: ButtonType.Capsule })
        .width(200)
        .height(100)
        .backgroundColor(this.color)
        .onMouse((event?: MouseEvent) => { // Set the onMouse callback for the Button component.
          if (event) {
            this.buttonText = 'Button onMouse:\\n' + '' +
              'button = ' + event.button + '\\n' +
              'action = ' + event.action + '\\n' +
              'x,y = ' + '\\n' + '(' + event.x + ',' + event.y + ')' + '\\n' +
              'windowXY=' + '\\n' + '(' + event.windowX + ',' + event.windowY + ')';
          }
        })
      Column() {
        Divider()
        Text(this.buttonText).fontColor(Color.Green).padding(5)
        Divider()
        Text(this.columnText).fontColor(Color.Red).padding(5)
      }
      .width('100%')
      .alignItems(HorizontalAlign.Start)
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .borderWidth(2)
    .borderColor(Color.Red)
    .onMouse((event?: MouseEvent) => { // Set the onMouse callback for the column.
      if (event) {
        this.columnText = 'Column onMouse:\\n' + '' +
          'button = ' + event.button + '\\n' +
          'action = ' + event.action + '\\n' +
          'x,y = ' + '\\n' + '(' + event.x + ',' + event.y + ')' + '\\n' +
          'windowXY=' + '\\n' + '(' + event.windowX + ',' + event.windowY + ')';
      }
    })
  }
}

In the preceding example, the **onMouse** API is bound to the **Button** component. The callback displays the values of callback parameters, such as **button** and **action**. Apply the same settings to the outer **Column** container. The entire process can be divided into the following two actions:

1.  Moving the mouse pointer: Before the mouse pointer moves from outside the **Button** component to inside, only the **onMouse** callback of the **Column** component is triggered. When the mouse pointer enters the **Button** component, as the **onMouse** event bubbles up by default, both the **onMouse** callbacks of the **Column** and **Button** components are invoked. Because no mouse button is clicked during this process, the displayed information shows **button** as **0** (enumerated value of **MouseButton.None**) and **action** as **3** (enumerated value of **MouseAction.Move**).
    
2.  Clicking the mouse button: After the mouse pointer enters the **Button** component, clicking the component twice (left-click and right-click) produces the following results:
    
    Left-click: button = 1 (enumerated value of **MouseButton.Left**); action = 1 (enumerated value of **MouseAction.Press**); action = 2 (enumerated value of **MouseAction.Release**).
    
    Right-click: button = 2 (enumerated value of **MouseButton.Right**); action = 1 (enumerated value of **MouseAction.Press**); action = 2 (enumerated value of **MouseAction.Release**)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/kMv9MwMQTVOSbWC3I1F6oA/en-us_image_0000002568764493.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72FB8CF5AC0AFFC4B0B1FDCEFBD64674284B1C71B11C91B56C5C007FC3CBD4F8)

To prevent the mouse event from bubbling, call the **stopPropagation** API.

@Entry
@Component
struct StopPropagation {
  @State buttonText: string = '';
  @State columnText: string = '';
  @State text: string = 'OnMouse Sample Button';
  @State color: Color = Color.Gray;

  build() {
    Column() {
      Button(this.text, { type: ButtonType.Capsule })
        .width(200)
        .height(100)
        .backgroundColor(this.color)
        .onMouse((event?: MouseEvent) => { // Set the onMouse callback for the Button component.
          if (event) {
            event.stopPropagation(); // Prevent the onMouse event from bubbling.
            this.buttonText = 'Button onMouse:\\n' + '' +
              'button = ' + event.button + '\\n' +
              'action = ' + event.action + '\\n' +
              'x,y = ' + '\\n' + '(' + event.x + ',' + event.y + ')' + '\\n' +
              'windowXY=' + '\\n' + '(' + event.windowX + ',' + event.windowY + ')';
          }
        })
      Column() {
        Divider()
        Text(this.buttonText).fontColor(Color.Green).padding(5)
        Divider()
        Text(this.columnText).fontColor(Color.Red).padding(5)
      }
      .width('100%')
      .alignItems(HorizontalAlign.Start)
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .borderWidth(2)
    .borderColor(Color.Red)
    .onMouse((event?: MouseEvent) => { // Set the onMouse callback for the Column component.
      if (event) {
        this.columnText = 'Column onMouse:\\n' + '' +
          'button = ' + event.button + '\\n' +
          'action = ' + event.action + '\\n' +
          'x,y = ' + '\\n' + '(' + event.x + ',' + event.y + ')' + '\\n' +
          'windowXY=' + '\\n' + '(' + event.windowX + ',' + event.windowY + ')';
      }
    })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/IjGRN4KqQDuYMs9LWN1LYg/en-us_image_0000002537764768.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2E9D9ECB0985FB28F2DF12E7CF789D780B68D8E913697886DE18B807F241E571)

To prevent mouse events from bubbling up from a child component (**Button**) to its parent component (**Column**), call the **stopPropagation** API using the **event** parameter in the **onMouse** callback of **Button**, as shown in the example above.

## onHover

To detect when the mouse pointer enters or exits a component's boundary, you are advised to use the advanced [onHover](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-hover#onhover) event. This approach simplifies your code and avoids the complexity of manually handling mouse move events.

onHover(event: (isHover: boolean) => void)

Triggered when the mouse pointer enters or leaves the component. The **isHover** parameter indicates whether the mouse pointer hovers over the component. Event bubbling is supported and can be customized; by default, events bubble between parent and child components.

If this API is bound to a component, it is triggered when the mouse pointer enters the component from outside and the value of **isHover** is **true**, or when the mouse pointer leaves the component and the value of **isHover** is **false**.

@Entry
@Component
struct OnHover {
  @State hoverText: string = 'Not Hover';
  @State color: Color = Color.Gray;

  build() {
    Column() {
      Button(this.hoverText)
        .width(200).height(100)
        .backgroundColor(this.color)
        .onHover((isHover?: boolean) => { // Listen for whether the mouse cursor is hovered over the button.
          if (isHover) {
            this.hoverText = 'Hovered!';
            this.color = Color.Green;
          } else {
            this.hoverText = 'Not Hover';
            this.color = Color.Gray;
          }
        })
    }.width('100%').height('100%').justifyContent(FlexAlign.Center)
  }
}

In this example, a **Button** component is created, with an initial gray background color and the content **Not Hover**. The component is bound to the **onHover** callback. In the callback, **this.isHovered** is set to the callback parameter **isHover**.

When the mouse pointer moves from outside the **Button** component to inside, the callback is invoked, setting the value of **isHovered** to **true**. As a result, the background color of the component changes to **Color.Green**, and the content is updated to **Hovered!**.

When the mouse pointer moves from inside the **Button** component to outside, the callback is invoked again, setting the value of **isHover** to **false**. The component then reverts to its initial style.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/d3Xh3e4KQLOEwAU2nPs-rw/en-us_image_0000002537924708.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7438FF0DA7A1D68DF730497B33CF90AA256712EFB8B1793E2F49795DA4350338)

#### Processing Mouse Buttons

When a user presses a mouse button, a mouse press event is triggered. You can access key details about the event through the [MouseEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-mouse-key#mouseevent) object, such as the timestamp and the specific button pressed (**MouseButton**: such as left or right). In addition, the [getModifierKeyState](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-customize-judge#getmodifierkeystate12) API allows you to detect the state of modifier keys (**Ctrl**, **Alt**, and **Shift**) on the physical keyboard at the time of the mouse interaction. By combining mouse and keyboard input, you can implement advanced interaction patterns like multi-selection.

The following example demonstrates multi-selection functionality using mouse button processing:

class ListDataSource implements IDataSource {
  private list: number\[\] = \[\];
  private listeners: DataChangeListener\[\] = \[\];

  constructor(list: number\[\]) {
    this.list = list;
  }

  totalCount(): number {
    return this.list.length;
  }

  getData(index: number): number {
    return this.list\[index\];
  }

  registerDataChangeListener(listener: DataChangeListener): void {
    if (this.listeners.indexOf(listener) < 0) {
      this.listeners.push(listener);
    }
  }

  unregisterDataChangeListener(listener: DataChangeListener): void {
    const pos = this.listeners.indexOf(listener);
    if (pos >= 0) {
      this.listeners.splice(pos, 1);
    }
  }

  // Notify the controller of data deletion.
  notifyDataDelete(index: number): void {
    this.listeners.forEach(listener => {
      listener.onDataDelete(index);
    });
  }

  // Delete an element at the specified index.
  public deleteItem(index: number): void {
    this.list.splice(index, 1);
    this.notifyDataDelete(index);
  }
}

@Entry
@Component
struct ListExample {
  private arr: ListDataSource = new ListDataSource(\[0, 1, 2, 3, 4, 5, 6, 7, 8, 9\]);
  private allSelectedItems: Array<number> = \[\];
  @State isSelected: boolean\[\] = \[\];

  @Styles
  selectedStyle(): void {
    .backgroundColor(Color.Blue);
  }

  isItemSelected(item: number): boolean {
    for (let i = 0; i < this.allSelectedItems.length; i++) {
      if (this.allSelectedItems\[i\] === item) {
        this.isSelected\[item\] = true;
        return true;
      }
    }
    this.isSelected\[item\] = false;
    return false;
  }

  build() {
    Column() {
      List({ space: 10, initialIndex: 0 }) {
        LazyForEach(this.arr, (index: number) => {
          ListItem() {
            Text('' + index)
              .width('100%')
              .height(100)
              .fontSize(16)
              .fontColor(this.isSelected\[index\] ? Color.White : Color.Black)
              .textAlign(TextAlign.Center)
          }
          .backgroundColor(Color.White)
          .selectable(true)
          .selected(this.isSelected\[index\])
          .stateStyles({
            selected: this.selectedStyle
          })
          .onMouse((event: MouseEvent) => {
            // Check whether the left mouse button is pressed.
            if (event.button === MouseButton.Left && event.action === MouseAction.Press) {
              // Check the item selected state.
              let isSelected: boolean = this.isItemSelected(index);
              // Check the Ctrl key state.
              let isCtrlPressing: boolean = false;
              if (event.getModifierKeyState) {
                isCtrlPressing = event.getModifierKeyState(\['Ctrl'\]);
              }
              // If the mouse is clicked without the Ctrl key held down, forcefully clear other selected items and keep only the current item selected.
              if (!isCtrlPressing) {
                this.allSelectedItems = \[\];
                for (let i = 0; i < this.isSelected.length; i++) {
                  this.isSelected\[i\] = false;
                }
              }
              if (isSelected) {
                this.allSelectedItems.filter(item => item !== index);
                this.isSelected\[index\] = false;
              } else {
                this.allSelectedItems.push(index);
                this.isSelected\[index\] = true;
              }
            }
          })
        }, (item: string) => item)
      }
      .listDirection(Axis.Vertical)
      .scrollBar(BarState.Off)
      .friction(0.6)
      .edgeEffect(EdgeEffect.Spring)
      .width('90%')
    }
    .width('100%')
    .height('100%')
    .backgroundColor(0xDCDCDC)
    .padding({ top: 5 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/BZSApmppQLSpFH_M4lTwnQ/en-us_image_0000002568684485.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72DCDFD33556B8E79863F698CC8064E2D2CB899B2DF8B40B44F0AFD2F2811289)

#### Processing Mouse Wheel Input

The mouse wheel is primarily used for vertical scrolling. When a user scrolls the wheel, the system generates a vertical [axis event](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-axis) and dispatches it to the application. Components can handle this event using the [onAxisEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-axis#onaxisevent) API. The event includes the cursor position and the angle of wheel rotation, accessible using the **axisVertical** property of the [BaseEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-customize-judge#baseevent8) object.

Mouse wheel axis events follow a structured lifecycle: Each scroll interaction begins with an [AxisAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#axisaction17).BEGIN event. When scrolling ends, an [AxisAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#axisaction17).End event is emitted. For slow or intermittent scrolling, multiple **BEGIN** and **END** events may be reported. The **axisVertical** value represents the angular change during a single scroll tick. Key characteristics include:

-   It reflects the delta of one scroll action, not the cumulative scroll distance.
-   The value is influenced by system-level wheel sensitivity settings.
-   The system's zoom configuration is communicated using the **scrollStep** property in the **AxisEvent** object.
-   A forward scroll (wheel up) yields a negative value. A backward scroll (wheel down) yields a positive value.

Built-in scrollable components automatically handle wheel input. No additional configuration is required.

When [PanGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-pangesture) is used, wheel input maps to vertical offset values: For forward scrolling, **offsetY** is positive; for backward scrolling, **offsetY** is negative.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/d5DFK6a2S0-fb1F36ABb9A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B0B4BE337E1347E9D98BF3C8B81FD2A1D26CF1C3E9E2AB708638B5836D75F140)

1.  Wheel-generated vertical axis values only trigger vertical scrolling gestures.
2.  If the system detects that only horizontally scrollable components are under the cursor, it may trigger horizontal scrolling.
3.  When both vertical and horizontal scrollable elements are present, vertical scrolling takes precedence.

This example demonstrates how a **List** component responds to mouse wheel input in both vertical and horizontal orientations.

export class ListDataSource implements IDataSource {
  private list: number\[\] = \[\];
  private listeners: DataChangeListener\[\] = \[\];

  constructor(list: number\[\]) {
    this.list = list;
  }

  totalCount(): number {
    return this.list.length;
  }

  getData(index: number): number {
    return this.list\[index\];
  }

  registerDataChangeListener(listener: DataChangeListener): void {
    if (this.listeners.indexOf(listener) < 0) {
      this.listeners.push(listener);
    }
  }

  unregisterDataChangeListener(listener: DataChangeListener): void {
    const pos = this.listeners.indexOf(listener);
    if (pos >= 0) {
      this.listeners.splice(pos, 1);
    }
  }

  // Notify the controller of data deletion.
  notifyDataDelete(index: number): void {
    this.listeners.forEach(listener => {
      listener.onDataDelete(index);
    });
  }

  // Notify the controller of data insertion.
  notifyDataAdd(index: number): void {
    this.listeners.forEach(listener => {
      listener.onDataAdd(index);
    });
  }

  // Delete an element at the specified index.
  public deleteItem(index: number): void {
    this.list.splice(index, 1);
    this.notifyDataDelete(index);
  }

  // Insert an element at the specified index.
  public insertItem(index: number, data: number): void {
    this.list.splice(index, 0, data);
    this.notifyDataAdd(index);
  }
}

import { ListDataSource } from './ListDataSource';

@Entry
@Component
struct MouseWheel {
  private arr: ListDataSource = new ListDataSource(\[0, 1, 2, 3, 4, 5, 6, 7, 8, 9\]);
  @State dir1: Axis = Axis.Vertical;

  build() {
    Column() {
      Button('Click to Change ListDirection')
        .margin(20)
        .onClick(() => {
          if (this.dir1 === Axis.Vertical) {
            this.dir1 = Axis.Horizontal
          } else {
            this.dir1 = Axis.Vertical
          }
        })
      List({ space: 20, initialIndex: 0 }) {
        LazyForEach(this.arr, (item: number) => {
          ListItem() {
            Text('' + item)
              .width('100%')
              .height(100)
              .fontSize(16)
              .textAlign(TextAlign.Center)
              .borderRadius(10)
              .backgroundColor(0xFFFFFF)
          }
          .margin(20)
          // Bind a pan gesture to the ListItem. When the mouse wheel is scrolled over the ListItem, the ListItem's own pan gesture is triggered first.
          .gesture(PanGesture({ direction: PanDirection.Vertical })
            .onActionStart(() => {
            })
            .onActionUpdate(() => {
            }))
        }, (item: number) => item.toString())
      }
      .borderWidth(1)
      .listDirection(this.dir1) // Arrangement direction
      .scrollBar(BarState.Off)
      .friction(0.6)
      .divider({
        strokeWidth: 2,
        color: 0xFFFFFF,
        startMargin: 20,
        endMargin: 20
      }) // Divider between rows
      .edgeEffect(EdgeEffect.Spring) // Set the edge scrolling effect to Spring.
      .width('90%')
    }
    .width('100%')
    .height('100%')
    .backgroundColor(0xDCDCDC)
    .padding(20)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/j48zMp5pRGG4rmAXBnzI5A/en-us_image_0000002568764495.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0C09EA67D7487CEF93EFDF3C4C90BE24E6D268162C053EBAB9D91E5F1B225EAE)
