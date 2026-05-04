# Using AppServiceExtensionAbility for Background Services

#### Overview

Starting from API version 20, you can use the [AppServiceExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability) component to provide background services for your application. Other third-party applications can obtain the services by starting or connecting to this component.

For example, Data Loss Prevention (DLP) software deployed by an enterprise needs to run long-term in the background without a UI, continuously monitor file operations and network traffic, and intercept violations. You can use the AppServiceExtensionAbility component to implement the core background monitoring service.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/JIW6pKuLS42UrdfA1zYQsA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=84D0F19F3F73A4B7866E74E96574485353026A6C17C76871D80C2C937D02D438)

In this document, the component (currently only the UIAbility is supported) that starts or connects to an AppServiceExtensionAbility is called the client, and the AppServiceExtensionAbility is called the server.

#### Constraints

## Device Limitations

The AppServiceExtensionAbility takes effect only on 2-in-1 devices.

## Specification Limitations

-   To integrate an AppServiceExtensionAbility, applications must request the ACL permission (ohos.permission.SUPPORT\_APP\_SERVICE\_EXTENSION). This ACL permission is available only for enterprise applications.
    
-   APIs provided by [Window](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window) cannot be called in the AppServiceExtensionAbility.
    

#### Working Principles

You can launch an AppServiceExtensionAbility from a [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) by either [starting](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startappserviceextensionability20) or [connecting to](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#connectappserviceextensionability20) it.

-   **Starting**: To call [startAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startappserviceextensionability20), the client must be the application to which the AppServiceExtensionAbility belongs, or an application listed in the AppServiceExtensionAbility's trustlist (by configuring the **appIdentifierAllowList** property under the [extensionAbilities](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#extensionabilities) tag).
-   **Connecting**: To call [connectAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#connectappserviceextensionability20), the client must be the application to which the AppServiceExtensionAbility belongs, or an application listed in the AppServiceExtensionAbility's trustlist (by configuring the **appIdentifierAllowList** property under the [extensionAbilities](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#extensionabilities) tag), if the [AppServiceExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability) instance is not started. If the instance is already started, there are no such restrictions.

The table below illustrates several scenarios for starting and connecting.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/nCaw22sxT72bwMa4muAnpw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2DDD936BF396FB6B9CDAFDBAAEB94DFB76741806F96999B4284D2B4C99B6E1AF)

If **Is Client Trusted** is **Yes**, the client belongs to the server's application or is configured in the server's **appIdentifierAllowList**. If it is set to **No**, the client does not belong to the server's application and is not in the server's **appIdentifierAllowList**.

| Client Action | Server Status | Is Client Trusted | Result Description |
| :-- | :-- | :-- | :-- |
| startAppServiceExtensionAbility | Not started | Yes | Success. The server is started via **start**, and its status changes to **Started**. |
| startAppServiceExtensionAbility | Not started | No | Failure. The client is not in the trustlist and cannot start the service. |
| startAppServiceExtensionAbility | Started | Yes | Success. The server is already started; the **start** operation returns success directly. |
| startAppServiceExtensionAbility | Started | No | Failure. The client is not in the trustlist and cannot start the service. |
| connectAppServiceExtensionAbility | Not started | Yes | Success. The server is started via **connect**, and a connection is established. |
| connectAppServiceExtensionAbility | Not started | No | Failure. The client is not in the trustlist and cannot connect to the server. |
| connectAppServiceExtensionAbility | Started | Yes | Success. The server is already started; a connection is established directly. |
| connectAppServiceExtensionAbility | Started | No | Success. The server is already started; a connection is established directly. |

#### Implementing a Background Service

To manually create an AppServiceExtensionAbility in the DevEco Studio project, perform the following steps:

1.  In the **ets** directory of a module in the project, right-click and choose **New > Directory** to create a directory named **myappserviceextability**.
    
2.  Right-click the **myappserviceextability** directory, and choose **New > ArkTS File** to create a file named **MyAppServiceExtAbility.ets**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/XcHckUpGQQOzq5NQ2Cw_iw/en-us_image_0000002537764350.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB20A10214959FBFEF93EF06B52A9641C479D321ADDEBAB446AC3ED436494384)
    
    The directory structure is as follows:
    
    ├── ets
    │ ├── myappserviceextability
    │ │   ├── MyAppServiceExtAbility.ets
    └
    
3.  In the **MyAppServiceExtAbility.ets** file, import the [AppServiceExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability) module. Customize a class that inherits from AppServiceExtensionAbility and implement the lifecycle callbacks.
    
    import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
    import { rpc } from '@kit.IPCKit';
    // ···
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = '\[MyAppServiceExtAbility\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    class StubTest extends rpc.RemoteObject {
      constructor(des: string) {
        super(des);
      }
    
      onRemoteMessageRequest(code: number,
        data: rpc.MessageSequence,
        reply: rpc.MessageSequence,
        options: rpc.MessageOption): boolean | Promise<boolean> {
        // Process messages sent by the client.
        return true;
      }
    }
    
    export default class MyAppServiceExtAbility extends AppServiceExtensionAbility {
      onCreate(want: Want): void {
        let appServiceExtensionContext = this.context;
        hilog.info(DOMAIN\_NUMBER, TAG, \`onCreate, want: ${want.abilityName}\`);
        // ···
      }
    
      onRequest(want: Want, startId: number): void {
        hilog.info(DOMAIN\_NUMBER, TAG, \`onRequest, want: ${want.abilityName}\`);
      }
    
      onConnect(want: Want): rpc.RemoteObject {
        hilog.info(DOMAIN\_NUMBER, TAG, \`onConnect, want: ${want.abilityName}\`);
        return new StubTest('test');
      }
    
      onDisconnect(want: Want): void {
        hilog.info(DOMAIN\_NUMBER, TAG, \`onDisconnect, want: ${want.abilityName}\`);
      }
    
      onDestroy(): void {
        hilog.info(DOMAIN\_NUMBER, TAG, 'onDestroy');
      }
    };
    
4.  Register the AppServiceExtensionAbility in the [module.json5 file](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) of the module in the project. Set **type** to **"appService"** and **srcEntry** to the code path of the AppServiceExtensionAbility component.
    
    {
      "module": {
        // ···
        "extensionAbilities": \[
        // ···
          {
            "name": "MyAppServiceExtAbility",
            "description": "appService",
            "type": "appService",
            "exported": true,
            "srcEntry": "./ets/myappserviceextability/MyAppServiceExtAbility.ets",
            "appIdentifierAllowList": \[
              // Fill in the list of clients that are allowed to start this background service in appIdentifiers.
            \],
          }
        \]
      }
    }
    

#### Starting a Background Service

An application uses [startAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startappserviceextensionability20) to start a background service. The [onRequest()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability#onrequest) callback is invoked, through which the background service receives the [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) object passed by the caller. After the background service is started, its lifecycle is independent of the client. In other words, even if the client is destroyed, the background service remains alive. Therefore, the background service must be stopped by calling [terminateSelf()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/-apis-inner-application-appserviceextensioncontext#terminateself) when its work is complete. Alternatively, another component can call [stopAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#stopappserviceextensionability20) to stop the background service.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/FeurATHoSraJfKtBpwpnsg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6ACDDB7F842FB6E5ADC609840EFFFD6FBAA4FCBF02617644F049CE2CB3735F75)

When the AppServiceExtensionAbility is started by means of starting and has no active connections, its process may be suspended. For details, see [Introduction to Background Tasks Kit](../../../../../background-tasks-kit/about-this-kit/document.md).

-   Start a new [AppServiceExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability) in an application. For details about how to obtain the context, see [Obtaining the Context of UIAbility](../../uiability-component/uiability-usage/document.md#obtaining-the-context-of-uiability).
    
    import { common, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[StartAppServiceExt\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct StartAppServiceExt {
      build() {
        Column() {
        // ···
          List({ initialIndex: 0 }) {
            ListItem() {
              Row() {
                // ···
              }
            // ···
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                let want: Want = {
                  deviceId: '',
                  bundleName: 'com.samples.appserviceextensionability',
                  abilityName: 'MyAppServiceExtAbility'
                };
                context.startAppServiceExtensionAbility(want).then(() => {
                  hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in starting AppServiceExtensionAbility.');
                  // The background service is started.
                  this.getUIContext().getPromptAction().showToast({
                    message: 'SuccessfullyStartBackendService'
                  });
                }).catch((err: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG,
                    \`Failed to start AppServiceExtensionAbility. Code is ${err.code}, message is ${err.message}\`);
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
    
-   Stop the [AppServiceExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability) in the application.
    
    import { common, Want } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[StopAppServiceExt\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    @Entry
    @Component
    struct StopAppServiceExt {
      build() {
        Column() {
        // ···
          List({ initialIndex: 0 }) {
            ListItem() {
              Row() {
                // ···
              }
            // ···
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                let want: Want = {
                  deviceId: '',
                  bundleName: 'com.samples.appserviceextensionability',
                  abilityName: 'MyAppServiceExtAbility'
                };
                context.stopAppServiceExtensionAbility(want).then(() => {
                  hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in stopping AppServiceExtensionAbility.');
                  this.getUIContext().getPromptAction().showToast({
                    message: 'SuccessfullyStoppedAStartedBackendService'
                  });
                }).catch((err: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG,
                    \`Failed to stop AppServiceExtensionAbility. Code is ${err.code}, message is ${err.message}\`);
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
    
-   Enable the [AppServiceExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability) to stop itself.
    
    import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
    // ···
    import { BusinessError } from '@kit.BasicServicesKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = '\[MyAppServiceExtAbility\]';
    // ···
    
    export default class MyAppServiceExtAbility extends AppServiceExtensionAbility {
      onCreate(want: Want): void {
        // ···
        // Execute the service logic.
        this.context.terminateSelf().then(() => {
          hilog.info(0x0000, TAG, '----------- terminateSelf succeed -----------');
        }).catch((error: BusinessError) => {
          hilog.error(0x0000, TAG, \`terminateSelf failed, error.code: ${error.code}, error.message: $   {error.message}\`);
        });
      }
    
    // ···
    };
    

#### Connecting to a Background Service

## Connecting to an AppServiceExtensionAbility

The client can connect to a background service (specified in the Want object) through [connectAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#connectappserviceextensionability20). The [onConnect()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-appserviceextensionability#onconnect) callback is invoked, through which the background service receives the [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) object passed by the client.

The server-side AppServiceExtensionAbility component returns an [IRemoteObject](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#iremoteobject) to the client via the [onConnect()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-connectoptions#onconnect) method in [ConnectOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-connectoptions) during its own **onConnect()** callback. Through this IRemoteObject, you can define communication interfaces for RPC interaction between the client and server. Multiple clients can simultaneously connect to the same background service. After a client finishes the interaction, it must call [disconnectAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#disconnectappserviceextensionability20) to disconnect from the service. If all clients connected to a background service are disconnected, the system destroys the service.

-   Call [connectAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#connectappserviceextensionability20) to establish a connection to a background service. For details about how to obtain the context, see [Obtaining the Context of UIAbility](../../uiability-component/uiability-usage/document.md#obtaining-the-context-of-uiability).
    
    import { common, Want } from '@kit.AbilityKit';
    import { rpc } from '@kit.IPCKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = '\[ConnectAppServiceExt\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    let connectionId: number;
    let want: Want = {
      deviceId: '',
      bundleName: 'com.samples.appserviceextensionability',
      abilityName: 'MyAppServiceExtAbility'
    };
    
    let options: common.ConnectOptions = {
      onConnect(elementName, remote: rpc.IRemoteObject): void {
        hilog.info(DOMAIN\_NUMBER, TAG, 'onConnect callback');
        if (remote === null) {
          hilog.info(DOMAIN\_NUMBER, TAG, \`onConnect remote is null\`);
          return;
        }
        // Use remote for communication.
      },
      onDisconnect(elementName): void {
        hilog.info(DOMAIN\_NUMBER, TAG, 'onDisconnect callback');
      },
      onFailed(code: number): void {
        hilog.info(DOMAIN\_NUMBER, TAG, 'onFailed callback', JSON.stringify(code));
      }
    };
    
    @Entry
    @Component
    struct ConnectAppServiceExt {
      build() {
        Column() {
        // ···
          List({ initialIndex: 0 }) {
            ListItem() {
              Row() {
                // ···
              }
            // ···
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                // Save the connection ID, which will be used when the background service is disconnected.
                connectionId = context.connectAppServiceExtensionAbility(want, options);
                // The background service is connected.
                this.getUIContext().getPromptAction().showToast({
                  message: 'SuccessfullyConnectBackendService'
                });
                hilog.info(DOMAIN\_NUMBER, TAG, \`connectionId is : ${connectionId}\`);
              })
            }
    
            // ···
          }
    
        // ···
        }
    
        // ···
      }
    }
    
-   Use [disconnectAppServiceExtensionAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#disconnectappserviceextensionability20) to disconnect from the background service.
    
    import { common } from '@kit.AbilityKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    const TAG: string = '\[DisConnectAppServiceExt\]';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    let connectionId: number;
    
    @Entry
    @Component
    struct DisConnectAppServiceExt {
      build() {
        Column() {
        // ···
          List({ initialIndex: 0 }) {
            ListItem() {
              Row() {
                // ···
              }
            // ···
              .onClick(() => {
                let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
                // connectionId is returned when connectServiceExtensionAbility is called and needs to be manually maintained.
                context.disconnectAppServiceExtensionAbility(connectionId).then(() => {
                  hilog.info(DOMAIN\_NUMBER, TAG, 'disconnectAppServiceExtensionAbility success');
                  // The background service is disconnected.
                  this.getUIContext().getPromptAction().showToast({
                    message: 'SuccessfullyDisconnectBackendService'
                  });
                }).catch((error: BusinessError) => {
                  hilog.error(DOMAIN\_NUMBER, TAG, 'disconnectAppServiceExtensionAbility failed');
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
    

## Communication Between the Client and Server

After obtaining the [rpc.IRemoteObject](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#iremoteobject) from the [onConnect()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-connectoptions#onconnect) lifecycle callback, the client can communicate with the server.

**Client**: Call [sendMessageRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#sendmessagerequest9) to send messages to the server.

import { common, Want } from '@kit.AbilityKit';
import { rpc } from '@kit.IPCKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

const TAG: string = '\[ClientServerExt\]';
const DOMAIN\_NUMBER: number = 0xFF00;
const REQUEST\_CODE = 1;
let connectionId: number;
let want: Want = {
  deviceId: '',
  bundleName: 'com.samples.appserviceextensionability',
  abilityName: 'MyAppServiceExtAbility'
};
let options: common.ConnectOptions = {
  onConnect(elementName, remote): void {
    hilog.info(DOMAIN\_NUMBER, TAG, 'onConnect callback');
    if (remote === null) {
      hilog.info(DOMAIN\_NUMBER, TAG, \`onConnect remote is null\`);
      return;
    }
    let option = new rpc.MessageOption();
    let data = new rpc.MessageSequence();
    let reply = new rpc.MessageSequence();

    //Write the request data.
    data.writeInt(1);
    data.writeInt(2);

    remote.sendMessageRequest(REQUEST\_CODE, data, reply, option).then((ret: rpc.RequestResult) => {
      if (ret.errCode === 0) {
        hilog.info(DOMAIN\_NUMBER, TAG, \`sendRequest got result\`);
        let sum = ret.reply.readInt();
        hilog.info(DOMAIN\_NUMBER, TAG, \`sendRequest success, sum:${sum}\`);
      } else {
        hilog.error(DOMAIN\_NUMBER, TAG, \`sendRequest failed\`);
      }
    }).catch((error: BusinessError) => {
      hilog.error(DOMAIN\_NUMBER, TAG, \`sendRequest failed, ${JSON.stringify(error)}\`);
    });
  },
  onDisconnect(elementName): void {
    hilog.info(DOMAIN\_NUMBER, TAG, 'onDisconnect callback');
  },
  onFailed(code): void {
    hilog.info(DOMAIN\_NUMBER, TAG, 'onFailed callback');
  }
};

// Call the code related to connectAppServiceExtensionAbility.

@Entry
@Component
struct ClientServerExt {
  build() {
    Column() {
    // ···
      List({ initialIndex: 0 }) {
        ListItem() {
          Row() {
            // ···
          }
        // ···
          .onClick(() => {
            let context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext
            connectionId = context.connectAppServiceExtensionAbility(want, options);
            hilog.info(DOMAIN\_NUMBER, TAG, \`connectionId is : ${connectionId}\`);
          })
        }
      }
    // ···
    }
  }
}

**Server**: Call [onRemoteMessageRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#onremotemessagerequest9) to receive the messages sent by the client.

import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
import { rpc } from '@kit.IPCKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = '\[MyAppServiceExtAbility\]';
const DOMAIN\_NUMBER: number = 0xFF00;

// You need to implement APIs in this class.
class Stub extends rpc.RemoteObject {
  onRemoteMessageRequest(code: number,
    data: rpc.MessageSequence,
    reply: rpc.MessageSequence,
    options: rpc.MessageOption): boolean | Promise<boolean> {
    hilog.info(DOMAIN\_NUMBER, TAG, 'onRemoteMessageRequest');
    let sum = data.readInt() + data.readInt();
    reply.writeInt(sum);
    return true;
  }
}

// Server implementation.
export default class MyAppServiceExtAbility extends AppServiceExtensionAbility {
  onCreate(want: Want): void {
    hilog.info(DOMAIN\_NUMBER, TAG, 'MyAppServiceExtAbility onCreate');
  }

  onDestroy(): void {
    hilog.info(DOMAIN\_NUMBER, TAG, 'MyAppServiceExtAbility onDestroy');
  }

  onConnect(want: Want): rpc.RemoteObject {
    hilog.info(DOMAIN\_NUMBER, TAG, 'MyAppServiceExtAbility onConnect');
    return new Stub('test');
  }

  onDisconnect(): void {
    hilog.info(DOMAIN\_NUMBER, TAG, 'MyAppServiceExtAbility onDisconnect');
  }
}

## Client Identity Verification by the Server

If your AppServiceExtensionAbility provides sensitive operations, verify the client's identity with one of the following approaches.

**Verifying the Client Identity Based on callerTokenId**

Call [getCallingTokenId()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#getcallingtokenid8) to obtain the token ID of the client, and then call [verifyAccessTokenSync()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-abilityaccessctrl#verifyaccesstokensync9) to check whether the client has the required permission. Currently, the system does not support permission customization. Therefore, only [system-defined permissions](../../../../../../system/security/application-access-control/application-permission-management/application-permissions/document.md) can be verified. The sample code is as follows:

import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
import { abilityAccessCtrl, bundleManager } from '@kit.AbilityKit';
import { rpc } from '@kit.IPCKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

const TAG: string = '\[AppServiceExtImpl\]';
const DOMAIN\_NUMBER: number = 0xFF00;

// You need to implement APIs in this class.

class Stub extends rpc.RemoteObject {
  onRemoteMessageRequest(
    code: number,
    data: rpc.MessageSequence,
    reply: rpc.MessageSequence,
    options: rpc.MessageOption): boolean | Promise<boolean> {
    // Implement service logic.
    hilog.info(DOMAIN\_NUMBER, TAG, \`onRemoteMessageRequest: ${data}\`);
    let callerUid = rpc.IPCSkeleton.getCallingUid();
    bundleManager.getBundleNameByUid(callerUid).then((callerBundleName) => {
      hilog.info(DOMAIN\_NUMBER, TAG, 'getBundleNameByUid: ' + callerBundleName);
      // Identify the bundle name of the client.
      if (callerBundleName !== 'com.samples.stagemodelabilitydevelop') { // The verification fails.
        hilog.info(DOMAIN\_NUMBER, TAG, 'The caller bundle is not in trustlist, reject');
        return;
      }
      // The verification is successful, and service logic is executed normally.
    }).catch((err: BusinessError) => {
      hilog.error(DOMAIN\_NUMBER, TAG, 'getBundleNameByUid failed: ' + err.message);
    });

    let callerTokenId = rpc.IPCSkeleton.getCallingTokenId();
    let accessManager = abilityAccessCtrl.createAtManager();
    // The permission to be verified varies depending on the service requirements. ohos.permission.GET\_BUNDLE\_INFO\_PRIVILEGED is only an example.
    let grantStatus = accessManager.verifyAccessTokenSync(callerTokenId, 'ohos.permission.GET\_BUNDLE\_INFO\_PRIVILEGED');
    if (grantStatus === abilityAccessCtrl.GrantStatus.PERMISSION\_DENIED) {
      hilog.error(DOMAIN\_NUMBER, TAG, 'PERMISSION\_DENIED');
      return false;
    }
    hilog.info(DOMAIN\_NUMBER, TAG, 'verify access token success.');
    return true;
  }
}

export default class MyAppServiceExtAbility extends AppServiceExtensionAbility {
  onConnect(want: Want): rpc.RemoteObject {
    return new Stub('test');
  }
  // Other lifecycle states.
}
