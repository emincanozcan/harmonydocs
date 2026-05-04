# Shadow Effect

You can use the [shadow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-image-effect#shadow)API to apply a shadow effect to a component. Even better, you can set the parameter of this API to [ShadowOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-image-effect#shadowoptions) to customize the shadow effect. When the radius or color opacity in **ShadowOptions** is set to **0**, there is no shadow effect.

@Entry
@Component
struct ShadowOptionDemo {
  build() {
    Row() {
      Column() {
        Column() {
          Text('shadowOption').fontSize(12)
        }
        .width(100)
        .aspectRatio(1)
        .margin(10)
        .justifyContent(FlexAlign.Center)
        .backgroundColor(Color.White)
        .borderRadius(20)
        .shadow({ radius: 10, color: Color.Gray })

        Column() {
          Text('shadowOption').fontSize(12)
        }
        .width(100)
        .aspectRatio(1)
        .margin(10)
        .justifyContent(FlexAlign.Center)
        .backgroundColor('#a8a888')
        .borderRadius(20)
        .shadow({
          radius: 10,
          color: Color.Gray,
          offsetX: 20,
          offsetY: 20
        })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/nhqMUZhTQy26ltS1DfyK2A/en-us_image_0000002568764547.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF0E4FD431603B71544229C4EE26A66E9247045635CAC79D8119937B8FC827E2)
