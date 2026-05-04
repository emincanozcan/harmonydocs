# Declaring the Support for Multi-Window

To support Multi-Window, add related fields in the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) to declare the support.

#### Declaring the Support for Floating Windows

Add **floating** to or use the default value of the **supportWindowMode** attribute under [abilities](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#abilities) in the **module.json5** file to declare that an application supports the floating window.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/ADMe6qrpRkO8Dy0ephITCg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0E8F5E249371501FC371FD938B36124B81DA87CBF9CDF6B52B37C0436C7A9306)

The default value of **supportWindowMode** is \["fullscreen", "split", "floating"\].

The **supportWindowMode** attribute identifies the window modes supported by the UIAbility. The following table lists the supported values and their meanings.

| 
Value

 | 

Meaning

 |
| :-- | :-- |
| 

fullscreen

 | 

A window in full-screen mode is supported.

 |
| 

split

 | 

A window in split-screen mode is supported.

 |
| 

floating

 | 

A floating window is supported.

 |

After the declaration, configure whether the application supports the landscape floating window or the upper/lower split-screen mode based on service requirements.

If the application needs to support a landscape floating window, add **landscape** or **landscape\_auto** (which requires an API) to the **preferMultiWindowOrientation** attribute under **abilities** in the **module.json5** file to declare that the application supports the landscape floating window or upper/lower split-screen mode.

The **preferMultiWindowOrientation** attribute identifies the Multi-Window orientation of the UIAbility. The following table lists the supported values and their meanings.

| 
Value

 | 

Meaning

 | 

Effect

 |
| :-- | :-- | :-- |
| 

portrait

 | 

Portrait. This value is recommended for gaming applications in portrait mode.

 | 

**Mobile phone**

Floating window triggered by gestures: portrait floating window

Split-screen triggered by gestures: not supported

Split-screen style switching: N/A

**Unfolded screens of a foldable mobile phone**

Floating window triggered by gestures: portrait floating window

Split-screen triggered by gestures: left and right split screens

Split-screen style switching: not supported

 |
| 

landscape

 | 

Landscape. This value is recommended for gaming applications in landscape mode. With this value, the landscape floating window and upper/lower split-screen mode are supported.

 | 

**Mobile phone**

Floating window triggered by gestures: landscape floating window

Split-screen triggered by gestures: not supported

Split-screen style switching: N/A

**Unfolded screens of a foldable mobile phone**

Floating window triggered by gestures: landscape floating window

Split-screen triggered by gestures: upper and lower split screens

Split-screen style switching: not supported

 |
| 

landscape\_auto

 | 

Landscape. This value must be used together with the API ([enableLandscapeMultiWindow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#enablelandscapemultiwindow12) or [disableLandscapeMultiWindow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#disablelandscapemultiwindow12)) and is recommended for video applications.

 | 

**If the system identifies that the application is running in landscape full-screen mode:**

**Mobile phone**

Floating window triggered by gestures: landscape floating window

Split-screen triggered by gestures: upper and lower split screens

Split-screen style switching: N/A

**Unfolded screens of a foldable mobile phone**

Floating window triggered by gestures: landscape floating window

Split-screen triggered by gestures: upper and lower split screens

Split-screen style switching: supported

**If the system identifies that the application is not running in landscape full-screen mode**, the effects are the same as those when the attribute is set to **default**.

 |
| 

default

 | 

Default. If this attribute is not specified, the value **default** is used.

This option is recommended for other types of applications.

 | 

**Mobile phone & Unfolded screens of a foldable mobile phone**

Floating window triggered by gestures: portrait floating window

Split-screen triggered by gestures: upper and lower split screens

Split-screen style switching: N/A

**Unfolded screens of a foldable mobile phone**

Floating window triggered by gestures: portrait floating window

Split-screen triggered by gestures: left and right split screens

Split-screen style switching: supported

 |

#### Declaring the Support for the Split-Screen Mode

Add **split** to or use the default value of the **supportWindowMode** attribute under [abilities](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#abilities) in the **module.json5** file to declare that an application supports the split-screen mode.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/DWA7R9-JSNG25Pb6t128Kg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B4AAB47DC2844DB42592B5CE95B8822E6B87E89C26A9492A1014B9C849D10B90)

The default value of **supportWindowMode** is \["fullscreen", "split", "floating"\].

The **supportWindowMode** attribute identifies the window modes supported by the UIAbility. The following table lists the supported values and their meanings.

| 
Value

 | 

Meaning

 |
| :-- | :-- |
| 

fullscreen

 | 

A window in full-screen mode is supported.

 |
| 

split

 | 

A window in split-screen mode is supported.

 |
| 

floating

 | 

A floating window is supported.

 |

#### In-Application Split-Screen Mode

The in-application split-screen mode allows an application that [declares its support for split-screen](#section2205081316) to launch two UIAbility components and create a split-screen view by calling **startAbility** while it is in full-screen mode. This mode enhances the multi-task processing capability of the application and improves user experience.

The following describes how to initiate split-screen by button press, providing the main steps and code snippets:

1.  Obtain a UIAbilityContext object within the application. The object is the context required for starting the split-screen mode and calling **startAbility**.
    
    this.hostContext = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
    
2.  Call **startAbility** to start a UIAbility and create a split-screen view. When calling **startAbility**, configure a **StartOptions** object, including its [windowMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilityconstant#windowmode12) (set to either **WINDOW\_MODE\_SPLIT\_PRIMARY** or **WINDOW\_MODE\_SPLIT\_SECONDARY**), and adjust other **StartOptions** attributes or parameters of **startAbility** as required, for example, the Want object.
    
    // Create a StartOptions object and set its window mode to WINDOW\_MODE\_SPLIT\_PRIMARY.
    let option: StartOptions = { windowMode: AbilityConstant.WindowMode.WINDOW\_MODE\_SPLIT\_PRIMARY }; 
    let want: Want = { bundleName: 'com.example.startsplitdemo', abilityName: 'EntryAbility1', moduleName: '' };
    this.hostContext?.startAbility(want, option);
    
3.  Repeat the preceding step to launch other UIAbility windows to achieve a dual-screen layout or to replace an existing split-screen panel.

The complete sample code is as follows:

Use DevEco Studio to create two abilities, named EntryAbility1 and EntryAbility2, which correspond to the two windows shown in a split screen. The default loading page is Index.ets.

// Index.ets
import { AbilityConstant, common, StartOptions, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  @State name: string = '';
  private hostContext: common.UIAbilityContext | null = null;

  aboutToAppear(): void {
    this.hostContext = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
    this.name = this.hostContext.abilityInfo.name;
  }

  build() {
    Column({ space: 20 }) {
      Text(this.name)

      Button() {
        Text('Enable in-application split-screen')
      }
      .height(40)
      .onClick(() => {
        // Specify the information about the application to be displayed in split-screen mode.
        let want: Want = { bundleName: 'com.example.startsplitdemo', abilityName: 'EntryAbility1', moduleName: '' };
        // Create a StartOptions object and configure the window to display on the left in split-screen view.
        let option: StartOptions = { windowMode: AbilityConstant.WindowMode.WINDOW\_MODE\_SPLIT\_PRIMARY };
        this.hostContext?.startAbility(want, option);
      })

      Button() {
        Text('Start the other window in split-screen mode')
      }
      .height(40)
      .onClick(() => {
        let want: Want = { bundleName: 'com.example.startsplitdemo', abilityName: 'EntryAbility2', moduleName: '' };
        // Specify the window mode for EntryAbility2 to display on the right in split-screen view.
        let option: StartOptions = { windowMode: AbilityConstant.WindowMode.WINDOW\_MODE\_SPLIT\_SECONDARY };
        this.hostContext?.startAbility(want, option, (error: BusinessError) => {
          if (error.code) {
            return;
          }
            hilog.info(0x0000, 'testTag','Split-screen enabled');
        });
      })
    }
    .padding(20)
    .height('100%')
    .width('100%')
  }
}
