# How do I implement an immersive page with an immersive status bar and immersive navigation bar?

**Answer**

Immersive page development consists of the following two steps:

1.  Implement the immersive effect.
    -   Solution 1: Use [setWindowLayoutFullScreen()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#setwindowlayoutfullscreen9) to set the window to the full-screen mode.
        
        import { UIAbility } from '@kit.AbilityKit';
        import { window } from '@kit.ArkUI';
        import { BusinessError } from '@kit.BasicServicesKit';
        
        
        export default class EntryAbility extends UIAbility {
          onWindowStageCreate(windowStage: window.WindowStage) {
            // 1.Get the main window of the application.
            let windowClass: window.Window | undefined = undefined;
            windowStage.getMainWindow().then(windowClass => {
              console.info('Succeeded in obtaining the main window. Data: ' + JSON.stringify(windowClass));
              // 2.Set the window to full screen to achieve immersive effects.
              windowClass.setWindowLayoutFullScreen(true).then(() => {
                console.info('Succeeded in setting the window layout to full-screen mode.');
              }).catch((e: BusinessError) => {
                console.error('Failed to set the window layout to full-screen mode. Cause:' + JSON.stringify(e));
              })
            }).catch((err: BusinessError) => {
              console.error('Failed to obtain the main window. Cause: ' + JSON.stringify(err));
            })
            // 3.Load the corresponding target page for the immersive window.
            windowStage.loadContent("pages/Index", (err) => {
              if (err.code) {
                console.error('Failed to load the content. Cause:' + JSON.stringify(err));
                return;
              }
              console.info('Succeeded in loading the content.');
            });
          }
        };
        
    -   Solution 2: Set the [expandSafeArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-expand-safe-area#expandsafearea) attribute of the target component to expand its safe area to the status bar and navigation bar.
        
        @Entry
        @Component
        struct Example {
          build() {
            Column() {
              Row() {
                Text('Top Row')
                  .fontSize(40)
                  .textAlign(TextAlign.Center)
                  .width('100%')
              }
              .backgroundColor('#F08080')
              // Set the top drawing to extend to the status bar
              .expandSafeArea(\[SafeAreaType.SYSTEM\], \[SafeAreaEdge.TOP\])
        
        
              Row() {
                Text('ROW2')
                  .fontSize(40)
              }
              .backgroundColor(Color.Orange)
              .padding(20)
        
        
              Row() {
                Text('ROW3')
                  .fontSize(40)
              }
              .backgroundColor(Color.Orange)
              .padding(20)
        
        
              Row() {
                Text('ROW4')
                  .fontSize(40)
              }
              .backgroundColor(Color.Orange)
              .padding(20)
        
        
              Row() {
                Text('ROW5')
                  .fontSize(40)
              }
              .backgroundColor(Color.Orange)
              .padding(20)
        
        
              Row() {
                Text('Bottom Row')
                  .fontSize(40)
                  .textAlign(TextAlign.Center)
                  .width('100%')
              }
              .backgroundColor(Color.Orange)
              // Set the bottom drawing to extend to the navigation bar
              .expandSafeArea(\[SafeAreaType.SYSTEM\], \[SafeAreaEdge.BOTTOM\])
            }
            .width('100%')
            .height('100%')
            .alignItems(HorizontalAlign.Center)
            .backgroundColor('#008000')
            .justifyContent(FlexAlign.SpaceBetween)
          }
        }
        
2.  Handle the adaptation between the avoid area and page content.
    
    The avoid area itself contains content, such as system information like the battery level and time in the status bar, or involves gesture interactions, such as touching or swiping up in the navigation bar. With implementation of the immersive page, issues may arise in the avoid area, such as UI element blocking, visual inconsistencies, and interaction conflicts. To address these issues, you can choose from the following methods for adaptation:
    
    -   Use [setWindowSystemBarEnable()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarenable9) or [setSpecificSystemBarEnabled()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#setspecificsystembarenabled11) to set whether to show the status bar and navigation bar.
    -   Use [setWindowSystemBarProperties()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarproperties9) to set the properties of the status bar and navigation bar.
    -   Use [getWindowAvoidArea()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-uiextension#getwindowavoidarea) to obtain the height of the avoid area, and then adjust the top and bottom padding of your application page accordingly to prevent overlap with the status bar and navigation bar.
    -   Use [getCutoutInfo()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#getcutoutinfo9-1) to obtain the width, height, and position of the notch, and then adjust the margins of your UI elements to avoid the notch.
    -   Use **getWindowAvoidArea()** if dynamic adjustment is required.

**Reference**

[Immersive Window](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-multi-device-window-immersive)
