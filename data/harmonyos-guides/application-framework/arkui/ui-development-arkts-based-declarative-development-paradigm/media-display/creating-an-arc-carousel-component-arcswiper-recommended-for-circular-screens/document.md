# Creating an Arc Carousel Component (ArcSwiper) (Recommended for Circular Screens)

**ArcSwiper** is an arc carousel component designed specifically for circular screens, allowing you to display content in an arc layout. For details, see [ArcSwiper](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arcswiper).

Before using the **ArcSwiper** component, import the **ArcSwiper** module in your code:

import {
  ArcSwiper,
  ArcSwiperAttribute,
  ArcDotIndicator,
  ArcDirection,
  ArcSwiperController
} from '@kit.ArkUI';

#### Setting the Navigation Point Indicator Style

**ArcSwiper** provides a default arc-shaped navigation point style, with the navigation points displayed centered below the **ArcSwiper**. You can customize the style of the arc-shaped navigation points using the [indicator](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arcswiper#indicator) attribute.

Using the **indicator** attribute, you can set the direction of the arc-shaped navigation points and customize the colors of the points and the selected point.

-   Example of using the navigation point indicator in its default style:
    
    ArcSwiper() {
      Text('0')
        .width(233)
        .height(233)
        .backgroundColor(Color.Gray)
        .textAlign(TextAlign.Center)
        .fontSize(30)
    
      Text('1')
        .width(233)
        .height(233)
        .backgroundColor(Color.Green)
        .textAlign(TextAlign.Center)
        .fontSize(30)
    
      Text('2')
        .width(233)
        .height(233)
        .backgroundColor(Color.Pink)
        .textAlign(TextAlign.Center)
        .fontSize(30)
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/4OaPfCN7R96ODmX6rjUUNw/en-us_image_0000002537924636.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C0440B2E055470B6DB9961038F5F0B2F85D7F524882BDCCD83F8EA6C88CC75A5)
    
-   Example of customizing the style of the navigation point indicator:
    
    In this example, the navigation dots are positioned at the 6 o'clock direction of the **ArcSwiper** component, with the dot color set to red and the selected point color set to blue.
    
    ArcSwiper() {
      // ···
    }
    .indicator(
      new ArcDotIndicator()
        .arcDirection(ArcDirection.SIX\_CLOCK\_DIRECTION) // Set the dots at the 6 o'clock direction.
        .itemColor (Color.Red) // Set the dot color to red.
        .selectedItemColor (Color.Blue) // Set the selected dot color to blue.
    )
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/tqI2bFamQWC8suRS2hhmUg/en-us_image_0000002568684413.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E24D964916CC9D724A05F02A16F475C0C2CA99C04EEF9BFCB1BD177E7FF3E28E)
    

#### Controlling Page Switching Modes

The **ArcSwiper** component supports four page switching modes: swiping with fingers, touching navigation points, rotating the digital crown, and using a controller. The following examples demonstrate how to use a controller and the digital crown to switch between pages.

-   Using a controller to switch between pages
    
    // Import the ArcButton and ArcSwiper modules.
    import {
      ArcButton,
      ArcButtonOptions,
      ArcButtonStatus,
      ArcButtonStyleMode,
      ArcButtonPosition,
      ArcSwiper,
      ArcSwiperAttribute, // Required import. The ArcSwiper component's attributes rely on the ArcSwiperAttribute object. Do not remove this import.
      ArcSwiperController,
    // ···
    } from '@kit.ArkUI';
    // ···
    @Entry
    @Component
    export struct ArcSwiperToggle {
      private wearableSwiperController: ArcSwiperController = new ArcSwiperController();
    
      build() {
        // ···
          Column({ space: 12 }) {
            // ···
              Stack() {
                ArcSwiper(
                  this.wearableSwiperController
                ) {
                // ···
                }
                .vertical(true)
                .indicator(false)
    
                // ···
    
    
                Column() {
                  ArcButton({
                    options: new ArcButtonOptions({
                      label: 'previous',
                      position: ArcButtonPosition.TOP\_EDGE,
                      styleMode: ArcButtonStyleMode.EMPHASIZED\_LIGHT,
                      onClick: () => {
                        this.wearableSwiperController.showPrevious(); // Switch to the previous page using the controller.
                      }
                    })
                  })
    
                  Blank()
    
                  ArcButton({
                    options: new ArcButtonOptions({
                      label: 'next',
                      position: ArcButtonPosition.BOTTOM\_EDGE,
                      styleMode: ArcButtonStyleMode.EMPHASIZED\_LIGHT,
                      onClick: () => {
                        this.wearableSwiperController.showNext(); // Switch to the next page using the controller.
                      }
                    })
                  })
                }.width('100%').height('100%')
              }
            // ···
          }
        // ···
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/jU9tW2RNS3GMaOUo4hQzAA/en-us_image_0000002568764423.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A1A32D484FC34AC8E841C5DDB36E72D8632B390E494ED57262513606E94F6E8C)
    
-   Using the digital crown to switch between pages
    
    When the **ArcSwiper** component is focused, it can respond to digital crown rotations. Users can scroll through the **ArcSwiper** component by rotating the crown to browse content.
    
    ArcSwiper(
    // ···
    ) {
    // ···
    }
    // ···
    
    .focusable(true)
    .focusOnTouch(true)
    .defaultFocus(true)
    
    You can also adjust the sensitivity of the digital crown to events using the [digitalCrownSensitivity](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arcswiper#digitalcrownsensitivity) attribute to adapt to different scales of data. For large datasets, you can increase the sensitivity; for smaller datasets, you can decrease it.
    
    ArcSwiper(
    // ···
    ) {
    // ···
    }
    // ···
    
    .digitalCrownSensitivity(CrownSensitivity.MEDIUM)
    

#### Setting the Swiping Direction

The **ArcSwiper** component supports both horizontal and vertical swiping, controlled primarily by the [vertical](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arcswiper#vertical) attribute.

When **vertical** is set to **true**, swiping occurs in the vertical direction. When **vertical** is set to **false**, swiping occurs in the horizontal direction. The default value is **false**.

-   Example of using horizontal swiping:
    
    ArcSwiper() {
      // ···
    }
    .indicator(true)
    .vertical(false)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/cZZUg7kEQ6axsRfvG2szgA/en-us_image_0000002537924636.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3177CAB99BD94392106E0C6EFE7D9D7C64F00A255FE23CC42A0D3E3D8567897D)
    
-   Example of using vertical swiping with dots at the 3 o'clock direction:
    
    ArcSwiper() {
      // ···
    }
    .indicator(new ArcDotIndicator()
      .arcDirection(ArcDirection.THREE\_CLOCK\_DIRECTION))
    .vertical(true)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/CoJyQlZcSK60_9Pgp7kEJg/en-us_image_0000002537764698.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8938EB761B6CF21681A4F4F079809A2CE1CBB7F3D59A18002D92B37A28E43D22)
    

#### Customizing the Transition Animation

Use the [customContentTransition](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arcswiper#customcontenttransition) attribute to set a custom transition animation for **ArcSwiper**. Define the animation by adjusting opacity, scale, translation, and rendering layer for all pages within the viewport frame by frame in the callback.

import { Decimal } from '@kit.ArkTS';
import {
  ArcSwiper,
  ArcSwiperAttribute, // Required import. The ArcSwiper component's attributes rely on the ArcSwiperAttribute object. Do not remove this import.
  ArcDotIndicator,
  ArcDirection,
  ArcSwiperController
} from '@kit.ArkUI';
// ···

@Entry
@Component
export struct ArcSwiperAction {
  private MIN\_SCALE: number = 0.1;
  @State backgroundColors: Color\[\] = \[Color.Green, Color.Blue, Color.Yellow, Color.Pink, Color.Gray, Color.Orange\];
  @State opacityList: number\[\] = \[\];
  @State scaleList: number\[\] = \[\];

  aboutToAppear(): void {
    for (let i = 0; i < this.backgroundColors.length; i++) {
      this.opacityList.push(1.0);
      this.scaleList.push(1.0);
    }
  }

  build() {
    // ···
      Column({ space: 12 }) {
        // ···
          ArcSwiper() {
            ForEach(this.backgroundColors, (backgroundColor: Color, index: number) => {
              Text(index.toString())
                .width(233)
                .height(233)
                .fontSize(50)
                .textAlign(TextAlign.Center)
                .backgroundColor(backgroundColor)
                .opacity(this.opacityList\[index\])
                .scale({ x: this.scaleList\[index\], y: this.scaleList\[index\] })
            })
          }
          .customContentTransition({
            timeout: 1000,
            transition: (proxy: SwiperContentTransitionProxy) => {
              if (proxy.position <= -1 || proxy.position >= 1) {
                // When a group of pages is completely scrolled out of the viewport, reset the attribute values.
                this.opacityList\[proxy.index\] = 1.0;
                this.scaleList\[proxy.index\] = 1.0;
              } else {
                let position: number = Decimal.abs(proxy.position).toNumber();
                this.opacityList\[proxy.index\] = 1 - position;
                this.scaleList\[proxy.index\] =
                  this.MIN\_SCALE + (1 - this.MIN\_SCALE) \* (1 - position);
              }
            }
          })
        // ···
      }
      .width('100%')
    // ···
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/DO8yc70FTRG8jZietuQGoA/en-us_image_0000002537924638.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B564AF6433D3DB9CE701270F53EC6C212119094AD218597693D902D6501BB590)

#### Implementing Swipe-to-Return

The swipe gesture of the **ArcSwiper** component may conflict with the swipe-to-return functionality. To resolve this, you can use [onGestureRecognizerJudgeBegin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-blocking-enhancement#ongesturerecognizerjudgebegin) to determine whether **ArcSwiper** has scrolled to the beginning. This allows you to intercept the swipe gesture and enable the swipe-to-return functionality.

import {
  ArcSwiper,
  ArcSwiperAttribute, // Required import. The ArcSwiper component's attributes rely on the ArcSwiperAttribute object. Do not remove this import.
  ArcDotIndicator,
  ArcDirection,
  ArcSwiperController
} from '@kit.ArkUI';
// ···

@Entry
@Component
export struct ArcSwiperSideSlip {
  @State backgroundColors: Color\[\] = \[Color.Green, Color.Blue, Color.Yellow, Color.Pink, Color.Gray, Color.Orange\];
  innerSelectedIndex: number = 0;

  build() {
    // ···
      Column({ space: 12 }) {
        // ···
          ArcSwiper() {
            ForEach(this.backgroundColors, (backgroundColor: Color, index: number) => {
              Text(index.toString())
                .width(233)
                .height(233)
                .fontSize(50)
                .textAlign(TextAlign.Center)
                .backgroundColor(backgroundColor)
            })
          }
          .onAnimationStart((index: number, targetIndex: number) => {
            this.innerSelectedIndex = targetIndex;
          })
          .onGestureRecognizerJudgeBegin((event: BaseGestureEvent, current: GestureRecognizer,
            others: Array<GestureRecognizer>): GestureJudgeResult => { // When the implementation is about to succeed, set the recognizer enabling state based on the current component state.
            if (current) {
              let target = current.getEventTargetInfo();
              if (target && current.isBuiltIn() && current.getType() == GestureControl.GestureType.PAN\_GESTURE) {
                let swiperTarget = target as ScrollableTargetInfo;
                if (swiperTarget instanceof ScrollableTargetInfo &&
                  (swiperTarget.isBegin() || this.innerSelectedIndex === 0)) { // Check whether the ArcSwiper has scrolled to the beginning: swiperTarget.isBegin() or innerSelectedIndex === 0.
                  let panEvent = event as PanGestureEvent;
                  if (panEvent && panEvent.offsetX > 0 && (swiperTarget.isBegin() || this.innerSelectedIndex === 0)) {
                    return GestureJudgeResult.REJECT;
                  }
                }
              }
            }
            return GestureJudgeResult.CONTINUE;
          })
        // ···
      }
      .width('100%')
    // ···
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/bU1JWGKcSm-jbi8NqnTFdA/en-us_image_0000002568684415.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B0C200E3371E216CDD8C3695C5BD9E4EF15A3F5A47BDE14A9F7984A6819ECF77)
