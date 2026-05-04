# How is the real-time background blur be implemented for swiping down to reveal the Control Panel?

Real-time blur is implemented by changing the blur value in real time through a state variable with the universal attribute [backdropBlur](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-background#backdropblur) of the component. The code snippet is as follows:

// xxx.ets
@Entry
@Component
struct BackGroundBlur {
  private imageSize: number = 150;

  build() {
    Column() {
      // backdropBlur Only blur radius and grayscale parameters can be set
      Stack() {
        Image($r('app.media.startIcon'))
          .width(this.imageSize)
          .height(this.imageSize)
        Column()
          .width(this.imageSize)
          .height(this.imageSize)
          .backdropBlur(20, { grayscale: \[30, 50\] })
      }
    }
    .width('100%')
    .padding({ top: 5 })
  }
}

**Reference**

[Image Effects](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-image-effect)
