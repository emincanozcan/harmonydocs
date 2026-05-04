# How do I resolve the issue of the List component not scrolling to the bottom without setting a height?

**Possible Causes**

When there are many items in the **List** component, sibling components can squeeze the layout space of the **List** component, causing display issues.

**Solution**

Set the **layoutWeight** attribute for the **List** component to enable the child components to adaptively occupy the remaining space of the parent container. When the container size is determined, child components with **layoutWeight** set will occupy the space along the main axis based on the layout weight, and their own component size settings are ignored. The code snippet is as follows:

// xxx.ets
@Entry
@Component
struct ListExample {
  @State arr: string\[\] = \['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12', '13', '14', '15'\];
  scroller: Scroller = new Scroller();

  build() {
    Column() {
      RichText('')
        .width('90%')
        .height(300)
        .backgroundColor(0XBDDB69)
      List({ space: 22, initialIndex: 0, scroller: this.scroller }) {
        ForEach(this.arr, (item: string) => {
          ListItem() {
            Text(item)
              .width('100%')
              .height(100)
              .fontSize(16)
              .textAlign(TextAlign.Center)
              .borderRadius(10)
              .backgroundColor(0xFFFFFF)
          }
        }, (item: string) => item)
      }
      .layoutWeight(1) // Adaptive occupancy of remaining space
      .listDirection(Axis.Vertical) // Arrangement direction
      .divider({ strokeWidth: 2, color: 0xFFFFFF, startMargin: 20, endMargin: 20 }) // The boundary line between each row
      .edgeEffect(EdgeEffect.Spring) // Sliding to the edge has no effect
      .scrollBar(BarState.Off) // Set scrollbar
      .margin({ top: 20 })
      .width('90%')
    }
    .width('100%')
    .height('100%')
    .backgroundColor(0xDCDCDC)
  }
}

The figure below shows the preview.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/AWgolPuTQheDBBhIIf7ZRg/en-us_image_0000002194158648.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062548Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3A028749C29E6D7BC8CF9D6D5B4884537BA367D69F0CDB85B5FE0EF0818BE8F1 "Click to enlarge")
