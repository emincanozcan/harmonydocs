# Modal Transition

Modal transition is a type of transition achieved by a modal – a view that appears on top of the current view while the current view remains.

**Table 1** Modal transition APIs

| API | Description | Usage |
| :-- | :-- | :-- |
| [bindContentCover](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-modal-transition#bindcontentcover) | Binds a modal to the component. | Use this API to display a custom modal. It can work with the transition animation and shared element animation to implement complex transition animation effects, for example, displaying an image in full in the modal upon the click of a thumbnail. |
| [bindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet) | Binds a sheet to the component. | Use this API to display a custom sheet, for example, a sharing confirmation dialog box. |
| [bindMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindmenu11) | Binds a menu to the component, which is displayed when the component is clicked. | Use this API where a menu is required, for example, for the plus sign (+), a common menu indicator in applications. |
| [bindContextMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu12) | Binds a context menu to the component, which is displayed when the user long-presses or right-clicks the component. | Use this API for components that bounce up when long-pressed, for example, home screen icons. |
| [bindPopup](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-popup#bindpopup) | Binds a popup to the component. | Use this API to display a popup containing additional information about a component when the component is clicked. |
| [if](../../../ui-paradigm-rendering-control/if-else-conditional-rendering/document.md) | Adds or deletes the component. | Use this API to display a temporary page in a certain state. In this mode, the return navigation needs to be implemented with a listener. |

#### Creating Modal Transition with bindContentCover

You can bind a full-screen modal to a component through the [bindContentCover](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-modal-transition#bindcontentcover) attribute. Better yet, with the **ModalTransition** parameter, you can apply a transition effect for when the component appears or disappears.

1.  Define [bindContentCover](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-modal-transition#bindcontentcover).
    
2.  Define the modal view.
    
    // Use @Builder to build a modal view.
    @Builder MyBuilder() {
      Column() {
        Text('my model view')
      }
      // Use the transition API to implement the transition animation for component appearance and disappearance. The transition API must be added to the first component of the builder.
      .transition(TransitionEffect.translate({ y: 1000 }).animation({ curve: curves.springMotion(0.6, 0.8) }))
    }
    
3.  Call the modal API to display the modal. Implement an animation by using the animation or shared element transition APIs.
    
    // Define the state variable to control the visibility of the modal.
    @State isPresent: boolean = false;
    
    Button('Click to present model view')
      // Bind a modal to the component. ModalTransition.NONE means not to use the default transition animation for the modal. You can use onDisappear to control state variable changes.
      .bindContentCover(this.isPresent, this.MyBuilder(), {
                modalTransition: ModalTransition.NONE,
                onDisappear: () => {
                  if (this.isPresent) {
                    this.isPresent = !this.isPresent;
                  }
                }
              })
      .onClick(() => {
        // Change the state variable to display the modal.
        this.isPresent = !this.isPresent;
      })
    

Below is the complete sample code and effect.

import { curves } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

interface PersonList {
  name: string,
  cardNum: string
}

@Entry
@Component
struct BindContentCoverDemo {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private personList: Array<PersonList> = \[
    { name: this.context.resourceManager.getStringByNameSync('modal\_transition\_text1'), cardNum: '1234\*\*\*\*\*\*\*\*\*\*\*789' },
    { name: this.context.resourceManager.getStringByNameSync('modal\_transition\_text2'), cardNum: '2345\*\*\*\*\*\*\*\*\*\*\*789' },
    { name: this.context.resourceManager.getStringByNameSync('modal\_transition\_text3'), cardNum: '3456\*\*\*\*\*\*\*\*\*\*\*789' },
    { name: this.context.resourceManager.getStringByNameSync('modal\_transition\_text4'), cardNum: '4567\*\*\*\*\*\*\*\*\*\*\*789' }
  \];
  // Step 1: Define bindContentCover.
  // Define the state variable to control the visibility of the modal.
  @State isPresent: boolean = false;

  // Step 2: Define the modal view.
  // Use @Builder to build a modal view.
  @Builder
  MyBuilder() {
    Column() {
      Row() {
        Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text5'))
          .fontSize(20)
          .fontColor(Color.White)
          .width('100%')
          .textAlign(TextAlign.Center)
          .padding({ top: 30, bottom: 15 })
      }
      .backgroundColor(0x007dfe)

      Row() {
        Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text6'))
          .fontSize(16)
          .fontColor(0x333333)
          .margin({ top: 10 })
          .padding({ top: 20, bottom: 20 })
          .width('92%')
          .borderRadius(10)
          .textAlign(TextAlign.Center)
          .backgroundColor(Color.White)
      }

      Column() {
        ForEach(this.personList, (item: PersonList, index: number) => {
          Row() {
            Column() {
              if (index % 2 === 0) {
                Column()
                  .width(20)
                  .height(20)
                  .border({ width: 1, color: 0x007dfe })
                  .backgroundColor(0x007dfe)
              } else {
                Column()
                  .width(20)
                  .height(20)
                  .border({ width: 1, color: 0x007dfe })
              }
            }
            .width('20%')

            Column() {
              Text(item.name)
                .fontColor(0x333333)
                .fontSize(18)
              Text(item.cardNum)
                .fontColor(0x666666)
                .fontSize(14)
            }
            .width('60%')
            .alignItems(HorizontalAlign.Start)

            Column() {
              Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text7'))
                .fontColor(0x007dfe)
                .fontSize(16)
            }
            .width('20%')
          }
          .padding({ top: 10, bottom: 10 })
          .border({ width: { bottom: 1 }, color: 0xf1f1f1 })
          .width('92%')
          .backgroundColor(Color.White)
        })
      }
      .padding({ top: 20, bottom: 20 })

      Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text8'))
        .width('90%')
        .height(40)
        .textAlign(TextAlign.Center)
        .borderRadius(10)
        .fontColor(Color.White)
        .backgroundColor(0x007dfe)
        .onClick(() => {
          this.isPresent = !this.isPresent;
        })
    }
    .size({ width: '100%', height: '100%' })
    .backgroundColor(0xf5f5f5)
    // Use the transition API to implement the transition animation for component appearance and disappearance.
    .transition(TransitionEffect.translate({ y: 1000 }).animation({ curve: curves.springMotion(0.6, 0.8) }))
  }

  build() {
    Column() {
      Row() {
        Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text9'))
          .fontSize(20)
          .fontColor(Color.White)
          .width('100%')
          .textAlign(TextAlign.Center)
          .padding({ top: 30, bottom: 60 })
      }
      .backgroundColor(0x007dfe)

      Column() {
        Row() {
          Column() {
            Text('00:25')
            Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text10'))
          }
          .width('30%')

          Column() {
            Text('G1234')
            Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text11'))
          }
          .width('30%')

          Column() {
            Text('08:26')
            Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text12'))
          }
          .width('30%')
        }
      }
      .width('92%')
      .padding(15)
      .margin({ top: -30 })
      .backgroundColor(Color.White)
      .shadow({ radius: 30, color: '#aaaaaa' })
      .borderRadius(10)

      Column() {
        Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text13'))
          .fontSize(18)
          .fontColor(Color.Orange)
          .fontWeight(FontWeight.Bold)
          .padding({ top: 10, bottom: 10 })
          .width('60%')
          .textAlign(TextAlign.Center)
          .borderRadius(15)
          // Bind a modal using the selected modal API. ModalTransition represents the built-in ContentCover transition animation type.
          // ModalTransition.DEFAULT means to use the slide-up and slide-down animation type. You can use onDisappear to control state variable changes.
          .bindContentCover(this.isPresent, this.MyBuilder(), {
            modalTransition: ModalTransition.DEFAULT,
            onDisappear: () => {
              if (this.isPresent) {
                this.isPresent = !this.isPresent;
              }
            }
          })
          .onClick(() => {
            // Step 3: Call the modal API to display the modal. Implement an animation by using the animation or shared element transition APIs.
            // Change the state variable to display the modal.
            this.isPresent = !this.isPresent;
          })
      }
      .padding({ top: 60 })
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/x-FMMnMjSwyliWEVHs5YTA/en-us_image_0000002537924744.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E4A6E28C04339614D173C43DD0EAE2DA8792595AF0A74A39CA6BF437D16CA734)

#### Creating Sheet Transition with bindSheet

You can bind a sheet to a component through the [bindSheet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet) attribute. You can also set the sheet to the preset or custom height for when the component appears. The process of creating a sheet transition is basically the same as that of creating a modal transition using [bindContentCover](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-modal-transition#bindcontentcover).

Below is the complete sample code and effect.

import { common } from '@kit.AbilityKit';

@Entry
@Component
struct BindSheetDemo {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  // Set visibility of the sheet.
  @State isShowSheet: boolean = false;
  private menuList: string\[\] = \[this.context.resourceManager.getStringByNameSync('modal\_transition\_text14'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text15'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text16'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text17'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text18'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text19'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text20')\];

  // Use @Builder to build a sheet view.
  @Builder
  mySheet() {
    Column() {
      Flex({ direction: FlexDirection.Row, wrap: FlexWrap.Wrap }) {
        ForEach(this.menuList, (item: string) => {
          Text(item)
            .fontSize(16)
            .fontColor(0x333333)
            .backgroundColor(0xf1f1f1)
            .borderRadius(8)
            .margin(10)
            .padding(15)
        })
      }
      .padding({ top: 18 })
    }
    .width('100%')
    .height('100%')
    .backgroundColor(Color.White)
  }

  build() {
    Column() {
      Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text21'))
        .fontSize(28)
        .padding({ top: 30, bottom: 30 })
      Column() {
        Row() {
          Row()
            .width(10)
            .height(10)
            .backgroundColor('#a8a8a8')
            .margin({ right: 12 })
            .borderRadius(20)

          Column() {
            Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text22'))
              .fontSize(16)
              .fontWeight(FontWeight.Medium)
          }
          .alignItems(HorizontalAlign.Start)

          Blank()

          Row()
            .width(12)
            .height(12)
            .margin({ right: 15 })
            .border({
              width: { top: 2, right: 2 },
              color: 0xcccccc
            })
            .rotate({ angle: 45 })
        }
        .borderRadius(15)
        .shadow({ radius: 100, color: '#ededed' })
        .width('90%')
        .alignItems(VerticalAlign.Center)
        .padding({ left: 15, top: 15, bottom: 15 })
        .backgroundColor(Color.White)
        // Bind a sheet to the component. Set height (sheet height; large by default) and
        // DragBar (whether to display the drag bar; true by default). You can use onDisappear to control state variable changes.
        .bindSheet(this.isShowSheet, this.mySheet(), {
          height: 300,
          dragBar: false,
          onDisappear: () => {
            this.isShowSheet = !this.isShowSheet;
          }
        })
        .onClick(() => {
          this.isShowSheet = !this.isShowSheet;
        })
      }
      .width('100%')
    }
    .width('100%')
    .height('100%')
    .backgroundColor(0xf1f1f1)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/m0qBai12TuKz7Sz-V5BZgA/en-us_image_0000002568684521.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=887E8827911A5516AFB01A286C92F3888F3F4DD25BC1885E89647671C653F291)

#### Creating a Menu with bindMenu

You can bind a menu to component through the [bindMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindmenu) attribute. The menu can then be triggered by clicking. Below is the complete sample code and effect.

import { common } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0xF811;
const TAG = '\[Sample\_Animation\]';

class BMD {
  public value: ResourceStr = '';
  public action: () => void = () => {
  };
}

@Entry
@Component
struct BindMenuDemo {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;

  // Step 1: Define a data array to represent menu items.
  @State items: BMD\[\] = \[
    {
      value: this.context.resourceManager.getStringByNameSync('modal\_transition\_text23'),
      action: () => {
        hilog.info(DOMAIN, TAG, 'handle Menu1 select');
      }
    },
    {
      value: this.context.resourceManager.getStringByNameSync('modal\_transition\_text24'),
      action: () => {
        hilog.info(DOMAIN, TAG, 'handle Menu2 select');
      }
    },
  \]

  build() {
    Column() {
      Button('click')
        .backgroundColor(0x409eff)
        // Step 2: Bind the menu data to the component through bindMenu.
        .bindMenu(this.items)
    }
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .height(437)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/s6VYNAlUQdCvB-fwThLOjA/en-us_image_0000002568764531.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AA4866B936A0CD1B7294216738316271227B596399B095E81D0FD8CA8D12FAE2)

#### Creating a Context Menu with bindContextMenu

You can bind a menu to component through the [bindContextMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu8) attribute. The menu can then be triggered by long-pressing or right-clicking.

Below is the complete sample code and effect.

import { common } from '@kit.AbilityKit';

@Entry
@Component
struct BindContextMenuDemo {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  private menu: string\[\] = \[this.context.resourceManager.getStringByNameSync('modal\_transition\_text25'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text26'),
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text27')\];
  // Replace $r('app.media.xxx') with the image resource file you use.
  private pics: Resource\[\] = \[$r('app.media.icon\_1'), $r('app.media.icon\_2')\];

  // Use @Builder to build custom menu items.
  @Builder
  myMenu() {
    Column() {
      ForEach(this.menu, (item: string) => {
        Row() {
          Text(item)
            .fontSize(18)
            .width('100%')
            .textAlign(TextAlign.Center)
        }
        .padding(15)
        .border({ width: { bottom: 1 }, color: 0xcccccc })
      })
    }
    .width(140)
    .borderRadius(15)
    .shadow({ radius: 15, color: 0xf1f1f1 })
    .backgroundColor(0xf1f1f1)
  }

  build() {
    Column() {
      Row() {
        Text(this.context.resourceManager.getStringByNameSync('modal\_transition\_text28'))
          .fontSize(20)
          .fontColor(Color.White)
          .width('100%')
          .textAlign(TextAlign.Center)
          .padding({ top: 20, bottom: 20 })
      }
      .backgroundColor(0x007dfe)

      Column() {
        ForEach(this.pics, (item: Resource) => {
          Row() {
            Image(item)
              .width('100%')
              .draggable(false)
          }
          .padding({
            top: 20,
            bottom: 20,
            left: 10,
            right: 10
          })
          .bindContextMenu(this.myMenu, ResponseType.LongPress)
        })
      }
    }
    .width('100%')
    .alignItems(HorizontalAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/tY9X97xgQs-NZUY5rWZxlQ/en-us_image_0000002537764806.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D301274D42A10CC033D0CB3CBFEDEBAF33DA90579555157380BE79018E1FD205)

#### Creating a Popup with bindPopup

You can bind a popup to a component through the [bindPopup](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-popup#bindpopup) attribute, specifying its content, interaction logic, and display status.

Below is the complete sample code and effect.

@Entry
@Component
struct BindPopupDemo {
  // Step 1: Define the state variable to control the visibility of the popup.
  @State customPopup: boolean = false;

  // Step 2: Use @Builder to build a custom popup.
  @Builder
  popupBuilder() {
    Column({ space: 2 }) {
      Row().width(64)
        .height(64)
        .backgroundColor(0x409eff)
      Text('Popup')
        .fontSize(10)
        .fontColor(Color.White)
    }
    .justifyContent(FlexAlign.SpaceAround)
    .width(100)
    .height(100)
    .padding(5)
  }

  build() {
    Column() {

      Button('click')
      // Step 4: Add a click event to control the visibility of the popup.
        .onClick(() => {
          this.customPopup = !this.customPopup;
        })
        .backgroundColor(0xf56c6c)
        // Step 3: Bind the popup to the component through bindPopup.
        .bindPopup(this.customPopup, {
          builder: this.popupBuilder,
          placement: Placement.Top,
          maskColor: 0x33000000,
          popupColor: 0xf56c6c,
          enableArrow: true,
          onStateChange: (e) => {
            if (!e.isVisible) {
              this.customPopup = false;
            }
          }
        })
    }
    .justifyContent(FlexAlign.Center)
    .width('100%')
    .height(437)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Z_Y9PgMbS76_x9rUcxJ30Q/en-us_image_0000002537924746.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2C5D5E29BA08CFA1DEB57965C0149C648F731F354970139E98A7C52EBC53B6BC)

#### Creating Modal Transition with if

In addition to the preceding modal transition APIs, you can also use the **if** syntax to create a modal transition, eliminating the need for binding to the component and listening for state variable changes.

Below is the complete sample code and effect.

import { common } from '@kit.AbilityKit';

@Entry
@Component
struct ModalTransitionWithIf {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  // In the resources\\base\\element\\string.json file, set name to 'modal\_transition\_text29' and value to a non-null string.
  private listArr: ResourceStr\[\] = \['WLAN', this.context.resourceManager.getStringByNameSync('modal\_transition\_text29'),
    // In the resources\\base\\element\\string.json file, set name to 'modal\_transition\_text30' and value to a non-null string.
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text30'),
    // In the resources\\base\\element\\string.json file, set name to 'modal\_transition\_text31' and value to a non-null string.
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text31')\];
  // In the resources\\base\\element\\string.json file, set name to 'modal\_transition\_text32' and value to a non-null string.
  private shareArr: ResourceStr\[\] = \[this.context.resourceManager.getStringByNameSync('modal\_transition\_text32'),
    // In the resources\\base\\element\\string.json file, set name to 'modal\_transition\_text33' and value to a non-null string.
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text33'), 'VPN',
    // In the resources\\base\\element\\string.json file, set name to 'modal\_transition\_text34' and value to a non-null string.
    this.context.resourceManager.getStringByNameSync('modal\_transition\_text34'), 'NFC'\];
  // Step 1: Define a state variable to control page display.
  @State isShowShare: boolean = false;

  private shareFunc(): void {
    this.getUIContext()?.animateTo({ duration: 500 }, () => {
      this.isShowShare = !this.isShowShare;
    })
  }

  build() {
    // Step 2: Define a stack layout to display the current view and modal view.
    Stack() {
      Column() {
        Column() {
          // Replace $r('app.string.modal\_transition\_text35') with the actual resource file. In this example, the value in the resource file is "Settings."
          Text($r('app.string.modal\_transition\_text35'))
            .fontSize(28)
            .fontColor(0x333333)
        }
        .width('90%')
        .padding({ top: 30, bottom: 15 })
        .alignItems(HorizontalAlign.Start)
        // Replace $r('app.string.modal\_transition\_text36') with the actual resource file. In this example, the value in the resource file is "Search by keyword."
        TextInput({ placeholder: $r('app.string.modal\_transition\_text36') })
          .width('90%')
          .height(40)
          .margin({ bottom: 10 })
          .focusable(false)

        List({ space: 12, initialIndex: 0 }) {
          ForEach(this.listArr, (item: string, index: number) => {
            ListItem() {
              Row() {
                Row() {
                  Text(\`${item.slice(0, 1)}\`)
                    .fontColor(Color.White)
                    .fontSize(14)
                    .fontWeight(FontWeight.Bold)
                }
                .width(30)
                .height(30)
                .backgroundColor('#a8a8a8')
                .margin({ right: 12 })
                .borderRadius(20)
                .justifyContent(FlexAlign.Center)

                Column() {
                  Text(item)
                    .fontSize(16)
                    .fontWeight(FontWeight.Medium)
                }
                .alignItems(HorizontalAlign.Start)

                Blank()

                Row()
                  .width(12)
                  .height(12)
                  .margin({ right: 15 })
                  .border({
                    width: { top: 2, right: 2 },
                    color: 0xcccccc
                  })
                  .rotate({ angle: 45 })
              }
              .borderRadius(15)
              .shadow({ radius: 100, color: '#ededed' })
              .width('90%')
              .alignItems(VerticalAlign.Center)
              .padding({ left: 15, top: 15, bottom: 15 })
              .backgroundColor(Color.White)
            }
            .width('100%')
            .onClick(() => {
              // Step 5: Change the state variable to display the modal view.
              // Configure the resource whose name is 'modal\_transition\_text37' and value is a non-empty string in the resources\\base\\element\\string.json file.
              if (item.slice(-2) === this.context.resourceManager.getStringByNameSync('modal\_transition\_text37')) {
                this.shareFunc();
              }
            })
          }, (item: string): string => item)
        }
        .width('100%')
      }
      .width('100%')
      .height('100%')
      .backgroundColor(0xfefefe)

      // Step 3: Define the modal view in if and display it at the top layer. Use if to control the appearance and disappearance of the modal view.
      if (this.isShowShare) {
        Column() {
          Column() {
            Row() {
              Row() {
                Row()
                  .width(16)
                  .height(16)
                  .border({
                    width: { left: 2, top: 2 },
                    color: 0x333333
                  })
                  .rotate({ angle: -45 })
              }
              .padding({ left: 15, right: 10 })
              .onClick(() => {
                this.shareFunc();
              })
              // Replace $r('app.string.modal\_transition\_text31') with the actual resource file. In this example, the value in the resource file is "Connect and share."
              Text($r('app.string.modal\_transition\_text31'))
                .fontSize(28)
                .fontColor(0x333333)
            }
            .padding({ top: 30 })
          }
          .width('90%')
          .padding({ bottom: 15 })
          .alignItems(HorizontalAlign.Start)

          List({ space: 12, initialIndex: 0 }) {
            ForEach(this.shareArr, (item: string) => {
              ListItem() {
                Row() {
                  Row() {
                    Text(\`${item.slice(0, 1)}\`)
                      .fontColor(Color.White)
                      .fontSize(14)
                      .fontWeight(FontWeight.Bold)
                  }
                  .width(30)
                  .height(30)
                  .backgroundColor('#a8a8a8')
                  .margin({ right: 12 })
                  .borderRadius(20)
                  .justifyContent(FlexAlign.Center)

                  Column() {
                    Text(item)
                      .fontSize(16)
                      .fontWeight(FontWeight.Medium)
                  }
                  .alignItems(HorizontalAlign.Start)

                  Blank()

                  Row()
                    .width(12)
                    .height(12)
                    .margin({ right: 15 })
                    .border({
                      width: { top: 2, right: 2 },
                      color: 0xcccccc
                    })
                    .rotate({ angle: 45 })
                }
                .borderRadius(15)
                .shadow({ radius: 100, color: '#ededed' })
                .width('90%')
                .alignItems(VerticalAlign.Center)
                .padding({ left: 15, top: 15, bottom: 15 })
                .backgroundColor(Color.White)
              }
              .width('100%')
            }, (item: string): string => item)
          }
          .width('100%')
        }
        .width('100%')
        .height('100%')
        .backgroundColor(0xffffff)
        // Step 4: Define the mode in which the modal view disappears.
        .transition(TransitionEffect.OPACITY
          .combine(TransitionEffect.translate({ x: '100%' }))
          .combine(TransitionEffect.scale({ x: 0.95, y: 0.95 })))
      }
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/-aqGc32sSresWDRseaEYGg/en-us_image_0000002568684523.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061937Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C727352FD31409C6BCA74CED94D7F99B719ACA77735145C115189AAB9A52DB1C)
