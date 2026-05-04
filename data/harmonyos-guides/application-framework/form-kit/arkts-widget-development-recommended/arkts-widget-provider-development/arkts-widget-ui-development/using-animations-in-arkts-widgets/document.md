# Using Animations in ArkTS Widgets

To make your ArkTS widgets more engaging, you can apply animations to it, including [explicit animation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-explicit-animation), [property animation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-animatorproperty), and [component transition](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-transition-animation-component). Pay attention to the following restrictions when using animations in ArkTS widgets.

**Table 1** Restrictions on animation parameters

| Name | Description | Restriction |
| :-- | :-- | :-- |
| duration | Animation playback duration | The maximum value is 1 second. If a larger value is set, the animation is still played for 1 second. |
| tempo | Animation playback speed. | Do not set this parameter in the widget. Use the default value **1**. |
| delay | Animation delay duration, in ms. | Do not set this parameter in the widget. Use the default value **0**. |
| iterations | Number of times that the animation is played. | Do not set this parameter in the widget. Use the default value **1**. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/HgYh62_qRSW2CDPOwDkyUg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=21BAE5E21616FE382842DFC5BD6FDD9CB4CB4658F0818F056EDB9B83DA83A986)

Static widgets do not support animations.

#### Component Animation

The following sample code uses the [animation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-animatorproperty) API to implement the animation effect of button rotation.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/BsfjYczMSw2rOqkxGOhZ-g/en-us_image_0000002537765056.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9432000EE625851EA25C17AB546916EE23AAD42CBADBDDF4CA35D9A8FA080190)

@Entry
@Component
struct AnimationCard {
  @State rotateAngle: number = 0;

  build() {
    Row() {
      Button('change rotate angle')
        .height('20%')
        .width('90%')
        .margin('5%')
        .onClick(() => {
          this.rotateAngle = (this.rotateAngle === 0 ? 90 : 0);
        })
        .rotate({ angle: this.rotateAngle })
        .animation({
          curve: Curve.EaseOut,
          playMode: PlayMode.Normal,
        })
    }.height('100%')
     .alignItems(VerticalAlign.Center)
  }
}

#### Transition Animation

The following sample code uses the [transition](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-transition-animation-component) API to implement the animation effect of image appearance and disappearance.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/fHvZ9_07RFmPQ_SMkzKWjQ/en-us_image_0000002537924996.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=17840E5662496AC999F60AE1DFC39D16A064C8138C3977E6E31497728F1E1D59)

// entry/src/main/ets/widget/pages/TransitionEffectExample1.ets
@Entry
@Component
struct TransitionEffectExample1 {
  @State flag: boolean = true;
  @State show: string = 'show';

  build() {
    Column() {
      Button(this.show).width(80).height(30).margin(30)
        .onClick(() => {
          // Tap the button to show or hide the image.
          if (this.flag) {
            this.show = 'hide';
          } else {
            this.show = 'show';
          }
          this.flag = !this.flag;
        })
      if (this.flag) {
        // Apply the same transition effect to the appearance and disappearance of the image.
        // When the image appears, it changes from the state where the opacity is 0 and the rotation angle is 180° around the z-axis to the state where the opacity is 1 and the rotation angle is 0°. The durations of the opacity and rotation animations are both 1000 ms.
        // When the image disappears, it changes from the state where the opacity is 1 and the rotation angle is 0° to the state where the opacity is 0 and the rotation angle is 180° around the z-axis. The durations of the opacity and rotation animations are both 1000 ms.
        // Replace $r('app.media.testImg') with the image resource file you use.
        Image($r('app.media.testImg')).width(200).height(200)
          .transition(TransitionEffect.OPACITY.animation({ duration: 1000, curve: Curve.Ease }).combine(
            TransitionEffect.rotate({ z: 1, angle: 180 })
          ))
      }
    }.width('100%')
  }
}
