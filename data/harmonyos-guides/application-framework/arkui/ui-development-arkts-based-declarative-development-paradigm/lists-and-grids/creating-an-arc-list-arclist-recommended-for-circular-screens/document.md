# Creating an Arc List (ArcList) (Recommended for Circular Screens)

This component is supported since API version 18. An arc list is a specialized list designed for circular screens. It can efficiently display information in a structured and scrollable form. For details, see [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist).

You can linearly arrange child components, [ArcListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem), vertically within the [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist) component. This allows each item in the **ArcList** to have its own view. To build a complex **ArcList**, you can use [ForEach](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md) to iterate over a set of list items or combine any number of individual views with the **ForEach** structure. The [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist) component supports various [rendering control](../../ui-paradigm-rendering-control/rendering-control-overview/document.md) methods, including conditional rendering, loop rendering, and lazy loading, to generate child components.

#### Creating an ArcList Component

To create an [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist) component, use the following:

ArcList({
  initialIndex: 2
}) {
  ArcListItem() {
    // ···
  }
  ArcListItem() {
    // ···
  }
// ···
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/8fSnN5jKTWSvGE9lSXXKow/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8E101F00E6AABA0D838CA2C1E52D568493CFD6D88ED3B06E7768EBE32FE0F205)

The child components of the [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist) must be [ArcListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem). [ArcListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem) must be used in conjunction with [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist).

#### Displaying Data in the ArcList Component

The **ArcList** component displays a collection of items vertically and provides scrolling functionality when items exceed the screen boundaries. This makes it ideal for displaying large datasets. In the simplest form of an **ArcList**, the list items, **ArcListItem**, are statically created within the **ArcList**.

import { ArcList, ArcListItem, ArcListAttribute, ArcListItemAttribute, LengthMetrics } from '@kit.ArkUI';

@Entry
@Component
export struct ArcListShow {
  build() {
    NavDestination() {
      Column({ space: 12 }) {
        // ...
          ArcList({ initialIndex: 2 }) {
            ArcListItem() {
              Row() {
                Image($r('app.media.wlan')).width('99px').height('99px')
                  .borderRadius('50px').margin({ left: 7 })
                Column() {
                  Text($r('app.string.ArcListStyles\_waln')).fontSize('38px').fontColor('#FFFFFFFF')
                  Text($r('app.string.ArcListStyles\_open')).fontSize('20px').fontColor('#FFFFFFFF')
                }.width('190px')

                Image($r('app.media.ic\_settings\_arrow')).width('92px').height('92px')
                  .borderRadius('50px')
              }
            }
            .borderRadius('65px')
            .width('414px')
            .height('129px')
            .backgroundColor('#26FFFFFF')

            ArcListItem() {
              Row() {
                Image($r('app.media.blueTooth')).width('99px').height('99px')
                  .borderRadius('50px').margin({ left: 7 })
                Column() {
                  Text($r('app.string.ArcListStyles\_blue')).fontSize('38px').fontColor('#FFFFFFFF')
                  Text($r('app.string.ArcListStyles\_open')).fontSize('20px').fontColor('#FFFFFFFF')
                }.width('190px')

                Image($r('app.media.ic\_settings\_arrow')).width('92px').height('92px')
                  .borderRadius('50px')
              }
            }
            .borderRadius('65px')
            .width('414px')
            .height('129px')
            .backgroundColor('#26FFFFFF')

            ArcListItem() {
              Row() {
                Image($r('app.media.mobileData')).width('99px').height('99px')
                  .borderRadius('50px').margin({ left: 7 })
                Column() {
                  Text($r('app.string.ArcListStyles\_net')).fontSize('38px').fontColor('#FFFFFFFF')
                }.width('190px')

                Image($r('app.media.ic\_settings\_arrow')).width('92px').height('92px')
                  .borderRadius('50px')
              }
            }
            .borderRadius('65px')
            .width('414px')
            .height('129px')
            .backgroundColor('#26FFFFFF')

            ArcListItem() {
              Row() {
                Image($r('app.media.ic\_settings\_more\_connections')).width('99px').height('99px')
                  .borderRadius('50px').margin({ left: 7 })
                Column() {
                  Text($r('app.string.ArcListStyles\_connect')).fontSize('38px').fontColor('#FFFFFFFF')
                }.width('190px')

                Image($r('app.media.ic\_settings\_arrow')).width('92px').height('92px')
                  .borderRadius('50px')
              }
            }
            .borderRadius('65px')
            .width('414px')
            .height('129px')
            .backgroundColor('#26FFFFFF')

            ArcListItem() {
              Row() {
                Image($r('app.media.displayAndBrightness')).width('99px').height('99px')
                  .borderRadius('50px').margin({ left: 7 })
                Column() {
                  Text($r('app.string.ArcListStyles\_light')).fontSize('38px').fontColor('#FFFFFFFF')
                }.width('190px')

                Image($r('app.media.ic\_settings\_arrow')).width('92px').height('92px')
                  .borderRadius('50px')
              }
            }
            .borderRadius('65px')
            .width('414px')
            .height('129px')
            .backgroundColor('#26FFFFFF')
          }
          .width('466px')
          .height('466px')
          .space(LengthMetrics.px(10))
          .borderRadius('233px')
          .backgroundColor(Color.Black)
        }
      // ...
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.ArcListShow\_title') with the actual resource file. In this example, the value in the resource file is "Displaying Data in ArcList."
    .title($r('app.string.ArcListShow\_title'))
  }
}

**Figure 1** Displaying data in the ArcList component

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/XMrTgAatQjiFR8SBCZAUxA/en-us_image_0000002537764596.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3BDE69A27A91C085283D2F7481E5A1C990833B56831C62C15EB6D025870B2B5F)

#### Iterating ArcList Content

Typically, applications dynamically create lists from data collections. Using [loop rendering](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md), you can iterate over the data source to create corresponding components during each iteration, thereby reducing code complexity.

ArkTS provides component loop rendering capabilities using [ForEach](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md). For example, in a simple contacts list, contact names and profile picture data are stored in a **contacts** array using a **Contact** class structure. By using [ForEach](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md) with nested [ArcListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem), you can replace multiple similar, flat-laid-out **ArcListItem** components, reducing redundant code and making your code more concise and efficient.

import { ArcList, ArcListAttribute, ArcListItemAttribute, ArcListItem, LengthMetrics } from '@kit.ArkUI';
import { util } from '@kit.ArkTS';
import { common } from '@kit.AbilityKit';

class Contact {
  key: string = util.generateRandomUUID(true);
  name: ResourceStr;
  icon: Resource;

  constructor(name: ResourceStr, icon: Resource) {
    this.name = name;
    this.icon = icon;
  }
}

@Entry
@Component
export struct ArcListContents {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  @State private contacts: Array<object> = \[
    // Replace $r('app.string.xxx') with the actual resource file.
    new Contact($r('app.string.name\_xiaohong'), $r('app.media.ic\_contact')),
    new Contact($r('app.string.name\_xiaolan'), $r('app.media.ic\_contact')),
    new Contact($r('app.string.name\_xiaowang'), $r('app.media.ic\_contact')),
    new Contact($r('app.string.name\_xiaoli'), $r('app.media.ic\_contact')),
    new Contact($r('app.string.name\_xiaoming'), $r('app.media.ic\_contact'))
  \];

  build() {
    NavDestination() {
      Column({ space: 12 }) {
        // ...
          ArcList({ initialIndex: 2 }) {
            ForEach(this.contacts, (item: Contact) => {
              ArcListItem() {
                Row() {
                  Image(item.icon)
                    .width(40)
                    .height(40)
                    .margin(10)
                    .backgroundColor('#FF9CC998')
                    .borderRadius(20)
                  Text(item.name).fontSize('38px').fontColor('#FFFFFFFF')
                }
                .width('100%')
                .justifyContent(FlexAlign.Start)
              }
              .borderRadius('65px')
              .width('410px')
              .height('130px')
              .backgroundColor('#26FFFFFF')
            }, (item: Contact) => JSON.stringify(item))
          }
          .space(LengthMetrics.px(10))
          .width('466px')
          .height('466px')
          .borderRadius('233px')
          .backgroundColor(Color.Black)
        }
        // ...
    }
    .backgroundColor('#f1f2f3')
    // Replace $r('app.string.ArcListContents\_title') with the actual resource file. In this example, the value in the resource file is "Iterating ArcList Content."
    .title($r('app.string.ArcListContents\_title'))
  }
}

**Figure 2** Iterating ArcList content

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/M3-vooTnSg2fcgQNffBOVg/en-us_image_0000002537924550.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1F868C214D7C2333CABFEE954455B409C000526CCA2AB9BE053F5DB54E8AD59B)

#### Customizing the ArcList Style

## Setting a Custom Header

You can add a custom header to an ArcList using the [header](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#arklistoptions) parameter.

1.  Construct the custom header component, **customHeader**.
    
    @Builder
    function customHeader() {
      Column() {
        Text($r('app.string.ArcListCrown\_set'))
          .fontColor('#FFFFFFFF')
          .fontSize('19fp')
      }
    }
    
2.  Wrap the custom header component. This step is required because the [header](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#arklistoptions) parameter expects a [ComponentContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-componentcontent) type.
    
    context: UIContext = this.getUIContext();
    arcListHeader: ComponentContent<Object> = new ComponentContent(this.context, wrapBuilder(customHeader));
    
3.  Set the **arcListHeader** to the **ArcList** component using the [header](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#arklistoptions) parameter.
    
    ArcList({ header: this.arcListHeader }) {
      ArcListItem() {
      // ···
      }
      // ···
    
      ArcListItem() {
      // ···
      }
      // ···
    }
    

**Figure 3** Setting a custom header

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/kVftgmEdRjas5Fjf_9c_NA/en-us_image_0000002568684327.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6C4A3170395F14B1BF594985F5C00C322E33C56ECD471A8CA72609EE98D95297)

## Setting the List Item Spacing

When initializing the **ArcList** component, you can use the [space](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#space) attribute to add spacing between list items. For example, to add a vertical spacing of 30 px between list items:

ArcList({ initialIndex: 2 }) {
  // ···
}
.space(LengthMetrics.px(30))

**Figure 4** Setting the list item spacing

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/oCrsCeAnSrSaaxUE_YfDcw/en-us_image_0000002568764337.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BA53209A1AAFACE3CDF9036C14C854029575C52A53F3C9345219B3215439C44B)

## Disabling Auto-Scaling for List Items

By default, items in an **ArcList** component automatically scale when they are near the top or bottom edges. However, in some cases, you might not want this scaling effect. To disable it, set the [autoScale](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem#autoscale) attribute of [ArcListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem) to **false**. For example, as shown in Figure 5, the **Network** and **Display** list items do not scale regardless of their position after the **autoScale** attribute is disabled.

ArcListItem() {
// ···
}
.autoScale(false)

**Figure 5** Disabling auto-scaling for list items

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/SSkoiRRLQNqranHrO7lXrw/en-us_image_0000002537764612.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D22B1CF51F8217E46A577667FBA52B917AD583DCE188C27EA4526BDC103A47ED)

## Adding a Built-in Scrollbar

When the height of the list items exceeds the screen height, the **ArcList** component can scroll vertically. To help users quickly navigate, a scrollbar can be provided to allow rapid scrolling through the list, as shown in Figure 6.

When using the [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist) component, you can control the display of the scrollbar using the [scrollBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#scrollbar) attribute. The value of **scrollBar** is of type [BarState](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#barstate). When set to **BarState.Auto**, the scrollbar is displayed as needed. In this mode, the scrollbar appears when the user touches the scrollbar area, allowing for up and down dragging to quickly scroll through the content. The scrollbar also thickens during dragging for better visibility. If the user takes no action, the scrollbar automatically disappears after 2 seconds. You can customize the scrollbar style, using the [scrollBarWidth](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#scrollbarwidth) attribute to set its width in the pressed state and the [scrollBarColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#scrollbarcolor) attribute to set its color.

ArcList({ header: this.arcListHeader }) {
  // ···
}
.scrollBar(BarState.Auto)
.scrollBarWidth(LengthMetrics.px(10))
.scrollBarColor(ColorMetrics.resourceColor(Color.White))

**Figure 6** Built-in scrollbar of the ArcList component

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/KgoQdRQ0SGuaLtUicpi9cg/en-us_image_0000002537924552.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EE2E540228B03CCED50CEB1645C747090224E3ABE41E207CE32A2118DC4CE68A)

#### Adding an External Scrollbar: ArcScrollBar

To add an external scrollbar to an [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist), you can use the [ArcScrollBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-arcscrollbar) component. By binding both the **List** and **ScrollBar** components to the same [Scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scroller) object, you can ensure they stay synchronized.

1.  Create a **Scroller** object named **arcListScroller**.
    
    private arcListScroller: Scroller = new Scroller();
    
2.  Bind the **arcListScroller** object to the **ArcList** component using the [scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#arklistoptions) parameter.
    
    // Use arcListScroller to initialize the scroller parameter to bind it with the ArcList component.
    ArcList({ scroller: this.arcListScroller, header: this.arcListHeader }) {
      // ···
    }
    
3.  Bind the **arcListScroller** object to the **ArcScrollBar** component using the [scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-arcscrollbar#arcscrollbaroptions) parameter.
    
    // Use arcListScroller to initialize the scroller parameter to bind it with the ArcScrollBar component.
    ArcScrollBar({ scroller: this.arcListScroller })
    

**Figure 7** External scrollbar of the ArcList component

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/qsjaTFZRTqeMwn18hJsfVw/en-us_image_0000002568684329.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F001C10908CD23A1130780D7ED99C01213DAB3703550FBF133B73BC1F2814285)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/61b74Vc4QIqLHpt4UMxspg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=32A02ECD9CAFAEFE369B30D6F45519579D23206DE5B7C28C5ECF733AF32CFD79)

The [ArcScrollBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-arcscrollbar) component can also be used with other scrollable components such as [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list), [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid), [Scroll](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll), and [WaterFlow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow).

#### Interacting with ArcAlphabetIndexer

Applications often need to monitor changes in the scroll position of a list and respond accordingly, or quickly navigate to specific sections by adjusting the scroll position. For example, in a contacts list, as the list scrolls through different sections (for example, from "A" to "B"), the external index bar should update to reflect the current letter. When a user selects an index item (for example, "C"), the list should jump to the corresponding section. To achieve this functionality, you can use the [ArcAlphabetIndexer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arc-alphabet-indexer) component.

As shown in Figure 8, when the list scrolls from contacts starting with "A" to those starting with "B," the external index bar should also update from the selected "A" state to the selected "B" state. This can be achieved by listening for the [onScrollIndex](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#onscrollindex) event of the **ArcList** component. When an index item "C" is clicked, the list should jump to the contacts starting with "C." This can be achieved by listening for the [onSelect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arc-alphabet-indexer#onselect) event of the [ArcAlphabetIndexer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arc-alphabet-indexer) component.

When the list scrolls, the **selectedIndex** value of the letter to highlight in the alphabet index bar is recalculated based on the **firstIndex** value of the item to which the list has scrolled. Since the **ArcAlphabetIndexer** component uses the [selected](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arc-alphabet-indexer#selected) attribute to set the selected item index, changes to **selectedIndex** will trigger the **ArcAlphabetIndexer** component to re-render and display the selected letter state.

When an index item is selected, the selected item index (**index**) is used to recalculate the corresponding position in the list. The list is then scrolled to that position using the [scrollToIndex](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scrolltoindex) API of the bound scroll controller (**arcListScroller**). The **ArcList** component can be bound to a [Scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scroller) (scroll controller) object using the [scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#arklistoptions) parameter.

import { ArcList, ArcListAttribute, ArcListItemAttribute, ArcListItem, LengthMetrics } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

// ...
const alphabets: string\[\] = \[
  '#', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'J', 'K', 'L', 'M', 'N',
  'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
\];

@Entry
@Component
export struct ArcListArcIndexerBar {

  // ...
  // Index of the selected item in the index bar
  @State indexerIndex: number = 0;
  // Scroll controller bound to the list
  private arcListScroller: Scroller = new Scroller();

  // ...

  build() {
    // ...
          Stack({alignContent: Alignment.End}) {
            ArcList({ initialIndex: 0, header:this.tabBar1, scroller:this.arcListScroller }) {
              // ...
            }
            // ...
            .onScrollIndex((firstIndex: number, lastIndex: number, centerIndex: number) => {
              // Recalculate the corresponding index bar position based on the index of the item to which the list has scrolled.
              this.indexerIndex = centerIndex + 1;
            })
            // ...
            // ArcAlphabetIndexer component
            ArcAlphabetIndexer({ arrayValue: alphabets, selected: this.indexerIndex})
              .selected(this.indexerIndex!!)
              .onSelect((index: number) => {
                // Scroll the list to the corresponding position when an index item is selected.
                this.indexerIndex = index
                this.arcListScroller.scrollToIndex(this.indexerIndex - 1)
              })
              // ...
          }
          // ...
  }
}

**Figure 8** Interaction between the ArcList and ArcAlphabetIndexer

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/fn77JiWkQLenRVIlxalymA/en-us_image_0000002568764339.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D9D8F3EC296512D4D792EE2B7606EB276F20E1C7C698F8564A423C26C7EC8093)

#### Responding to Swipe on List Items

To enable swipe gestures on list items in the **ArcList** component, you can use the [swipeAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem#swipeaction) attribute of **ArcListItem**. This attribute requires a [SwipeActionOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-listitem#swipeactionoptions9) object with **start** and **end** parameters. Here, **start** defines the swipe action item displayed on the start edge of the list item when the item is swiped right, while **end** defines the swipe action item displayed on the end edge of the list item when the item is swiped left.

For example, in a contacts list, you can use the **end** parameter to show a delete button when an item is swiped left. During the initialization of the **end** parameter, the index of the list item to be swiped is passed to the delete button. When the user taps the delete button, the data corresponding to that list item is deleted based on the index.

1.  Build the component that appears from the end edge when the list item is swiped left.
    
    @Builder
    itemEnd(item: Contact) {
      // Build the component that appears from the end edge when the list item is swiped left.
      Button({ type: ButtonType.Circle }) {
        Image($r('app.media.ic\_public\_delete\_filled'))
          .width(20)
          .height(20)
      }
      .width(20)
      .height(20)
      .backgroundColor(Color.Black)
      .onClick(() => {
        this.getUIContext()?.animateTo({
          duration: 1000,
          curve: Curve.Smooth,
          iterations: 1,
          playMode: PlayMode.Normal,
        }, () => {
          // this.contacts is the data source. The indexOf API obtains the index of the item to be deleted.
          let index = this.contacts.indexOf(item);
          // Remove the specified data item from the data source.
          this.contacts.splice(index, 1);
        })
      })
    }
    
2.  Bind the [swipeAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclistitem#swipeaction) attribute to the **ArcListItem** that can be swiped left.
    
    // When constructing an ArcList component, use ForEach to render list items based on the data source this.contacts.
    ArcListItem() {
    // ···
    }
    .swipeAction({
      end: {
        // index is the index of the arc list item.
        builder: () => {
          this.itemEnd(item);
        },
      }
    }) // Set the swipe action.
    

**Figure 9** Swipe-to-delete feature

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/1JkAuhuWS-GxFJzWH2SXPg/en-us_image_0000002537764614.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4CA6093DF3F71BE72FF7DA39C5E11690B2E74C673181BCA07DF9F4A8C1BEE921)

#### Handling Long Lists

While [ForEach](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md) is suitable for short lists, using it for long lists with a large number of items can significantly slow down page loading, as it loads all items at once. Therefore, for better list performance, use [LazyForEach](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md) instead to implement on-demand iterative data loading. For details about the implementation, see the example in [LazyForEach: Lazy Data Loading](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md).

When the list is rendered in lazy loading mode, to improve the list scrolling experience and minimize white blocks during list scrolling, you can use the [cachedCount](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#cachedcount) attribute of the [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist) component. This attribute sets the number of list items preloaded outside of the screen and is valid only in [LazyForEach](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md).

ArcList() {
  // ···
}.cachedCount(3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/GZZL0X3kTdytcuzYHTkqfg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ED82A3E42830126F3C83F9D64AEFC7D495F7F405B760C9515C67BA7A1CD65EC9)

-   A greater **cachedCount** value may result in higher CPU and memory overhead of the UI. Adjust the value by taking into account both the comprehensive performance and user experience.
    
-   When a list uses data lazy loading, all list items except the list items in the display area and the cached list items are destroyed.
    

#### Responding to Digital Crown Rotations

On wearable devices, the **ArcList** component can respond to digital crown rotations when it is in focus. Users can scroll through the list items by rotating the crown. To make the **ArcList** the default focus on the page and enable it to respond to crown rotations, you can use the following [focus control](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-focus) attributes:

ArcList({
  initialIndex: 2,
}) {
// ···
}
// Enable focus for the ArcList component.
.focusable(true)
// Allow the ArcList component to gain focus on touch.
.focusOnTouch(true)
// Set the ArcList component as the default focus on the page.
.defaultFocus(true)

You can also adjust the sensitivity of the digital crown response using the [digitalCrownSensitivity](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist#digitalcrownsensitivity) attribute. This allows you to fine-tune the responsiveness based on the amount of data in the list. For lists with more items, you might want to increase the sensitivity, while for lists with fewer items, you can decrease it.

ArcList({
  initialIndex: 2,
}) {
// ···
}
// ···
.digitalCrownSensitivity(CrownSensitivity.MEDIUM)
