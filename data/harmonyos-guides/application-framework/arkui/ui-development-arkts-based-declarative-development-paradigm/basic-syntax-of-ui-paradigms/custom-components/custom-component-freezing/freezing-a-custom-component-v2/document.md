# Freezing a Custom Component (V2)

When a custom component decorated by @ComponentV2 is inactive, it can be frozen so that its state variables do not respond to updates. This means that the [@Monitor](../../../../ui-paradigm-state-management/state-management-v2/data-object-state-management/monitor-decorator-listening-for-value-changes-of-the-state-variables/document.md) decorated callback will not be triggered, and any nodes associated with these state variables will not be re-rendered. This freezing mechanism offers significant performance benefits in complex UI scenarios. It prevents inactive components from performing unnecessary updates when their state variables update, thereby reducing resource consumption. You can use the **freezeWhenInactive** attribute to specify whether to enable the freezing feature. If no parameter is passed in, this feature is disabled. The freezing feature is supported in the following scenarios and components: [page navigation and routing](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-router), [TabContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabcontent), [Navigation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navigation), [Repeat](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-rendering-control-repeat).

To implement this feature, a solid understanding of the basic syntax for @ComponentV2 is required. You are advised to read [@ComponentV2](../../creating-a-custom-component/document.md#componentv2) in advance.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/En81ReseTIyhjf9J1KeLhg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DF843687FD84FC147FEB17F646CE3CF02C057B4161F24786E20E724339AE1014)

Freezing of @ComponentV2 decorated custom components is supported since API version 12.

Since API version 18, custom components can be frozen and used together.

Since API version 22, you can set [inheritFreezeOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode#inheritfreezeoptions20) of [BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode) to true to implement the following scenario: When component freezing is enabled for the parent component and BuilderNode is enabled for the middle layer of the component tree, the child components of BuilderNode can be frozen. For details, see [Configuring BuilderNode Freeze Inheritance](../../../../using-customization-capabilities/custom-nodes/custom-declarative-node-buildernode/document.md#configuring-buildernode-freeze-inheritance).

Different from the component freezing of @Component, the custom component decorated by @ComponentV2 does not support the freezing of cache node components in the [LazyForEach](../../../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md) scenario.

#### Use Scenarios

## Defining Page Routes

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/r55bn_ESQXu3Wt8nQSwQYw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3F3BB7367100D25A253DE855E6A4765B1D512A27E6F3503925BBE5C86FFD6B8B)

While this example demonstrates page navigation and routing using **router** APIs, you are advised to use the **Navigation** component instead, which offers enhanced functionality and greater customization flexibility. For details, see the use cases of [Navigation](#navigation).

When page 1 navigates to page 2 using **this.getUIContext().getRouter().pushUrl()**, it enters the hidden state, where updating its state variables will not trigger UI re-rendering.

For details, see the following.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/cQMHNoSrQOOfvOUedaX3OQ/en-us_image_0000002568684123.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=220F4286EF09ADACD986FEFFBEE15A108476AA1E3B20DED32CCDC3ABE943B9EF)

Page 1:

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@ObservedV2
export class Book {
  @Trace public name: string = '100';

  constructor(page: string) {
    this.name = page;
  }
}

@Entry
@ComponentV2({ freezeWhenInactive: true })
export struct Page1 {
  @Local bookTest: Book = new Book(\`A Midsummer Night's Dream\`);

  @Monitor('bookTest.name')
  onMessageChange(monitor: IMonitor) {
    hilog.info(DOMAIN, 'testTag', \`The book name change from ${monitor.value()?.before} to ${monitor.value()?.now}\`);
  }

  build() {
    Column() {
      Text(\`Book name is  ${this.bookTest.name}\`).fontSize(25)
      Button('changeBookName').fontSize(25)
        .onClick(() => {
          this.bookTest.name = 'The Old Man and the Sea';
        })
      Button('go to next page').fontSize(25)
        .onClick(() => {
          this.getUIContext().getRouter().pushUrl({ url: 'pages/freeze/template1/Page2' });
          setTimeout(() => {
            this.bookTest = new Book(\`Jane Austen's Pride and Prejudice\`);
          }, 1000)
        })
    }
  }
}

Page 2:

@Entry
@ComponentV2
struct Page2 {
  build() {
    Column() {
      Text('This is the page2').fontSize(25)
      Button('Back')
        .onClick(() => {
          this.getUIContext().getRouter().back();
        })
    }
  }
}

In the preceding example:

1.  Click **changeBookName** on page 1. The name attribute of the bookTest variable is changed, and the onMessageChange method registered in @Monitor is called.
    
2.  Click **go to next page** on page 1 to jump to page 2, and then update the status variable bookTest after 1s. When **bookTest** is updated, page 1 is already in the inactive state, where the [@Local](../../../../ui-paradigm-state-management/state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md) decorated state variable **bookTest** does not respond to updates. Therefore, the @Monitor is not called, and no UI re-rendering occurs for nodes bound to this state variable.
    

The trace information is shown below.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/pcwDMjmWSfWfZtKNGuSQMQ/en-us_image_0000002537924356.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99578F7FFF61D5C5C8ABC42D46245ACA386B84E994CF6162FAD892E1B726B9D1)

1.  Click **Back**. Page 2 is destroyed, and the state of page 1 changes from inactive to active. The update of the **bookTest** state variable is now observed. As a result, the **onMessageChange** method registered in @Monitor is called, and the bound **Text** component updates its display content.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/N9rwj3ZDSf29bgFmCpHDpw/en-us_image_0000002568684133.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8A1AD1A9E266C282C8A00A3E778CA0C7F0CDDF51FC948CEF4D22DCDC7EDF6E9F)

## TabContent

Freezes the TabContent that is currently invisible in Tabs. Modifying the status variable does not trigger the update of the frozen component.

During initial rendering, only the **TabContent** component that is being displayed is created. The remaining **TabContent** components are created only when all TabContent components are switched.

For details, see the following.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/_dMabxQ1RqOBjwxi6JwvHg/en-us_image_0000002568764133.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0B5D1637E9E11F692BD9F8DB8BBB204A6412BE8F7228945145C2FEB366487E0C)

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@Entry
@ComponentV2
struct TabContentTest {
  @Local message: number = 0;
  @Local data: number\[\] = \[0, 1\];

  build() {
    Row() {
      Column() {
        Button('change message').onClick(() => {
          this.message++;
        })

        Tabs() {
          ForEach(this.data, (item: number) => {
            TabContent() {
              FreezeChild({ message: this.message, index: item })
            }.tabBar(\`tab${item}\`)
          }, (item: number) => item.toString())
        }
      }
      .width('100%')
    }
    .height('100%')
  }
}

@ComponentV2({ freezeWhenInactive: true })
struct FreezeChild {
  @Param message: number = 0;
  @Param index: number = 0;

  @Monitor('message')
  onMessageUpdated(mon: IMonitor) {
    hilog.info(DOMAIN, 'testTag', \`FreezeChild message callback func ${this.message}, index: ${this.index}\`);
  }

  build() {
    Text('message' + \`${this.message}, index: ${this.index}\`)
      .fontSize(50)
      .fontWeight(FontWeight.Bold)
  }
}

In the preceding example:

1.  When **change message** is clicked, the value of **message** changes, triggering the @Monitor decorated **onMessageUpdated** callback of the **TabContent** component being displayed.
    
2.  When **tab1** in **TabBar** is clicked to navigate to another **TabContent** component, the component switches from inactive to active, triggering the corresponding **onMessageUpdated** callback registered via @Monitor.
    
3.  When **change message** is clicked again, the value of **message** changes, triggering only the **onMessageUpdated** callback registered via @Monitor in of the **TabContent** component being displayed. Other inactive **TabContent** components do not trigger @Monitor decorated callbacks.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/czAVBEAPSHyhFlYDxP6rSQ/en-us_image_0000002537764408.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C6016EB9C6D9720F12112F4C7CF351AC2971A76472786D195E9AF77818EEF7D8)

## Navigation

When a **NavDestination** component becomes invisible, its child custom components enter an inactive state. In this state, modifying state variables does not trigger UI re-rendering of these components. When this **NavDestination** component is visible again, its child custom components are restored to the active state and the @Monitor decorated callback is triggered for UI re-rendering.

Note: The terms "Active" and "Inactive" in this document refer to the component's frozen active/inactive state, distinct from the [onActive](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#onactive17) and [onInactive](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#oninactive17) lifecycle callbacks in the [NavDestination](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination) component.

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@Entry
@ComponentV2
struct MyNavigationTestStack {
  @Provider('pageInfo') pageInfo: NavPathStack = new NavPathStack();
  @Local message: number = 0;

  @Monitor('message')
  info() {
    hilog.info(DOMAIN, 'testTag', \`freeze-test MyNavigation message callback ${this.message}\`);
  }

  @Builder
  PageMap(name: string) {
    if (name === 'pageOne') {
      PageOneStack({ message: this.message })
    } else if (name === 'pageTwo') {
      PageTwoStack({ message: this.message })
    } else if (name === 'pageThree') {
      PageThreeStack({ message: this.message })
    }
  }

  build() {
    Column() {
      Button('change message')
        .onClick(() => {
          this.message++;
        })
      Navigation(this.pageInfo) {
        Column() {
          Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
            .onClick(() => {
              this.pageInfo.pushPath({ name: 'pageOne' }); // Push the navigation destination page specified by name to the navigation stack.
            })
        }
      }.title('NavIndex')
      .navDestination(this.PageMap)
      .mode(NavigationMode.Stack)
    }
  }
}

@ComponentV2
struct PageOneStack {
  @Consumer('pageInfo') pageInfo: NavPathStack = new NavPathStack();
  @Local index: number = 1;
  @Param message: number = 0;

  build() {
    NavDestination() {
      Column() {
        NavigationContentMsgStack({ message: this.message, index: this.index })
        Text('cur stack size:' + \`${this.pageInfo.size()}\`)
          .fontSize(30)
        Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
          .onClick(() => {
            this.pageInfo.pushPathByName('pageTwo', null);
          })
        Button('Back Page', { stateEffect: true, type: ButtonType.Capsule })
          .onClick(() => {
            this.pageInfo.pop();
          })
      }.width('100%').height('100%')
    }.title('pageOne')
    .onBackPressed(() => {
      this.pageInfo.pop();
      return true;
    })
  }
}

@ComponentV2
struct PageTwoStack {
  @Consumer('pageInfo') pageInfo: NavPathStack = new NavPathStack();
  @Local index: number = 2;
  @Param message: number = 0;

  build() {
    NavDestination() {
      Column() {
        NavigationContentMsgStack({ message: this.message, index: this.index })
        Text('cur stack size:' + \`${this.pageInfo.size()}\`)
          .fontSize(30)
        Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
          .onClick(() => {
            this.pageInfo.pushPathByName('pageThree', null);
          })
        Button('Back Page', { stateEffect: true, type: ButtonType.Capsule })
          .onClick(() => {
            this.pageInfo.pop();
          })
      }
    }.title('pageTwo')
    .onBackPressed(() => {
      this.pageInfo.pop();
      return true;
    })
  }
}

@ComponentV2
struct PageThreeStack {
  @Consumer('pageInfo') pageInfo: NavPathStack = new NavPathStack();
  @Local index: number = 3;
  @Param message: number = 0;

  build() {
    NavDestination() {
      Column() {
        NavigationContentMsgStack({ message: this.message, index: this.index })
        Text('cur stack size:' + \`${this.pageInfo.size()}\`)
          .fontSize(30)
        Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
          .height(40)
          .onClick(() => {
            this.pageInfo.pushPathByName('pageOne', null);
          })
        Button('Back Page', { stateEffect: true, type: ButtonType.Capsule })
          .height(40)
          .onClick(() => {
            this.pageInfo.pop();
          })
      }
    }.title('pageThree')
    .onBackPressed(() => {
      this.pageInfo.pop();
      return true;
    })
  }
}

@ComponentV2({ freezeWhenInactive: true })
struct NavigationContentMsgStack {
  @Param message: number = 0;
  @Param index: number = 0;

  @Monitor('message')
  info() {
    hilog.info(DOMAIN, 'testTag', \`freeze-test NavigationContent message callback ${this.message}\`);
    hilog.info(DOMAIN, 'testTag', \`freeze-test ---- called by content ${this.index}\`);
  }

  build() {
    Column() {
      Text('msg:' + \`${this.message}\`)
        .fontSize(30)
    }
  }
}

In the preceding example:

1.  When **change message** is clicked, the value of **message** changes, triggering the @Monitor decorated **info** callback of the **MyNavigationTestStack** component being displayed.
    
2.  When **Next Page** is clicked, the page is switched to **PageOne** and the **PageOneStack** node is created.
    
3.  When **change message** is clicked again, the value of **message** changes, triggering only the @Monitor decorated **info** method of the **NavigationContentMsgStack** child component in **PageOneStack**.
    
4.  When **Next Page** is clicked, the page is switched to **PageTwo** and the **PageTwoStack** node is created. The state of the **PageOneStack** node changes from active to inactive.
    
5.  When **change message** is clicked again, the value of **message** changes, triggering only the @Monitor decorated **info** method of the **NavigationContentMsgStack** child component in **PageTwoStack**. The @Monitor method does not trigger for child custom components of **NavDestination** that are not on the top of the navigation stack and are in an inactive state.
    
6.  When **Next Page** is clicked, the page is switched to **PageThree** and the **PageThreeStack** node is created. The state of the **PageTwoStack** node changes from active to inactive.
    
7.  When **change message** is clicked again, the value of **message** changes, triggering only the @Monitor decorated **info** method of the **NavigationContentMsgStack** child component in **PageThreeStack**. The @Monitor method does not trigger for child custom components of **NavDestination** that are not on the top of the navigation stack and are in an inactive state.
    
8.  After **Back Page** is clicked to return to **PageTwo**, the state of the **PageTwoStack** node changes from inactive to active, triggering the @Monitor decorated **info** method of the **NavigationContentMsgStack** child component.
    
9.  After **Back Page** is clicked again to return to **PageOne**, the state of the **PageOneStack** node changes from inactive to active, triggering the @Monitor decorated **info** method of the **NavigationContentMsgStack** child component.
    
10.  When **Back Page** is clicked again, the initial page is displayed, and no method is called.
     

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/DcwxvYaMRVyF7KDZgoFogw/en-us_image_0000002568684125.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=69D3603A044A1BECD9F55BB0F4D3660BFE664A59701E256A3251DFE38346E957)

## Repeat

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/fe-x8gTuTsy60MEHuy_5Mw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=22D6EB908680C31616584EC9507A7D021B527C9C90C53C6FE623F7976496ED62)

Repeat supports custom component freezing since API version 18.

Freezing custom components in the cache pool of **Repeat** prevents unnecessary component re-renders. Before proceeding, reviewing the [Node Update and Reuse Mechanism](../../../../ui-paradigm-rendering-control/repeat-reusing-components-for-repeated-content-rendering/document.md#node-update-and-reuse-mechanism) is recommended.

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@Entry
@ComponentV2
struct RepeatVirtualScrollFreeze {
  @Local simpleList: Array<string> = \[\];
  @Local bgColor: Color = Color.Pink;

  aboutToAppear(): void {
    for (let i = 0; i < 7; i++) {
      this.simpleList.push(\`item${i}\`);
    }
  }

  build() {
    Column() {
      Row() {
        Button('Reduce length to 5')
          .onClick(() => {
            this.simpleList = this.simpleList.slice(0, 5);
          })
        Button('Change bgColor')
          .onClick(() => {
            this.bgColor = this.bgColor == Color.Pink ? Color.Blue : Color.Pink;
          })
      }

      List() {
        Repeat(this.simpleList)
          .each((obj: RepeatItem<string>) => {
          })
          .key((item: string, index: number) => item)
          .virtualScroll({ totalCount: this.simpleList.length })
          .templateId(() => 'a')
          .template('a', (ri) => {
            ChildComponent({
              message: ri.item,
              bgColor: this.bgColor
            })
          }, { cachedCount: 2 })
      }
      .cachedCount(0)
      .height(500)
    }
    .height('100%')
  }
}

// Enable component freezing.
@ComponentV2({ freezeWhenInactive: true })
struct ChildComponent {
  @Param @Require message: string = '';
  @Param @Require bgColor: Color = Color.Pink;

  @Monitor('bgColor')
  onBgColorChange(monitor: IMonitor) {
    // When the value of bgColor changes, the components in the cache pool are not re-rendered, so no log is printed.
    hilog.info(DOMAIN, 'testTag', \`repeat---bgColor change from ${monitor.value()?.before} to ${monitor.value()?.now}\`);
  }

  build() {
    Text(\`\[a\]: ${this.message}\`)
      .fontSize(50)
      .backgroundColor(this.bgColor)
  }
}

In the preceding example:

After **Reduce length to 5** is clicked, the two removed components enter the cache pool of **Repeat**. Then, clicking **Change bgColor** changes the value of **bgColor**, triggering component re-rendering.

With component freezing enabled (**freezeWhenInactive: true**), only the @Monitor decorated **onBgColorChange** callback in the remaining active nodes is triggered. In the example, the five active nodes are re-rendered, causing five logs to be printed.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/DtIpJxrARY6ssS66jA-jFw/en-us_image_0000002568764143.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A4F7AC20335CFE8010E0412EAEFACBCC20189E44620C1A1D682C2309152DEB14)

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;
// ...
// Disable component freezing.
@ComponentV2({ freezeWhenInactive: false })
struct ChildComponent1 {
  @Param @Require message: string = '';
  @Param @Require bgColor: Color = Color.Pink;

  @Monitor('bgColor')
  onBgColorChange(monitor: IMonitor) {
    // When the value of bgColor changes, components in the cache pool are also re-rendered, printing logs.
    hilog.info(DOMAIN, 'testTag', \`repeat---bgColor change from ${monitor.value()?.before} to ${monitor.value()?.now}\`);
  }

  build() {
    Text(\`\[a\]: ${this.message}\`)
      .fontSize(50)
      .backgroundColor(this.bgColor)
  }
}

When component freezing is disabled (**freezeWhenInactive: false** - the default setting when **freezeWhenInactive** is not specified), the @Monitor decorated **onBgColorChange** callback is triggered for both the remaining active components and components in the cache pool. This means all seven components are re-rendered, printing seven logs.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/KnYwLUOeQ86HuxUXZKIQRA/en-us_image_0000002537764418.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=896599624420FFA02BE3861E89E7B3D361E0AFB90EB2A33431437DD57FA5BCEA)

## Component Freezing for Child Components Only

You can selectively freeze specific child components by setting **freezeWhenInactive: true** only on those child components.

// src/main/ets/pages/freeze/template5/PageA.ets
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@ObservedV2
class Book {
  @Trace public name: string = 'TS';

  constructor(name: string) {
    this.name = name;
  }
}

@Entry
@ComponentV2
struct PageA {
  pageInfo: NavPathStack = new NavPathStack();

  build() {
    Column() {
      Navigation(this.pageInfo) {
        Child()

        Button('Go to next page').fontSize(30)
          .onClick(() => {
            this.pageInfo.pushPathByName('PageB', null);
          })
      }
    }
  }
}

@ComponentV2({ freezeWhenInactive: true })
export struct Child {
  @Local bookTest: Book = new Book(\`A Midsummer Night's Dream\`);

  @Monitor('bookTest.name')
  onMessageChange(monitor: IMonitor) {
    hilog.info(DOMAIN, 'testTag', \`The book name change from ${monitor.value()?.before} to ${monitor.value()?.now}\`);
  }

  textUpdate(): number {
    hilog.info(DOMAIN, 'testTag', 'The text is update');
    return 25;
  }

  build() {
    Column() {
      Text(\`The book name is ${this.bookTest.name}\`).fontSize(this.textUpdate())

      Button('change BookName')
        .onClick(() => {
          setTimeout(() => {
            this.bookTest = new Book(\`Jane Austen's Pride and Prejudice\`);
          }, 3000);
        })
    }
  }
}

// src/main/ets/pages/freeze/template5/PageB.ets
@Builder
function pageBBuilder() {
  PageB()
}

@ComponentV2
struct PageB {
  pathStack: NavPathStack = new NavPathStack();

  build() {
    NavDestination() {
      Column() {
        Text('This is the PageB')

        Button('Back').fontSize(30)
          .onClick(() => {
            this.pathStack.pop();
          })
      }
    }.onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack;
    })
  }
}

When using **Navigation**, create a **route\_map.json** file as shown below in the **src/main/resources/base/profile** directory, replacing the value of **pageSourceFile** with the actual path to **PageB**. Then, add **"routerMap": "$profile: route\_map"** to the **module.json5** file.

{
  "routerMap": \[
    {
      "name": "PageB",
      "pageSourceFile": "src/main/ets/pages/freeze/template5/PageB.ets",
      "buildFunction": "pageBBuilder",
      "data": {
        "description" : "This is the PageB"
      }
    }
  \]
}

In the preceding example:

-   The child component **Child** in **PageA** has **freezeWhenInactive: true** configured.
-   During the test, click the **change BookName** button; within 3 seconds, click the **Go to next page** button. When **bookTest** is updated, **PageA** is already in the inactive state after navigation to **PageB**. Due to component freezing enabled for **Child**, the **@Local bookTest** state variable does not respond to updates. This means that the @Monitor decorated method will not be called, and any nodes associated with the state variable will not be re-rendered.
-   After the **Back** button is clicked to return to the previous page, the @Monitor decorated callback is triggered, and components associated with the state variable will be re-rendered.

## Mixed Use of Component Freezing

When scenarios that support component freezing are used together, the freezing behavior varies according to the API version. Set the component freezing flag for the parent component. In API version 17 or earlier, when the parent component is unfrozen, all nodes of its child components are unfrozen. Since API version 18, when a parent component is unfrozen, only the on-screen nodes of its child components are unfrozen. For details, see [Mixed Component Usage](../freezing-a-custom-component-v1/document.md#mixed-component-usage).

**Mixed Use of Navigation and TabContent**

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@ComponentV2
struct ChildOfParamComponent {
  @Require @Param childVal: number;

  @Monitor('childVal')
  onChange(m: IMonitor) {
    hilog.info(DOMAIN, 'testTag',
      \`Appmonitor ChildOfParamComponent: changed ${m.dirty\[0\]}: ${m.value()?.before} -> ${m.value()?.now}\`);
  }

  build() {
    Column() {
      Text(\`Child Param: ${this.childVal}\`)
    }
  }
}

@ComponentV2
struct ParamComponent {
  @Require @Param val: number;

  @Monitor('val')
  onChange(m: IMonitor) {
    hilog.info(DOMAIN, 'testTag',
      \`Appmonitor ParamComponent: changed ${m.dirty\[0\]}: ${m.value()?.before} -> ${m.value()?.now}\`);
  }

  build() {
    Column() {
      Text(\`val: ${this.val}\`)
      ChildOfParamComponent({ childVal: this.val })
    }
  }
}

@ComponentV2
struct DelayComponent {
  @Require @Param delayVal1: number;

  @Monitor('delayVal1')
  onChange(m: IMonitor) {
    hilog.info(DOMAIN, 'testTag',
      \`Appmonitor DelayComponent: changed ${m.dirty\[0\]}: ${m.value()?.before} -> ${m.value()?.now}\`);
  }

  build() {
    Column() {
      Text(\`Delay Param: ${this.delayVal1}\`)
    }
  }
}

@ComponentV2({ freezeWhenInactive: true })
struct TabsComponent {
  private controller: TabsController = new TabsController();
  @Local tabState: number = 47;

  @Monitor('tabState')
  onChange(m: IMonitor) {
    hilog.info(DOMAIN, 'testTag',
      \`Appmonitor TabsComponent: changed ${m.dirty\[0\]}: ${m.value()?.before} -> ${m.value()?.now}\`);
  }

  build() {
    Column({ space: 10 }) {
      Button(\`Incr state ${this.tabState}\`)
        .fontSize(25)
        .onClick(() => {
          hilog.info(DOMAIN, 'testTag', 'Button increment state value');
          this.tabState = this.tabState + 1;
        })
      Tabs({ barPosition: BarPosition.Start, index: 0, controller: this.controller }) {
        TabContent() {
          ParamComponent({ val: this.tabState })
        }.tabBar('Update')
        TabContent() {
          DelayComponent({ delayVal1: this.tabState })
        }.tabBar('DelayUpdate')
      }
      .vertical(false)
      .scrollable(true)
      .barMode(BarMode.Fixed)
      .barWidth(400)
      .barHeight(150)
      .animationDuration(400)
      .width('100%')
      .height(200)
      .backgroundColor(0xF5F5F5)
    }
  }
}

@Entry
@Component
struct MyNavigationTestStack1 {
  @Provide('pageInfo') pageInfo: NavPathStack = new NavPathStack();

  @Builder
  PageMap(name: string) {
    if (name === 'pageOne') {
      PageOneStack1()
    } else if (name === 'pageTwo') {
      PageTwoStack2()
    }
  }

  build() {
    Column() {
      Navigation(this.pageInfo) {
        Column() {
          Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
            .width('80%')
            .height(40)
            .margin(20)
            .onClick(() => {
              this.pageInfo.pushPath({ name: 'pageOne' }); // Push the navigation destination page specified by name to the navigation stack.
            })
        }
      }.title('NavIndex')
      .navDestination(this.PageMap)
      .mode(NavigationMode.Stack)
    }
  }
}

@Component
struct PageOneStack1 {
  @Consume('pageInfo') pageInfo: NavPathStack;

  build() {
    NavDestination() {
      Column() {
        TabsComponent()

        Button('Next Page', { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.pageInfo.pushPathByName('pageTwo', null);
          })
      }.width('100%').height('100%')
    }.title('pageOne')
    .onBackPressed(() => {
      this.pageInfo.pop();
      return true;
    })
  }
}

@Component
struct PageTwoStack2 {
  @Consume('pageInfo') pageInfo: NavPathStack;

  build() {
    NavDestination() {
      Column() {
        Button('Back Page', { stateEffect: true, type: ButtonType.Capsule })
          .width('80%')
          .height(40)
          .margin(20)
          .onClick(() => {
            this.pageInfo.pop();
          })
      }.width('100%').height('100%')
    }.title('pageTwo')
    .onBackPressed(() => {
      this.pageInfo.pop();
      return true;
    })
  }
}

For API version 17 or earlier:

Navigating to the next page using the **Next page** button and then returning to the previous page will thaw all **TabContent** components.

For API version 18 or later:

Navigating to the next page using the **Next page** button and then returning to the previous page will thaw only the **TabContent** component being displayed.

#### Constraints

In API version 21 and earlier versions, as shown in the following example, the custom node [BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode) is used in FreezeBuildNode. When a BuilderNode is used within a frozen component hierarchy, its imperative mounting mechanism conflicts with the functionality of component freezing, which relies on parent-child relationships. As a result, the child components of the BuilderNode remain active, regardless of their parent's frozen state. Since API version 22, you can [configuring BuilderNode freeze inheritance](../../../../using-customization-capabilities/custom-nodes/custom-declarative-node-buildernode/document.md#configuring-buildernode-freeze-inheritance).

import { BuilderNode, FrameNode, NodeController, UIContext } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

// Define a Params class to pass parameters.
@ObservedV2
class Params {
  // Singleton pattern to ensure that there is only one Params instance.
  public static singleton\_: Params;

  // Method for obtaining the Params instance.
  public static instance() {
    if (!Params.singleton\_) {
      Params.singleton\_ = new Params(0);
    }
    return Params.singleton\_;
  }

  // Use the @Trace decorator to decorate the message attribute so that its changes are observable.
  @Trace public message: string = 'Hello';
  public index: number = 0;

  constructor(index: number) {
    this.index = index;
  }
}

// Define a BuildNodeChild component that contains a storage attribute and an index attribute.
@ComponentV2
struct BuildNodeChild {
  // Use the Params instance as the storage attribute.
  storage: Params = Params.instance();
  @Param index: number = 0;

  // Use the @Monitor decorator to listen for the changes of storage.message.
  @Monitor('storage.message')
  onMessageChange(monitor: IMonitor) {
    hilog.info(DOMAIN, 'onMessageChange',
      \`FreezeBuildNode BuildNodeChild message callback func ${this.storage.message}, index:${this.index}\`);
  }

  build() {
    Text(\`buildNode Child message: ${this.storage.message}\`).fontSize(30)
  }
}

// Define a buildText function that receives a Params parameter and constructs a Column component.
@Builder
function buildText(params: Params) {
  Column() {
    BuildNodeChild({ index: params.index })
  }
}

class TextNodeController extends NodeController {
  private textNode: BuilderNode<\[Params\]> | null = null;
  private index: number = 0;

  // The constructor receives an index parameter.
  constructor(index: number) {
    super();
    this.index = index;
  }

  // Create and return a FrameNode.
  makeNode(context: UIContext): FrameNode | null {
    this.textNode = new BuilderNode(context);
    this.textNode.build(wrapBuilder<\[Params\]>(buildText), new Params(this.index));
    return this.textNode.getFrameNode();
  }
}

// Define an index component that contains a message attribute and a data array.
@Entry
@ComponentV2
struct Index {
  // Use the Params instance as the storage attribute.
  storage: Params = Params.instance();
  private data: number\[\] = \[0, 1\];

  build() {
    Row() {
      Column() {
        Button('change').fontSize(30)
          .onClick(() => {
            this.storage.message += 'a';
          })

        Tabs() {
          // Use Repeat to repeatedly render the TabContent component.
          Repeat<number>(this.data)
            .each((obj: RepeatItem<number>) => {
              TabContent() {
                FreezeBuildNode({ index: obj.item })
                  .margin({ top: 20 })
              }.tabBar(\`tab${obj.item}\`)
            })
            .key((item: number) => item.toString())
        }
      }
    }
    .width('100%')
    .height('100%')
  }
}

// Define a FreezeBuildNode component that contains a message attribute and an index attribute.
@ComponentV2({ freezeWhenInactive: true })
struct FreezeBuildNode {
  // Use the Params instance as the storage attribute.
  storage: Params = Params.instance();
  @Param index: number = 0;

  // Use the @Monitor decorator to listen for the changes of storage.message.
  @Monitor('storage.message')
  onMessageChange(monitor: IMonitor) {
    hilog.info(DOMAIN, 'onMessageChange',
      \`FreezeBuildNode message callback func ${this.storage.message}, index: ${this.index}\`);
  }

  build() {
    NodeContainer(new TextNodeController(this.index))
      .width('100%')
      .height('100%')
      .backgroundColor('#FFF0F0F0')
  }
}

When **change** is clicked, the **message** value is modified. This triggers the **onMessageChange** method registered through @Monitor in the currently displayed **TabContent** component. Unexpected: For **TabContent** components that are not being displayed, the @Monitor decorated **onMessageChange** callbacks of child components under the BuilderNode are also triggered, indicating that these components are not frozen.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/uGxpbGCGQWm9V_9r4GX-Ig/en-us_image_0000002537764416.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EABAF83120CB28E965B3FAB041F5479AAB010C8CF5C0A9F3FF566101D4BAAA7D)
