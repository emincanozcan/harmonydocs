# How do I dynamically control the keyboard binding to different TextInput components?

The visibility of the soft keyboard is related to the focus state of the bound **TextInput** component. You can transfer the focus between different **TextInput** components using **focusControl**, thereby causing the soft keyboard to show or hide based on the focused **TextInput** component. The code snippet is as follows:

@Entry
@Component
struct DynamicControlKeyboard {
  // Whether focus is on "key1" TextInput
  private flag: boolean = true;
  @Builder
  customKeyboardBuilder() {
    Row() {
      Text('Customize keyboard')
    }
    .justifyContent(FlexAlign.Center)
    .width('1260px')
    .height('1161px')
    .backgroundColor(Color.Brown)
  }
  build() {
    Column({space: 10}) {
      TextInput()
        .key('key1')
        .onAppear(() => {
          focusControl.requestFocus('key1');
        })
        .defaultFocus(true)
      TextInput()
        .key('key2')
        .customKeyboard(this.customKeyboardBuilder())
      Button('Switch TextInput')
        .onClick(() => {
          if (this.flag) {
            console.info('TextInput2 ==> ' + focusControl.requestFocus('key2'));
          } else {
            console.info('TextInput1 ==> ' + focusControl.requestFocus('key1'));
          }
          this.flag = !this.flag;
        })
      Button()
        .width(0)
        .height(0)
        .key('key3')
    }
    .padding({ top: 20 })
    .width('100%')
    .height('100%')
    .onClick(() => {
      focusControl.requestFocus('key3');
    })
  }
}

The figures below show the preview.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/NupV9kSBR42UDn2UYKdaCA/en-us_image_0000002426207326.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062552Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9E1E015F5BDC41D82AC645CE193C04BD8F357ABAF57F9CC264E7559FBCA81DBC)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/7VZ8TkicRguD_fHWP0RU6A/en-us_image_0000002426218940.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062552Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=346EBAF2491502DCF61A8DD3999B5EF6827BE67D91C29DF4F12522F9C2521C37 "Click to enlarge")

**Reference**

[focusControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-focus#focuscontrol9)
