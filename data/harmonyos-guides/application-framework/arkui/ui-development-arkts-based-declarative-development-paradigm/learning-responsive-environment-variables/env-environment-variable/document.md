# @Env: Environment Variable

In multi-device development scenarios, you can use the [@Env](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-env-system-property) decorator to listen for changes of system environment variables and determine the scenario based on the system environment variables, reducing the adaptation logic and repeated development between different devices.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/xFox9oPQT8ClaQHhTjhjVg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5C155E20F34A0ECE1BE63EDF0DA18CD89053EA555555A3BFF883D5B7DEC5CF0A)

Since API version 22, @Env can be used in [@Component](../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#component) and [@ComponentV2](../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#componentv2).

This decorator can be used in atomic services since API version 22.

#### Overview

@Env is a decorator for environment variables in the reactive system. It provides the following functionalities:

-   Reads the environment variable information based on the input parameter. Currently, only [SystemProperties.BREAK\_POINT](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-env-system-property#systemproperties) is supported, which is used to obtain the breakpoint value corresponding to different width and height thresholds of a [window](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window). For details, see [Supported Parameters](#supported-parameters).
-   When the system environment variable changes, the @Env-decorated variable is updated and the component associated with @Env is refreshed, implementing synchronous update of the UI content.
-   You are not allowed to initialize the variables decorated by @Env. @Env returns an instance of an observable environment variable class decorated by [@ObservedV2](../../ui-paradigm-state-management/state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md), whose attributes are in turn decorated by [@Trace](../../ui-paradigm-state-management/state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md). To listen for the change of an environment variable, use [addMonitor](../../ui-paradigm-state-management/auxiliary-apis/addmonitor-and-clearmonitor-apis-dynamically-adding-and-removing-listeners/document.md). For details, see [Using @Env in @ComponentV2](#using-env-in-componentv2).

#### Supported Parameters

For details about the parameters supported by @Env, see [SystemProperties](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-env-system-property#systemproperties).

#### @Env and Environment Capability Comparison

@Env and [Environment](../../ui-paradigm-state-management/state-management-v1/application-state-management/environment-querying-the-device-environment/document.md) are related to system environment variables, but their capabilities are different. For details, see the following table.

| Capability | @Env | Environment |
| :-- | :-- | :-- |
| Supported since | API version 22 | API version 7 |
| Supported parameters | Only **SystemProperties.BREAK\_POINT** is supported. | **languageCode** and so on. For details, see [Environment Built-in Parameters](../../ui-paradigm-state-management/state-management-v1/application-state-management/environment-querying-the-device-environment/document.md#environment-built-in-parameters). |
| Usage | @Env is a decorator that can be declared in @Component or @ComponentV2 to obtain the environment variables of the corresponding parameters. | Obtains the environment variables of the current application through APIs such as [envProp](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-state-management#envprop10) and saves them to [AppStorage](../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md). You can access the values of system environment variables through **AppStorage** APIs. For details, see [Accessing Environment Parameters from the UI](../../ui-paradigm-state-management/state-management-v1/application-state-management/environment-querying-the-device-environment/document.md#accessing-environment-parameters-from-the-ui). |
| Responsive capability supported | Yes. When the system environment variable changes, the environment variable decorated by @Env is notified of the change and the component associated with @Env is notified to refresh. | No. When the system environment variable changes, **Environment** is not notified of the change. |

#### Constraints

-   @Env can be used only in @Component and @ComponentV2. Otherwise, a compile-time error is reported. If you bypass the compilation check, a runtime error is thrown.
    
    import { uiObserver } from '@kit.ArkUI';
    
    class Info {
      @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage. A compile-time error is reported.
    }
    
    @Entry
    @Component
    struct Index {
      @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
    
      build() {
      }
    }
    
-   The variable decorated by @Env is read-only and cannot be initialized or assigned a value. Otherwise, a compile-time error is reported. If you bypass the compilation check, a runtime error is thrown.
    
    import { uiObserver } from '@kit.ArkUI';
    
    @Entry
    @Component
    struct Index {
      @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo =
        new uiObserver.WindowSizeLayoutBreakpointInfo(); // Incorrect usage. Compile-time error occurs.
    
      build() {
        Column() {
          Text(\`breakpoint height ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
          Text(\`breakpoint width ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
          Button('change breakpoint').onClick(() => {
            this.breakpoint = new uiObserver.WindowSizeLayoutBreakpointInfo(); // Incorrect usage. Compile-time error occurs.
          })
        }
      }
    }
    
-   Currently, @Env supports only the **SystemProperties.BREAK\_POINT** parameter. If an unsupported parameter is used, a compile-time error is reported.
    
    import { uiObserver } from '@kit.ArkUI';
    
    @Entry
    @Component
    struct Index {
      @Env(SystemProperties.BREAK\_POINT) breakpoint1: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
      @Env('unsupported\_key') breakpoint2: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage. @Env is an invalid input parameter, and a compile-time error is reported.
    
      build() {
        Text(\`breakpoint2 width: ${this.breakpoint2.widthBreakpoint} height: ${this.breakpoint2.heightBreakpoint}\`)
      }
    }
    
-   The variable decorated by @Env can only be of the **uiObserver.WindowSizeLayoutBreakpointInfo** type. Currently, @Env supports only the **SystemProperties.BREAK\_POINT** parameter. Therefore, the decoration type of @Env can only be **uiObserver.WindowSizeLayoutBreakpointInfo**. Otherwise, a compile-time error is reported.
    
    import { uiObserver } from '@kit.ArkUI';
    
    @Entry
    @Component
    struct Index {
      @Env(SystemProperties.BREAK\_POINT) breakpoint1: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
      @Env(SystemProperties.BREAK\_POINT) breakpoint2: string; // Incorrect usage. @Env supports only the WindowSizeLayoutBreakpointInfo type.
    
      build() {
      }
    }
    
-   Avoid using @Env together with other V1 and V2 state variable decorators or @Require. Otherwise, a compile-time error occurs.
    
    @Env(SystemProperties.BREAK\_POINT) breakpoint1: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
    @State @Env(SystemProperties.BREAK\_POINT) breakpoint2: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage. A compile-time error is reported.
    @Require @Env(SystemProperties.BREAK\_POINT) breakpoint3: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage. A compile-time error is reported.
    @Local @Env(SystemProperties.BREAK\_POINT) breakpoint4: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage. A compile-time error is reported.
    
-   The rules for passing the @Env decorated variables between @Component and @ComponentV2 are as follows:
    
    -   The @Env decorated variables can only be used to initialize the @Param decorated variable in @ComponentV2. Otherwise, a compile-time error is reported.
    -   The @Env decorated variables can only be used to initialize common variables in @Component. Otherwise, a compile-time error is reported. Note that switching the window through [BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode) will cause @Env to update the environment variable instance based on the new window. In the window switching scenario, you are not advised to use the @Env variable to initialize the common variables of the child component. Otherwise, @Env cannot notify the common variables to trigger the associated UI component refresh. For details, see [Switching Windows Through BuilderNode](#switching-windows-through-buildernode).
    
    import { uiObserver } from '@kit.ArkUI';
    
    @Entry
    @Component
    struct Index {
      @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
    
      build() {
        Column() {
          CompV2({ breakpoint: this.breakpoint }) // Correct usage.
          Comp({ breakpoint: this.breakpoint }) // Correct usage.
    
          CompV2Invalid({ breakpoint: this.breakpoint }) // Incorrect usage. The variable decorated by @Env can only initialize the @Param variables of V2.
          CompInvalid({ breakpoint: this.breakpoint }) // Incorrect usage. The variable decorated by @Env can only initialize common variables of V1.
        }
      }
    }
    
    @ComponentV2
    struct CompV2 {
      @Require @Param breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
    
      build() {
      }
    }
    
    @ComponentV2
    struct CompV2Invalid {
      @Require breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage.
    
      build() {
      }
    }
    
    @Component
    struct Comp {
      @Require breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Correct usage.
    
      build() {
      }
    }
    
    @Component
    struct CompInvalid {
      @ObjectLink breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo; // Incorrect usage.
    
      build() {
      }
    }
    

#### @Env Initialization Process

@Env variables cannot be initialized by developers. Their values are automatically provided by the framework based on the environment variables of the current window. When the @Env variables are read for the first time, initialization is triggered. The initialization of @Env variables complies with the following process:

1.  Search for an existing instance in the parent component.
    -   Recursively search for the parent component.
    -   If the @Env variable with the same key has been initialized by a parent component in the same window, reuse the instance.
    -   If no instance is found, continue to search for the parent component until the parent component is empty. Note that the process of searching for the parent component will be interrupted by **BuilderNode**.
2.  Search for the @Env instance of the current window.
    -   If the corresponding instance is not found in the parent component, check whether the current window has an @Env variable instance with the same key.
    -   If yes, reuse the @Env instance in the window.
3.  Create an environment variable instance for the first request.
    -   If no instance is obtained in the preceding two steps, the environment variable is read for the first time in the current window.
    -   The framework creates a new observable environment variable instance, binds it to the current window, and completes initialization.

The following figure shows the flowchart.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/-FBM2xkiRSKVwlk6O-Hadg/en-us_image_0000002568764245.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=940F2498276B909FF4433DBAE6D8DD219B15A36FAD9DF9BE9B4800152867B7CC)

The initialization process of @Env in each component is shown in the following figure.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/N5JQLRmrTbemJ82JtJ29Mw/en-us_image_0000002537764520.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D4220262CFF6CCE7D2159603F9D3D2CC4CD32225E61B8952EFB9A3D577706181)

1.  **Child1** initializes **@Env(SystemProperties.BREAK\_POINT)**.
    -   Recursively search until the parent component is empty. Search for the parent component **Index** upwards. There is no **SystemProperties.BREAK\_POINT** instance corresponding to @Env.
    -   Search for the current window. No **SystemProperties.BREAK\_POINT** instance corresponding to @Env is found.
    -   Create an observable environment variable instance corresponding to **SystemProperties.BREAK\_POINT** and bind it to the current window.
2.  Initialize **@Env(SystemProperties.BREAK\_POINT)** for **GrandChild1**.
    -   Recursively search for the parent component until it is empty. Search for the parent component **Child1** upwards. The **Child1** has a **SystemProperties.BREAK\_POINT** instance corresponding to @Env.
    -   Reuse the **SystemProperties.BREAK\_POINT** instance corresponding to @Env in **Child1**.
3.  Initialize **@Env(SystemProperties.BREAK\_POINT)** for **GrandChild2**.
    -   Recursively search for the parent component until it is empty. Search for the parent component **Child2** and ancestor node **Index** upwards. Neither of them has a **SystemProperties.BREAK\_POINT** instance corresponding to @Env.
    -   Search for the current window. There is a **SystemProperties.BREAK\_POINT** instance corresponding to @Env.
    -   Reuse the environment variable instance corresponding to **SystemProperties.BREAK\_POINT** in the window.

import { uiObserver } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    Column() {
      Text(\`Index\`)
      Child1()
      Child2()
    }
    .height('100%')
    .width('100%')
  }
}

@Component
struct Child1 {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`Child1 breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`Child1 breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
      GrandChild1()
    }
  }
}

@Component
struct Child2 {
  build() {
    Column() {
      GrandChild2()
    }
  }
}

@Component
struct GrandChild1 {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`GrandChild1 breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`GrandChild1 breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
    }
  }
}

@Component
struct GrandChild2 {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`GrandChild2 breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`GrandChild2 breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
    }
  }
}

#### When to Use

## Using @Env in @ComponentV2

In the following example:

-   Declare @Env in @ComponentV2 to obtain the layout breakpoint of the window where the current @ComponentV2 component is created, and use [addMonitor](../../ui-paradigm-state-management/auxiliary-apis/addmonitor-and-clearmonitor-apis-dynamically-adding-and-removing-listeners/document.md) to listen for the changes of the **this.breakpoint** attribute.
-   Pass the @Env decorated variables to the [@Param](../../ui-paradigm-state-management/state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md) decorated variables in **CompV2** and the common variables in **Comp**.
-   Click **Button('Landscape')** and **Button('Portrait')** to switch between landscape and portrait modes. The **Index**, **CompV2**, and **Comp** associated components are refreshed, and the listener for **orientationChange** is triggered.

import { uiObserver, UIUtils, window } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

@Entry
@ComponentV2
struct Index {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  private changeOrientation(isLandscape: boolean) {
    const context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
    window.getLastWindow(context).then((lastWindow) => {
      lastWindow.setPreferredOrientation(isLandscape ? window.Orientation.LANDSCAPE : window.Orientation.PORTRAIT);
    });
  }

  orientationChange(mon: IMonitor) {
    mon.dirty.forEach((path: string) => {
      console.info(\`${path} changes from ${mon.value(path)?.before} to ${mon.value(path)?.now}\`);
    })
  }

  aboutToAppear(): void {
    // The object returned by @Env is actually an @ObservedV2 decorated object (whose properties are decorated by @Trace). Therefore, the change of its properties can be listened through addMonitor.
    UIUtils.addMonitor(this.breakpoint, \['widthBreakpoint', 'heightBreakpoint'\], this.orientationChange);
  }

  build() {
    Column() {
      Text(\`Index breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`Index breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)

      Button('Landscape').onClick(() => {
        this.changeOrientation(true);
      })

      Button('Portrait').onClick(() => {
        this.changeOrientation(false);
      })

      CompV2({ breakpoint: this.breakpoint })
      Comp({ breakpoint: this.breakpoint })
    }
  }
}

@ComponentV2
struct CompV2 {
  @Require @Param breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`CompV2 breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`CompV2 breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
    }
  }
}

@Component
struct Comp {
  @Require breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`Comp breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`Comp breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
    }
  }
}

## Using @Env in @Component

The usage of @Env in @Component is similar to that in @ComponentV2. The following is an example:

import { uiObserver, UIUtils, window } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  private changeOrientation(isLandscape: boolean) {
    const context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
    window.getLastWindow(context).then((lastWindow) => {
      lastWindow.setPreferredOrientation(isLandscape ? window.Orientation.LANDSCAPE : window.Orientation.PORTRAIT);
    });
  }

  orientationChange(mon: IMonitor) {
    mon.dirty.forEach((path: string) => {
      console.info(\`${path} changes from ${mon.value(path)?.before} to ${mon.value(path)?.now}\`);
    })
  }

  aboutToAppear(): void {
    // The object returned by @Env is actually an @ObservedV2 decorated object (whose properties are decorated by @Trace). Therefore, the change of its properties can be listened through addMonitor.
    UIUtils.addMonitor(this.breakpoint, \['widthBreakpoint', 'heightBreakpoint'\], this.orientationChange);
  }

  build() {
    Column() {
      Text(\`Index breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`Index breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)

      Button('Landscape').onClick(() => {
        this.changeOrientation(true);
      })

      Button('Portrait').onClick(() => {
        this.changeOrientation(false);
      })

      CompV2({ breakpoint: this.breakpoint })
      Comp({ breakpoint: this.breakpoint })
    }
  }
}

@ComponentV2
struct CompV2 {
  @Require @Param breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`CompV2 breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`CompV2 breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
    }
  }
}

@Component
struct Comp {
  @Require breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`Comp breakpoint width: ${this.breakpoint.widthBreakpoint}\`).fontSize(20)
      Text(\`Comp breakpoint height: ${this.breakpoint.heightBreakpoint}\`).fontSize(20)
    }
  }
}

## Switching Windows Through BuilderNode

@Env is used to display the environment variable information of the [window](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window) where @Component or @ComponentV2 is located. When you switch the window instance where @Component or @ComponentV2 is located through **BuilderNode**, @Env obtains the corresponding environment variable information based on the new window and triggers refreshes of the associated UI component. **SystemProperties.BREAK\_POINT** is used as an example.

In the following example:

1.  Click **Button('add node to tree')** to create a **BuilderNode** and mount it to **NodeContainer**.
2.  Click **Button('remove node from tree')** to remove the **BuilderNode** from **NodeContainer**.
3.  Click **Button(create sub window)** to create a subwindow and display the **SubWindow** window.
4.  Click **Button('add node to tree')** in **SubWindow** to mount the **BuilderNode** to the **NodeContainer** in the **SubWindow**.
    -   When **ComponentUnderBuilderNode** is mounted to a new window, @Env is triggered to obtain new environment variables.
    -   After @Env obtains new environment variables, the associated component is refreshed. **@Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo** in **ComponentUnderBuilderNode** notifies **@Param breakpoint** in **CompV2** of the refresh, but does not notify the common variable **breakpoint** in **Comp** of the refresh. Therefore, in the scenario where @Env re-obtains environment variables after the window is switched, you are advised not to pass @Env to the common variable to avoid the problem that the common variable cannot be notified of UI refresh.

The following example contains the process of creating a subwindow. For details, see [Application Window Development (Stage Model)](../../../window-manager/application-window-development-stage-model/document.md).

// EntryAbility.ets
import { UIAbility } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';

const DOMAIN = 0x0000;

export default class EntryAbility extends UIAbility {
  onWindowStageCreate(windowStage: window.WindowStage) {
    windowStage.loadContent('pages/Index', (err) => {
      if (err.code) {
        hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
        return;
      }
      hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
    })

    // Pass the window stage to the Index page.
    AppStorage.setOrCreate('windowStage', windowStage);
  }
}

// Index.ets
import { BuilderNode, FrameNode, NodeController, uiObserver, window } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

let windowStage\_: window.WindowStage | undefined = undefined;
let sub\_windowClass: window.Window | undefined = undefined;
let globalBuilderNode: BuilderNode<\[\]> | undefined = undefined;

export class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;
  private uiContext: UIContext | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);
    this.uiContext = uiContext;
    return this.rootNode;
  }

  addBuilderNode(): void {
    if (!globalBuilderNode && this.uiContext) {
      globalBuilderNode = new BuilderNode(this.uiContext);
      globalBuilderNode.build(wrapBuilder<\[\]>(buildComponent), undefined);
    }
    if (this.rootNode && globalBuilderNode) {
      this.rootNode.appendChild(globalBuilderNode.getFrameNode());
    }
  }

  removeBuilderNode(): void {
    if (this.rootNode && globalBuilderNode) {
      this.rootNode.removeChild(globalBuilderNode.getFrameNode());
    }
  }

  disposeNode(): void {
    if (this.rootNode && globalBuilderNode) {
      globalBuilderNode.dispose();
      globalBuilderNode = undefined;
    }
  }
}

@Builder
function buildComponent() {
  Column() {
    ComponentUnderBuilderNode()
  }
}

@Entry
@ComponentV2
struct Index {
  private nodeController: MyNodeController = new MyNodeController();

  private createSubWindow() {
    windowStage\_ = AppStorage.get('windowStage');
    if (windowStage\_ == null) {
      hilog.error(DOMAIN, 'testTag', 'Failed to create the subwindow. Cause: windowStage\_ is null');
    } else {
      // Create a subwindow.
      windowStage\_.createSubWindow('mySubWindow', (err: BusinessError, data) => {
        let errCode: number = err.code;
        if (errCode) {
          hilog.error(DOMAIN, 'testTag', 'Failed to create the subwindow. Cause: ' + JSON.stringify(err));
          return;
        }
        sub\_windowClass = data;
        if (!sub\_windowClass) {
          hilog.error(DOMAIN, 'testTag', 'sub\_windowClass is null');
          return;
        }
        hilog.info(DOMAIN, 'testTag', 'Succeeded in creating the subwindow. Data: ' + JSON.stringify(data));
        // Set the position, size, and other properties of the subwindow.
        sub\_windowClass.moveWindowTo(200, 1300, (err: BusinessError) => {
          let errCode: number = err.code;
          if (errCode) {
            hilog.error(DOMAIN, 'testTag', 'Failed to move the window. Cause:' + JSON.stringify(err));
            return;
          }
          hilog.info(DOMAIN, 'testTag', 'Succeeded in moving the window.');
        });
        sub\_windowClass.resize(900, 1800, (err: BusinessError) => {
          let errCode: number = err.code;
          if (errCode) {
            hilog.error(DOMAIN, 'testTag', 'Failed to change the window size. Cause:' + JSON.stringify(err));
            return;
          }
          hilog.info(DOMAIN, 'testTag', 'Succeeded in changing the window size.');
        });
         // Load the target page to the subwindow.
        sub\_windowClass.setUIContent('pages/SubWindow', (err: BusinessError) => {
          let errCode: number = err.code;
          if (errCode) {
            hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause:' + JSON.stringify(err));
            return;
          }
          hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
          if (!sub\_windowClass) {
            hilog.error(DOMAIN, 'testTag', 'sub\_windowClass is null');
            return;
          }
          sub\_windowClass.showWindow((err: BusinessError) => {
            let errCode: number = err.code;
            if (errCode) {
              hilog.error(DOMAIN, 'testTag', 'Failed to show the window. Cause: ' + JSON.stringify(err));
              return;
            }
            hilog.info(DOMAIN, 'testTag', 'Succeeded in showing the window.');
          });
        });
      })
    }
  }

  private destroySubWindow() {
    if (!sub\_windowClass) {
      console.error('sub\_windowClass is null');
      return;
    }
    // Destroy the subwindow when it is no longer needed (depending on the service logic).
    sub\_windowClass.destroyWindow((err: BusinessError) => {
      let errCode: number = err.code;
      if (errCode) {
        console.error('Failed to destroy the window. Cause: ' + JSON.stringify(err));
        return;
      }
      console.info('Succeeded in destroying the window.');
    });
  }

  build() {
    Column({ space: 10 }) {
      Text(\`Index\`)
      // Step 1: Create a globalBuilderNode and mount its nodes to the placeholder node of NodeContainer.
      Button('add node to tree').width(200).onClick(() => {
        this.nodeController.addBuilderNode();
      })
      // Step 2: Remove the nodes of globalBuilderNode from the placeholder node of NodeContainer.
      Button('remove node from tree').width(200).onClick(() => {
        this.nodeController.removeBuilderNode();
      })
      // Destroy nodes of globalBuilderNode.
      Button('dispose node').width(200).onClick(() => {
        this.nodeController.disposeNode();
      })
      // Step 3: Create a subwindow.
      Button(\`create sub window\`).width(200).onClick(() => {
        this.createSubWindow();
      })
      // Destroy the subwindow.
      Button(\`destroy sub window\`).width(200).onClick(() => {
        this.destroySubWindow();
      })
      NodeContainer(this.nodeController).backgroundColor('#FFEEF0')
    }
    .width('100%')
    .height('100%')
  }
}

@Component
struct ComponentUnderBuilderNode {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`ComponentUnderBuilderNode breakpoint width: ${this.breakpoint.widthBreakpoint}\`)
      Text(\`ComponentUnderBuilderNode breakpoint height: ${this.breakpoint.heightBreakpoint}\`)

      CompV2({ breakpoint: this.breakpoint })
      Comp({ breakpoint: this.breakpoint })
    }
  }
}

@ComponentV2
struct CompV2 {
  @Require @Param breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`CompV2 breakpoint width: ${this.breakpoint.widthBreakpoint}\`)
      Text(\`CompV2 breakpoint height: ${this.breakpoint.heightBreakpoint}\`)
    }
  }
}

@Component
struct Comp {
  @Require breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`Comp breakpoint width: ${this.breakpoint.widthBreakpoint}\`)
      Text(\`Comp breakpoint height: ${this.breakpoint.heightBreakpoint}\`)
    }
  }
}

// SubWindow.ets
import { MyNodeController } from './Index';

@Entry
@Component
struct SubWindow {
  private nodeController: MyNodeController = new MyNodeController();

  build() {
    Column({ space: 10 }) {
      Text(\`SubWindow\`)
      // Step 4: Mount the nodes of globalBuilderNode created in step 1 to the placeholder node under the NodeContainer of the subwindow.
      Button('add node to tree').width(200).onClick(() => {
        this.nodeController.addBuilderNode();
      })
      Button('remove node from tree').width(200).onClick(() => {
        this.nodeController.removeBuilderNode();
      })
      Button('dispose node').width(200).onClick(() => {
        this.nodeController.disposeNode();
      })
      NodeContainer(this.nodeController).backgroundColor('#FFEEF0')
    }
    .height('100%')
    .width('100%')
    .backgroundColor('#0D9FFB')
  }
}

The following figure shows the running effect.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/baecg3lJR-KPbkNnIPPL9g/en-us_image_0000002537924460.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ED6235845490A7837D2778B583402A6B9BA3E9B8190C6AD7C637DEA025ACA31E)

You can use the Lambda closure function to pass @Env in **ComponentUnderBuilderNode** downwards. In this way, @Env in **ComponentUnderBuilderNode** can collect the internal dependencies of the child component **Comp**, and trigger the refresh of the components in **Comp** when the window instance is switched.

The following is an example:

import { BuilderNode, FrameNode, NodeController, uiObserver, window } from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

let windowStage\_: window.WindowStage | undefined = undefined;
let sub\_windowClass: window.Window | undefined = undefined;
let globalBuilderNode: BuilderNode<\[\]> | undefined = undefined;

export class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;
  private uiContext: UIContext | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);
    this.uiContext = uiContext;
    return this.rootNode;
  }

  addBuilderNode(): void {
    if (!globalBuilderNode && this.uiContext) {
      globalBuilderNode = new BuilderNode(this.uiContext);
      globalBuilderNode.build(wrapBuilder<\[\]>(buildComponent), undefined);
    }
    if (this.rootNode && globalBuilderNode) {
      this.rootNode.appendChild(globalBuilderNode.getFrameNode());
    }
  }

  removeBuilderNode(): void {
    if (this.rootNode && globalBuilderNode) {
      this.rootNode.removeChild(globalBuilderNode.getFrameNode());
    }
  }

  disposeNode(): void {
    if (this.rootNode && globalBuilderNode) {
      globalBuilderNode.dispose();
      globalBuilderNode = undefined;
    }
  }
}

@Builder
function buildComponent() {
  Column() {
    ComponentUnderBuilderNode()
  }
}

@Entry
@ComponentV2
struct Index {
  private nodeController: MyNodeController = new MyNodeController();

  private createSubWindow() {
    windowStage\_ = AppStorage.get('windowStage');
    if (windowStage\_ == null) {
      hilog.error(DOMAIN, 'testTag', 'Failed to create the subwindow. Cause: windowStage\_ is null');
    } else {
      // Create a subwindow.
      windowStage\_.createSubWindow('mySubWindow', (err: BusinessError, data) => {
        let errCode: number = err.code;
        if (errCode) {
          hilog.error(DOMAIN, 'testTag', 'Failed to create the subwindow. Cause: ' + JSON.stringify(err));
          return;
        }
        sub\_windowClass = data;
        if (!sub\_windowClass) {
          hilog.error(DOMAIN, 'testTag', 'sub\_windowClass is null');
          return;
        }
        hilog.info(DOMAIN, 'testTag', 'Succeeded in creating the subwindow. Data: ' + JSON.stringify(data));
        // Set the position, size, and other properties of the subwindow.
        sub\_windowClass.moveWindowTo(200, 1300, (err: BusinessError) => {
          let errCode: number = err.code;
          if (errCode) {
            hilog.error(DOMAIN, 'testTag', 'Failed to move the window. Cause:' + JSON.stringify(err));
            return;
          }
          hilog.info(DOMAIN, 'testTag', 'Succeeded in moving the window.');
        });
        sub\_windowClass.resize(900, 1800, (err: BusinessError) => {
          let errCode: number = err.code;
          if (errCode) {
            hilog.error(DOMAIN, 'testTag', 'Failed to change the window size. Cause:' + JSON.stringify(err));
            return;
          }
          hilog.info(DOMAIN, 'testTag', 'Succeeded in changing the window size.');
        });
         // Load the target page to the subwindow.
        sub\_windowClass.setUIContent('pages/SubWindow', (err: BusinessError) => {
          let errCode: number = err.code;
          if (errCode) {
            hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause:' + JSON.stringify(err));
            return;
          }
          hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
          if (!sub\_windowClass) {
            hilog.error(DOMAIN, 'testTag', 'sub\_windowClass is null');
            return;
          }
          sub\_windowClass.showWindow((err: BusinessError) => {
            let errCode: number = err.code;
            if (errCode) {
              hilog.error(DOMAIN, 'testTag', 'Failed to show the window. Cause: ' + JSON.stringify(err));
              return;
            }
            hilog.info(DOMAIN, 'testTag', 'Succeeded in showing the window.');
          });
        });
      })
    }
  }

  private destroySubWindow() {
    if (!sub\_windowClass) {
      console.error('sub\_windowClass is null');
      return;
    }
    // Destroy the subwindow when it is no longer needed (depending on the service logic).
    sub\_windowClass.destroyWindow((err: BusinessError) => {
      let errCode: number = err.code;
      if (errCode) {
        console.error('Failed to destroy the window. Cause: ' + JSON.stringify(err));
        return;
      }
      console.info('Succeeded in destroying the window.');
    });
  }

  build() {
    Column({ space: 10 }) {
      Text(\`Index\`)
      // Step 1: Create a globalBuilderNode and mount its nodes to the placeholder node of NodeContainer.
      Button('add node to tree').width(200).onClick(() => {
        this.nodeController.addBuilderNode();
      })
      // Step 2: Remove the nodes of globalBuilderNode from the placeholder node of NodeContainer.
      Button('remove node from tree').width(200).onClick(() => {
        this.nodeController.removeBuilderNode();
      })
      // Destroy nodes of globalBuilderNode.
      Button('dispose node').width(200).onClick(() => {
        this.nodeController.disposeNode();
      })
      // Step 3: Create a subwindow.
      Button(\`create sub window\`).width(200).onClick(() => {
        this.createSubWindow();
      })
      // Destroy the subwindow.
      Button(\`destroy sub window\`).width(200).onClick(() => {
        this.destroySubWindow();
      })
      NodeContainer(this.nodeController).backgroundColor('#FFEEF0')
    }
    .width('100%')
    .height('100%')
  }
}

@Component
struct ComponentUnderBuilderNode {
  @Env(SystemProperties.BREAK\_POINT) breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`ComponentUnderBuilderNode breakpoint width: ${this.breakpoint.widthBreakpoint}\`)
      Text(\`ComponentUnderBuilderNode breakpoint height: ${this.breakpoint.heightBreakpoint}\`)

      CompV2({ breakpoint: this.breakpoint })
      // Use the Lambda closure function to associate @Env with the components in Comp.
      Comp({ getEnv: () => this.breakpoint })
    }
  }
}

@ComponentV2
struct CompV2 {
  @Require @Param breakpoint: uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`CompV2 breakpoint width: ${this.breakpoint.widthBreakpoint}\`)
      Text(\`CompV2 breakpoint height: ${this.breakpoint.heightBreakpoint}\`)
    }
  }
}

@Component
struct Comp {
  // Use the Lambda closure function to obtain the @Env instance of the parent component.
  @Require getEnv: () => uiObserver.WindowSizeLayoutBreakpointInfo;

  build() {
    Column() {
      Text(\`Comp breakpoint width: ${this.getEnv().widthBreakpoint}\`)
      Text(\`Comp breakpoint height: ${this.getEnv().heightBreakpoint}\`)
    }
  }
}

The following figure shows the running effect.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/Jj1oq8FmS7WAZlJd-r2Riw/en-us_image_0000002568684237.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65B15F918E596224DF5077A5CE1FA5154C068C8433E08EECC00FFE599768B08C)
