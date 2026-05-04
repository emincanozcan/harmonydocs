# @ohos.continuation.continuationManager (Continuation/Collaboration Management)

The continuationManager module provides the continuation/collaboration management entry. You can use the APIs of this module to connect to and cancel the continuation/collaboration management service, subscribe to and unsubscribe from device connection events, start the device selection module, and update the device connection state.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/1OrEtPJvTGSnu0s_S6vgoQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=00BD6E972B582045A4AF13A977B7B84EF91087C2AB96CB403E7639C686666214)

The initial APIs of this module have been supported since API version 8 and deprecated since API version 22. You are advised to use the APIs in [Distributed Device Management](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md) instead.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { continuationManager } from '@kit.AbilityKit';

#### continuationManager.register(deprecated)

register(callback: AsyncCallback<number>): void

Registers the continuation management service and obtains a token. This API does not involve any filter parameters and uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/9olLTYjjQROJd3JgSfulrw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=498F0E26A683402D8774DA8DC1614D78F78DFD51A76B36F6818D5759E5F449BC)

This API has been deprecated since API version 9. You are advised to use [ondevicestatechange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| callback | AsyncCallback<number> | Yes | Callback used to return the token generated after the continuation management service is connected. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
continuationManager.register((err, data) => {
  if (err.code != 0) {
    console.error('register failed, cause: ' + JSON.stringify(err));
    return;
  }
  console.info('register finished, ' + JSON.stringify(data));
  token = data;
});

#### continuationManager.register(deprecated)

register(options: ContinuationExtraParams, callback: AsyncCallback<number>): void

Registers the continuation management service and obtains a token. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/i0aBvmj2QOOHX3r_xGtnBA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FA6F3FCBC79C517EB89998FACB40950CA0B19F1720FD39EA9C4A4D35FFAAB621)

This API has been deprecated since API version 9. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | Yes | Extra parameters used to filter the list of available devices. |
| callback | AsyncCallback<number> | Yes | Callback used to return the token generated after the continuation management service is connected. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
continuationManager.register(
  {
    deviceType: \["00E"\]
  },
  (err, data) => {
    if (err.code != 0) {
      console.error('register failed, cause: ' + JSON.stringify(err));
      return;
    }
    console.info('register finished, ' + JSON.stringify(data));
    token = data;
});

#### continuationManager.register(deprecated)

register(options?: ContinuationExtraParams): Promise<number>

Registers the continuation management service and obtains a token. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/YeaO0ojmQ3ic8AvOC5_gCA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=396664B3FBA8F905114211BFA4472602F5D129B56B5A6036968CE2DCE57B0757)

This API has been deprecated since API version 9. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | No | Extra parameters used to filter the list of available devices. This parameter can be null. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<number> | Promise used to return the token generated after the continuation management service is connected. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = -1;
continuationManager.register(
  { deviceType: \["00E"\] }).then((data) => {
    console.info('register finished, ' + JSON.stringify(data));
    token = data;
  }).catch((err: BusinessError) => {
    console.error('register failed, cause: ' + JSON.stringify(err));
});

#### continuationManager.registerContinuation(deprecated)

registerContinuation(callback: AsyncCallback<number>): void

Registers the continuation management service and obtains a token. This API does not involve any filter parameters and uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/N8aLaFIbR3ysL-24sfOl7g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6D2075F6002B63DA89364F25EA3C1C3E706760B427821709CFE88F97D69ED304)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| callback | AsyncCallback<number> | Yes | Callback used to return the token generated after the continuation management service is connected. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600003 | The number of token registration times has reached the upper limit. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
try {
  continuationManager.registerContinuation((err, data) => {
    if (err.code != 0) {
      console.error('registerContinuation failed, cause: ' + JSON.stringify(err));
      return;
    }
    console.info('registerContinuation finished, ' + JSON.stringify(data));
    token = data;
  });
} catch (err) {
  console.error('registerContinuation failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.registerContinuation(deprecated)

registerContinuation(options: ContinuationExtraParams, callback: AsyncCallback<number>): void

Registers the continuation management service and obtains a token. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/VqLzGSiRQMGibBMocOY_4Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65D984A6F16323133966E1DEFA7097EDC7FCDAF40FD945D3E4907BDC3D45BF2B)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | Yes | Extra parameters used to filter the list of available devices. |
| callback | AsyncCallback<number> | Yes | Callback used to return the token generated after the continuation management service is connected. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600003 | The number of token registration times has reached the upper limit. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
try {
  continuationManager.registerContinuation(
    {
      deviceType: \["00E"\]
    },
    (err, data) => {
      if (err.code != 0) {
        console.error('registerContinuation failed, cause: ' + JSON.stringify(err));
        return;
      }
      console.info('registerContinuation finished, ' + JSON.stringify(data));
      token = data;
  });
} catch (err) {
  console.error('registerContinuation failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.registerContinuation(deprecated)

registerContinuation(options?: ContinuationExtraParams): Promise<number>

Registers the continuation management service and obtains a token. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/1Z7huczkQKiqtxQjSNGahw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5EAD12916D57F68625CC0B1B88FD729C3A8663440931D4A33FB2188F79C23B52)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | No | Extra parameters used to filter the list of available devices. This parameter can be null. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<number> | Promise used to return the token generated after the continuation management service is connected. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600003 | The number of token registration times has reached the upper limit. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = -1;
try {
  continuationManager.registerContinuation(
    {
      deviceType: \["00E"\]
    }).then((data) => {
      console.info('registerContinuation finished, ' + JSON.stringify(data));
      token = data;
    }).catch((err: BusinessError) => {
      console.error('registerContinuation failed, cause: ' + JSON.stringify(err));
  });
} catch (err) {
  console.error('registerContinuation failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.on('deviceConnect')(deprecated)

on(type: 'deviceConnect', callback: Callback<ContinuationResult>): void

Subscribes to device connection events. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/IW_9mTlwTO2Km874WgEyqQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=076CE92D207FC1B689DEF2B0DADEEB19CFB08802EDA8F1D28678166B04A6C56F)

This API has been deprecated since API version 9. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceConnect**. |
| callback | Callback<[ContinuationResult](../continuation/continuationresult/document.md)\> | Yes | Callback invoked when a device is selected from the device list provided by the device selection module. This callback returns the device ID, type, and name. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

continuationManager.on("deviceConnect", (data) => {
  console.info('onDeviceConnect deviceId: ' + JSON.stringify(data.id));
  console.info('onDeviceConnect deviceType: ' + JSON.stringify(data.type));
  console.info('onDeviceConnect deviceName: ' + JSON.stringify(data.name));
});

#### continuationManager.on('deviceDisconnect')(deprecated)

on(type: 'deviceDisconnect', callback: Callback<string>): void

Subscribes to device disconnection events. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/dQhs0EYuQT-EX3YVnVmQvQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=69A0C6A45C6AB6BC90DBE4A52FEED5AFFC0C6317831F66EC7EFCFC5DE5937A35)

This API has been deprecated since API version 9. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceDisconnect**. |
| callback | Callback<string> | Yes | Callback invoked when a device is unselected from the device list provided by the device selection module. This callback returns the device ID. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

continuationManager.on("deviceDisconnect", (data) => {
  console.info('onDeviceDisconnect deviceId: ' + JSON.stringify(data));
});

#### continuationManager.off('deviceConnect')(deprecated)

off(type: 'deviceConnect', callback?: Callback<ContinuationResult>): void

Unsubscribes from device connection events. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/uimXRHgxTPKSxVZEmVE1KA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C95419CB0DAD11889542D0106D82980F9B8B25EEA9F34C2AA2FDF1ECB8D3E45F)

This API has been deprecated since API version 9. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceConnect**. |
| callback | Callback<[ContinuationResult](../continuation/continuationresult/document.md)\> | No | Callback invoked when a device is selected from the device list provided by the device selection module. This callback returns the device ID, type, and name. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

continuationManager.off("deviceConnect", (data) => {
  console.info('onDeviceConnect deviceId: ' + JSON.stringify(data.id));
  console.info('onDeviceConnect deviceType: ' + JSON.stringify(data.type));
  console.info('onDeviceConnect deviceName: ' + JSON.stringify(data.name));
});

#### continuationManager.off('deviceDisconnect')(deprecated)

off(type: 'deviceDisconnect', callback?: Callback<string>): void

Unsubscribes from device disconnection events. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/cfySVNEwR_2oNxA-kSAASw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2F82C421769581ABC80AC6EC99D91BA5ABC53BC405E7EC56A971F56FB9252EFA)

This API has been deprecated since API version 9. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceDisconnect**. |
| callback | Callback<string> | No | Callback invoked when a device is unselected from the device list provided by the device selection module. This callback returns the device ID. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

continuationManager.off("deviceDisconnect", (data) => {
  console.info('onDeviceDisconnect deviceId: ' + JSON.stringify(data));
});

#### continuationManager.on('deviceSelected')(deprecated)

on(type: 'deviceSelected', token: number, callback: Callback<Array<ContinuationResult>>): void

Subscribes to device connection events. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/fTR9K2UmT3uU41zu6cQhwA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A5EF77F3A2FA3F2271908CD5BE842543F1773D9E62E8A1332DF412F83D01540A)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceSelected**. |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| callback | Callback<Array<[ContinuationResult](../continuation/continuationresult/document.md)\>> | Yes | Callback invoked when a device is selected from the device list provided by the device selection module. This callback returns the device ID, type, and name. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |
| 16600004 | The specified callback has been registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
try {
  continuationManager.on("deviceSelected", token, (data) => {
    console.info('onDeviceSelected len: ' + data.length);
    for (let i = 0; i < data.length; i++) {
      console.info('onDeviceSelected deviceId: ' + JSON.stringify(data\[i\].id));
      console.info('onDeviceSelected deviceType: ' + JSON.stringify(data\[i\].type));
      console.info('onDeviceSelected deviceName: ' + JSON.stringify(data\[i\].name));
    }
  });
} catch (err) {
  console.error('on failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.on('deviceUnselected')(deprecated)

on(type: 'deviceUnselected', token: number, callback: Callback<Array<ContinuationResult>>): void

Subscribes to device disconnection events. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/8YfSX-_ISXyjAkghQWIKMg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C7DA76328CCDAF6A58D234F58136F54AC5B8C37264525A70E8AA1E1F231D5B69)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [onDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#ondevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceUnselected**. |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| callback | Callback<Array<[ContinuationResult](../continuation/continuationresult/document.md)\>> | Yes | Callback invoked when a device is unselected from the device list provided by the device selection module. This callback returns the device ID, type, and name. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |
| 16600004 | The specified callback has been registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
try {
  continuationManager.on("deviceUnselected", token, (data) => {
    console.info('onDeviceUnselected len: ' + data.length);
    for (let i = 0; i < data.length; i++) {
      console.info('onDeviceUnselected deviceId: ' + JSON.stringify(data\[i\].id));
      console.info('onDeviceUnselected deviceType: ' + JSON.stringify(data\[i\].type));
      console.info('onDeviceUnselected deviceName: ' + JSON.stringify(data\[i\].name));
    }
    console.info('onDeviceUnselected finished.');
  });
} catch (err) {
  console.error('on failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.off('deviceSelected')(deprecated)

off(type: 'deviceSelected', token: number): void

Unsubscribes from device connection events.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/kXJLj1hRSaKtRvq_BqwTIA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F1B6CB9B1AAC4C1DA407A8A355EB48691A29860559D08F99F654EA5C7C1262E4)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceSelected**. |
| token | number | Yes | Token obtained after the registration of the continuation management service. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |
| 16600004 | The specified callback has been registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
try {
  continuationManager.off("deviceSelected", token);
} catch (err) {
  console.error('off failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.off('deviceUnselected')(deprecated)

off(type: 'deviceUnselected', token: number): void

Unsubscribes from device disconnection events.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/CxmHtGipSPSXYKdqRcxgRA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D3E6FDA60F28050C1ECB832D5ED5C95102A67ECA14CA60DC11EF5AECD1E97395)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | string | Yes | Event type. The value is fixed at **deviceUnselected**. |
| token | number | Yes | Token obtained after the registration of the continuation management service. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |
| 16600004 | The specified callback has been registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
try {
  continuationManager.off("deviceUnselected", token);
} catch (err) {
  console.error('off failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.startDeviceManager(deprecated)

startDeviceManager(token: number, callback: AsyncCallback<void>): void

Starts the device selection module to show the list of available devices on the network. This API does not involve any filter parameters and uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/i72ziNgsTPaQZUNz6VcOLg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0945C21CE8FB28CBA124F97083BC0BF351B5F4517BCEFF43DFDA13D70BE9B2CF)

This API has been deprecated since API version 9. You are advised to use [startDiscovering](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#startdiscovering) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the module is started, **err** is **undefined**; otherwise, **err** is an error object. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
continuationManager.startDeviceManager(token, (err) => {
  if (err.code != 0) {
    console.error('startDeviceManager failed, cause: ' + JSON.stringify(err));
    return;
  }
  console.info('startDeviceManager finished. ');
});

#### continuationManager.startDeviceManager(deprecated)

startDeviceManager(token: number, options: ContinuationExtraParams, callback: AsyncCallback<void>): void

Starts the device selection module to show the list of available devices on the network. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/H8LCnqorQ0W4MGZfiweQ6A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=459D12A26377BDC59CE7CB90607AA0CF61C230BF8D6C0596BC71E2A9CBF66053)

This API has been deprecated since API version 9. You are advised to use [startDiscovering](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#startdiscovering) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | Yes | Extra parameters used to filter the list of available devices. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the module is started, **err** is **undefined**; otherwise, **err** is an error object. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
continuationManager.startDeviceManager(
  token,
  {
    deviceType: \["00E"\]
  },
  (err) => {
    if (err.code != 0) {
      console.error('startDeviceManager failed, cause: ' + JSON.stringify(err));
      return;
    }
    console.info('startDeviceManager finished. ');
});

#### continuationManager.startDeviceManager(deprecated)

startDeviceManager(token: number, options?: ContinuationExtraParams): Promise<void>

Starts the device selection module to show the list of available devices on the network. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/AS-P8whpTJSnzeuZFOH1Qg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=33C775444AFE29A7F9B391D8B24D825F3C28C9C56C85DBC26FE31C045E8AB0AA)

This API has been deprecated since API version 9. You are advised to use [startDiscovering](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#startdiscovering) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | No | Extra parameters used to filter the list of available devices. This parameter can be null. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise used to return the result. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = -1;
continuationManager.startDeviceManager(
  token,
  {
    deviceType: \["00E"\]
  }).then(() => {
    console.info('startDeviceManager finished. ');
  }).catch((err: BusinessError) => {
    console.error('startDeviceManager failed, cause: ' + JSON.stringify(err));
});

#### continuationManager.startContinuationDeviceManager(deprecated)

startContinuationDeviceManager(token: number, callback: AsyncCallback<void>): void

Starts the device selection module to show the list of available devices on the network. This API does not involve any filter parameters and uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/q2m0za5VTomrZnTzPD-m8g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=06818FBCD4FC0ADB46E7A6EF97F613EA09961B524E6DDC1E5A7D8EDEA05EDAA2)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [startDiscovering](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#startdiscovering) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the module is started, **err** is **undefined**; otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
try {
  continuationManager.startContinuationDeviceManager(token, (err) => {
    if (err.code != 0) {
      console.error('startContinuationDeviceManager failed, cause: ' + JSON.stringify(err));
      return;
    }
    console.info('startContinuationDeviceManager finished. ');
  });
} catch (err) {
  console.error('startContinuationDeviceManager failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.startContinuationDeviceManager(deprecated)

startContinuationDeviceManager(token: number, options: ContinuationExtraParams, callback: AsyncCallback<void>): void

Starts the device selection module to show the list of available devices on the network. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/PsCabDPCRiOx4hC3J5QbAg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A2508AB1E31E5B5C14AA66132F2B70342173B50C70F38CB09A129E77D3A21E82)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [startDiscovering](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#startdiscovering) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | Yes | Extra parameters used to filter the list of available devices. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the module is started, **err** is **undefined**; otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
try {
  continuationManager.startContinuationDeviceManager(
    token,
    {
      deviceType: \["00E"\]
    },
    (err) => {
      if (err.code != 0) {
        console.error('startContinuationDeviceManager failed, cause: ' + JSON.stringify(err));
        return;
      }
      console.info('startContinuationDeviceManager finished. ');
  });
} catch (err) {
  console.error('startContinuationDeviceManager failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.startContinuationDeviceManager(deprecated)

startContinuationDeviceManager(token: number, options?: ContinuationExtraParams): Promise<void>

Starts the device selection module to show the list of available devices on the network. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/0zhTAKhmQpSpFpwJ7Odmhw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A769634F3319414FA5A101824D96B9EABEF437D9F755B34F13D8BA8D2AC32179)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [startDiscovering](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#startdiscovering) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| options | [ContinuationExtraParams](../continuation/continuationextraparams/document.md) | No | Extra parameters used to filter the list of available devices. This parameter can be null. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = -1;
try {
  continuationManager.startContinuationDeviceManager(
    token,
    {
      deviceType: \["00E"\]
    }).then(() => {
      console.info('startContinuationDeviceManager finished. ');
    }).catch((err: BusinessError) => {
      console.error('startContinuationDeviceManager failed, cause: ' + JSON.stringify(err));
    });
} catch (err) {
  console.error('startContinuationDeviceManager failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.updateConnectStatus(deprecated)

updateConnectStatus(token: number, deviceId: string, status: DeviceConnectState, callback: AsyncCallback<void>): void

Instructs the device selection module to update the device connection state. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/V9OP5WvaSpSEOoKf245acg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B834969AF392EA3D8D983E2F3A1425ABB2284B54FF83098AE348AFC1580E86C2)

This API has been deprecated since API version 9. You are advised to use [getAvailableDeviceListSync](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#getavailabledevicelistsync) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| deviceId | string | Yes | Device ID. |
| status | [DeviceConnectState](#deviceconnectstatedeprecated) | Yes | Device connection state. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the state is updated, **err** is **undefined**; otherwise, **err** is an error object. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = -1;
let deviceId: string = "test deviceId";
continuationManager.updateConnectStatus(token, deviceId, continuationManager.DeviceConnectState.CONNECTED, (err) => {
  if (err.code != 0) {
    console.error('updateConnectStatus failed, cause: ' + JSON.stringify(err));
    return;
  }
  console.info('updateConnectStatus finished. ');
});

#### continuationManager.updateConnectStatus(deprecated)

updateConnectStatus(token: number, deviceId: string, status: DeviceConnectState): Promise<void>

Instructs the device selection module to update the device connection state. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/_BUUjqKSQD2Xac8SsylFUQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=563E69FB3829A8B3952C663950AB0C518520494B38D844C1F0EED665A3CE4A1B)

This API has been deprecated since API version 9. You are advised to use [getAvailableDeviceListSync](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#getavailabledevicelistsync) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| deviceId | string | Yes | Device ID. |
| status | [DeviceConnectState](#deviceconnectstatedeprecated) | Yes | Device connection state. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise used to return the result. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = 1;
let deviceId: string = "test deviceId";
continuationManager.updateConnectStatus(token, deviceId, continuationManager.DeviceConnectState.CONNECTED)
  .then(() => {
    console.info('updateConnectStatus finished. ');
  })
  .catch((err: BusinessError) => {
    console.error('updateConnectStatus failed, cause: ' + JSON.stringify(err));
});

#### continuationManager.updateContinuationState(deprecated)

updateContinuationState(token: number, deviceId: string, status: DeviceConnectState, callback: AsyncCallback<void>): void

Instructs the device selection module to update the device connection state. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/efYnJRw0Ra2EqcmqTU6OCA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DBB636C4C0CCDB0475D2B7783F4CED092FE33242D35B67E2FE2337B27ABBAEDE)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [getAvailableDeviceListSync](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#getavailabledevicelistsync) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| deviceId | string | Yes | Device ID. |
| status | [DeviceConnectState](#deviceconnectstatedeprecated) | Yes | Device connection state. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the state is updated, **err** is **undefined**; otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
let deviceId: string = "test deviceId";
try {
  continuationManager.updateContinuationState(token, deviceId, continuationManager.DeviceConnectState.CONNECTED, (err) => {
    if (err.code != 0) {
      console.error('updateContinuationState failed, cause: ' + JSON.stringify(err));
      return;
    }
    console.info('updateContinuationState finished. ');
  });
} catch (err) {
  console.error('updateContinuationState failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.updateContinuationState(deprecated)

updateContinuationState(token: number, deviceId: string, status: DeviceConnectState): Promise<void>

Instructs the device selection module to update the device connection state. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/x8q7Rls4TwK3Bd_eAvlRtg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F951C17AB436F3EBEB3BB970DEA1F02C3E6995236FD67433D7BC8D37FB074CAF)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [getAvailableDeviceListSync](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#getavailabledevicelistsync) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| deviceId | string | Yes | Device ID. |
| status | [DeviceConnectState](#deviceconnectstatedeprecated) | Yes | Device connection state. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = 1;
let deviceId: string = "test deviceId";
try {
  continuationManager.updateContinuationState(token, deviceId, continuationManager.DeviceConnectState.CONNECTED)
    .then(() => {
      console.info('updateContinuationState finished. ');
    })
    .catch((err: BusinessError) => {
      console.error('updateContinuationState failed, cause: ' + JSON.stringify(err));
    });
} catch (err) {
  console.error('updateContinuationState failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.unregister(deprecated)

unregister(token: number, callback: AsyncCallback<void>): void

Unregisters the continuation management service by passing the token obtained during registration. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/SDvw8THJQ1CYzujvhQ1H2A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD1A5976B902CA7115609775B12E7A77CFB711A971B859E7FDBA916C3CA6BEE9)

This API has been deprecated since API version 9. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the unregistration is successful, **err** is **undefined**; otherwise, **err** is an error object. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
continuationManager.unregister(token, (err) => {
  if (err.code != 0) {
    console.error('unregister failed, cause: ' + JSON.stringify(err));
    return;
  }
  console.info('unregister finished. ');
});

#### continuationManager.unregister(deprecated)

unregister(token: number): Promise<void>

Unregisters the continuation management service by passing the token obtained during registration. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/YHAlpBiFTBi0WTADzV5asg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F9A93CE06E48D438E9F674154044C9D81BB6F104B5860613177E16BBB1FF1B3A)

This API has been deprecated since API version 9. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise used to return the result. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = 1;
continuationManager.unregister(token)
  .then(() => {
    console.info('unregister finished. ');
  }).catch((err: BusinessError) => {
    console.error('unregister failed, cause: ' + JSON.stringify(err));
});

#### continuationManager.unregisterContinuation(deprecated)

unregisterContinuation(token: number, callback: AsyncCallback<void>): void

Unregisters the continuation management service by passing the token obtained during registration. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/8lMXuqCeQmeCjavlLYHOXQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B609FCA59728DA93EEEEE0E98E07091AD829638546735FC823CF8B0EE0BA9CAA)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the unregistration is successful, **err** is **undefined**; otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';

let token: number = 1;
try {
  continuationManager.unregisterContinuation(token, (err) => {
    if (err.code != 0) {
      console.error('unregisterContinuation failed, cause: ' + JSON.stringify(err));
      return;
    }
    console.info('unregisterContinuation finished. ');
  });
} catch (err) {
  console.error('unregisterContinuation failed, cause: ' + JSON.stringify(err));
}

#### continuationManager.unregisterContinuation(deprecated)

unregisterContinuation(token: number): Promise<void>

Unregisters the continuation management service by passing the token obtained during registration. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/XvxcYEPsQqGB0SRVmoqYiQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8EBE38FA6842E7B40DE65E4BC49A286CC8B5194702BFC61B209297BD81ED8DE9)

This API has been supported since API version 9 and deprecated since API version 22. You are advised to use [offDeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#offdevicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| token | number | Yes | Token obtained after the registration of the continuation management service. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../../../../../api-reference-overview/universal-error-codes/document.md) and [Distributed Scheduler Error Codes](../../../error-codes/distributed-scheduler-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 16600001 | The system ability works abnormally. |
| 16600002 | The specified token or callback is not registered. |

**Example**

import { continuationManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let token: number = -1;
try {
  continuationManager.unregisterContinuation(token).then(() => {
      console.info('unregisterContinuation finished. ');
    }).catch((err: BusinessError) => {
      console.error('unregisterContinuation failed, cause: ' + JSON.stringify(err));
  });
} catch (err) {
  console.error('unregisterContinuation failed, cause: ' + JSON.stringify(err));
}

#### DeviceConnectState(deprecated)

Device connection state.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/-eIok2WzS0GLcgijIVaufA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3F0A1581259EAB480B69968BBF84647DDC7C8C735E684CBB654350FD38596F94)

This API has been deprecated since API version 22. You are advised to use [DeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#devicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

| Name | Value | Description |
| :-- | :-- | :-- |
| IDLE | 0 | The device is in the initial state. |
| CONNECTING | 1 | The device is being connected. |
| CONNECTED | 2 | The device is connected. |
| DISCONNECTING | 3 | The device is being disconnected. |

#### ContinuationMode(deprecated)

Enumerates the continuation modes provided by the device selection module.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/SbZVEF3GRVWlFqSdMlUs8w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=611AC53414E8D7E345D55A275276E54DA5D2F4FEF6E18FD38ED86DCD5AFF2466)

This API has been deprecated since API version 22. You are advised to use [DeviceStateChange](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#devicestatechange) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

| Name | Value | Description |
| :-- | :-- | :-- |
| COLLABORATION\_SINGLE | 0 | Single-choice mode. |
| COLLABORATION\_MULTIPLE | 1 | Multi-choice mode. |

#### ContinuationResult(deprecated)

type ContinuationResult = \_ContinuationResult

Defines the device information returned by the continuation management entry.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/iNboCdZ9STi2sIgA7G8cBg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A52612AC5132EE69E893E396E47F8DF2BF53200FA1C84E320620E333A08C8CC7)

This API has been supported since API version 10 and deprecated since API version 22. You are advised to use [DeviceBasicInfo](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#devicebasicinfo) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

| Type | Description |
| :-- | :-- |
| [\_ContinuationResult](../continuation/continuationresult/document.md) | Device information returned by the continuation management entry. |

#### ContinuationExtraParams(deprecated)

type ContinuationExtraParams = \_ContinuationExtraParams

Defines the extra parameters required by the device selection module in the continuation management entry.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/2rbnEe9AR0eMq9QKqkdP1g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062206Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7D84BA39F343D47640701499CECB080DAC91C2049AAAD74D652BCB1763CEE72E)

This API has been supported since API version 10 and deprecated since API version 22. You are advised to use [DeviceBasicInfo](../../../../../system/network/distributed-service-kit/arkts-apis/ohos-distributeddevicemanager-device-management/document.md#devicebasicinfo) instead.

**Atomic service API**: This API can be used in atomic services since API version 11.

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Ability.DistributedAbilityManager

| Type | Description |
| :-- | :-- |
| [\_ContinuationExtraParams](../continuation/continuationextraparams/document.md) | Extra parameters required by the device selection module in the continuation management entry. |
