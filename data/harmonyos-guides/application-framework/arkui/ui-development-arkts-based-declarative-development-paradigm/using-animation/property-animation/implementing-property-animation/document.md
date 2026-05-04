# Implementing Property Animation

Continuous visual effects on the UI resulting from changes to animatable properties are called property animations. As the most fundamental and intuitive type of animation, property animations form the core of UI animation systems. ArkUI provides three animation APIs to create these effects: [animateTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#animateto), [animation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-animatorproperty), and [keyframeAnimateTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-keyframeanimateto).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/lkZzR6DDSJ-bmAz9JNd5Kw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0535A8B56DCCD65935835D04BCE3581C369DB5848B0199A0632D8B2F98B65785)

The property animation discussed in this topic refers to the method of generating animation by specifying the target value of animatable properties, not just the specific [property animation API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-animatorproperty).

| Animation API | Scope | Principle | Use Scenario |
| :-- | :-- | :-- | :-- |
| animateTo | UI changes caused by property changes in closures. | 
This API is a common function. It animates the differences between the UIs before and after state variables in the closure change.

This API supports multiple calls and nesting.

 | 

A single set of animation parameters is used to animate multiple properties.

Animations need to be nested.

Note: To achieve multiple animation cycles, it is recommended that you set the **playMode** and **iterations** properties of [AnimateParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-explicit-animation#animateparam) or use **keyframeAnimateTo**.

 |
| animation | UI changes caused by property changes bound to components through property APIs. | 

This API automatically detects changes to animatable properties and applies animations.

As the API call sequence of the component is from bottom to top, this API applies only to the properties declared above it in the component chain.

In a component, you can set **animation** for individual properties based on the API call sequence.

 | Different animation parameters are used for different properties. |
| keyframeAnimateTo | Segmented property animation caused by property changes in multiple closures. | 

This API is a common function. It animates the difference between state variables in each closure and the previous state.

This API supports multiple calls, but nesting is not recommended.

 | Multiple animations are applied to the same property sequentially. |

#### animateTo

animateTo(value: AnimateParam, event: () => void): void

In the [animateTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#animateto) API, **value** specifies the [AnimateParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-explicit-animation#animateparam) (including **duration** and **curve**). **event** is the closure function of the animation. The attribute animation generated due to variable changes in the closure follows the same animation parameters.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/ohHQgENDQrGDaSM77lOZOA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A0A231A02A307E581BC6414F2BDA9ABFD06A4799AA8EB6EE029397781C68D608)

Directly using **animateTo** can lead to the issue of [ambiguous UI context](../../../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md). To avoid this, obtain the [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) object using the [getUIContext()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-api#getuicontext) API and then call the [animateTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#animateto) API through this object.

import { curves } from '@kit.ArkUI';
@Entry
@Component
struct attrAnimateToDemo2 {
  @State animate: boolean = false;
  // Step 1: Declare related state variables.
  @State rotateValue: number = 0; // Rotation angle of component 1.
  @State translateX: number = 0; // Offset of component 2
  @State opacityValue: number = 1; // Opacity of component 2.

  // Step 2: Set the declared state variables to the related animatable property APIs.
  build() {
    Row() {
      // Component 1
      Column() {
      }
      .rotate({ angle: this.rotateValue })
      .backgroundColor('#317AF7')
      .justifyContent(FlexAlign.Center)
      .width(100)
      .height(100)
      .borderRadius(30)
      .onClick(() => {
        this.getUIContext()?.animateTo({ curve: curves.springMotion() }, () => {
          this.animate = !this.animate;
          // Step 3: Change the state variables in the closure to update the UI.
          // You can write any logic that can change the UI, such as array adding and visibility control. The system detects the differences between the new UI and the previous UI and adds animations for the differences.
          // The rotate property of component 1 is changed. Therefore, a rotate animation is added to component 1.
          this.rotateValue = this.animate ? 90 : 0;
          // The opacity property of component 2 is changed. Therefore, an opacity animation is added to component 2.
          this.opacityValue = this.animate ? 0.6 : 1;
          // The translate property of component 2 is changed. Therefore, a translate animation is added to component 2.
          this.translateX = this.animate ? 50 : 0;
        })
      })

      // Component 2
      Column() {
      }
      .justifyContent(FlexAlign.Center)
      .width(100)
      .height(100)
      .backgroundColor('#D94838')
      .borderRadius(30)
      .opacity(this.opacityValue)
      .translate({ x: this.translateX })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/R6H6Eq2ZRB2l84bcWFukag/en-us_image_0000002568684517.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=01EC48F9550835FA2DDBD144117A31A34B8B88F030A057E3C7EAE471D05799B4)

#### animation

The **animateTo** API needs to encapsulate attribute changes into a closure for execution, while the [animation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-animatorproperty) API only needs to append attribute changes to the animatable attribute without requiring a closure. and it will automatically apply animations when bound properties change.

import { curves } from '@kit.ArkUI';
@Entry
@Component
struct attrAnimationDemo3 {
  @State animate: boolean = false;
  // Step 1: Declare related state variables.
  @State rotateValue: number = 0; // Rotation angle of component 1.
  @State translateX: number = 0; // Offset of component 2
  @State opacityValue: number = 1; // Opacity of component 2.

  // Step 2: Set the declared state variables to the related animatable property APIs.
  build() {
    Row() {
      // Component 1
      Column() {
      }
      .opacity(this.opacityValue)
      .rotate({ angle: this.rotateValue })
      // Step 3: Enable property animation.
      .animation({ curve: curves.springMotion() })
      .backgroundColor('#317AF7')
      .justifyContent(FlexAlign.Center)
      .width(100)
      .height(100)
      .borderRadius(30)
      .onClick(() => {
        this.animate = !this.animate;
        // Step 4: Change the state variables in the closure to update the UI.
        // You can write any logic that can change the UI, such as array adding and visibility control. The system detects the differences between the new UI and the previous UI and adds animations for the differences.
        // The rotate property of component 1 is changed. Therefore, a rotate animation is added to component 1.
        this.rotateValue = this.animate ? 90 : 0;
        // The translate property of component 2 is changed. Therefore, a translate animation is added to component 2.
        this.translateX = this.animate ? 50 : 0;
        // The opacity property of the parent component <Column> is changed, which results in an opacity change of its child components. Therefore, opacity animations are added to <Column> and its child components.
        this.opacityValue = this.animate ? 0.6 : 1;
      })

      // Component 2
      Column() {
      }
      .justifyContent(FlexAlign.Center)
      .width(100)
      .height(100)
      .backgroundColor('#D94838')
      .borderRadius(30)
      .opacity(this.opacityValue)
      .translate({ x: this.translateX })
      .animation({ curve: curves.springMotion() })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/TGN1DuZmTuSJmqznGv5vJA/en-us_image_0000002568764527.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C0B0F2D24C77C0C0F32421829A5ED4D64CECF706EFCEAA018A09F8DA37EEB3EB)

#### keyframeAnimateTo

keyframeAnimateTo(param: KeyframeAnimateParam, keyframes: Array<KeyframeState>): void

In the [keyframeAnimateTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-keyframeanimateto) API, the first parameter [KeyframeAnimateParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-keyframeanimateto#keyframeanimateparam) is the overall parameter of the keyframe animation (including the **delay**, **iterations**, **onFinish**, and **expectedFrameRateRange**). The second parameter is an array. Each item indicates the animation behavior in a keyframe. The animation parameters (including **duration** and **curve**) of each animation can be controlled separately.

If there are multiple animations for the same attribute, you can create a new animation in the end callback. However, compilation is complex, and it takes time to create a new animation each time, which may cause frame freezing. Keyframe animations are more suitable for this scenario.

This example demonstrates how to set the keyframe animation using **keyframeAnimateTo**.

@Entry
@Component
struct KeyframeAnimateToDemo {
  // Step 1: Declare related state variables.
  @State rotateValue: number = 0; // Rotation angle of component 1.
  @State translateX: number = 0; // Offset of component 2
  @State opacityValue: number = 1; // Opacity of component 2.
  // Step 2: Set the declared state variables to the related animatable property APIs.
  build() {
    Row() {
      // Component 1
      Column() {
      }
      .rotate({ angle: this.rotateValue })
      .backgroundColor('#317AF7')
      .justifyContent(FlexAlign.Center)
      .width(100)
      .height(100)
      .borderRadius(30)
      .onClick(() => {
        // Step 3: Call the keyframeAnimateTo API.
        this.getUIContext()?.keyframeAnimateTo({
          iterations: 1
        }, \[
          {
            // The first keyframe animation has a duration of 800 ms: Component 1 rotates 90 degrees clockwise. Component 2's opacity changes from 1 to 0.6, and its translation (translate) changes from 0 to 50.
            duration: 800,
            event: () => {
              this.rotateValue = 90;
              this.opacityValue = 0.6;
              this.translateX = 50;
            }
          },
          {
            // The second keyframe animation has a duration of 500 ms. Component 1 rotates 90 degrees counterclockwise to return to 0 degrees. Component 2's opacity changes from 0.6 back to 1, and its translation (translate) changes from 50 back to 0.
            duration: 500,
            event: () => {
              this.rotateValue = 0;
              this.opacityValue = 1;
              this.translateX = 0;
            }
          }
        \]);
      })
      // Component 2
      Column() {
      }
      .justifyContent(FlexAlign.Center)
      .width(100)
      .height(100)
      .backgroundColor('#D94838')
      .borderRadius(30)
      .opacity(this.opacityValue)
      .translate({ x: this.translateX })
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/qyM4F83ZTdiBxRK2iA5qfA/en-us_image_0000002537764802.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9044A05FCA0F4B4B192ACE65BF5502DE6E16BBE70BD211C151BE80E45D6427F8)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/LZcJj4jCSAqxa_WBbdwJWg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=022C1F44149C4908C63E39D5B356850F4D5BAC7035F834A803634E19F06FA013)

-   When an animation is applied to the position or size change of a component, as layout measurement is involved, performance overheads are high. To reduce performance overheads, use the [scale](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-transformation#scale) attribute instead, whose value change does not involve layout re-measurement. This practice is applicable where the component position and size change continuously, for example, where the component size changes as a response to gestures.
    
-   Apply property animations only to consistently visible components. For those components whose visibility may change, use the [transition animation](../../transition-animation/transition-animation-overview/document.md).
    
-   Avoid using end callbacks with property animations. Property animations are applied to states that have occurred. As such, you do not need to process the end logic. If end callbacks are needed, be sure to correctly handle the data management for continuous operations.
    
-   If transition animations are disabled in Developer options, or if the UIAbility switches from the foreground to the background, the end callback will be triggered immediately. It is recommended that you verify these scenarios and avoid placing timing-sensitive logic in this callback.
