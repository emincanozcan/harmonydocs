# AppStorageV2: Storing Application-wide UI State

To enhance the capability of the state management framework to share the global UI state variables of applications, you are advised to use AppStorageV2.

AppStorageV2 provides the capability of globally sharing state variables within an application. You can bind the same key through **connect** to share data across abilities.

Before reading this topic, you are advised to read [@ComponentV2](../../../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#componentv2), [@ObservedV2 and @Trace](../../data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md), and API reference of [AppStorageV2-API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-statemanagement#appstoragev2).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/I6uJ_BzST5a439dze-QdAA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061930Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0A3EA4E6A78CAA9C0F3B8BCC9459ABE68DD36B1E3B3C9E2A75C880C4B4BF4E82)

AppStorageV2 is supported since API version 12.

#### Overview

AppStorageV2 is a singleton created when the application UI is started. It provides central storage for application state data that is accessible at the application level and remains persistent throughout the application lifecycle. Properties in AppStorageV2 are accessed using unique key strings. It should be noted that data between AppStorage and AppStorageV2 is not shared.

The **connect** API of AppStorageV2 enables customizable synchronization between stored data and UI components.

AppStorageV2 supports state sharing among multiple UIAbility instances in the [main thread](../../../../../../ability-kit/stage-model-development/thread-model-stage-model/document.md) of the same application.

#### How to Use

-   **connect**: creates or obtains the stored data.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/1UWF_g8HTuyourOBbpDXAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061930Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F11DC3A89F83D40F6A058B10E602C5ED692EFABCCF088CD05D771BDA9696403E)

1.  The second parameter is used when no **key** is specified, and the third parameter is used otherwise (including when the second parameter is invalid).
    
2.  If the data has been stored in AppStorageV2, you can obtain the stored data without using the default constructor. If the data has not been stored, you must specify a default constructor; otherwise, an application exception will be thrown.
    
3.  Ensure that the data types match the key. Connecting different types of data to the same key will result in an application exception.
    
4.  You are advised to use meaningful values for keys. The values can contain letters, digits, and underscores (\_) and a maximum of 255 characters. Using invalid characters or null characters will result in undefined behavior.
    
5.  When matching the key with the [@Observed](../../../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) object, specify the key or customize the **name** property.
    

-   **remove**: deletes the stored data of a specified key.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/8FTZEPykSgGS4bZQkVRDlw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061930Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD1A4A7DFA76C051DACD90A57FC1A12C310B3C9F51F231660FCDAFB9D265E0CA)

If a key that does not exist in AppStorageV2 is deleted, a warning is reported.

-   **keys**: returns all keys in AppStorageV2.

For details about the preceding APIs, see [@ohos.arkui.StateManagement (State Management)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-statemanagement#appstoragev2).

#### Constraints

1.  Only the class type is supported.
    
2.  Must be used together with UI (UI thread) and cannot be used in other threads. For example, [@Sendable](../../../../../../arkts/arkts-concurrency/inter-thread-communication/inter-thread-communication-objects/sendable-object/overview-of-sendable-objects/document.md) is not supported.
    
3.  The [collections.Set](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-arkts-collections-set) and [collections.Map](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-arkts-collections-map) types are not supported.
    
4.  Non-built-in types, such as [PixelMap](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-image-pixelmap), NativePointer, and [ArrayList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arraylist), are not supported.
    
5.  Primitive types, such as string, number, and boolean, are not supported. Note: The lack of support for storing primitive types means that the type passed to the **connect** API cannot be a primitive type. However, the class passed to **connect** can contain primitive types.
    

#### Use Scenarios

## Using AppStorageV2

AppStorageV2 provides the **connect** API to enable data modification and synchronization. When modified data is decorated with @Trace, changes automatically trigger UI re-rendering. Note that the **remove** API only deletes data from AppStorageV2 without affecting already instantiated component data.

import { AppStorageV2 } from '@kit.ArkUI';

@ObservedV2
class Message {
  @Trace public userID: number;
  public userName: string;

  constructor(userID?: number, userName?: string) {
    this.userID = userID ?? 1;
    this.userName = userName ?? 'Jack';
  }
}

@Entry
@ComponentV2
struct Index {
  // Use connect to create an object with key Message in AppStorageV2.
  // Changes to the return value of connect will be synchronized back to AppStorageV2.
  @Local message: Message = AppStorageV2.connect<Message>(Message, () => new Message())!;

  build() {
    Column() {
      // Modifying class properties decorated with @Trace will synchronously update the UI.
      Button(\`Index userID: ${this.message.userID}\`)
        .onClick(() => {
          this.message.userID += 1;
        })
      // Modifying class properties not decorated with @Trace will not update the UI, but changes are still synchronized back to AppStorageV2.
      Button(\`Index userName: ${this.message.userName}\`)
        .onClick(() => {
          this.message.userName += 'suf';
        })
      // Clicking the button deletes the object with key Message from AppStorageV2.
      // After removal, changes to the parent component's userId are still synchronized to the child component, because remove only deletes the object from AppStorageV2 and does not affect the existing component data.
      Button('remove key: Message')
        .onClick(() => {
          AppStorageV2.remove<Message>(Message);
        })
      // Clicking the button adds an object with key Message to AppStorageV2.
      // After removal, when the key is re-added and the userID in both parent and child components is modified, it is found that the data is out of sync. Once the child component reconnects via connect(), the data becomes consistent again.
      Button('connect key: Message')
        .onClick(() => {
          this.message = AppStorageV2.connect<Message>(Message, () => new Message(5, 'Rose'))!;
        })
      Divider()
      Child()
    }
    .width('100%')
    .height('100%')
  }
}

@ComponentV2
struct Child {
  // Use connect to obtain the object with key Message from AppStorageV2 (created in the parent component).
  @Local message: Message = AppStorageV2.connect<Message>(Message, () => new Message())!;
  @Local name: string = this.message.userName;

  build() {
    Column() {
      // Modifying @Trace decorated properties updates the UI, and the change is propagated to the parent component.
      Button(\`Child userID: ${this.message.userID}\`)
        .onClick(() => {
          this.message.userID += 5;
        })
      // After the userName property is modified in the parent component, clicking the name button synchronizes the parent's class property changes.
      Button(\`Child name: ${this.name}\`)
        .onClick(() => {
          this.name = this.message.userName;
        })
      // Clicking the button deletes the object with key Message from AppStorageV2.
      Button('remove key: Message')
        .onClick(() => {
          AppStorageV2.remove<Message>(Message);
        })
      // Clicking the button adds an object with key Message to AppStorageV2.
      Button('connect key: Message')
        .onClick(() => {
          this.message = AppStorageV2.connect<Message>(Message, () => new Message(10, 'Lucy'))!;
        })
    }
    .width('100%')
    .height('100%')
  }
}

## Storing Data Between Two Pages

Data page

// Data center.
// Sample.ets
@ObservedV2
export class Sample {
  @Trace public p1: number = 0;
  public p2: number = 10;
}

Page 1

import { AppStorageV2 } from '@kit.ArkUI';
import { Sample } from './Sample';

@Entry
@ComponentV2
struct PageOne {
  // Create a key-value pair with Sample as the key in AppStorageV2 (if the key exists, existing data in AppStorageV2 is returned) and associate it with prop.
  @Local prop: Sample = AppStorageV2.connect(Sample, () => new Sample())!;
  pageStack: NavPathStack = new NavPathStack();

  build() {
    Navigation(this.pageStack) {
      Column() {
        Button('Go to pageTwo')
          .onClick(() => {
            this.pageStack.pushPathByName('PageTwo', null);
          })

        Button('PageOne connect the key Sample')
          .onClick(() => {
            // Create a key-value pair with Sample as the key in AppStorageV2 (if the key exists, existing data in AppStorageV2 is returned) and associate it with prop.
            this.prop = AppStorageV2.connect(Sample, 'Sample', () => new Sample())!;
          })

        Button('PageOne remove the key Sample')
          .onClick(() => {
            // After deletion from AppStorageV2, prop will no longer be associated with the value whose key is Sample.
            AppStorageV2.remove(Sample);
          })

        Text(\`PageOne add 1 to prop.p1: ${this.prop.p1}\`)
          .fontSize(30)
          .onClick(() => {
            this.prop.p1++;
          })

        Text(\`PageOne add 1 to prop.p2: ${this.prop.p2}\`)
          .fontSize(30)
          .onClick(() => {
            // The page is not re-rendered, but the value of p2 is changed.
            this.prop.p2++;
          })

        // Obtain all current keys in AppStorageV2.
        Text(\`all keys in AppStorage: ${AppStorageV2.keys()}\`)
          .fontSize(30)
      }
    }
  }
}

Page 2

import { AppStorageV2 } from '@kit.ArkUI';
import { Sample } from './Sample';

@Builder
export function PageTwoBuilder() {
  PageTwo()
}
@Entry
@ComponentV2
struct PageTwo {
  // Create a key-value pair with Sample as the key in AppStorageV2 (if the key exists, existing data in AppStorageV2 is returned) and associate it with prop.
  @Local prop: Sample = AppStorageV2.connect(Sample, () => new Sample())!;
  pathStack: NavPathStack = new NavPathStack();

  build() {
    NavDestination() {
      Column() {
        Button('PageTwo connect the key Sample1')
          .onClick(() => {
            // Create a key-value pair with Sample1 as the key in AppStorageV2 (if the key exists, existing data in AppStorageV2 is returned) and associate it with prop.
            this.prop = AppStorageV2.connect(Sample, 'Sample1', () => new Sample())!;
          })

        Text(\`PageTwo add 1 to prop.p1: ${this.prop.p1}\`)
          .fontSize(30)
          .onClick(() => {
            this.prop.p1++;
          })

        Text(\`PageTwo add 1 to prop.p2: ${this.prop.p2}\`)
          .fontSize(30)
          .onClick(() => {
            // The page is not re-rendered, but the value of p2 is changed, which is performed after re-initialization.
            this.prop.p2++;
          })

        // Obtain all current keys in AppStorageV2.
        Text(\`all keys in AppStorage: ${AppStorageV2.keys()}\`)
          .fontSize(30)
      }
    }
    .onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack;
    })
  }
}

When using **Navigation**, create a **route\_map.json** file as shown below in the **src/main/resources/base/profile** directory, replacing the value of **pageSourceFile** with the actual path to **PageTwo**. Then, add **"routerMap": "$profile: route\_map"** to the **module.json5** file.

{
  "routerMap": \[
    {
      "name": "PageTwo",
      "pageSourceFile": "src/main/ets/pages/PageTwo.ets",
      "buildFunction": "PageTwoBuilder",
      "data": {
        "description" : "AppStorageV2 example"
      }
    }
  \]
}
