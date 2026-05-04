# Custom Component Lifecycle

The following lifecycle callbacks are provided for the lifecycle of a custom component, which is one decorated with [@Component](../creating-a-custom-component/document.md#component) or [@ComponentV2](../creating-a-custom-component/document.md#componentv2):

-   [aboutToAppear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttoappear): Invoked when the custom component is about to appear. Specifically, it is invoked after a new instance of the custom component is created and before its **build** function is executed.
    
-   [onDidBuild](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#ondidbuild12): Invoked after the build function triggered by the first rendering of the component is executed. This API is not invoked when the component is re-rendered. You can use this callback for actions that do not directly affect the UI, such as tracking data reporting.
    
-   [aboutToDisappear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttodisappear): Invoked when the custom component is about to be destroyed. Do not change state variables in the **aboutToDisappear** function. Modifying the [@Link variable](../../../ui-paradigm-state-management/state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md) may lead to unstable application behavior.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/hJevq3jUTiyXlVX3pAQTpg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=18DEA3F94B1A18EA7C8F1BDF67A5A677F55062729CA1B52C7435AE8E3B270C5E)

For details about the page lifecycle and related content, see [Page Routing](../../../setting-component-navigation-and-page-routing/page-routing-ohos-router-not-recommended/document.md#lifecycle).

The preceding figure shows the lifecycle of a custom component.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/hPYoyifoRqiyGcQW1nz1vQ/en-us_image_0000002568684117.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=624C4876D68DFA654E5F6E536DE7ECE9286DBA457F546C76530986D900F7AB20)

Based on the preceding flowchart, this document describes the initial creation, re-rendering, and deletion of custom components.

#### Custom Component Creation and Rendering

1.  Custom component creation: An instance of a custom component is created by the ArkUI framework.
    
2.  Initialization of custom component member variables: The member variables are initialized with locally defined defaults or component constructor parameters. The initialization happens in the document order, which is the order in which the member variables are defined.
    
3.  If **aboutToAppear** is defined, this method is executed before the build method is executed.
    
4.  On initial render, the **build** function of the built-in component is executed for rendering. If the child component is a custom component, the rendering creates an instance of the child component. During initial render, the framework records the mapping between state variables and components. When a state variable changes, the framework drives the related components to update.
    
5.  If **onDidBuild** is defined, this method is executed before the build method is executed.
    

#### Custom Component Re-rendering

Re-rending of a custom component is triggered when its state variable is changed by an event (for example, click) or by an update to the associated attribute in [LocalStorage](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md) or [AppStorage](../../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md).

1.  The framework detects the change and starts re-rendering.
    
2.  Based on the mapping between state variables and components recorded by the framework, only the components associated with the changed state variables are refreshed to implement minimum update.
    

#### Custom Component Deletion

For example, if the branch of the if component changes or the number of arrays in the ForEach loop rendering changes, the component is removed.

1.  Before the component is deleted, the **aboutToDisappear** callback is invoked to mark the component for deletion. The node deletion mechanism of ArkUI is as follows: The backend node is directly removed from the component tree, the backend node is destroyed, and the frontend node is de-referenced. When the frontend node has no reference, the Ark VM garbage collection is performed.
    
2.  The custom component and its variables will be deleted. If the component has synchronous variables (such as [@Link](../../../ui-paradigm-state-management/state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md), [@Prop](../../../ui-paradigm-state-management/state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), and [@StorageLink](../../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storagelink)), the component is deregistered from the [Data Source](../../../ui-paradigm-state-management/state-management-terms/document.md#data-source)
    

You are not advised to use async await in aboutToDisappear. If asynchronous operations (such as Promise or callback methods) are used in this lifecycle, the custom component will be retained in the Promise closure until the callback method is executed. This will prevent the custom component from being garbage collected.

#### Nested Custom Components

The following example details the call sequence of the custom component lifecycle when custom components are nested:

import { hilog } from '@kit.PerformanceAnalysisKit';

@Entry
@Component
struct Parent {
  @State showChild: boolean = true;
  @State btnColor: string = '#FF007DFF';

  // Component lifecycle
  aboutToAppear() {
    hilog.info(0x0000, 'testTag', 'Parent aboutToAppear');
  }

  // Component lifecycle
  onDidBuild() {
    hilog.info(0x0000, 'testTag', 'Parent onDidBuild');
  }

  // Component lifecycle
  aboutToDisappear() {
    hilog.info(0x0000, 'testTag', 'Parent aboutToDisappear');
  }

  build() {
    Column() {
      // When this.showChild is true, create the Child component and invoke Child aboutToAppear and Child onDidBuild.
      if (this.showChild) {
        Child()
      }
      Button(this.showChild ? 'delete Child' : 'add Child')
        .margin(20)
        .backgroundColor(this.btnColor)
        .onClick(() => {
          // When this.showChild is false, delete the Child child component and invoke Child aboutToDisappear.
          // When this.showChild is true, add the Child component and invoke Child aboutToAppear and Child onDidBuild.
          this.showChild = !this.showChild;
        })
    }
  }
}

@Component
struct Child {
  @State title: string = 'Hello World';

  // Component lifecycle
  aboutToDisappear() {
    hilog.info(0x0000, 'testTag', 'Child aboutToDisappear');
  }

  // Component lifecycle
  onDidBuild() {
    hilog.info(0x0000, 'testTag', 'Child onDidBuild');
  }

  // Component lifecycle
  aboutToAppear() {
    hilog.info(0x0000, 'testTag', 'Child aboutToAppear');
  }

  build() {
    Text(this.title)
      .fontSize(50)
      .margin(20)
      .onClick(() => {
        this.title = 'Hello ArkUI';
      })
  }
}

In the preceding example, the Index page contains two custom components: Parent and Child. The Parent and Child components declare their own lifecycle functions (aboutToAppear, onDidBuild, and aboutToDisappear).

-   The initialization process of cold start is as follows: Parent aboutToAppear --> Parent build --> Parent onDidBuild --> Child aboutToAppear --> Child build --> Child onDidBuild. This demonstrates the lazy expansion feature of custom components. That is, the aboutToAppear function of the Child component is executed only after the onDidBuild function of the Parent component is executed. The log output is as follows:

Parent aboutToAppear
Parent onDidBuild
Child aboutToAppear
Child onDidBuild

-   Click the button to change showChild to false, delete the Child component, and execute the aboutToDisappear method of the Child component.
    
-   If you exit the application, the following lifecycle functions are triggered: Parent aboutToDisappear --> Child aboutToDisappear. This demonstrates that custom components are deleted from the parent to the child. The log output is as follows:
    

Parent aboutToDisappear
Child aboutToDisappear

-   Minimize the application or switch to another application. The Index page is not destroyed, so the aboutToDisappear function of the component is not executed.
    
-   If the default value of showChild is false, the initialization process of cold start is as follows: Parent aboutToAppear --> Parent build --> Parent onDidBuild. The log output is as follows:
    

Parent aboutToAppear
Parent onDidBuild

-   If the default value of showChild is false, the application exits directly. In this case, only the Parent aboutToDisappear method is executed.
    
-   If the default value of showChild is false, click the button to change the value of showChild to true and add the child component. The adding process is as follows: Child aboutToAppear --> Child build --> Child onDidBuild. The log output information is as follows:
    

Child aboutToAppear
Child onDidBuild

When **showChild** is set to the default value **true**, the lifecycle of this example is as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/xPY2uqiSQQCw-UAuBQEb_g/en-us_image_0000002568764127.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7159819BCF83AA212D31990FC7B59E10DE76C7051EA7096902E7E6B019F1EB99)
