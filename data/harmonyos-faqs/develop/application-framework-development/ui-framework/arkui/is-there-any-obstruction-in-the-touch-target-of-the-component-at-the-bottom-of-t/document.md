# Is there any obstruction in the touch target of the component at the bottom of the screen?

**Symptom**

After a window is created and a custom keyboard is loaded, the lower part of the button at the bottom does not respond to click events.

**Solution**

The bottom obstruction area is around 20 px. You can obtain this area by listening for changes with **on('avoidAreaChange')**. You can also define a click area to test whether the click event can be triggered. The following is a code example:

@Entry
@Component
struct Index {
  build() {
    Column() {
      Column() {
      }
      .width('100%')
      .height(5) // 5px click range
      .backgroundColor(Color.Red)
      .onClick(() => {
        console.log("Trigger click event")
      })
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.End)
  }
}

**Reference**

[on('avoidAreaChange')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#onavoidareachange9)
