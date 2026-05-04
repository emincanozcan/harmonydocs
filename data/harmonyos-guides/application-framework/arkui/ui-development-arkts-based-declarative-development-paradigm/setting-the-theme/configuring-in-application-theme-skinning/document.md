# Configuring In-Application Theme Skinning

#### Overview

For applications developed with ArkTS, you can switch themes within the application, such as toggling between dark and light modes or changing the skin. Note that this feature is limited to in-application use and does not apply at the UIAbility or window level. It is not available for the C API and Node-API.

#### Customizing Theme Colors

To implement theme switching for your application, you must define custom theme colors. Use [CustomTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-theme#customtheme) to specify the colors you wish to modify. Its properties are optional. Only values that need to be changed from system defaults should be specified. Unmodified values inherit from the system's default settings. For details, see [System Default Token Color Values](#system-default-token-color-values). The following is an example of how to define custom theme colors:

import { CustomColors, CustomTheme } from '@kit.ArkUI';

export class AppColors implements CustomColors {
  // Custom theme colors
  public brand: ResourceColor = '#FF75D9';
  // Use $r to set the primary warning color to different colors in dark and light modes.
  public warning: ResourceColor = $r('sys.color.ohos\_id\_color\_warning');
}

export class AppTheme implements CustomTheme {
  public colors: AppColors = new AppColors();
}

export let gAppTheme: CustomTheme = new AppTheme();

#### Setting Custom Theme Colors for Application Components

-   When setting custom theme colors at the page entry point, ensure that [ThemeControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-theme#themecontrol).[setDefaultTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-theme#setdefaulttheme) is executed before the page is built.
    
    Use the [onWillApplyTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onwillapplytheme12) callback to allow custom components to access the currently active **Theme** object.
    
    // Index.ets
    import { Theme, ThemeControl } from '@kit.ArkUI';
    import { gAppTheme } from './AppTheme';
    
    // Execute ThemeControl before the page builds.
    ThemeControl.setDefaultTheme(gAppTheme);
    
    @Entry
    @Component
    struct DisplayPage {
      @State menuItemColor: ResourceColor = $r('sys.color.background\_primary');
    
      onWillApplyTheme(theme: Theme) {
        this.menuItemColor = theme.colors.backgroundPrimary;
      }
    
      build() {
        Column() {
          List({ space: 10 }) {
            ListItem() {
              Column({ space: '5vp' }) {
                Text('Color mode')
                  .margin({ top: '5vp', left: '14fp' })
                  .width('100%')
                Row() {
                  Column() {
                    Text('Light')
                      .fontSize('16fp')
                      .textAlign(TextAlign.Start)
                      .alignSelf(ItemAlign.Center)
                    Radio({ group: 'light or dark', value: 'light' })
                      .checked(true)
                  }
                  .width('50%')
    
                  Column() {
                    Text('Dark')
                      .fontSize('16fp')
                      .textAlign(TextAlign.Start)
                      .alignSelf(ItemAlign.Center)
                    Radio({ group: 'light or dark', value: 'dark' })
                  }
                  .width('50%')
                }
              }
              .width('100%')
              .height('90vp')
              .borderRadius('10vp')
              .backgroundColor(this.menuItemColor)
            }
    
            ListItem() {
              Column() {
                Text('Brightness')
                  .width('100%')
                  .margin({ top: '5vp', left: '14fp' })
                Slider({ value: 40, max: 100 })
              }
              .width('100%')
              .height('70vp')
              .borderRadius('10vp')
              .backgroundColor(this.menuItemColor)
            }
    
            ListItem() {
              Column() {
                Row() {
                  Column({ space: '5vp' }) {
                    Text('Touch sensitivity')
                      .fontSize('16fp')
                      .textAlign(TextAlign.Start)
                      .width('100%')
                    Text('Increase the touch sensitivity of your screen' +
                      ' for use with screen protectors')
                      .fontSize('12fp')
                      .fontColor(Color.Blue)
                      .textAlign(TextAlign.Start)
                      .width('100%')
                  }
                  .alignSelf(ItemAlign.Center)
                  .margin({ left: '14fp' })
                  .width('75%')
    
                  Toggle({ type: ToggleType.Switch, isOn: true })
                    .margin({ right: '14fp' })
                    .alignSelf(ItemAlign.Center)
                }
                .width('100%')
                .height('80vp')
              }
              .width('100%')
              .borderRadius('10vp')
              .backgroundColor(this.menuItemColor)
            }
            ListItem() {
              Column() {
                Text('Warning')
                  .width('100%')
                  .margin({ top: '5vp', left: '14fp' })
                Button('Text')
                  .type(ButtonType.Capsule)
                  .role(ButtonRole.ERROR)
                  .width('40%')
              }
              .width('100%')
              .height('70vp')
              .borderRadius('10vp')
              .backgroundColor(this.menuItemColor)
            }
          }
        }
        .padding('10vp')
        .backgroundColor('#dcdcdc')
        .width('100%')
        .height('100%')
      }
    }
    
-   When setting custom theme colors in UIAbility, call [ThemeControl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-theme#themecontrol).[setDefaultTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-theme#setdefaulttheme) within the completion callback of windowStage.[loadContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#loadcontent9) in the **onWindowStageCreate()** API.
    
    // EntryAbility.ets
    import {AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { window, CustomColors, ThemeControl } from '@kit.ArkUI';
    
    class AppColors implements CustomColors {
      fontPrimary = 0xFFD53032;
      iconOnPrimary = 0xFFD53032;
      iconFourth = 0xFFD53032;
    }
    
    const abilityThemeColors = new AppColors();
    
    export default class EntryAbility extends UIAbility {
      onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
        hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
      }
    
      onDestroy() {
        hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
      }
    
      onWindowStageCreate(windowStage: window.WindowStage) {
        // The main window is created. Set a main page for this ability.
        hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');
    
        windowStage.loadContent('pages/Index', (err, data) => {
          if (err.code) {
            hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
            return;
          }
          hilog.info(0x0000, 'testTag', 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
          // Call setDefaultTheme in the onWindowStageCreate() API.
          ThemeControl.setDefaultTheme({ colors: abilityThemeColors });
          hilog.info(0x0000, 'testTag', '%{public}s', 'ThemeControl.setDefaultTheme done');
        });
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/FLTlnwMyTeui08-bfelYKg/en-us_image_0000002568764585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1990A41F07D1156B7CDAC7E351640519FBB6FD6978CBBB47EA56E3A20C172A17)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/6uL_mvbsSiiyhA5CgJXlHw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=408828C5B43FFD4FD0AE17B6AB70DA79A62818BCE2DA75D1E62B52F09F7B2988)
    
    -   When the parameter passed to **setDefaultTheme** is **undefined**, the previously applied custom theme is cleared. The color values corresponding to the theme tokens will then revert to the system defaults defined in [System Default Token Color Values](#system-default-token-color-values).
        
    -   **setDefaultTheme** must be called after ArkUI initialization completes, specifically within the **windowStage.loadContent** completion callback.
        
    

#### Setting a Custom Theme Style for Specific Application Pages

You can use [WithTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-with-theme) to apply the color scheme of a custom theme to the default styles of internal components. Within the scope of **WithTheme**, the color scheme of components will be adjusted according to the theme's color scheme.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/U_SwCYlORH6Arc_AsIgjCA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FFFA77C3279906C5C6255E85845D7629979C6C1ACAD4B49E434777BA9E768285)

When using [WithTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-with-theme) in the custom node [BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode), to ensure the correct display effect, it is necessary to manually pass system environment change events to trigger a full update of the node. For details, see the [BuilderNode system environment change](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode#updateconfiguration12) section.

As demonstrated in the example, **WithTheme({ theme: this.CustomTheme })** applies the custom theme styling to all components within its scope. Theme styles can be dynamically updated by modifying **this.CustomTheme**. The [onWillApplyTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onwillapplytheme12) callback allows custom components to access the currently active **Theme** object.

import { CustomColors, CustomTheme, Theme } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';
// Replace $r('app.color.xxx') with the actual resource file.
class AppColors implements CustomColors {
  public fontPrimary: ResourceColor = $r('app.color.brand\_purple');
  public backgroundEmphasize: ResourceColor = $r('app.color.brand\_purple');
}

class AppColorsSec implements CustomColors {
  public fontPrimary: ResourceColor = $r('app.color.brand');
  public backgroundEmphasize: ResourceColor = $r('app.color.brand');
}

class AppTheme implements CustomTheme {
  public colors: AppColors = new AppColors();
}

class AppThemeSec implements CustomTheme {
  public colors: AppColors = new AppColorsSec();
}

@Entry
@Component
struct DisplayPage1 {
  @State customTheme: CustomTheme = new AppTheme();
  // Replace $r('app.string.SetCustomThemeStyle') with the actual resource file. In this example, the value for the resource file is "Set a custom theme style for specific pages".
  @State message: ResourceStr = $r('app.string.SetCustomThemeStyle');
  count = 0;

  build() {
    WithTheme({ theme: this.customTheme }) {
      Row(){
        Column() {
          Text('WithTheme')
            .fontSize(30)
            .margin({bottom: 10})
          Text(this.message)
            .margin({bottom: 10})
          Button('change theme').onClick(() => {
            this.count++;
            if (this.count > 1) {
              this.count = 0;
            }
            switch (this.count) {
              case 0:
                this.customTheme = new AppTheme();
                break;
              case 1:
                this.customTheme = new AppThemeSec();
                break;
              default:
                break;
            }
          })
        }
        .width('100%')
      }
      .height('100%')
      .width('100%')
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/wFF4bF8lTMuKTn7bEjLgBg/en-us_image_0000002537764860.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E43851512C1EE97F3027F78019886BFF078C656CAC822A9A9CF1AB06046B771A)

#### Setting the Color Mode for Application Pages

Using [WithTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-with-theme), you can set three color modes: following the system mode, light mode, and dark mode.

Within the scope of **WithTheme**, component styles adapt to the specified color mode by accessing the corresponding system and application resource values. This means that the color schemes of components are adjusted according to the chosen color mode.

In the example below, components within the scope are set to dark mode using **WithTheme({ colorMode: ThemeColorMode.DARK })**.

For the light and dark modes to take effect, add a **dark.json** resource file.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/A887eDMLQkCQgt6aQDtXEg/en-us_image_0000002537924800.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8D216932E9EEECFCE07F172C1BCC70E7B0011F010A1B224D669F77307C3DD449)

Example of the **dark.json** file content:

  {
    "color": \[
      {
        "name": "start\_window\_background",
        "value": "#000000"
      }
    \]
  }

import { ThemeControl } from '@kit.ArkUI';

ThemeControl.setDefaultTheme(undefined);

@Entry
@Component
struct DisplayPage3 {
  @State message: string = 'Hello World';
  @State colorMode: ThemeColorMode = ThemeColorMode.DARK;

  build() {
    WithTheme({ colorMode: this.colorMode }) {
      Row() {
        Column() {
          Text(this.message)
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
          Button('Switch ColorMode').onClick(() => {
            if (this.colorMode === ThemeColorMode.LIGHT) {
              this.colorMode = ThemeColorMode.DARK;
            } else if (this.colorMode === ThemeColorMode.DARK) {
              this.colorMode = ThemeColorMode.LIGHT;
            }
          })
        }
        .width('100%')
      }
      .backgroundColor($r('sys.color.background\_primary'))
      .height('100%')
      // Extend the safe area to implement an immersive effect that adapts to light and dark mode changes.
      .expandSafeArea(
        \[SafeAreaType.SYSTEM\], \[SafeAreaEdge.TOP, SafeAreaEdge.END, SafeAreaEdge.BOTTOM, SafeAreaEdge.START\])
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/g7Pk_sAtR8247HwVqIJmYA/en-us_image_0000002568684577.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F7141BED40A80D99CDCE5E462CC1DC77C77F50206A58B3518E6506BDFBBC65E3)

#### System Default Token Color Values

| Token | Category | Light | Description | Dark | Description |
| :-- | :-- | :-- | :-- | :-- | :-- |
| theme.colors.brand | Brand color. | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/yNV1o4DiRhqlkuepTDscdA/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=69003EFB6B3B5F743DD9E22AFB864CB9463C22092D78609374C843B61C028177) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ZCS8GArhR5CONCAmRQ6vxg/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7527EB66D75B66B3BBF6BDDFA3D72576B9C80090FB6CFEB26102D45B1F0E117F) |
| theme.colors.warning | Alert color. | #ffe84026 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/_GFQNMcMRSi9P10Hm-QqEw/en-us_image_0000002537924802.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0D648257D284DE283F912C9DC89BB98E9ED7D9AE492EFDE27269F89827CF33C) | #ffd94838 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/KepWjJp2TiumcPyctoOfhQ/en-us_image_0000002568684579.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D1FEF79125B114923552B3FC074DD7417989BB953BE18DF34EC69588662C91E6) |
| theme.colors.alert | Warning color. | #ffed6f21 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/liMp2xd3Sm-tMPp1tAKBPg/en-us_image_0000002568764589.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0F97B1619E6E7C5DE2D38D313C3F6F3B46D6BC079B069938FE17DBAEDD3815DB) | #ffdb6b42 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/okXyhhEpTPaIP3pD0nXx3A/en-us_image_0000002537764864.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F4F169A04D42FE288DF8F1311111C757B76CC744D33FE1B1F330596EBBFF37D3) |
| theme.colors.confirm | Confirmation color. | #ff64bb5c | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/yBEmELZjTjKEtPDYwoGHrQ/en-us_image_0000002537924804.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=00FF0A425FF8092203CE5632FAFEF447EB479FB93EA03442C80602CE09813076) | #ff5be854 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/wwQ0fTv9REe4KGZWUUP0tw/en-us_image_0000002568684581.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=306E6B75FDFD03F88BC41983049D5CD65240717A9D258AE66C96E00EA3AF4C65) |
| theme.colors.fontPrimary | Primary text color. | #e5000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/0vhG6LOaQVuPTy2N6dDD3w/en-us_image_0000002568764591.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=500BB8EF454A4F4A8F5AF490BE084B49CC4F0306C617848A63B0814EBB2A5B8C) | #e5ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/jUEZ0OCFTK-y-DuBuVA8NA/en-us_image_0000002537764866.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9E861C330EBA2044734655427484A734A25C537DB087EFC8449121EF2007D518) |
| theme.colors.fontSecondary | Secondary text color. | #99000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/fuay7qUQSwiLGseYGC75Dw/en-us_image_0000002537924806.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=70C26BC0F9FF0B214A0D9522615A874E7DA97CDA3E4119DE3FC64727BB257902) | #99ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/xVy89E6XRMORTFNr-4JpcA/en-us_image_0000002568684583.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1A924CFB46FC0E1941E8694D6428E3F7B83B776F203F7887F453DCEE030D9CE4) |
| theme.colors.fontTertiary | Tertiary text color. | #66000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/TEDrUoCYTEKbwJ7L_2tDvQ/en-us_image_0000002568764593.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9D98E28841C1088261D94088759E6BF6E951A34565A1E3D4A4E767C177D24A93) | #66ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/5dMPQHUuTrma5U_GjU4kdA/en-us_image_0000002537764868.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DE64527964922CFF0CE2B71B016CB5C61DE87E0B5CC4ADA62DA74900130211B3) |
| theme.colors.fontFourth | Quaternary text color. | #33000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/PVH2rp41SE-AYTnVQjB9jQ/en-us_image_0000002537924808.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=943998B6141AD103E0BF3CE6B1843689430621D06D5B16DE31CEC6F64997767B) | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/jQHHB1E_SLGp13LeS8NYhg/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF49CD9C45D98BAEF7771F4B20BD6797045224A7F1C14D0A03F5A545C04E6843) |
| theme.colors.fontEmphasize | Highlight text color. | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/AgAwfgVrQKau-NdbAoRQLw/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2586681844D699C4D6D18E5DF6CD271C00BDBAADD7311838AE1A8216B08F099) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/6k--Y8_qSJSVdCR4Rpc1zA/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=22DB7E29ADA09F3EE36CF9B199B253DFA3AA77CBED2CEFD9BCC0C236A820632A) |
| theme.colors.fontOnPrimary | Primary text invert color. | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/jMgvQzBZT_-9y5kz2v7t3A/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F9646D3582846E04C6C090561D4C64ADBD0F0F01900A94D90FF47B545C7FB5E6) | #ff000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/RBan5NNoQbu0nRupalgnTQ/en-us_image_0000002537764870.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=45CA0A3156A1EFDCB933B3F819C71D50D23595ED1FBD78556A260AEE07E70C0B) |
| theme.colors.fontOnSecondary | Secondary text invert color. | #99ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/YaMKBN3hTryUhqtAJVB8vg/en-us_image_0000002568684583.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=94C770D1EC1EF28E887D4E31AB9623C0B5DC69BFBC648B739B909B71BB917030) | #99000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/aca_NEmSS02FKkeAOnpUuA/en-us_image_0000002537924806.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=014BF6AF05E95CF6DDA7F1E89BC10A6A248EE86FC47F853263388A4C0EF41E39) |
| theme.colors.fontOnTertiary | Tertiary text invert color. | #66ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/XwtBsMn9Sta-G7U6kc_pmQ/en-us_image_0000002537764868.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8100E44DD58073E1A16D857DDC0A5DE98E20B5207C8D6DC853D461BAF3EA3A29) | #66000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/2cRSe3g5S1CHqbPkWMPmJQ/en-us_image_0000002568764593.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F21AA7B945BA209F4D219D7BB86F215747881A93BCE994E96D6D5965FF1A5DFF) |
| theme.colors.fontOnFourth | Quaternary text invert color. | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/IBvLVZUFQNe1j4jiFCiimA/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E63F5DC0D38B1CC07D03E780F22D1CF55672C15D3AAD6CCB03A4B5F5164470E6) | #33000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/NknL9nV4TYy8BDulNZRp2w/en-us_image_0000002537924808.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6FB506B3A86958500996D774ABF9E9FB7F1CA75F446866A6DABECC8435447AD7) |
| theme.colors.iconPrimary | Primary icon color. | #e5000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/nea6xUnNStGmCvyV5iaEQw/en-us_image_0000002568764591.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EA5F08065CE4192AEBBF334D9724D14395A87BE4376922F1D15EE1B7A09E755E) | #e5ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/OO_Na-3VQsOvVg_kh_YsMQ/en-us_image_0000002537764866.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=84AC618386F4D84F6DD2EA5F6FD470F39E1983D0A40A32B911CBD7A98C739DA7) |
| theme.colors.iconSecondary | Secondary icon color. | #99000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/NbZHbJLJRBO-y8O8JPKbNw/en-us_image_0000002537924806.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C9F8C01B06D266795B3FCF982D32020A35F5EB2ABDAB6438423268A01D60904D) | #99ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/EftmBtdpRKmKezST1x9Epg/en-us_image_0000002568684583.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8EE8FDB872D1D7CD1BEE91AB15AC37A8BD1E1976967EE06EAFA570BD664FCC26) |
| theme.colors.iconTertiary | Tertiary icon color. | #66000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/oKM2hUY9S1Ozf4vGWcXB1g/en-us_image_0000002568764593.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BDC5033D9596AA249CE487FCD2A9ABE8A40C3E95E4F6BBAA50C4BC26E8C4ECA7) | #66ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ecsvak8TSzOSiZ-O2VJJAA/en-us_image_0000002537764868.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B8E7D679EBE68B89F46EEE10F49EC599445A423CD092212BF133DFE30F3560CE) |
| theme.colors.iconFourth | Quaternary icon color. | #33000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/JuRuU273Slq7sLm2LYuqQg/en-us_image_0000002537924808.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=58A0E46FE2D2E3B56119C3329393E8CE30078EAC3FDDA9AAC7A51991CA91EEAF) | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/S7CN7n-0RTi40DuPlDKclw/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=354CFAFA4991EDC39E7963D67E20EC047B7C9E6C380D9066967D2B216D31D339) |
| theme.colors.iconEmphasize | Emphasis icon color. | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/dBaH_tHDT46lhr3_3tyRag/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=50FF332B0E232FF16C218703507263E3B12D1831E773CCC88D105FB46608D561) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/2-9cOmUvTbqUnb-xFZm80g/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B569225B25085ECF75D29AB30477FF0E1C4E87176E2BFDC690E5B0D0D77AECA9) |
| theme.colors.iconSubEmphasize | Emphasis auxiliary icon color. | #660a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/cCNqrF8iTCisNUAe-BNRoQ/en-us_image_0000002537924810.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF5E889A6C9749E5465F6458A5DF966FF5B764333F6A472E65DA7B37166186E7) | #66317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/UC7fKAUzQmu_4RJcoaFo-g/en-us_image_0000002568684587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6B284B014DCCE6568EC0CCC587E361E8C0636F2D701BE9D868BA0E8C391C182C) |
| theme.colors.iconOnPrimary | Primary icon invert color. | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/WImBrvbYTlens9RHhcA4Wg/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DD6D6BAB8D77764AA0679338CCA6C87AD271ED020335BEFE112FCFE37EDC9CDD) | #ff000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/qKyO68EcRwe4-KesW3vJRQ/en-us_image_0000002537764870.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4D46E0707AE81D315B64146A24C005D1F97BC9CEC141E5B6FC43675DC9E18461) |
| theme.colors.iconOnSecondary | Secondary icon invert color. | #99ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/3rflLTBVS8Gwoqck_XYtIA/en-us_image_0000002568684583.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E291D22ED57F4B54850B9EA35B7359AA241BB080E6F8E98DF7820B87B5E21B88) | #99000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/XQhJixTWTiy6wvgcFsBq6A/en-us_image_0000002537924806.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=87C0B1A9DC695B6D75717D072DF502181A804352CA69DEAB4093D0FC713C74EF) |
| theme.colors.iconOnTertiary | Tertiary icon invert color. | #66ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/V_OLsfgfQoaDJGA-46t1xg/en-us_image_0000002537764868.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=73DD14C5F9B8DB4935C50BEC6DFD7701C905FA39BD42ACB3EEBAD508A379B974) | #66000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/5jaRBeuxTOqrn6BzACDASw/en-us_image_0000002568764593.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B722B4D3F01E59077C35F2903124200E26FF6256BA17E50E9AFFD3C54CD8E47D) |
| theme.colors.iconOnFourth | Quaternary icon invert color. | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/BQFIOAi-TtKHh3dTqse7kw/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9BCC96D61D758BDB63524BC6114933A0F82A571757FE31C4F9D259F294A978D6) | #33000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/gN9iv0hhSUe5kPSoaZHMuA/en-us_image_0000002537924808.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=889CE3DFDDA28B84CBFFD5F11355332FEC242E47EF7ECCE7D561B36A59579785) |
| theme.colors.backgroundPrimary | Primary background color (solid, opaque). | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/otHKIQdoR360svxvWkirsA/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=55667478A23A850BAFBE51417B04889D0550A346F80AEF570C67A763B22403B4) | #ffe5e5e5 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/o2fBz4xvQA68pDttV9nAnw/en-us_image_0000002568764597.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0A35C7BD19761FC85275D495B9CE7432A33AFC8F5FF5EAF8A53EE05274CE046A) |
| theme.colors.backgroundSecondary | Secondary background color (solid, opaque). | #fff1f3f5 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/x3fZScg3QsiqyVsg3KCMwQ/en-us_image_0000002537764872.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF7A25CB58E58883A1E9C52D45966FF12FED380273F87F9D2AE632AA9B7BE5B7) | #ff191a1c | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/VBDmHFgXQXCEg5z6K_E7EA/en-us_image_0000002537924812.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7EA8B5DE436D03A3C5948721CC6EFD5208568DAB9B25F8ABFB4A5048B5B6B0B4) |
| theme.colors.backgroundTertiary | Tertiary background color (solid, opaque). | #ffe5e5ea | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/7xaizmCRQ5iTaZVgpu9n0g/en-us_image_0000002568684589.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AE129A822EFA5AD3D1F8119CF933A2629DC6CCD372D1D024F597ADC15AAA9ECD) | #ff202224 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/jkwhl8XhTT2hg3FraG1Wog/en-us_image_0000002568764599.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4C3C06E23851043CCE80B1217FFBE8D92FA8DF322FEFE1AAFDD81E3BCB583D1E) |
| theme.colors.backgroundFourth | Quaternary background color (solid, opaque). | #ffd1d1d6 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/KTMVLAlyToaVJ4p52WWALA/en-us_image_0000002537764874.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=844A8A24D5050325F4212E6EEE7F88C11B9CA5A8FC33C77B362FAFE3E41C1874) | #ff2e3033 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/p9f6C_KJTC-Qv2RcYSJ6rA/en-us_image_0000002537924814.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B4E572C578C07727EFFF86A2D8F9A24645DA351C489D2ECE00F54C2B188CE4B0) |
| theme.colors.backgroundEmphasize | Emphasis background color (solid, opaque). | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/25vBuv1PT9ewYZgr26Lb-A/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C6CF903AD563C1A49570DF1D455434382973BA2D97EA25D30F0564325C3DE746) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/rOKU5W9UR6-7sxUOqWCAhQ/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A1D1E7308F1EAF58D8D7FAABF90ED3E0D58686ECB8583003E55143579E87E6EB) |
| theme.colors.compForegroundPrimary | Foreground. | #ff000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/fLK-FCOwSq-JYZGlQ1y7Gg/en-us_image_0000002537764870.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8E9343100500B64282562FD858CB5AAE1074F3FA2F1A5C416D7F8CD807BD0186) | #ffe5e5e5 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/XGWYrfkWQ3qXJXHGEL_j7Q/en-us_image_0000002568764597.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F0CCC903E51E6BFFBD45CD07C69AD9158B6AF4D38E6E21DBCE21C02B2E1E3514) |
| theme.colors.compBackgroundPrimary | White background. | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/MC7gxD0TQG2khEEyk6DatQ/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E5ABBC4E229602F709AB492608C81F23553097918A9436316DF1E79502EEFEEA) | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/jNF0Hr5zSK2GHV6wYFyECg/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=70B8A0BB2F002FACD70A670F0FBEEB470F4B25ECB7D9625569999C0C06F78F6E) |
| theme.colors.compBackgroundPrimaryTran | White transparent background. | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/vqiOlmKYSFaEUBWD5aIWTQ/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8848F4ED28EDD9E46BAAD68FF68A745993D016ADF61C07A74C17081086B25920) | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/n9t4Xnb4T6eBoDsWWGFdJg/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A048D094A4357FA86762552840FA7E8E64922E16A0C0129087965A819ACA9748) |
| theme.colors.compBackgroundPrimaryContrary | Always-on background. | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/celcigsBSPaC4RO36-KfFA/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=40D4BB40DBEE433941852875C104DF5160C4E136113CC920A21822BC7B78D1EA) | #ffe5e5e5 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/5n5-WmJYQa-WhX1Rk7PH-Q/en-us_image_0000002568764597.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9237DF7431311E6D4D25DA26762B1CCD5CFF5E0E8BF9963307C58F6E7E6F3CC7) |
| theme.colors.compBackgroundGray | Gray background. | #fff1f3f5 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/2qNHqdNaR3GBCT0cwyDIWg/en-us_image_0000002537764872.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=98C60DD15834DE9B27B1330E206CE82B25C45CFF8924A9E4C9A198A12BE29D8F) | #ffe5e5ea | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/GhcTSF5GT3ua2MqSX0s1zw/en-us_image_0000002568684589.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=87434889F85DEB87632B881EB950DC6886F37FB9D1955E5D2256FF13CD4CBEBD) |
| theme.colors.compBackgroundSecondary | Secondary background. | #19000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/EIqNeR5VTIiL8PMR7rKJlA/en-us_image_0000002568684591.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=526CEBD4E88F53F3CEA0F7D21C21591C3C3ADF3FA498A0FED01EDA83287A78B0) | #19ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/hcNCTOTWTa2WOeT35rqy9Q/en-us_image_0000002568764601.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EFC81FB371F27FA11B299CDEEE132444B032F5A925AEC3E7C9C3A1DC1CBCCBCD) |
| theme.colors.compBackgroundTertiary | Tertiary background. | #0c000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/TubsrFuXSy-cmVaSdWSTzQ/en-us_image_0000002537764876.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D9C21DDEB7D39B88675B25CB467972BFE32256BD3A3175EBB04B3760EA1989DC) | #0cffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/C_Eyx6yQRRCSb22C94fPsQ/en-us_image_0000002537924816.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=456785FB1D9A6BCBE201AE15BFE6714D7E7FF69E1A2B78DCAF6A7262AC0B9211) |
| theme.colors.compBackgroundEmphasize | Emphasis background. | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/LUfL0oXYSb6e3HJTQgtWpQ/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D3B5B82BA7E0CF6F512653B2C7919EB69313F5A9B6D8F270673BCD04CFE6A28D) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/1ERSFtOST8Wc33B8YXboJg/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=28201904A1B82093D7884BBDAAF689153BFF778E2F8F0655D2C741088380831E) |
| theme.colors.compBackgroundNeutral | Black, neutral, emphasis background. | #ff000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/4sgaKdC7TeCGTF949uODUA/en-us_image_0000002537764870.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0548A0BCFE563A13125C9E94EA541AB76BA97C734EB7916F7041D34FC53280EA) | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/DT_9fQMTTcujg0kc9to3cQ/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=37B60589443EFD4CEAE8A0929429EDFDD2C8C9621B638BC7D88E8356DEE13BBA) |
| theme.colors.compEmphasizeSecondary | 20% emphasis background. | #330a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/3321-g8XRLyIls1Z6I1Dfg/en-us_image_0000002568684593.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5F2952B9A751845F8D4A2E04D12EAE1AB10B4BCAA5CA381C2A86C0FF59D5F25C) | #33317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/u01i-S6ZTSi0BSuygJoUDQ/en-us_image_0000002568764603.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B58A981A7B8F87CA6CAC51CBB9C9211063D4F24D75632928B7C0369FBA92F077) |
| theme.colors.compEmphasizeTertiary | 10% emphasis background. | #190a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/jb5jqLthQIq_btNe3dTbPg/en-us_image_0000002537764878.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FC4C2164937F71B804DF6C0128180E5D656530A1D9D71887F9668433F9939BFF) | #19317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/GDM_M7e9SeaPFkcOlgR4-Q/en-us_image_0000002537924818.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=559AADDF926A4A9058BD5FE0D9387F9E8351C89D8F61F584C5DDDE8DFC1E7D76) |
| theme.colors.compDivider | Divider color. | #33000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/n8wEi3F3Q1CLg5EdJxQYGg/en-us_image_0000002537924808.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E558EB0093EFD3D8B545D1DCD330738FA5D9F7A0FCF70D965F82C2C05B2E5FC1) | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/VnFyq5q9R9mdRSnziGGDqw/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6C4369ECB683AD9560BA9C3DAE47C8830A5159158CB9ED5BC9238CF7C621A26B) |
| theme.colors.compCommonContrary | Common invert color. | #ffffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/t37LKxbQQrWZ5pmqPraVoA/en-us_image_0000002568764595.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EB6C76D72CE8BB9E0AE67040BEE17494CAC492564B7A2CF94AB27EDA8E275C09) | #ff000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/Xd9YLFFvRSi4G-Xu0ygtLA/en-us_image_0000002537764870.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=828EC56537D7A8091C329F498D1A1C7CDD9DDEDB5530846BA3A8BB0B5A8C6372) |
| theme.colors.compBackgroundFocus | Background color in the focused state. | #fff1f3f5 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/k6co37QCQuGrwNAsp7epBg/en-us_image_0000002537764872.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BC5C4726E603B263CBB82C364111226676ADD58D0BCC2B003CAF2BA51482ADF3) | #ff000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/7wo30X2KRMeCYRGfB5IL6A/en-us_image_0000002537764872.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=763D869E70B15427989B6A844DE9901A9F4D3D337BFEDBEC8193DA0A7A81C7B0) |
| theme.colors.compFocusedPrimary | Primary inverted color in the focused state. | #e5000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/MN57AH9XSuW0tz09k9LksQ/en-us_image_0000002568764591.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D46E03F9B7F5256D7761BB19920EBAC98A7425DF117BBE9BDDBE97849E6FF818) | #e5ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/4P_imgIPTVClBtoMAnrULw/en-us_image_0000002537764866.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1C93854E1A3D53F0AE684DAB0B517CEA7F530DDA2EAFDEC12811D86E91A7B2CB) |
| theme.colors.compFocusedSecondary | Secondary inverted color in the focused state. | #99000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/4PaAxtbESB2RbaxphoFW0Q/en-us_image_0000002537924806.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=542D5FA70D1A2A42E076A9FCBB902812A690BF7DD2F5331C5498E7DE69DDC8E7) | #99ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/XsBB2McHQre7d1PBz-LAlg/en-us_image_0000002568684583.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0262D692F18AC48CC0CD84FCCF8018A5A81EE9CF4C93208E769785329A31C1A1) |
| theme.colors.compFocusedTertiary | Tertiary inverted color in the focused state. | #66000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/ZNII0ih0RSOMg7sKkB0yZA/en-us_image_0000002568764593.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1AC7883616B471ADCF17143D528D51B874C12DE0DB254674826DE82655CD3C7A) | #66ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/numMA0bUTYWzFX9yZxzO_Q/en-us_image_0000002537764868.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6F9E459EF09B57648BA2BD1932CDD183F63C057D22CD8333C1662A8939D42304) |
| theme.colors.interactiveHover | Common interactive color for the hover state. | #0c000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/G_c7OWLhSfCDmTDm8RF5yQ/en-us_image_0000002537764876.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F3EFC9A31D285BFD340CE0E952EFDE1E126919473425E3E58266121CF0E2101E) | #0cffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/Vy1y5Dn_S4GF4mAoM2o93w/en-us_image_0000002537924816.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E44F191F4C09B3FA12AF0FF0DFA18C0DBBCDD4146A39FD44A2A61DB6F930D2B8) |
| theme.colors.interactivePressed | Common interactive color for the pressed state. | #19000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/C55Pd2reSkGf3lj8PhVhiA/en-us_image_0000002568684591.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=188E9C7D4BCE0F1AAB65FFF205FDE7B5F3162422C691542B5B8A1C1312D784D3) | #19ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/1AwUMnKDSKeo2oOnQqFVrg/en-us_image_0000002568764601.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=38DA3ACB9F0347B6C5E41289811C83850FE5C585337B548F10D8ABF3479B7F99) |
| theme.colors.interactiveFocus | Common interactive color for the focused state. | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/mLo7B1BfS_qBK6PLtjdNrA/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=07A0C34FD4F2446D7F8EF751AEE182E30256702E0CE0428C87E797CD3C710DD4) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/UzXGBwRMQ6WUMfh-KUnmwQ/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2AC847C98AA01650E6AC9245A4AB94C1B7D9D0A43BD6DC24E5BF3FD5D6BEFAB7) |
| theme.colors.interactiveActive | Common interactive color for the active state. | #ff0a59f7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/3l0wmr_XS8696HAW66BvlA/en-us_image_0000002568764587.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B845321FC7C50511CED4945D099A3A32F5945917AEECBA104EEE2345DA7FEF02) | #ff317af7 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/1ZQhgue6TPaYJ59JXBfu0w/en-us_image_0000002537764862.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CE7920C2EF73BAB03296C9A5A649D694D31C472672AE7CA0A7C0E099FE10BBB5) |
| theme.colors.interactiveSelect | Common interactive color for the selected state. | #33000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/IJtXzoV5SPGO_Xz4LAu0-A/en-us_image_0000002537924808.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=931A1B63510434852230DD3AF987241E54A5550A09E273D81F32D56BA601C1AA) | #33ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/-zmwd75jT72mlG9rjbIsVw/en-us_image_0000002568684585.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F35DB54CCA725D38BA67786390E9AF589352F9835AE5BB64ACAFE42E67696F0F) |
| theme.colors.interactiveClick | Common interactive color for the clicked state. | #19000000 | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/G5NrlErjQVam8sZIC-wsmw/en-us_image_0000002568684591.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D813FE1668C7AA7CF8F3420BFBF3AD3634E132B429BB5C7C4569EB31D02EBDEE) | #19ffffff | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/zLJKQACwRy-yD_TU32_uaQ/en-us_image_0000002568764601.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC6EEDA27DCE4A86A1AA6F1518C6DBAC10C69DA85EC7502A9C543823AF0BA1AA) |

For details about the components that can be affected by each token color value, see [Colors](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-theme#colors).
