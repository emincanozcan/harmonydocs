# Creating a Waterfall Flow (WaterFlow)

You can use the [WaterFlow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow) component in ArkUI to create a waterfall flow layout, which is commonly used to display image collections, especially in e-commerce and news applications.

ArkUI provides the WaterFlow container component for building a waterfall layout. The WaterFlow component supports conditional rendering, cyclic rendering, and lazy loading to generate subcomponents.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/bq1FH_exTAK7HsXKpQYX6g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A9C0681A512D99B6FE1168B0F0477ACD66D379098C02F81C62774C2F08E66A13)

This topic presents key code excerpts. For complete executable code, see the [WaterFlow example](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#example).

#### Layout and Constraints

The waterfall flow supports both horizontal and vertical layouts. In a vertical layout, you can set the number of columns using [columnsTemplate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#columnstemplate). In a horizontal layout, you can set the number of rows using [rowsTemplate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#rowstemplate).

In the vertical layout, child nodes in the first row are arranged from left to right. From the second row onward, each child node is placed in the column with the smallest total height. If multiple columns have the same total height, they are filled in order from left to right. The following figure shows this arrangement logic.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/twcv_U1eRdyw0yh5RjAjQA/en-us_image_0000002568764321.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D29359C53189F5C5EBF30A9EBEBF47107DAC6C1E3539832875F916C2D6C2DEAE)

In the horizontal layout, each child node is placed in the row with the smallest total width. If multiple rows have the same width, they are filled in order from left to right.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/oYqdJEBKSWiD04A2XOr6lA/en-us_image_0000002568764345.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D90048632F00E8A702BFAC9361F6A056452D88932ACFC8BB63B8DE0AA35DFA1D)

#### Infinite Scrolling

## Adding Data When Reaching the End

The waterfall flow layout is often used for infinite scrolling feeds. You can add new data to [LazyForEach](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-rendering-control-lazyforeach) in the [onReachEnd](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#onreachend) event callback when the **WaterFlow** component reaches the end position, and create a footer that indicates loading new data (using the [LoadingProgress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-loadingprogress) component).

@Builder
itemFoot() {
  Row() {
    LoadingProgress()
      .color(Color.Blue).height(50).aspectRatio(1).width('20%')
    // Replace $r('app.string.waterFlow\_text1') with the actual resource file. In this example, the value in the resource file is "Loading."
    Text($r('app.string.waterFlow\_text1'))
      .fontSize(20)
      .width('30%')
      .height(50)
      .align(Alignment.Center)
      .margin({ top: 2 })
  }.width('100%').justifyContent(FlexAlign.Center)
}

build() {
  NavDestination() {
    Column({ space: 12 }) {
      // ...
        WaterFlow({ footer: this.itemFoot(), layoutMode: WaterFlowLayoutMode.SLIDING\_WINDOW }) {
          LazyForEach(this.dataSource, (item: number) => {
            FlowItem() {
              ReusableFlowItem({ item: item })
            }
            .width('100%')
            .aspectRatio(this.itemHeightArray\[item % 100\] / this.itemWidthArray\[item%100\])
            .backgroundColor(this.colors\[item % 5\])
          }, (item: string) => item)
        }
        .columnsTemplate('1fr '.repeat(this.columns))
        .backgroundColor(0xFAEEE0)
        .width('100%')
        .height('100%')
        .layoutWeight(1)
        // Load data once the component reaches the bottom.
        .onReachEnd(() => {
          setTimeout(() => {
            this.dataSource.addNewItems(100);
          }, 1000)
        })
      }
      // ...
  }
  .backgroundColor('#f1f2f3')
  // Replace $r('app.string.WaterFlowInfiniteScrolling\_title') with the actual resource file. In this example, the value in the resource file is "Infinite Scrolling (Adding Data When Reaching the End)."
  .title($r('app.string.WaterFlowInfiniteScrolling\_title'))
}

Always append data to the end of the data array (**dataArray**) instead of modifying the array directly using the [onDataReloaded](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-rendering-control-lazyforeach#ondatareloaded) API of **LazyForEach**.

Since the heights of the child nodes in the **WaterFlow** component are inconsistent, the position of the lower nodes depends on the upper nodes. Therefore, reloading all data triggers full layout recalculation, potentially causing lag. When data is appended to the end of the data, you should call [onDataAdd](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-rendering-control-lazyforeach#ondataadd8) to notify the component, so that the waterfall flow can recognize the newly added data and continue loading it, while avoiding redundant processing of existing data.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/fP2Nu1FmSJKkG0FG17jlig/en-us_image_0000002537764620.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=337A77184217F2D666FA30C96049138B4DDD7AA3C2C6C0D866AE10F909699C24)

## Pre-loading Data

Triggering data loading at **onReachEnd()** can cause noticeable pause when the component scrolls to the bottom.

To enable smooth infinite scrolling, you need to adjust the timing of adding new data. For example, you can preload new data when there are still several items left to be traversed in **LazyForEach**. The following code monitors the scroll position (distance of the last displayed child node from the end of the dataset) in the [onScrollIndex](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#onscrollindex11) API of **WaterFlow** and pre-loads new data at the right time to achieve smooth infinite scrolling.

build() {
  NavDestination() {
    Column({ space: 12 }) {
      // ...
        WaterFlow({ layoutMode: WaterFlowLayoutMode.SLIDING\_WINDOW }) {
          LazyForEach(this.dataSource, (item: number) => {
            FlowItem() {
              ReusableFlowItem({ item: item })
            }
            .width('100%')
            .aspectRatio(this.itemHeightArray\[item % 100\] / this.itemWidthArray\[item%100\])
            .backgroundColor(this.colors\[item % 5\])
          }, (item: string) => item)
        }
        .columnsTemplate('1fr '.repeat(this.columns))
        .backgroundColor(0xFAEEE0)
        .width('100%')
        .height('100%')
        .layoutWeight(1)
        // Pre-load data when approaching the bottom.
        .onScrollIndex((first: number, last: number) => {
          if (last + 20 >= this.dataSource.totalCount()) {
            setTimeout(() => {
              this.dataSource.addNewItems(100);
            }, 1000);
          }
        })
      }
      // ...
  }
  .backgroundColor('#f1f2f3')
  // Replace $r('app.string.WaterFlowInfiniteScrollingEarly\_title') with the actual resource file. In this example, the value in the resource file is "Infinite Scrolling (Adding Data in Advance)."
  .title($r('app.string.WaterFlowInfiniteScrollingEarly\_title'))
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/F56AmTOqQJeJSwiE206AEQ/en-us_image_0000002537924560.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E9EC6955B42CF34401DEFEF5ABC60DC13C84C44B6C01C47C9747368D8D8E6840)

#### Dynamically Adjusting the Column Count

Dynamically adjusting the column count allows applications to switch between list and waterfall flow modes or adapt to screen width changes. For faster transitions, use the sliding window layout mode.

@Reusable
@Component
struct ReusableListItem {
  @State item: number = 0;

  aboutToReuse(params: Record<string, number>) {
    this.item = params.item;
  }

  build() {
    Row() {
      Image('res/waterFlow(' + this.item % 5 + ').JPG')
        .objectFit(ImageFit.Fill)
        .height(100)
        .aspectRatio(1)
      Text('N' + this.item).fontSize(12).height('16').layoutWeight(1).textAlign(TextAlign.Center)
    }
  }
}

@Entry
@Component
export struct WaterFlowDynamicSwitchover {
  // Use a state variable to manage the column count and trigger layout updates.
  @State columns: number = 2;

  // ...
  build() {
    NavDestination() {
      Column({ space: 12 }) {
        // ...
          Column({ space: 2 }) {
            // Replace $r('app.string.waterFlow\_text2') with the actual resource file. In this example, the value in the resource file is "Switching the number of columns."
            Button($r('app.string.waterFlow\_text2')).fontSize(20).onClick(() => {
              if (this.columns === 2) {
                this.columns = 1;
              } else {
                this.columns = 2;
              }
            })
            WaterFlow({ layoutMode: WaterFlowLayoutMode.SLIDING\_WINDOW }) {
              LazyForEach(this.dataSource, (item: number) => {
                FlowItem() {
                  if (this.columns === 1) {
                    ReusableListItem({ item: item })
                  } else {
                    ReusableFlowItem({ item: item })
                  }
                }
                .width('100%')
                .aspectRatio(this.columns === 2 ? this.itemHeightArray\[item % 100\] / this.itemWidthArray\[item % 100\] : 0)
                .backgroundColor(this.colors\[item % 5\])
              }, (item: string) => item)
            }
            .columnsTemplate('1fr '.repeat(this.columns))
            .backgroundColor(0xFAEEE0)
            .width('100%')
            .height('100%')
            .layoutWeight(1)
            // Pre-load data when approaching the bottom.
            .onScrollIndex((first: number, last: number) => {
              if (last + 20 >= this.dataSource.totalCount()) {
                setTimeout(() => {
                  this.dataSource.addNewItems(100);
                }, 1000);
              }
            })
            // ...
          }
        }
        // ...
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.WaterFlowDynamicSwitchover\_title') with the actual resource file. In this example, the value in the resource file is "Switch Columns."
    .title($r('app.string.WaterFlowDynamicSwitchover\_title'))
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/_K6WxjSgQ02CAvWkd4tTLA/en-us_image_0000002568684337.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BDA6B686BF29B9CB397E0D79FE5C0EBE70E6B3437F2B7C0D33B42794990125D)

#### Mixed Section Layout

Many application UIs feature supplementary content above the **WaterFlow** component. This scenario can be implemented by nesting a **WaterFlow** within a **Scroll** or **List** container, as illustrated in the following figure:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/89y1jFe6SLu7xOedtpsuAA/en-us_image_0000002568764347.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=656F4AF58BA4376335D800A190AED019C258FC90F45FB5766EA5C12773CB6B15)

When child nodes from different sections can be merged into a single data source, using [WaterFlowSections](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#waterflowsections12) enables mixed layouts within a single **WaterFlow** container. This approach simplifies scroll event handling logic compared to nested scrolling implementations.

Each **WaterFlow** section can individually set its own number of columns, row spacing, column spacing, margin, and total number of child nodes. The following code can achieve the above effect:

@Entry
@Component
export struct WaterFlowGroupingMixing {
  minSize: number = 80;
  maxSize: number = 180;
  colors: number\[\] = \[0xFFC0CB, 0xDA70D6, 0x6B8E23, 0x6A5ACD, 0x00FFFF, 0x00FF7F\];
  dataSource: WaterFlowDataSource = new WaterFlowDataSource(100);
  private itemWidthArray: number\[\] = \[\];
  private itemHeightArray: number\[\] = \[\];
  private gridItems: number\[\] = \[\];
  @State sections: WaterFlowSections = new WaterFlowSections();
  sectionMargin: Margin = {
    top: 10,
    left: 5,
    bottom: 10,
    right: 5
  };
  oneColumnSection: SectionOptions = {
    itemsCount: 1,
    crossCount: 1,
    columnsGap: 5,
    rowsGap: 10,
    margin: this.sectionMargin,
  };
  twoColumnSection: SectionOptions = {
    itemsCount: 98,
    crossCount: 2,
  };
  // Use the last section as a footer, since footers are not supported with sections.
  lastSection: SectionOptions = {
    itemsCount: 1,
    crossCount: 1,
  };

  // Calculate the FlowItem width and height.
  getSize() {
    let ret = Math.floor(Math.random() \* this.maxSize);
    return (ret > this.minSize ? ret : this.minSize);
  }

  // Set the FlowItem size array.
  setItemSizeArray() {
    for (let i = 0; i < 100; i++) {
      this.itemWidthArray.push(this.getSize());
      this.itemHeightArray.push(this.getSize());
    }
  }

  aboutToAppear() {
    this.setItemSizeArray();
    for (let i = 0; i < 15; ++i) {
      this.gridItems.push(i);
    }
    // The total number of itemCount values across sections must match the data source item count of the WaterFlow.
    let sectionOptions: SectionOptions\[\] = \[this.oneColumnSection, this.twoColumnSection, this.lastSection\];
    this.sections.splice(0, 0, sectionOptions);
  }

  build() {
    NavDestination() {
      // ...
        WaterFlow({ layoutMode: WaterFlowLayoutMode.SLIDING\_WINDOW, sections: this.sections }) {
          LazyForEach(this.dataSource, (item: number) => {
            FlowItem() {
              if (item === 0) {
                Grid() {
                  ForEach(this.gridItems, (day: number) => {
                    GridItem() {
                      Text('GridItem').fontSize(14).height(16)
                    }.backgroundColor(0xFFC0CB)
                  }, (day: number) => day.toString())
                }
                .height('30%')
                .rowsGap(5)
                .columnsGap(5)
                .columnsTemplate('1fr '.repeat(5))
                .rowsTemplate('1fr '.repeat(3))
              } else {
                ReusableFlowItem({ item: item })
              }
            }
            .width('100%')
            .aspectRatio(item != 0 ? this.itemHeightArray\[item % 100\] / this.itemWidthArray\[item % 100\] : 0)
            .backgroundColor(item != 0 ? this.colors\[item % 5\] : Color.White)
          }, (item: string) => item)
        }
        .backgroundColor(0xFAEEE0)
        .height('100%')
        // Pre-load data when approaching the bottom.
        .onScrollIndex((first: number, last: number) => {
          if (last + 20 >= this.dataSource.totalCount()) {
            setTimeout(() => {
              this.dataSource.addNewItems(100);
              // Update the itemCount values for sections after adding data.
              this.twoColumnSection.itemsCount += 100;
              this.sections.update(1, this.twoColumnSection);
            }, 1000);
          }
        })
        .margin(10)
      }
      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/5qMTAfwnTkG3DL3ekM5qoQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7F67EEF1439A0018434AA8B5430E176AA17DF0E54D1EE0D8B955F9A364605AFF)

Footers are not supported in mixed section layouts. Use the last section as a footer instead.

Always update the corresponding **itemCount** when adding or removing data to maintain layout consistency.
