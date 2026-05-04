# Single Gesture

#### Click Event (onClick)

A click is a common gesture that can be easily implemented using the [onClick](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-click#onclick) API. Although it is called an event, it is essentially a basic gesture type equivalent to **TapGesture** with **count** set to **1**, that is, a single-tap gesture.

**onClick** behaves like other gesture types and also participates in processes such as hit testing and response chain collection. You can [intervene in gesture processing](../document.md#intervention-in-gesture-processing) to dynamically control how **onClick** responses are handled.

@Entry
@Component
export struct OnClickGesture {
  private judgeCount: number = 0;

  increaseJudgeGuard(): void {
    this.judgeCount++;
  }

  build() {
    NavDestination() {
      Column() {
        Column() {
          Column()
            .width('60%')
            .height('50%')
            .backgroundColor(Color.Grey)
            .onClick (() => { // 1. A click event is registered on the child component. Normally, clicking the child component triggers its own click handler first.
              console.info('Clicked on child');
              this.increaseJudgeGuard();
            })
            .onGestureJudgeBegin((gestureInfo: GestureInfo, event: BaseGestureEvent) => {
              // 3. When the tap count is a multiple of 5, reject the tap gesture on the child component, allowing the parent component's tap gesture to respond instead.
              if (this.judgeCount % 5 == 0 && gestureInfo.type == GestureControl.GestureType.CLICK) {
                return GestureJudgeResult.REJECT;
              } else {
                return GestureJudgeResult.CONTINUE;
              }
            })
        }
        .width('80%')
        .height('80%')
        .justifyContent(FlexAlign.Center)
        .backgroundColor(Color.Green)
        .gesture(
          TapGesture() // 2. A tap gesture is registered on the parent component. Normally, tapping inside the child area gives priority to the child's click event.
            .onAction(() => {
              console.info('Clicked on parent');
              this.increaseJudgeGuard();
            }))
      }
      .height('100%')
      .width('100%')
      .justifyContent(FlexAlign.Center)
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_Index\_Click\_title') with the actual resource file. In this example, the value in the resource file is "onClick."
    .title($r('app.string.singlegesture\_Index\_Click\_title'))
  }
}

In this example, the child component's click event is temporarily disabled every five taps, ensuring that the parent component's tap gesture is triggered first on those occasions.

#### Tap Gesture (TapGesture)

TapGesture(value?: TapGestureParameters)

The tap gesture supports single-tap and multi-tap. For detailed parameter definitions, see [TapGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-tapgesture).

@Entry
@Component
export struct Tap {
  @State value: string = '';

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        Column() {
          Text('Click twice').fontSize(28)
            .gesture(
              // Bind a tap gesture with count set to 2 (double-tap).
              TapGesture({ count: 2 })
                .onAction((event: GestureEvent|undefined) => {
                  if(event){
                    this.value = JSON.stringify(event.fingerList\[0\]);
                  }
                }))
          Text(this.value)
        }
        .height(300)
        .width(250)
        .padding(20)
        .border({ width: 3 })
        .margin(30)
      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_TapGesture\_title') with the actual resource file. In this example, the value in the resource file is "TapGesture."
    .title($r('app.string.singlegesture\_TapGesture\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/ZA7QBGsMTq-VYXT34Ek_6g/en-us_image_0000002568764503.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7D528F978ECB3F3A0071382F948B157C9650C980B556950E325803B4CB93D989)

#### Long Press Gesture (LongPressGesture)

LongPressGesture(value?:{fingers?:number, repeat?:boolean, duration?:number})

The long press gesture triggers a long press event. For detailed parameter definitions, see [LongPressGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-longpressgesture).

The following exemplifies how to bind a long press gesture that can be repeatedly triggered to the **Text** component:

@Entry
@Component
export struct LongPress {
  @State count: number = 0;

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        Column() {
          Text('LongPress OnAction:' + this.count).fontSize(28)
            .gesture(
              // Bind a long press gesture that can be triggered repeatedly.
              LongPressGesture({ repeat: true })
                .onAction((event: GestureEvent | undefined) => {
                  if (event) {
                    if (event.repeat) {
                      this.count++;
                    }
                  }
                })
                .onActionEnd(() => {
                  this.count = 0;
                })
            )
        }
        .height(200)
        .width(250)
        .padding(20)
        .border({ width: 3 })
        .margin(30)
      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_LongPressGesture\_title') with the actual resource file. In this example, the value in the resource file is "LongPressGesture."
    .title($r('app.string.singlegesture\_LongPressGesture\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/es-noxH7T7SBZE6jDUlnpQ/en-us_image_0000002537764778.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=227A2FB4603CF8D894795C81CBE71A81BCF43BB1115AB7AE09A909B429912A0C)

#### Pan Gesture (PanGesture)

PanGesture(value?: { fingers?: number; direction?: PanDirection; distance?: number } | PanGestureOptions)

A pan gesture triggers a pan gesture event. The gesture is recognized when the pan distance reaches the minimum pan distance (default: 5 vp). For detailed parameter definitions, see [PanGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-pangesture).

The following example implements a simple volume control slider. The callback of the pan gesture processes volume increase or decrease logic for different input sources.

Five input modes are supported:

1.  One-finger vertical swipe on the screen.
2.  Mouse drag with the left button pressed.
3.  Scrolling by mouse wheel.
4.  One-finger vertical swipe on the touchpad.
5.  Two-finger vertical swipe on the touchpad.

@Entry
@Component
export struct VolumeControlDemo {
  @State currentVolume: number = 50;
  private readonly MAX\_VOLUME: number = 100;
  private readonly MIN\_VOLUME: number = 0;

  private handlePanUpdate(event: GestureEvent) {
    const volumeChange = -event.offsetY \* 0.1;
    this.handleVolumeChange(volumeChange);
  }

  private handleWheelEvent(event: GestureEvent) {
    const volumeChange = event.offsetY \* 0.1;
    this.handleVolumeChange(volumeChange);
  }

  private handleTouchPadScroll(event: GestureEvent) {
    const volumeChange = -event.offsetY \* 0.02;
    this.handleVolumeChange(volumeChange);
  }

  private handleVolumeChange(delta: number) {
    this.currentVolume = Math.min(
      this.MAX\_VOLUME,
      Math.max(this.MIN\_VOLUME, this.currentVolume + delta)
    );
  }

  build() {
    NavDestination() {
      Column() {
        Row() {
          // Replace $r('app.string.video') with the actual resource file. In this example, the value in the resource file is "Volume."
          Text($r('app.string.video'))
          Text(\`: ${this.currentVolume}\`).fontSize(20)
        }.margin(10)
        Column()
          .width('100%')
          .height(250)
          .backgroundColor('#F5F5F5')
          .borderRadius(12)
          .gesture(
            PanGesture()
              .onActionStart(() => {
                console.info('Pan start');
              })
              .onActionUpdate((event: GestureEvent) => {
                if (event.source === SourceType.TouchScreen) {
                  console.info('finger move triggered PanGesture');
                  this.handlePanUpdate(event);
                }
                if (event.source === SourceType.Mouse && event.sourceTool === SourceTool.MOUSE) {
                  if (event.axisHorizontal === 0 && event.axisVertical === 0) {
                    console.info('mouse move with left button pressed triggered PanGesture');
                    this.handlePanUpdate(event);
                  } else {
                    console.info('mouse wheel triggered PanGesture');
                    this.handleWheelEvent(event);
                  }
                }
                if (event.sourceTool === SourceTool.TOUCHPAD &&
                  (event.axisHorizontal !== 0 || event.axisVertical !== 0)) {
                  console.info('touchpad double finger move triggered PanGesture');
                  this.handleTouchPadScroll(event);
                }
              })
          )
      }
      .width('100%')
      .height('100%')
      .padding(20)
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_Index\_Pancom\_title') with the actual resource file. In this example, the value in the resource file is "PanGesture."
    .title($r('app.string.singlegesture\_Index\_Pancom\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/fidr8ecSThiPD1jP29fozw/en-us_image_0000002537924718.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=35E49D840048CCCF06120F18A68B32064513AB883D93407408D85E825132E357)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/3GAMvqhtRtWZcP6qNXxJzQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DC5851315F6D99C12D2E08AD721183BABB44E24CBF630FD359BA48BD7F3EC35F)

-   Most swipeable components, such as **List**, **Grid**, **Scroll**, and **Tab**, allow for swiping through the pan gesture. If you bind the [pan gesture](#pan-gesture-pangesture) or [swipe gesture](#swipe-gesture-swipegesture) to a child of these components, competition for gesture recognition will result.
    
-   If a pan gesture is bound to a child component, the child component will respond to the recognized pan gesture instead of the parent. To make the parent respond, you must either adjust the gesture binding approach, have the child forward the gesture event to the parent, or modify the **distance** parameter of the pan gesture on both parent and child to make the swiping more sensitive. If the swipe gesture is bound to a child component, to allow the parent component to respond to gestures, you must modify the parameters of **PanGesture** and **SwipeGesture**, since the swipe gesture and pan gesture are recognized under different conditions.
    
-   An inappropriate value can lead to slow response or lagging.
    

#### Pinch Gesture (PinchGesture)

PinchGesture(value?: { fingers?: number; distance?: number })

The pinch gesture triggers a pinch gesture event. For detailed parameter definitions, see [PinchGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-pinchgesture).

The following exemplifies how to bind a three-finger pinch gesture to the **Column** component. You can obtain the scale factor from the callback of **PinchGesture** to scale the component.

@Entry
@Component
export struct Pinch {
  @State scaleValue: number = 1;
  @State pinchValue: number = 1;
  @State pinchX: number = 0;
  @State pinchY: number = 0;

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        Column() {
          Column() {
            Text('PinchGesture scale:\\n' + this.scaleValue)
            Text('PinchGesture center:\\n(' + this.pinchX + ',' + this.pinchY + ')')
          }
          .height(200)
          .width(300)
          .border({ width: 3 })
          .margin({ top: 100 })
          // Bind the scale factor to the component so that scaling updates when the factor changes.
          .scale({ x: this.scaleValue, y: this.scaleValue, z: 1 })
          .gesture(
            // Bind a three-finger pinch gesture to the component.
            PinchGesture({ fingers: 3 })
              .onActionStart((event: GestureEvent | undefined) => {
                console.info('Pinch start');
              // When the pinch gesture is triggered, obtain the scale factor from the callback and apply it to the component.
              .onActionUpdate((event: GestureEvent | undefined) => {
                if (event) {
                  this.scaleValue = this.pinchValue \* event.scale;
                  this.pinchX = event.pinchCenterX;
                  this.pinchY = event.pinchCenterY;
                }
              })
              .onActionEnd(() => {
                this.pinchValue = this.scaleValue;
                console.info('Pinch end');
              })
          )
        }
      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_PinchGesture\_title') with the actual resource file. In this example, the value in the resource file is "PinchGesture."
    .title($r('app.string.singlegesture\_PinchGesture\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/jitNaBpOTseblAux4pqy5A/en-us_image_0000002568684495.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=48365B7AC4AC55E39DDEB25703FF5D0F123CAC838079D1F2BCEFA365DD1ED00D)

#### Rotation Gesture (RotationGesture)

RotationGesture(value?: { fingers?: number; angle?: number })

The rotation gesture triggers a rotation gesture event. For detailed parameter definitions, see [RotationGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-rotationgesture).

The following exemplifies how to bind a rotation gesture to the **Text** component. You can obtain the rotation angle from the callback of **RotationGesture** and implement rotation on the component.

@Entry
@Component
export struct Rotation {
  @State angle: number = 0;
  @State rotateValue: number = 0;

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        Column() {
          Text('RotationGesture angle:' + this.angle).fontSize(28)
            // Bind the rotation angle to the component so that rotation updates when the angle changes.
            .rotate({ angle: this.angle })
            .gesture(
              RotationGesture()
                .onActionStart((event: GestureEvent|undefined) => {
                  console.info('RotationGesture is onActionStart');
                })
                  // When the rotation gesture is triggered, obtain the rotation angle and apply it to the component.
                .onActionUpdate((event: GestureEvent|undefined) => {
                  if(event){
                    this.angle = this.rotateValue + event.angle;
                  }
                  console.info('RotationGesture is onActionEnd');
                })
                  // When fingers lift, fix the component at the final rotation angle.
                .onActionEnd(() => {
                  this.rotateValue = this.angle;
                  console.info('RotationGesture is onActionEnd');
                })
                .onActionCancel(() => {
                  console.info('RotationGesture is onActionCancel');
                })
            )
            .height(200)
            .width(300)
            .padding(20)
            .border({ width: 3 })
            .margin(100)
        }
      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_RotationGesture\_title') with the actual resource file. In this example, the value in the resource file is "RotationGesture."
    .title($r('app.string.singlegesture\_RotationGesture\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/D4-4rFOFTVawcwe_HCuVaQ/en-us_image_0000002568764505.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FE7367F19E5BA04CE97C14A3D029884A6221D778A79053B0B864A0E03E26CAF0)

#### Swipe Gesture (SwipeGesture)

SwipeGesture(value?: { fingers?: number; direction?: SwipeDirection; speed?: number })

A swipe gesture triggers a swipe event. The gesture is recognized when the swipe speed exceeds 100 vp/s. For detailed parameter definitions, see [SwipeGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-swipegesture).

The following example shows how to bind a swipe gesture to a **Column** component to rotate the component:

@Entry
@Component
export struct Swipe {
  @State rotateAngle: number = 0;
  @State speed: number = 1;

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        Column() {
          Column() {
            Text('SwipeGesture speed\\n' + this.speed)
            Text('SwipeGesture angle\\n' + this.rotateAngle)
          }
          .border({ width: 3 })
          .width(300)
          .height(200)
          .margin(100)
          // Bind rotation to the Column component and update the rotation angle based on the swipe speed and direction.
          .rotate({ angle: this.rotateAngle })
          .gesture(
            // Bind a swipe gesture that triggers only for vertical swipes.
            SwipeGesture({ direction: SwipeDirection.Vertical })
              // When the swipe gesture is triggered, obtain the swipe speed and angle to modify layout parameters.
              .onAction((event: GestureEvent|undefined) => {
                if(event){
                  this.speed = event.speed;
                  this.rotateAngle = event.angle;
                }
              })
          )
        }
      }
      .width('100%')
      .height('100%')
      .padding({ left: 12, right: 12 })
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.singlegesture\_SwipeGesture\_title') with the actual resource file. In this example, the value in the resource file is "SwipeGesture."
    .title($r('app.string.singlegesture\_SwipeGesture\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/bCMpyHa9R_ShPzQlP7-uiQ/en-us_image_0000002537764780.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=61E6A9D15CF736A5ACF2719EE8A40ABD87C40DE84B1A33F4C67ED8FD8394F50B)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/q941StIQSwOcJt4KYigo7A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FD12A31D4559807722A3115C8C51F25B7F3EB247C784D8167994A4E1E0FB9A08)

When both a swipe gesture and a pan gesture are bound to the same component in the default or mutually exclusive mode, competition for gesture recognition occurs. The gesture that meets its trigger condition first is recognized. By default, a swipe gesture is recognized when the swipe speed reaches 100 vp/s, and a pan gesture is recognized when the finger movement reaches 5 vp. To make one gesture take precedence over the other, adjust the parameter settings in **SwipeGesture** and **PanGesture** accordingly.
