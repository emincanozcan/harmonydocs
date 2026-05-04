# @ohos.app.ability.AppServiceExtensionAbility (ExtensionAbility for Application Background Services)

The AppServiceExtensionAbility module provides extended capabilities for background services, including lifecycle callbacks for creating, destroying, connecting, and disconnecting background services.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/OzGLPvXNSB2Qx1RN4E1EUg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062204Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1E27201015817A97473F03FD07123A9F3BFCA9C2DBB089E1505352EB1576DB6F)

The initial APIs of this module are supported since API version 20. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Constraints

-   Currently, only 2-in-1 devices are supported.
-   To integrate an AppServiceExtensionAbility, applications must request the ACL permission (ohos.permission.SUPPORT\_APP\_SERVICE\_EXTENSION). Currently, the ACL permission is available only to common enterprise applications. For details about how to apply for the permission, see [Declaring Permissions](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/declare-permissions).

#### Lifecycle

The AppServiceExtensionAbility provides the following lifecycle callbacks: [onCreate()](#oncreate), [onRequest()](#onrequest), [onConnect()](#onconnect), [onDisconnect()](#ondisconnect), and [onDestroy()](#ondestroy). You can override the callback methods as required. The following figure shows the AppServiceExtensionAbility lifecycle.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/o0mXoV0TTYO1FoEYYw9q8Q/en-us_image_0000002568765035.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062204Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EDC817C55586B9B27AA2525B590E01564445FF21C25D7CEBDB8CB73C6F7DF860)

-   **onCreate**
    
    Called when an AppServiceExtensionAbility instance is created.
    
-   **onDestroy**
    
    Called when an AppServiceExtensionAbility instance is destroyed.
    
-   **onRequest**
    
    Called when an AppServiceExtensionAbility instance is started by calling [startAppServiceExtensionAbility()](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#startappserviceextensionability20).
    
-   **onConnect**
    
    Called when an AppServiceExtensionAbility instance is connected by calling [connectAppServiceExtensionAbility](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#connectappserviceextensionability20).
    
-   **onDisconnect**
    
    Called when all connections to an AppServiceExtensionAbility instance are interrupted.
    

#### Modules to Import

import { AppServiceExtensionAbility } from '@kit.AbilityKit';

#### AppServiceExtensionAbility

The AppServiceExtensionAbility module provides extended capabilities for background services, including lifecycle callbacks for creating, destroying, connecting, and disconnecting background services.

#### \[h2\]Properties

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| context | [AppServiceExtensionContext](../../dependent-elements-and-definitions/application/appserviceextensioncontext-extensionability-context-for-application-background-s/document.md) | No | No | Context environment for an AppServiceExtensionAbility. This context inherits from [ExtensionContext](../../dependent-elements-and-definitions/application/extensioncontext/document.md). |

#### \[h2\]onCreate

onCreate(want: Want): void

Called when an AppServiceExtensionAbility instance is created. Applications can perform initialization operations, such as registering common event listeners, in this callback.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/AJ3MfK_JQlyryN9AYJm1FQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062204Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E4EE46DBFE5687186CDD372366E8D43901FFBE8A2488F9C005A36E23CB2F9390)

If an AppServiceExtensionAbility instance has already been created, the **onCreate()** callback is not invoked again when the instance is started or connected.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| want | [Want](../../both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Want information about the target AppServiceExtensionAbility instance, including the ability name and bundle name. |

**Example**

import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = '\[AppServiceExtAbility\]';

export default class AppServiceExtAbility extends AppServiceExtensionAbility {
  onCreate(want: Want) {
    hilog.info(0x0000, TAG, \`onCreate, want: ${want.abilityName}\`);
  }
}

#### \[h2\]onDestroy

onDestroy(): void

Called when an AppServiceExtensionAbility instance is destroyed. Applications can perform resource cleanup operations, such as unregistering listeners, in this callback.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Example**

import { AppServiceExtensionAbility } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = '\[AppServiceExtAbility\]';

export default class AppServiceExtAbility extends AppServiceExtensionAbility {
  onDestroy() {
    hilog.info(0x0000, TAG, \`onDestroy\`);
  }
}

#### \[h2\]onRequest

onRequest(want: Want, startId: number): void

Called each time an AppServiceExtensionAbility instance is started by calling [startAppServiceExtensionAbility()](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#startappserviceextensionability20).

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| want | [Want](../../both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Want information about the target AppServiceExtensionAbility instance, including the ability name and bundle name. |
| startId | number | Yes | Number of times the instance has been started. The initial value is **1** for the first start, and it increments automatically for subsequent starts. |

**Example**

import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = '\[AppServiceExtAbility\]';

export default class AppServiceExtAbility extends AppServiceExtensionAbility {
  onRequest(want: Want, startId: number) {
    hilog.info(0x0000, TAG, \`onRequest, want: ${want.abilityName}, startId: ${startId}\`);
  }
}

#### \[h2\]onConnect

onConnect(want: Want): rpc.RemoteObject

Called when an AppServiceExtensionAbility instance is connected by calling [connectAppServiceExtensionAbility](../../dependent-elements-and-definitions/application/uiabilitycontext/document.md#connectappserviceextensionability20).

Applications need to return a RemoteObject in this callback for communication between the client and the server. When an AppServiceExtensionAbility instance is in a connected state, if the caller initiates a new connection, the system returns the cached RemoteObject instead of calling **onConnect()** again.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| want | [Want](../../both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Want information about the target AppServiceExtensionAbility instance, including the ability name and bundle name. |

**Return value**

| Type | Description |
| :-- | :-- |
| [rpc.RemoteObject](../../../../ipc-kit/arkts-apis/ohos-rpc-rpc/document.md#iremoteobject) | A RemoteObject used for communication between the server and client. |

**Example**

import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
import { rpc } from '@kit.IPCKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = '\[AppServiceExtAbility\]';

class StubTest extends rpc.RemoteObject {
  constructor(des: string) {
    super(des);
  }

  onConnect(code: number, data: rpc.MessageSequence, reply: rpc.MessageSequence, option: rpc.MessageOption) {
  }
}

export default class AppServiceExtAbility extends AppServiceExtensionAbility {
  onConnect(want: Want) {
    hilog.info(0x0000, TAG, \`onConnect, want: ${want.abilityName}\`);
    return new StubTest('test');
  }
}

#### \[h2\]onDisconnect

onDisconnect(want: Want): void

Called when all connections to an AppServiceExtensionAbility instance are interrupted.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| want | [Want](../../both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Want information passed by the caller when the AppServiceExtensionAbility instance was most recently started or connected. This includes information such as the ability name and bundle name. |

**Example**

import { AppServiceExtensionAbility, Want } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = '\[AppServiceExtAbility\]';

export default class AppServiceExtAbility extends AppServiceExtensionAbility {
  onDisconnect(want: Want) {
    hilog.info(0x0000, TAG, \`onDisconnect, want: ${want.abilityName}\`);
  }
}
