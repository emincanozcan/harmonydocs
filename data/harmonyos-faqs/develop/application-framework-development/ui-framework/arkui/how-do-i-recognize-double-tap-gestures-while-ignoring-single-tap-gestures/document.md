# How do I recognize double-tap gestures while ignoring single-tap gestures?

Use the exclusive recognition feature for combined gestures in **GestureGroup**. Exclusive recognition is based on the order of arrangement. As such, for the double-tap gesture to be recognized, place it before the single-tap gesture. The code snippet is as follows:

@Entry
@Component
struct TapGestureExample {
  build() {
    Column() {
      Text('Click twice')
        .fontSize(28)
        .gesture(GestureGroup(GestureMode.Exclusive,
          TapGesture({ count: 2 })
            .onAction(() => {
              console.info('TapGesture 2');
            }),
          TapGesture({ count: 1 })
            .onAction(() => {
              console.info('TapGesture 1');
            })
        ))
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .alignSelf(ItemAlign.Center)
  }
}

**Reference**

[Exclusive Recognition](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-gesture-events-combined-gestures#exclusive-recognition)
