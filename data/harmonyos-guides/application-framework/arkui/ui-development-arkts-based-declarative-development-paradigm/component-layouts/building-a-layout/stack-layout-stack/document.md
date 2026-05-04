# Stack Layout (Stack)

#### Overview

The stack layout reserves an area on the screen to display elements in a component and allows the elements to be stacked. You can implement a stack layout through the [Stack](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-stack) component, which provides a stack container where positioned or non-positioned child elements are pushed successively and the latter one sits on top of the previous one.

The stack layout excels at page stacking and positioning, and is widely used in ad and widget arrangement.

In the **Stack** component shown in Figure 1, the sequence of child elements is Item1 -> Item2 -> Item3.

**Figure 1** Stack layout

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/odjuRkyoRMONGDufKTw5xA/en-us_image_0000002537764550.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=600BC2A9BDF6467BE152C934AC93CCD53D8F364E441F97FBE1817CFF94A5AA76)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/IBPSaEhbSgiueGMTKCI8mw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DDC31F15F5674E8BA3740FE324C540489652B9DB2C9DFFAC51001CDEBB8C884D)

Excessive nesting of components can lead to performance degradation. In some scenarios, using component attributes directly or leveraging system APIs can achieve the same effect as the stack layout, reducing the number of nested components and optimizing performance. For best practices, see [Preferentially Using Component Properties Instead of Nested Components](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-component-nesting-optimization#section78181114123811).

#### How to Develop

The **Stack** component can contain various child elements, which are stacked in the center by default. While respecting the constraints of **Stack**, child elements are laid out in their respective style.

// xxx.ets
let mTop:Record<string,number> = { 'top': 50 }

@Entry
@Component
struct StackLayoutExample {
  build() {
    Column(){
      Stack({ }) {
        Column(){}.width('90%').height('100%').backgroundColor('#ff58b87c')
        Text('text').width('60%').height('60%').backgroundColor('#ffc3f6aa')
        Button('button').width('30%').height('30%').backgroundColor('#ff8ff3eb').fontColor('#000')
      }.width('100%').height(150).margin(mTop)
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/FUhogWElSxu2TlpIo5txTg/en-us_image_0000002537924490.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FC9B915939165C9556FEEEC470A9EA43673C12704E09055D2F6DDED5BEEC6483)

#### Alignment

Alignment of elements in the **Stack** component is set through the [alignContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-stack#aligncontent) parameter. As shown in Figure 2, nine alignment modes are supported.

**Figure 2** Alignment modes in the Stack component

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/b2B80UVNSwq0p2tIC2n3QA/en-us_image_0000002568684267.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E95E08EAE73109717F8704A0D26CC9EEE8F3ECDA4B510B9E10D999C17D27B067)

// xxx.ets
@Entry
@Component
struct StackAlignContentExample {
  build() {
    Stack({ alignContent: Alignment.TopStart }) {
      Text('Stack').width('90%').height('100%').backgroundColor('#e1dede').align(Alignment.BottomEnd)
      Text('Item 1').width('70%').height('80%').backgroundColor(0xd2cab3).align(Alignment.BottomEnd)
      Text('Item 2').width('50%').height('60%').backgroundColor(0xc1cbac).align(Alignment.BottomEnd)
    }.width('100%').height(150).margin({ top: 5 })
  }
}

#### Z-order Control

The stacking order of child elements in the **Stack** component is set through the [zIndex](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-z-order) attribute. A larger **zIndex** value indicates a higher display level.

In the stack layout, if the size of an element is greater than that of the one before it, the one before it is hidden.

Stack({ alignContent: Alignment.BottomStart }) {
  Column() {
    // Replace $r('app.string.stack\_num1') with the actual resource file. In this example, the value in the resource file is "Stack child element 1."
    Text($r('app.string.stack\_num1')).textAlign(TextAlign.End).fontSize(20)
  }.width(100).height(100).backgroundColor(0xffd306)

  Column() {
    // Replace $r('app.string.stack\_num2') with the actual resource file. In this example, the value in the resource file is "Stack child element 2."
    Text($r('app.string.stack\_num2')).fontSize(20)
  }.width(150).height(150).backgroundColor(Color.Pink)

  Column() {
    // Replace $r('app.string.stack\_num3') with the actual resource file. In this example, the value in the resource file is "Stack child element 3."
    Text($r('app.string.stack\_num3')).fontSize(20)
  }.width(200).height(200).backgroundColor(Color.Grey)
}.width(350).height(350).backgroundColor(0xe0e0e0)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/xMz0-gMuRs-l4zuXYaVe7A/en-us_image_0000002568764277.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BA448B26A20787DF688B0E8BCF3877331185DD123C7DFB7486AED4218A39416D)

In the preceding figure, the size of the stacked element 3 is greater than that of all the elements before it. Therefore, the first two elements are completely hidden. To show these elements, modify their **zIndex** attribute settings.

Stack({ alignContent: Alignment.BottomStart }) {
  Column() {
    // Replace $r('app.string.stack\_num1') with the actual resource file. In this example, the value in the resource file is "Stack child element 1."
    Text($r('app.string.stack\_num1')).fontSize(20)
  }.width(100).height(100).backgroundColor(0xffd306).zIndex(2)

  Column() {
    // Replace $r('app.string.stack\_num2') with the actual resource file. In this example, the value in the resource file is "Stack child element 2."
    Text($r('app.string.stack\_num2')).fontSize(20)
  }.width(150).height(150).backgroundColor(Color.Pink).zIndex(1)

  Column() {
    // Replace $r('app.string.stack\_num3') with the actual resource file. In this example, the value in the resource file is "Stack child element 3."
    Text($r('app.string.stack\_num3')).fontSize(20)
  }.width(200).height(200).backgroundColor(Color.Grey)
}.width(350).height(350).backgroundColor(0xe0e0e0)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/UasWAOBkRvObmYHZF-tPSg/en-us_image_0000002537764552.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A145D9CAF4F31D9A8EB70483955B194805B663A064EEBEF80D31F9E0631E6308)

#### Example Scenario

In this example, the stack layout is used to quickly set up a page.

@Entry
@Component
struct StackSample {
  private arr: string\[\] = \['APP1', 'APP2', 'APP3', 'APP4', 'APP5', 'APP6', 'APP7', 'APP8'\];

  build() {
    Stack({ alignContent: Alignment.Bottom }) {
      Flex({ wrap: FlexWrap.Wrap }) {
        ForEach(this.arr, (item:string) => {
          Text(item)
            .width(100)
            .height(100)
            .fontSize(16)
            .margin(10)
            .textAlign(TextAlign.Center)
            .borderRadius(10)
            .backgroundColor(0xFFFFFF)
        }, (item:string):string => item)
      }.width('100%').height('100%')

      Flex({ justifyContent: FlexAlign.SpaceAround, alignItems: ItemAlign.Center }) {
        // Replace $r('app.string.contacts') with the actual resource file. In this example, the value in the resource file is "Contacts."
        Text($r('app.string.contacts')).fontSize(16)
        // Replace $r('app.string.setting') with the actual resource file. In this example, the value in the resource file is "Settings."
        Text($r('app.string.setting')).fontSize(16)
        // Replace $r('app.string.text\_message') with the actual resource file. In this example, the value in the resource file is "Messaging."
        Text($r('app.string.text\_message')).fontSize(16)
      }
      .width('50%')
      .height(50)
      .backgroundColor('#16302e2e')
      .margin({ bottom: 15 })
      .borderRadius(15)
    }.width('100%').height('100%').backgroundColor('#CFD0CF')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/kAnk9SbqQKmIPIQWio_byQ/en-us_image_0000002537924492.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CAA311DC62745639ED6A4C28F7833008AB83EA8C8257B0A742EB3902EC824747)
