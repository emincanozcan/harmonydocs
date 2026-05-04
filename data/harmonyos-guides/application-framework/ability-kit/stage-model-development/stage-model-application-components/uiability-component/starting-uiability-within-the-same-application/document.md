# Starting UIAbility Within the Same Application

[UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) is the minimum unit that can be scheduled by the system. Redirection between functional modules in a device involves starting of specific UIAbility components, which belong to the same or a different application (for example, starting the UIAbility of a third-party payment application).

This topic describes how to start the UIAbility component that belongs to the same application. For details about component redirection between applications, see [Application Redirection](../../../inter-application-redirection/overview-of-application-redirection/document.md).

-   [Starting UIAbility in the Same Application](#starting-uiability-in-the-same-application)
-   [Starting UIAbility in the Same Application and Obtaining the Return Result](#starting-uiability-in-the-same-application-and-obtaining-the-return-result)
-   [Starting a Specified Page of UIAbility](#starting-a-specified-page-of-uiability)

#### Starting UIAbility in the Same Application

This scenario is possible when an application contains multiple [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) components. For example, in a payment application, you may need to start the payment UIAbility from the entry UIAbility.

Assume that your application has two UIAbility components: EntryAbility and FuncAbility, either in the same module or different modules. To start FuncAbility from EntryAbility, proceed as follows:

1.  In EntryAbility, call [startAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) and pass the [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) parameter to start the UIAbility instance. In the **want** parameter, **bundleName** indicates the bundle name of the application to start; **abilityName** indicates the name of the UIAbility to start; **moduleName** is required only when the target UIAbility belongs to a different module from EntryAbility; **parameters** is used to carry custom information. For details about how to obtain the context in the example, see [Obtaining the Context of UIAbility](../uiability-usage/document.md#obtaining-the-context-of-uiability).
    
    import { common, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[MainPage\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct MainPage {
      private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    
      build() {
        Column() {
          List({ initialIndex: 0, space: 8 }) {
            ListItem() {
              Row() {
                // ···
              }
              .onClick(() => {
                // Context is a member of the ability object and is required for invoking inside a non-ability object.
                // Pass in the Context object.
                let wantInfo: Want = {
                  deviceId: '', // An empty deviceId indicates the local device.
                  bundleName: 'com.samples.uiabilityinteraction',
                  moduleName: 'entry', // moduleName is optional.
                  abilityName: 'FuncAbilityA',
                  parameters: {
                    // Custom information.
                    // The value of app.string.main\_page\_return\_info in the resource file is 'From EntryAbility MainPage'.
                   info: $r('app.string.main\_page\_return\_info')
                  },
                };
                // context is the UIAbilityContext of the initiator UIAbility.
                this.context.startAbility(wantInfo).then(() => {
                  hilog.info(DOMAIN\_NUMBER, TAG, 'startAbility success.');
                }).catch((error: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG, 'startAbility failed.');
                });
              })
            }
            // ···
          }
        // ···
        }
        // ···
      }
    }
    
2.  In FuncAbility, use [onCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) or [onNewWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant) to receive the parameters passed in by EntryAbility.
    
    import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
    // ···
    
    export default class FuncAbilityA extends UIAbility {
      onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
        // Receive the parameters passed by the initiator UIAbility.
        let funcAbilityWant = want;
        let info = funcAbilityWant?.parameters?.info;
        // ···
      }
    
    // ···
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/qUzQZTdoTwGp5DHjtLlkkQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C28891DB993EDAD60CE487F5196E26F9962D067AA48B13CDE0D2EE4438E54C0F)
    
    In FuncAbility started, you can obtain the PID and bundle name of the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) through **parameters** in the passed [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) parameter.
    
3.  To stop the [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instance after the FuncAbility service is not needed, call [terminateSelf()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#terminateself) in FuncAbility.
    
    import { common } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = '\[FuncAbilityAPage\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct FuncAbilityAPage {
    
      build() {
        Column() {
          // The value of app.string.Stop\_AbilityA in the resource file is 'StopFuncAbilityA'.
          Button($r('app.string.Stop\_AbilityA'))
            .onClick(() => {
              let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
              // context is the UIAbilityContext of the UIAbility instance to stop.
              context.terminateSelf((err) => {
                if (err.code) {
                  hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to terminate self. Code is ${err.code}, message is ${err.message}\`);
                  return;
                }
              });
            })
            // ···
        }
        // ···
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/6PtXcUTwTc62I6Q0e_9Qrg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4760F3A9A1E07C9F81CB8DCFD5F037FE6D7495BF20ADD5B2B5926D66FF6E8C36)
    
    When **terminateSelf()** is called to stop the UIAbility instance, the snapshot of the instance is retained by default. That is, the mission corresponding to the instance is still displayed in the recent task list. If you do not want to retain the snapshot, set **removeMissionAfterTerminate** under the [abilities](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#abilities) tag to **true** in the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) of the corresponding UIAbility.
    
4.  To stop all [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) instances of the application, call [killAllProcesses()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-applicationcontext#applicationcontextkillallprocesses) of [ApplicationContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-applicationcontext).
    

#### Starting UIAbility in the Same Application and Obtaining the Return Result

When starting FuncAbility from EntryAbility, you may want the result to be returned after the FuncAbility service is finished. For example, after the sign-in operation is finished in the sign-in [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) of your application, you want the sign-in result to be returned to the entry UIAbility.

1.  In EntryAbility, call [startAbilityForResult()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startabilityforresult-2) to start FuncAbility. Use **data** in the asynchronous callback to receive information returned after FuncAbility stops itself. For details about how to obtain the context in the example, see [Obtaining the Context of UIAbility](../uiability-usage/document.md#obtaining-the-context-of-uiability).
    
    import { common, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[MainPage\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct MainPage {
      private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    
      build() {
        Column() {
          List({ initialIndex: 0, space: 8 }) {
    
            // ···
    
            ListItem() {
              Row() {
                // ···
              }
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                const RESULT\_CODE: number = 1001;
                let want: Want = {
                  deviceId: '', // An empty deviceId indicates the local device.
                  bundleName: 'com.samples.uiabilityinteraction',
                  moduleName: 'entry', // moduleName is optional.
                  abilityName: 'FuncAbilityA',
                  parameters: {
                    // Custom information.
                    // The value of app.string.main\_page\_return\_info in the resource file is 'From EntryAbility MainPage'.
                    info: $r('app.string.main\_page\_return\_info')
                  }
                };
                context.startAbilityForResult(want).then((data) => {
                  if (data?.resultCode === RESULT\_CODE) {
                    // Parse the information returned by the target UIAbility.
                    let info = data.want?.parameters?.info;
                    hilog.info(DOMAIN\_NUMBER, TAG, JSON.stringify(info) ?? '');
                    if (info !== null) {
                      this.getUIContext().getPromptAction().showToast({
                        message: JSON.stringify(info)
                      });
                    }
                  }
                  hilog.info(DOMAIN\_NUMBER, TAG, JSON.stringify(data.resultCode) ?? '');
                }).catch((err: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to start ability for result. Code is ${err.code}, message is ${err.message}\`);
                });
              })
            }
    
            // ···
          }
        // ···
        }
        // ···
      }
    }
    
2.  Call [terminateSelfWithResult()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#terminateselfwithresult) to stop FuncAbility. Use the input parameter [abilityResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-abilityresult) to carry the information that FuncAbility needs to return to EntryAbility.
    
    import { common } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = '\[FuncAbilityAPage\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct FuncAbilityAPage {
    
      build() {
        Column() {
        // ···
    
          List({ initialIndex: 0 }) {
            ListItem() {
              Row() {
                // ···
              }
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                const RESULT\_CODE: number = 1001; // Result returned by FuncAbilityA.
                let abilityResult: common.AbilityResult = {
                  resultCode: RESULT\_CODE,
                  want: {
                    bundleName: 'com.samples.uiabilityinteraction',
                    moduleName: 'entry', // moduleName is optional.
                    abilityName: 'FuncAbilityA',
                    parameters: {
                      // The value of app.string.ability\_return\_info in the resource file is 'From FuncAbility Index page'.
                      info: $r('app.string.ability\_return\_info')
                    },
                  },
                };
                context.terminateSelfWithResult(abilityResult, (err) => {
                  if (err.code) {
                    hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to terminate self with result. Code is ${err.code}, message is ${err.message}\`);
                    return;
                  }
                });
              })
            }
          }
        // ···
        }
        // ···
      }
    }
    
3.  After FuncAbility stops itself, EntryAbility uses [startAbilityForResult()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startabilityforresult-2) to receive the information returned by FuncAbility. The value of **RESULT\_CODE** must be the same as that specified in the preceding step.
    
    import { common, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[MainPage\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct MainPage {
      private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    
      build() {
        Column() {
          List({ initialIndex: 0, space: 8 }) {
    
            // ···
    
            ListItem() {
              Row() {
                // ···
              }
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                const RESULT\_CODE: number = 1001;
                let want: Want = {
                  deviceId: '', // An empty deviceId indicates the local device.
                  bundleName: 'com.samples.uiabilityinteraction',
                  moduleName: 'entry', // moduleName is optional.
                  abilityName: 'FuncAbilityA',
                  parameters: {
                    // Custom information.
                    // The value of app.string.main\_page\_return\_info in the resource file is 'From EntryAbility MainPage'.
                    info: $r('app.string.main\_page\_return\_info')
                  }
                };
                context.startAbilityForResult(want).then((data) => {
                  if (data?.resultCode === RESULT\_CODE) {
                    // Parse the information returned by the target UIAbility.
                    let info = data.want?.parameters?.info;
                    hilog.info(DOMAIN\_NUMBER, TAG, JSON.stringify(info) ?? '');
                    if (info !== null) {
                      this.getUIContext().getPromptAction().showToast({
                        message: JSON.stringify(info)
                      });
                    }
                  }
                  hilog.info(DOMAIN\_NUMBER, TAG, JSON.stringify(data.resultCode) ?? '');
                }).catch((err: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to start ability for result. Code is ${err.code}, message is ${err.message}\`);
                });
              })
            }
    
            // ···
          }
        // ···
        }
        // ···
      }
    }
    

#### Starting a Specified Page of UIAbility

## Overview

A [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) component can have multiple pages that each display in specific scenarios.

A UIAbility component can be started in two modes:

-   Cold start: The UIAbility instance is totally closed before being started. This requires that the code and resources of the UIAbility instance be completely loaded and initialized.
-   Hot start: The UIAbility instance has been started, running in the foreground, and then switched to the background before being started again. In this case, the status of the UIAbility instance can be quickly restored.

This section describes how to start a specified page in both modes: [cold start](#cold-starting-uiability) and [hot start](#hot-starting-uiability). Before starting a specified page, you will learn how to specify a startup page on the initiator UIAbility.

## Specifying a Startup Page

When the initiator [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) starts another UIAbility, it usually needs to redirect to a specified page of the target UIAbility. For example, with FuncAbility, which contains two pages, starting FuncAbility means to redirect to either of the pages: Index (corresponding to the home page) and Second (corresponding to feature A page). You can configure the specified page URL in the want parameter by adding a custom parameter to parameters in [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want). For details about how to obtain the context in the example, see [Obtaining the Context of UIAbility](../uiability-usage/document.md#obtaining-the-context-of-uiability).

import { common, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

const TAG: string = '\[MainPage\]';
const DOMAIN\_NUMBER: number = 0xFF00;

@Entry
@Component
struct MainPage {
  private context = this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      List({ initialIndex: 0, space: 8 }) {

        // ···

        ListItem() {
          Row() {
            // ···
          }
          .onClick(() => {
            let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
            let want: Want = {
              deviceId: '', // An empty deviceId indicates the local device.
              bundleName: 'com.samples.uiabilityinteraction',
              moduleName: 'entry', // moduleName is optional.
              abilityName: 'ColdStartAbility',
              parameters: { // Custom parameter used to pass the page information.
                router: 'funcA'
              }
            };
            // context is the UIAbilityContext of the initiator UIAbility.
            context.startAbility(want).then(() => {
              hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in starting ability.');
            }).catch((err: BusinessError) => {
              hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to start ability. Code is ${err.code}, message is ${err.message}\`);
            });
          })
        }

        // ···
      }
    // ···
    }
    // ···
  }
}

## Cold Starting UIAbility

In cold start mode, obtain the parameters from the initiator [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) through the [onCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) callback of the target UIAbility. Then, in the [onWindowStageCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) callback of the target UIAbility, parse the [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) parameter passed by the EntryAbility to obtain the URL of the page to be loaded, and pass the URL to the [windowStage.loadContent()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#loadcontent9) method.

import { AbilityConstant, Want, UIAbility } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window, UIContext } from '@kit.ArkUI';

const DOMAIN\_NUMBER: number = 0xFF00;
const TAG: string = '\[ColdStartAbility\]';

export default class ColdStartAbility extends UIAbility {
  private funcAbilityWant: Want | undefined = undefined;
  private uiContext: UIContext | undefined = undefined;

  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // Receive the parameters passed by the initiator UIAbility.
    this.funcAbilityWant = want;
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Main window is created. Set a main page for this UIAbility.
    hilog.info(DOMAIN\_NUMBER, TAG, '%{public}s', 'Ability onWindowStageCreate');
    // Main window is created. Set a main page for this UIAbility.
    let url = 'pages/Index';
    if (this.funcAbilityWant?.parameters?.router && this.funcAbilityWant.parameters.router === 'funcA') {
      url = 'pages/ColdPage';
    }
    windowStage.loadContent(url, (err, data) => {
    // ···
    });
  }
}

## Hot Starting UIAbility

If the target [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) has been started, the initialization logic is not executed again. Instead, the [onNewWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant) lifecycle callback is directly triggered. To implement redirection, parse the required parameters in **onNewWant()**.

An example scenario is as follows:

1.  A user opens the SMS application. The UIAbility instance of the SMS application is started, and the home page of the application is displayed.
2.  The user returns to the home screen, and the SMS application switches to the background.
3.  The user opens the Contacts application and finds a contact.
4.  The user touches the SMS button next to the contact. The UIAbility instance of the SMS application is restarted.
5.  Since the UIAbility instance of the SMS application has been started, the onNewWant() callback of the UIAbility is triggered, and the initialization logic such as [onCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#oncreate) and [onWindowStageCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) is skipped.

**Figure 1** Hot starting the target UIAbility

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/HAd9NDpBTZ2Bd7VjwfDfCQ/en-us_image_0000002568764073.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=31C0336B9F3FC6FD59743A5FBDDCD5189A1E2280CEE6DA77F44952E1BD770635)

The development procedure is as follows:

1.  When the UIAbility instance of the SMS application is cold started, call [getUIContext()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#getuicontext10) in the [onWindowStageCreate()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onwindowstagecreate) lifecycle callback to obtain the [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext).
    
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { Want, UIAbility } from '@kit.AbilityKit';
    import { window, UIContext } from '@kit.ArkUI';
    const DOMAIN\_NUMBER: number = 0xFF00;
    const TAG: string = '\[HotStartAbility\]';
    
    export default class HotStartAbility extends UIAbility {
      private funcAbilityWant: Want | undefined = undefined;
      private uiContext: UIContext | undefined = undefined;
     // ···
     
      onWindowStageCreate(windowStage: window.WindowStage): void {
        // Main window is created. Set a main page for this UIAbility.
        hilog.info(DOMAIN\_NUMBER, TAG, '%{public}s', 'Ability onWindowStageCreate');
        let url = 'pages/Index';
        windowStage.loadContent(url, (err, data) => {
          if (err.code) {
            return;
          }
    
          let windowClass: window.Window;
          windowStage.getMainWindow((err, data) => {
            if (err.code) {
              hilog.error(DOMAIN\_NUMBER, TAG, \`Failed to obtain the main window. Code is ${err.code}, message is ${err.message}\`);
              return;
            }
            windowClass = data;
            this.uiContext = windowClass.getUIContext();
          });
          hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
        });
      }
    
    // ···
    }
    
2.  In the [onNewWant()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability#onnewwant) callback of the UIAbility instance of the SMS application, set the value of the global variable **nameForNavi** through AppStorage, and perform the specified page navigation. When the UIAbility instance of the SMS application is started again, the specified page of the UIAbility instance of the SMS application is displayed.
    
    1.  Import the required modules, and set the global variable **nameForNavi** in the **onNewWant()** lifecycle callback.
        
        import { hilog } from '@kit.PerformanceAnalysisKit';
        import { Want, UIAbility, AbilityConstant } from '@kit.AbilityKit';
        // ···
        const DOMAIN\_NUMBER: number = 0xFF00;
        const TAG: string = '\[HotStartAbility\]';
        
        export default class HotStartAbility extends UIAbility {
        // ···
        
          onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
            hilog.info(DOMAIN\_NUMBER, TAG, '%{public}s', 'onNewWant');
            AppStorage.setOrCreate<string>('nameForNavi', 'pageOne');
          }
        }
        
    2.  When the Index page is displayed, trigger the **onPageShow** callback to obtain the value of **nameForNavi**, and execute the page navigation.
        
        @Entry
        @Component
        struct Index {
          @State message: string = 'Index';
          pathStack: NavPathStack = new NavPathStack();
        
          onPageShow(): void {
            let somePage = AppStorage.get<string>('nameForNavi')
            if (somePage) {
              this.pathStack.pushPath({ name: somePage }, false);
              AppStorage.delete('nameForNavi');
            }
          }
        
          build() {
            Navigation(this.pathStack) {
              Text(this.message)
                .id('Index')
                .fontSize($r('app.float.page\_text\_font\_size'))
                .fontWeight(FontWeight.Bold)
                .alignRules({
                  center: { anchor: '\_\_container\_\_', align: VerticalAlign.Center },
                  middle: { anchor: '\_\_container\_\_', align: HorizontalAlign.Center }
                })
            }
            .mode(NavigationMode.Stack)
            .height('100%')
            .width('100%')
            .margin({top:250})
          }
        }
        
    3.  Implement the **Navigation** subpage.
        
        @Builder
        export function PageOneBuilder() {
          PageOne();
        }
        
        @Component
        export struct PageOne {
          @State message: string = 'PageOne';
          pathStack: NavPathStack = new NavPathStack();
        
          build() {
            NavDestination() {
              Text(this.message)
                .id('PageOne')
                .fontSize($r('app.float.page\_text\_font\_size'))
                .fontWeight(FontWeight.Bold)
                .alignRules({
                  center: { anchor: '\_\_container\_\_', align: VerticalAlign.Center },
                  middle: { anchor: '\_\_container\_\_', align: HorizontalAlign.Center }
                })
            }
            .onReady((context: NavDestinationContext) => {
              this.pathStack = context.pathStack;
            })
            .height('100%')
            .width('100%')
            .margin({top:250})
          }
        }
        
    4.  Configure subpages in the system configuration file **route\_map.json**. For details, see [System Routing Table](../../../../../arkui/ui-development-arkts-based-declarative-development-paradigm/setting-component-navigation-and-page-routing/component-navigation-recommended/document.md#system-routing-table).
        
        // route\_map.json
        {
          "routerMap": \[
            {
              "name": "pageOne",
              "pageSourceFile": "src/main/ets/pages/PageOne.ets",
              "buildFunction": "PageOneBuilder",
              "data": {
                "description": "this is pageOne"
              }
            }
          \]
        }
        
    5.  Configure **routerMap** in the [module.json5](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#routermap) file.
        
        {
          "module": {
            // ···
            "routerMap": "$profile:router\_map",
            // ···
          }
        }
        

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/0-SlgVC3QBuQdsarzAkYag/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F18980E45BCC040055CAFFD551F1D585FE43049E9AA731B545DD2C908A31B8FF)

When the [launch type of the target UIAbility](../uiability-launch-type/document.md) is set to **multiton**, a new instance is created each time the target UIAbility is started. In this case, the **onNewWant()** callback will not be invoked.
