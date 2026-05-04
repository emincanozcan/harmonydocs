# Menu Control (Menu)

You can use menu APIs to display a context menu, a vertical list of items displayed by long pressing, clicking, or right-clicking a component. For details, see [Menu Control](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu).

A context menu displayed using [bindContextMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu12) and configured with a preview image has a mask applied; in this case, it is modal.

A context menu displayed using [bindMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindmenu11), or **bindContextMenu** without a preview image configured, does not have a mask applied; in this case, it is non-modal.

#### Creating a Menu in the Default Style

Use the [bindMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindmenu) API to implement a menu. **bindMenu** responds to the click event of the bound component. When the bound component is clicked, the menu is displayed.

Button('click for Menu')
  .bindMenu(\[
    {
      value: 'Menu1',
      action: () => {
        hilog.info(0xFF00, 'DialogProject', 'handle Menu1 select');
      }
    }
  \])

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/Jg6tY4hQRgWeoK4k3ukC6A/en-us_image_0000002568684455.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8F1571EE2635BFE4D55DD592D15E3EB467E5E0D096BE3DF27660EA1460DC9725)

#### Creating a Menu in a Custom Style

If the default style does not meet requirements, you can use [@Builder](../../../basic-syntax-of-ui-paradigms/component-extension/builder-decorator-custom-builder-function/document.md) to customize menu content and use the **bindMenu** API to bind the custom menu to a component.

## Using @Builder to Customize Menu Content

import { hilog } from '@kit.PerformanceAnalysisKit';

class Tmp {
  // Replace $r('app.media.view\_list\_filled') with the actual resource file.
  public iconStr2: ResourceStr = $r('app.media.view\_list\_filled');

  set(val: Resource) {
    this.iconStr2 = val;
  }
}

@Entry
@Component
export struct BuilderCustomMenuExample {
  @State select: boolean = true;
   // Replace $r('app.media.view\_list\_filled') with the actual resource file.
  private iconStr: ResourceStr = $r('app.media.view\_list\_filled');
  private iconStr2: ResourceStr = $r('app.media.view\_list\_filled');
  // Replace $r('app.string.copy') with the actual resource file. In this example, the value in the resource file is "Copy."
  private copy: ResourceStr = $r('app.string.copy');
  // Replace $r('app.string.paste') with the actual resource file. In this example, the value in the resource file is "Paste."
  private paste: ResourceStr = $r('app.string.paste');

  @Builder
  SubMenu() {
    Menu() {
      MenuItem({ content: this.copy, labelInfo: 'Ctrl+C' })
      MenuItem({ content: this.paste, labelInfo: 'Ctrl+V' })
    }
  }

  @Builder
  MyMenu() {
    Menu() {
      // Replace $r('app.string.menu\_selection') with the actual resource file. In this example, the value in the resource file is "Menu item."
      // Replace $r('app.media.icon') with the actual resource file.
      // Replace $r('app.media.arrow\_right\_filled') with the actual resource file.
      MenuItem({ startIcon: $r('app.media.icon'), content: $r('app.string.menu\_selection') })
      MenuItem({ startIcon: $r('app.media.icon'), content: $r('app.string.menu\_selection') }).enabled(false)
      MenuItem({
        startIcon: this.iconStr,
        content: $r('app.string.menu\_selection'),
        endIcon: $r('app.media.arrow\_right\_filled'),
        // When the builder parameter is set, it indicates that a submenu is bound to a menu item. When the user hovers the cursor over the menu item, the submenu is displayed.
        builder: this.SubMenu
      })
      // Replace $r('app.string.menu\_subtitle') with the actual resource file. In this example, the value in the resource file is "Subtitle."
      MenuItemGroup({ header: $r('app.string.menu\_subtitle') }) {
        // Replace $r('app.string.menu\_selection') with the actual resource file. In this example, the value in the resource file is "Menu item."
        MenuItem({ content: $r('app.string.menu\_selection') })
          .selectIcon(true)
          .selected(this.select)
          .onChange((selected) => {
            hilog.info(0xFF00, 'DialogProject', 'menuItem select' + selected);
            let str: Tmp = new Tmp();
            str.set($r('app.media.icon'));
          })
        // Replace $r('app.string.menu\_selection') with the actual resource file. In this example, the value in the resource file is "Menu item."
        // Replace $r('app.media.view\_list\_filled') with the actual resource file.
        // Replace $r('app.media.arrow\_right\_filled') with the actual resource file.
        MenuItem({
          startIcon: $r('app.media.view\_list\_filled'),
          content: $r('app.string.menu\_selection'),
          endIcon: $r('app.media.arrow\_right\_filled'),
          builder: this.SubMenu
        })
      }

      // Replace $r('app.string.menu\_selection') with the actual resource file. In this example, the value in the resource file is "Menu item."
      // Replace $r('app.media.arrow\_right\_filled') with the actual resource file.
      MenuItem({
        startIcon: this.iconStr2,
        content: $r('app.string.menu\_selection'),
        endIcon: $r('app.media.arrow\_right\_filled')
      })
    }
  }

  build() {
    // ...
  }
}

## Using the bindMenu Attribute to Bind a Component

Button('click for Menu')
  .bindMenu(this.MyMenu)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/6K2srJBDQISH1S4GCiiojQ/en-us_image_0000002568764465.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=266545DA619542B0398E3E16D8FACFD966AB980CED9EC1E9FB37774BC6D7554C)

#### Creating a Context Menu Displayed Upon Right-clicking or Long Pressing

Use the [bindContextMenu](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#bindcontextmenu8) API to customize the menu content and menu popup mode: right-click or long press. The menu items that are displayed using **bindContextMenu** are in an independent child window and can be displayed outside the application window.

-   Use @Builder to customize the menu content. The content configuration follows the same logic as the preceding section.
    
-   Check the menu popup mode and bind the component through the **bindContextMenu** attribute. In the example, the menu is displayed upon right-clicking.
    
    Button('Right-click for Menu')
      .bindContextMenu(this.MyMenu, ResponseType.RightClick)
    

#### Configuring Haptic Feedback When Menu Appears

Menu haptic feedback is supported since API version 18. By default, menus are displayed without haptic feedback. To enable haptic feedback when menus appear, configure the haptic feedback mode using the **hapticFeedbackMode** property in [ContextMenuOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#contextmenuoptions10).

-   The haptic feedback mode is only configurable for level-1 menus.
    
-   The settings take effect only when the application has the ohos.permission.VIBRATE permission and the user has enabled haptic feedback. To enable haptic feedback, you must [declare the required permission](../../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/declaring-permissions/document.md) under **requestPermissions** in the **module.json5** file of the project as follows:
    
    "requestPermissions": \[
      {
        "name": "ohos.permission.VIBRATE",
      }
    \],
    

Button('click for Menu')
  .id('click for Menu')
  .bindMenu(this.MyMenu, { hapticFeedbackMode: HapticFeedbackMode.ENABLED})

#### Implementing Center Axis Avoidance

Since API version 18, menus support center axis avoidance. Since API version 20, it is enabled by default on 2-in-1 devices (avoidance only occurs when the window is in waterfall mode). You can control whether to enable axis avoidance through the **enableHoverMode** property in [ContextMenuOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#contextmenuoptions10).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Cf862ehASYihMnk4tUpvvQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C9BD23D44F2698A8392996CC03F3897E9BF81DDFF453E94D82A341EBBE641D5A)

-   Menus will not avoid the center axis if tapped in the axis area.
-   On 2-in-1 devices, center axis avoidance occurs only when the window is in waterfall mode.

@Entry
@Component
export struct SupportAvoidCentralAxisMenuExample {
  @State message: string = 'Hello World';
  // Configure the resource whose name is 'xxx' and value is a non-empty string in the resources\\base\\element\\string.json file.
  @State upScreen: string =
    this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('Upper\_half\_screen') as string;
  @State middleAxle: string =
    this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('Middle\_axle') as string;
  @State lowerScreen: string =
    this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('Lower\_half\_screen') as string;
  @State zone: string =
    this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('zone') as string;
  @State hoverModeStart: string =
    this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('hoverMode\_start') as string;
  // Replace $r('app.media.startIcon') with the actual resource file.
  private iconStr: Resource = $r('app.media.startIcon');
  @State index: number = 0;
  @State arrayStr: Array<string> = \[this.upScreen, this.middleAxle, this.lowerScreen\];
  @State enableHoverMode: boolean | undefined = true;
  @State showInSubwindow: boolean = false;

  @Builder
  MyMenu1() {
    Menu() {
      // Replace $r('app.string.menu\_selection') with the actual resource file. In this example, the value in the resource file is "Menu item."
      MenuItem({ startIcon: this.iconStr, content: $r('app.string.menu\_selection') })
      MenuItem({ startIcon: this.iconStr, content: $r('app.string.menu\_selection') })
      MenuItem({ startIcon: this.iconStr, content: $r('app.string.menu\_selection') })
      MenuItem({ startIcon: this.iconStr, content: $r('app.string.menu\_selection') })
    }
  }

  @State isShow: boolean = false;

  build() {
    NavDestination() {
      Column({ space: 5 }) {
        Button(this.zone + this.arrayStr\[this.index\])
          .onClick(() => {
            if (this.index < 2) {
              this.index++
            } else {
              this.index = 0
            }
          })

        Button(this.hoverModeStart + this.enableHoverMode)
          .id('hoverMode\_start')
          .onClick(() => {
            if (this.enableHoverMode === undefined) {
              this.enableHoverMode = true
            } else if (this.enableHoverMode === true) {
              this.enableHoverMode = false
            } else {
              this.enableHoverMode = undefined
            }
          })
        Button('Menu')
          .fontWeight(FontWeight.Bold)
          .bindMenu(this.MyMenu1(), {
            enableHoverMode: this.enableHoverMode,
            showInSubWindow: this.showInSubwindow
          })
      }
      .height('100%')
      .width('100%')
    }
    // ...

#### Controlling Event Passthrough for Subwindow Menus

When a menu appears in a subwindow, surrounding events are passed to the host window by default. Since API version 20, you can use the **modalMode** property in [ContextMenuOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#contextmenuoptions10) to configure modal behavior when submenus appear, controlling whether surrounding events are passed through. When **modalMode** is set to **ModalMode.TARGET\_WINDOW**, events around the menu are blocked, and underlying controls will not respond to interactions.

@Entry
@Component
export struct EventTransSubWindowMenuExample {
  build() {
    NavDestination() {
      Column() {
      }
      .id('click')
      .bindContextMenu(this.contextMenuBuilder, ResponseType.RightClick, {
        modalMode: ModalMode.TARGET\_WINDOW
      })
      .onClick(() => {
        this.getUIContext().getPromptAction().showToast({
          message: 'Clicked!'
        })
      })
      .width('100%')
      .height('100%')
    }
    // ...
  }

  @Builder
  bindMenuBuilder() {
    Menu() {
      MenuItem({ content: 'bindMenu item' }) {

      }
    }
  }

  @Builder
  contextMenuBuilder() {
    Menu() {
      MenuItem({ content: 'contextMenu item' }) {

      }
    }
  }
}

#### Positioning Menus Relative to Bound Components

Since API version 20, menus can be displayed at specific positions relative to their bound components. By configuring horizontal and vertical offsets, you can control the menu's popup position relative to the bound component's upper left corner. Unlike the standalone **offset** parameter, this approach enables menu overlay directly on the bound component. Use the **anchorPosition** property in [ContextMenuOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#contextmenuoptions10) to specify precise positioning.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Xn2poUiTQqyNLlqEhneXfA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1E292A35133188BF5A367B079F2A2F770901F631259F76C4BF896CA96D126091)

-   Positioning offsets do not apply during menu preview state.
-   Predefined [placement](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#contextmenuoptions10) settings become ineffective.
-   Offsets combine with the [offset](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-menu#contextmenuoptions10) parameter for final positioning.
-   With both horizontal and vertical offsets negative, positioning references the bound component's lower left corner.
-   With only one negative offset, positioning uses the upper left corner with reverse offset applied.

@Entry
@Component
export struct BindComponentMenuExample {
  @Builder
  MenuBuilder() {
    Column() {
      Menu() {
        MenuItemGroup() {
          // Replace $r('app.media.app\_icon') with the actual resource file.
          MenuItem({ startIcon: $r('app.media.app\_icon'), content: 'Select Mixed Menu 1', labelInfo: '' })
          MenuItem({ startIcon: $r('app.media.app\_icon'), content: 'Select Mixed Menu 2', labelInfo: '' })
          MenuItem({ startIcon: $r('app.media.app\_icon'), content: 'Select Mixed Menu 3', labelInfo: '' })
        }
      }
    }
  }

  build() {
    NavDestination() {
      Column() {
        Text()
          .borderRadius(10)
          .width(200)
          .height(150)
          .borderWidth(1)
          .backgroundColor(Color.White)
          .borderColor(Color.Red)
          .margin({ top: 200, left: 125 })
          .bindContextMenu(this.MenuBuilder, ResponseType.RightClick, {
            anchorPosition: { x: 45, y: 50 },
          })
      }
      .alignItems(HorizontalAlign.Start)
      .width('100%')
      .height('100%')
      .backgroundColor('#F5F5F5')
    }
    // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/79IshlnISeOfFaaYQ3cV4Q/en-us_image_0000002537764740.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=112D33191CFB7F6823EB3F6A59B0EEB416B4B34DDA67F1E06937BA69B8E4203A)
