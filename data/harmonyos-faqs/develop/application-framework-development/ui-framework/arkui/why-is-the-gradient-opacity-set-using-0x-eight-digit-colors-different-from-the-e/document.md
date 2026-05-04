# Why is the gradient opacity set using 0x eight-digit colors different from the # eight-digit resource color values?

HarmonyOS supports the notation of 0x plus eight or six digits. When the opacity is set to **00**, the first two digits of opacity no longer carry over, which means **0x00333333** equals **0x333333**. This is equivalent to not setting any opacity, so there is no transparent effect. You are advised to use the RGBA notation to specify colors. The code snippet is as follows:

@Entry
@Component
struct ColorGradientExample {
  @State transparent: number | string = '#00333333';
  private bool: boolean = true;

  build() {
    Column({ space: 5 }) {
      Text('linearGradient')
        .fontSize(12)
        .width('90%')
        .fontColor(0xCCCCCC)
      Row()
        .width('90%')
        .height(150)
        .linearGradient({
          direction: GradientDirection.Bottom,
          colors: \[\[this.transparent, 0.0\], \[0x80000000, 1.0\]\]
        })
      Button('Switch color resources')
        .onClick(() => {
          if (this.bool) {
            this.transparent = 0x00333333;
            this.bool = false;
          } else {
            this.transparent = '#00333333';
            this.bool = true;
          }
        })
    }
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .height('100%')
    .padding({ top: 5 })
  }
}

The figures below show the preview.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/G3BQRd8zTrK7SlPaa-PbOQ/en-us_image_0000002458749397.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062553Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A7B4B30B6E5667C885C10E90891C2657031097AF258BE888894D190063481279)
