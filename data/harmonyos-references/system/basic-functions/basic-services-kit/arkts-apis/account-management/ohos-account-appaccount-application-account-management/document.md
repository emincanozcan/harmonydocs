# @ohos.account.appAccount (Application Account Management)

The **appAccount** module provides APIs for adding, deleting, modifying, and querying application account information, and supports inter-application authentication and distributed data synchronization.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/S-GDA4kRSI-fALm3MYeqcA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=085CDA8B05467D8425EB866AF8A508E4B728A05F586FCD7487B34DD33982DE89)

The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import { appAccount } from '@kit.BasicServicesKit';

#### appAccount.createAppAccountManager

createAppAccountManager(): AppAccountManager

Creates an **AppAccountManager** object.

**System capability**: SystemCapability.Account.AppAccount

**Return value**

| Type | Description |
| :-- | :-- |
| [AppAccountManager](#appaccountmanager) | **AppAccountManager** object created. |

**Example**

let appAccountManager: appAccount.AppAccountManager = appAccount.createAppAccountManager();

#### AppAccountManager

Defines the application account manager, which is used to manage account information of applications.

#### \[h2\]createAccount9+

createAccount(name: string, callback: AsyncCallback<void>): void

Creates an application account with the given name. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300004 | Account already exists. |
| 12300007 | The number of accounts reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.createAccount('WangWu', (err: BusinessError) => {
    if (err) {
      console.error(\`createAccount code: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('createAccount successful.');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`createAccount err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]createAccount9+

createAccount(name: string, options: CreateAccountOptions, callback: AsyncCallback<void>): void

Creates an application account with custom data. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| options | [CreateAccountOptions](#createaccountoptions9) | Yes | Options for creating the application account. You can customize data based on service requirements, but do not add sensitive data (such as passwords and tokens). |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or options. |
| 12300004 | Account already exists. |
| 12300007 | The number of accounts reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let options: appAccount.CreateAccountOptions = {
  customData: {
    age: '10'
  }
}
try {
  appAccountManager.createAccount('LiSi', options, (err: BusinessError) => {
    if (err) {
      console.error(\`createAccount failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('createAccount successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`createAccount exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]createAccount9+

createAccount(name: string, options?: CreateAccountOptions): Promise<void>

Creates an application account with custom data. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| options | [CreateAccountOptions](#createaccountoptions9) | No | 
Options for creating the application account. You can customize data based on service requirements, but do not add sensitive data (such as passwords and tokens).

By default, no value is passed in, which means no additional information needs to be added for the account.

 |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or options. |
| 12300004 | Account already exists. |
| 12300007 | The number of accounts reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let options: appAccount.CreateAccountOptions = {
  customData: {
    age: '10'
  }
}
try {
  appAccountManager.createAccount('LiSi', options).then(() => {
    console.info('createAccount successfully');
  }).catch((err: BusinessError) => {
    console.error(\`createAccount failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`createAccount exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]createAccountImplicitly9+

createAccountImplicitly(owner: string, callback: AuthCallback): void

Creates an application account implicitly based on the specified account owner. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner. |
| 12300007 | The number of accounts reaches the upper limit. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext

  onResultCallback(code: number, result?: appAccount.AuthResult): void {
    console.info('resultCode: ' + code);
    console.info('result: ' + JSON.stringify(result));
  }

  onRequestRedirectedCallback(request: Want): void {
    let wantInfo: Want = {
      deviceId: '',
      bundleName: 'com.example.accountjsdemo',
      action: 'ohos.want.action.viewData',
      entities: \['entity.system.default'\],
    }
    this.context.startAbility(wantInfo).then(() => {
      console.info('startAbility successfully');
    }).catch((err: BusinessError) => {
      console.error(\`startAbility err: code is ${err.code}, message is ${err.message}\`);
    })
  }

  aboutToAppear(): void {
    try {
      appAccountManager.createAccountImplicitly('com.example.accountjsdemo', {
        onResult: this.onResultCallback,
        onRequestRedirected: this.onRequestRedirectedCallback
      });
    } catch (e) {
      const err = e as BusinessError;
      console.error(\`createAccountImplicitly exception: code is ${err.code}, message is ${err.message}\`);
    }
  }
  build() {}
}

#### \[h2\]createAccountImplicitly9+

createAccountImplicitly(owner: string, options: CreateAccountImplicitlyOptions, callback: AuthCallback): void

Creates an application account implicitly based on the specified account owner and options. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| options | [CreateAccountImplicitlyOptions](#createaccountimplicitlyoptions9) | Yes | Options for implicitly creating the account. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner or options. |
| 12300007 | The number of accounts reaches the upper limit. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext

  onResultCallback(code: number, result?: appAccount.AuthResult): void {
    console.info('resultCode: ' + code);
    console.info('result: ' + JSON.stringify(result));
  }

  onRequestRedirectedCallback(request: Want): void {
    let wantInfo: Want = {
      deviceId: '',
      bundleName: 'com.example.accountjsdemo',
      action: 'ohos.want.action.viewData',
      entities: \['entity.system.default'\],
    }
    this.context.startAbility(wantInfo).then(() => {
      console.info('startAbility successfully');
    }).catch((err: BusinessError) => {
      console.error(\`startAbility err: code is ${err.code}, message is ${err.message}\`);
    })
  }

  aboutToAppear(): void {
    let options: appAccount.CreateAccountImplicitlyOptions = {
      authType: 'getSocialData',
      requiredLabels: \['student'\]
    };
    try {
      appAccountManager.createAccountImplicitly('com.example.accountjsdemo', options, {
        onResult: this.onResultCallback,
        onRequestRedirected: this.onRequestRedirectedCallback
      });
    } catch (e) {
      const err = e as BusinessError;
      console.error(\`createAccountImplicitly exception: code is ${err.code}, message is ${err.message}\`);
    }
  }
  build() {}
}

#### \[h2\]removeAccount9+

removeAccount(name: string, callback: AsyncCallback<void>): void

Removes an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.removeAccount('ZhaoLiu', (err: BusinessError) => {
    if (err) {
      console.error(\`removeAccount failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('removeAccount successfully');
    }
 });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`removeAccount exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]removeAccount9+

removeAccount(name: string): Promise<void>

Removes an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.removeAccount('Lisi').then(() => {
    console.info('removeAccount successfully');
  }).catch((err: BusinessError) => {
    console.error(\`removeAccount failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`removeAccount exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAppAccess9+

setAppAccess(name: string, bundleName: string, isAccessible: boolean, callback: AsyncCallback<void>): void

Sets the access to the data of an account for an application. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |
| isAccessible | boolean | Yes | Whether the access is allowed. The value **true** means to allow the access; the value **false** means the opposite. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or bundleName. |
| 12300003 | Account not found. |
| 12400005 | The size of authorization list reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAppAccess('ZhangSan', 'com.example.accountjsdemo', true, (err: BusinessError) => {
    if (err) {
      console.error(\`setAppAccess failed: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('setAppAccess successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAppAccess exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAppAccess9+

setAppAccess(name: string, bundleName: string, isAccessible: boolean): Promise<void>

Sets the access to the data of an account for an application. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |
| isAccessible | boolean | Yes | Whether the access is allowed. The value **true** means to allow the access; the value **false** means the opposite. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or bundleName. |
| 12300003 | Account not found. |
| 12400005 | The size of authorization list reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAppAccess('ZhangSan', 'com.example.accountjsdemo', true).then(() => {
    console.info('setAppAccess successfully');
  }).catch((err: BusinessError) => {
    console.error(\`setAppAccess failed: code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAppAccess exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkAppAccess9+

checkAppAccess(name: string, bundleName: string, callback: AsyncCallback<boolean>): void

Checks whether an application can access the data of an account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |
| callback | AsyncCallback<boolean> | Yes | Callback used to return the result. The value **true** means the application can access the account data; the value **false** means the opposite. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or bundleName. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.checkAppAccess('ZhangSan', 'com.example.accountjsdemo',
    (err: BusinessError, isAccessible: boolean) => {
      if (err) {
        console.error(\`checkAppAccess failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('checkAppAccess successfully');
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkAppAccess exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkAppAccess9+

checkAppAccess(name: string, bundleName: string): Promise<boolean>

Checks whether an application can access the data of an account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<boolean> | Promise used to return the result. The value **true** means the application can access the account data; the value **false** means the opposite. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or bundleName. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.checkAppAccess('ZhangSan', 'com.example.accountjsdemo').then((isAccessible: boolean) => {
    console.info('checkAppAccess successfully, isAccessible: ' + isAccessible);
  }).catch((err: BusinessError) => {
    console.error(\`checkAppAccess failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkAppAccess exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setDataSyncEnabled9+

setDataSyncEnabled(name: string, isEnabled: boolean, callback: AsyncCallback<void>): void

Sets data synchronization for an application account. This API uses an asynchronous callback to return the result.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| isEnabled | boolean | Yes | Whether to enable data synchronization. The value **true** means that data synchronization is enabled, and **false** means the opposite. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
    appAccountManager.setDataSyncEnabled('ZhangSan', true, (err: BusinessError) => {
        console.error(\`setDataSyncEnabled err: code is ${err.code}, message is ${err.message}\`);
    });
} catch (e) {
    const err = e as BusinessError;
    console.error(\`setDataSyncEnabled err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setDataSyncEnabled9+

setDataSyncEnabled(name: string, isEnabled: boolean): Promise<void>

Sets data synchronization for an application account. This API uses a promise to return the result.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| isEnabled | boolean | Yes | Whether to enable data synchronization. The value **true** means that data synchronization is enabled, and **false** means the opposite. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
    appAccountManager.setDataSyncEnabled('ZhangSan', true).then(() => {
        console.info('setDataSyncEnabled Success');
    }).catch((err: BusinessError) => {
        console.error(\`setDataSyncEnabled err: code is ${err.code}, message is ${err.message}\`);
    });
} catch (e) {
    const err = e as BusinessError;
    console.error(\`setDataSyncEnabled err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkDataSyncEnabled9+

checkDataSyncEnabled(name: string, callback: AsyncCallback<boolean>): void

Checks whether data synchronization is enabled for an application account. This API uses an asynchronous callback to return the result.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<boolean> | Yes | Callback used to return the result. The value **true** means data synchronization is enabled for the application account; the value **false** means the opposite. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.checkDataSyncEnabled('ZhangSan', (err: BusinessError, isEnabled: boolean) => {
    if (err) {
      console.error(\`checkDataSyncEnabled failed, err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('checkDataSyncEnabled successfully, isEnabled: ' + isEnabled);
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkDataSyncEnabled err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkDataSyncEnabled9+

checkDataSyncEnabled(name: string): Promise<boolean>

Checks whether data synchronization is enabled for an application account. This API uses a promise to return the result.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<boolean> | Promise used to return the result. The value **true** means data synchronization is enabled for the application account; the value **false** means the opposite. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.checkDataSyncEnabled('ZhangSan').then((isEnabled: boolean) => {
      console.info('checkDataSyncEnabled successfully, isEnabled: ' + isEnabled);
  }).catch((err: BusinessError) => {
    console.error(\`checkDataSyncEnabled failed, err: code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkDataSyncEnabled err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setCredential9+

setCredential(name: string, credentialType: string, credential: string,callback: AsyncCallback<void>): void

Sets a credential for an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| credential | string | Yes | Credential value. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the credential is set successfully, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, credentialType or credential. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setCredential('ZhangSan', 'PIN\_SIX', 'xxxxxx', (err: BusinessError) => {
    if (err) {
      console.error(\`setCredential failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('setCredential successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setCredential exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setCredential9+

setCredential(name: string, credentialType: string, credential: string): Promise<void>

Sets a credential for an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| credential | string | Yes | Credential value. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, credentialType or credential. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setCredential('ZhangSan', 'PIN\_SIX', 'xxxxxx').then(() => {
    console.info('setCredential successfully');
  }).catch((err: BusinessError) => {
    console.error(\`setCredential failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setCredential exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getCredential9+

getCredential(name: string, credentialType: string, callback: AsyncCallback<string>): void

Obtains the credential of an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the credential obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or credentialType. |
| 12300003 | Account not found. |
| 12300102 | Credential not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getCredential('ZhangSan', 'PIN\_SIX', (err: BusinessError, result: string) => {
    if (err) {
      console.error(\`getCredential failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('getCredential successfully, result: ' + result);
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getCredential err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getCredential9+

getCredential(name: string, credentialType: string): Promise<string>

Obtains the credential of an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the credential obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or credentialType. |
| 12300003 | Account not found. |
| 12300102 | Credential not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getCredential('ZhangSan', 'PIN\_SIX').then((credential: string) => {
    console.info('getCredential successfully, credential: ' + credential);
  }).catch((err: BusinessError) => {
    console.error(\`getCredential failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getCredential exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setCustomData9+

setCustomData(name: string, key: string, value: string, callback: AsyncCallback<void>): void

Sets custom data for an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the custom data. |
| value | string | Yes | Value of the custom data. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, key or value. |
| 12300003 | Account not found. |
| 12400003 | The number of custom data reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setCustomData('ZhangSan', 'age', '12', (err: BusinessError) => {
    if (err) {
      console.error(\`setCustomData failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('setCustomData successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setCustomData exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setCustomData9+

setCustomData(name: string, key: string, value: string): Promise<void>

Sets custom data for an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the custom data. |
| value | string | Yes | Value of the custom data. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, key or value. |
| 12300003 | Account not found. |
| 12400003 | The number of custom data reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setCustomData('ZhangSan', 'age', '12').then(() => {
    console.info('setCustomData successfully');
  }).catch((err: BusinessError) => {
    console.error(\`setCustomData failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setCustomData exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getCustomData9+

getCustomData(name: string, key: string, callback: AsyncCallback<string>): void

Obtains the custom data of an application account based on the specified key. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the custom data. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the custom data value obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or key. |
| 12300003 | Account not found. |
| 12400002 | Custom data not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getCustomData('ZhangSan', 'age', (err: BusinessError, data: string) => {
    if (err) {
      console.error('getCustomData failed, error: ' + err);
    } else {
      console.info('getCustomData successfully, data: ' + data);
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getCustomData exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getCustomData9+

getCustomData(name: string, key: string): Promise<string>

Obtains the custom data of an application account based on the specified key. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the custom data. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the custom data value obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or key. |
| 12300003 | Account not found. |
| 12400002 | Custom data not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getCustomData('ZhangSan', 'age').then((data: string) => {
    console.info('getCustomData successfully, data: ' + data);
  }).catch((err: BusinessError) => {
    console.error(\`getCustomData failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getCustomData exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getCustomDataSync9+

getCustomDataSync(name: string, key: string): string

Obtains the custom data of an application account based on the specified key. The API returns the result synchronously.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the custom data. |

**Return value**

| Type | Description |
| :-- | :-- |
| string | Value of the custom data. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or key. |
| 12300003 | Account not found. |
| 12400002 | Custom data not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  let value = appAccountManager.getCustomDataSync('ZhangSan', 'age');
  console.info('getCustomDataSync successfully, value: ' + value);
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getCustomDataSync failed, code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAllAccounts9+

getAllAccounts(callback: AsyncCallback<Array<AppAccountInfo>>): void

Obtains information about all accessible application accounts. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| callback | AsyncCallback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of accessible application accounts. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAllAccounts((err: BusinessError, data: appAccount.AppAccountInfo\[\]) => {
    if (err) {
      console.error(\`getAllAccounts failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('getAllAccounts successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAllAccounts exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAllAccounts9+

getAllAccounts(): Promise<Array<AppAccountInfo>>

Obtains information about all accessible application accounts. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AppAccountInfo](#appaccountinfo)\>> | Promise used to return information about all accessible accounts. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 12300001 | System service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAllAccounts().then((data: appAccount.AppAccountInfo\[\]) => {
    console.info('getAllAccounts successfully');
  }).catch((err: BusinessError) => {
    console.error(\`getAllAccounts failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAllAccounts exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAccountsByOwner9+

getAccountsByOwner(owner: string, callback: AsyncCallback<Array<AppAccountInfo>>): void

Obtains the application accounts that can be accessed by the invoker based on the application account owner. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | AsyncCallback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback used to return the result. If the operation is successful, **err** is null and **data** is the application account information obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAccountsByOwner('com.example.accountjsdemo2',
    (err: BusinessError, data: appAccount.AppAccountInfo\[\]) => {
      if (err) {
        console.error(\`getAccountsByOwner failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('getAccountsByOwner successfully, data:' + JSON.stringify(data));
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAccountsByOwner exception:code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAccountsByOwner9+

getAccountsByOwner(owner: string): Promise<Array<AppAccountInfo>>

Obtains the application accounts that can be accessed by the invoker based on the application account owner. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AppAccountInfo](#appaccountinfo)\>> | Promise used to return the application account information obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAccountsByOwner('com.example.accountjsdemo2').then((
    data: appAccount.AppAccountInfo\[\]) => {
    console.info('getAccountsByOwner successfully, data: ' + JSON.stringify(data));
  }).catch((err: BusinessError) => {
    console.error(\`getAccountsByOwner failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAccountsByOwner exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]on('accountChange')9+

on(type: 'accountChange', owners: Array<string>, callback: Callback<Array<AppAccountInfo>>): void

Subscribes to account information changes of apps.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | 'accountChange' | Yes | Event type to subscribe to. The value is **'accountChange'**. An event will be reported when the account information of the target application changes. |
| owners | Array<string> | Yes | Application bundle names of the account. |
| callback | Callback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback registered to return the list of changed application accounts. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid type or owners. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

function changeOnCallback(data: appAccount.AppAccountInfo\[\]): void {
  console.info('receive change data:' + JSON.stringify(data));
}

try {
  appAccountManager.on('accountChange', \['com.example.actsaccounttest'\], changeOnCallback);
} catch (e) {
  const err = e as BusinessError;
  console.error(\`on accountChange failed, code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]off('accountChange')9+

off(type: 'accountChange', callback?: Callback<Array<AppAccountInfo>>): void

Unsubscribes from account information changes.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | 'accountChange' | Yes | Event type to unsubscribe from. The value is **'accountChange'**. |
| callback | Callback<Array<[AppAccountInfo](#appaccountinfo)\>> | No | Callback to unregister. By default, no value is passed, which means to unregister all callbacks for the specified event. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid type. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

function changeOnCallback(data: appAccount.AppAccountInfo\[\]): void {
  console.info('receive change data:' + JSON.stringify(data));
}

try {
  appAccountManager.on('accountChange', \['com.example.actsaccounttest'\], changeOnCallback);
} catch (e) {
  const err = e as BusinessError;
  console.error(\`on accountChange failed, code is ${err.code}, message is ${err.message}\`);
}
try {
  appAccountManager.off('accountChange', changeOnCallback);
} catch (e) {
  const err = e as BusinessError;
  console.error(\`off accountChange failed, code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]auth9+

auth(name: string, owner: string, authType: string, callback: AuthCallback): void

Authenticates an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner or authType. |
| 12300003 | Account not found. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext

  onResultCallback(code: number, authResult?: appAccount.AuthResult): void {
    console.info('resultCode: ' + code);
    console.info('authResult: ' + JSON.stringify(authResult));
  }

  onRequestRedirectedCallback(request: Want): void {
    let wantInfo: Want = {
      deviceId: '',
      bundleName: 'com.example.accountjsdemo',
      action: 'ohos.want.action.viewData',
      entities: \['entity.system.default'\],
    }
    this.context.startAbility(wantInfo).then(() => {
      console.info('startAbility successfully');
    }).catch((err: BusinessError) => {
      console.error(\`startAbility err: code is ${err.code}, message is ${err.message}\`);
    })
  }

  aboutToAppear(): void {
    try {
      appAccountManager.auth('LiSi', 'com.example.accountjsdemo', 'getSocialData', {
        onResult: this.onResultCallback,
        onRequestRedirected: this.onRequestRedirectedCallback
      });
    } catch (e) {
      const err = e as BusinessError;
      console.error(\`auth exception: code is ${err.code}, message is ${err.message}\`);
    }
  }

  build() {}
}

#### \[h2\]auth9+

auth(name: string, owner: string, authType: string, options: Record<string, Object>, callback: AuthCallback): void

Authenticates an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| options | Record<string, Object> | Yes | Options for the authentication. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner, authType or options. |
| 12300003 | Account not found. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext

  onResultCallback(code: number, authResult?: appAccount.AuthResult): void {
    console.info('resultCode: ' + code);
    console.info('authResult: ' + JSON.stringify(authResult));
  }

  onRequestRedirectedCallback(request: Want): void {
    let wantInfo: Want = {
      deviceId: '',
      bundleName: 'com.example.accountjsdemo',
      action: 'ohos.want.action.viewData',
      entities: \['entity.system.default'\],
    }
    this.context.startAbility(wantInfo).then(() => {
      console.info('startAbility successfully');
    }).catch((err: BusinessError) => {
      console.error(\`startAbility err: code is ${err.code}, message is ${err.message}\`);
    })
  }

  aboutToAppear(): void {
    let options: Record<string, Object> = {
      'password': 'xxxx',
    };
    try {
      appAccountManager.auth('LiSi', 'com.example.accountjsdemo', 'getSocialData', options, {
        onResult: this.onResultCallback,
        onRequestRedirected: this.onRequestRedirectedCallback
      });
    } catch (e) {
      const err = e as BusinessError;
      console.error(\`auth exception: code is ${err.code}, message is ${err.message}\`);
    }
  }

  build() {}
}

#### \[h2\]getAuthToken9+

getAuthToken(name: string, owner: string, authType: string, callback: AsyncCallback<string>): void

Obtains the authorization token of the specified authentication type for an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the authorization token value obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner or authType. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData',
    (err: BusinessError, token: string) => {
      if (err) {
        console.error(\`getAuthToken failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('getAuthToken successfully, token: ' + token);
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAuthToken exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAuthToken9+

getAuthToken(name: string, owner: string, authType: string): Promise<string>

Obtains the authorization token of the specified authentication type for an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the authorization token obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner or authType. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData').then((token: string) => {
    console.info('getAuthToken successfully, token: ' + token);
  }).catch((err: BusinessError) => {
    console.error(\`getAuthToken failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAuthToken exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAuthToken9+

setAuthToken(name: string, authType: string, token: string, callback: AsyncCallback<void>): void

Sets an authorization token of the specific authentication type for an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, authType or token. |
| 12300003 | Account not found. |
| 12400004 | The number of tokens reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAuthToken('LiSi', 'getSocialData', 'xxxx', (err: BusinessError) => {
    if (err) {
      console.error(\`setAuthToken failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('setAuthToken successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAuthToken exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAuthToken9+

setAuthToken(name: string, authType: string, token: string): Promise<void>

Sets an authorization token of the specific authentication type for an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, authType or token. |
| 12300003 | Account not found. |
| 12400004 | The number of tokens reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAuthToken('LiSi', 'getSocialData', 'xxxx').then(() => {
    console.info('setAuthToken successfully');
  }).catch((err: BusinessError) => {
    console.error(\`setAuthToken failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAuthToken exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]deleteAuthToken9+

deleteAuthToken(name: string, owner: string, authType: string, token: string, callback: AsyncCallback<void>): void

Deletes the authorization token of the specified authentication type for an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. If the token does not exist, no operation is performed. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner, authType or token. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.deleteAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData', 'xxxxx',
    (err: BusinessError) => {
      if (err) {
        console.error(\`deleteAuthToken failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('deleteAuthToken successfully');
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`deleteAuthToken exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]deleteAuthToken9+

deleteAuthToken(name: string, owner: string, authType: string, token: string): Promise<void>

Deletes the authorization token of the specified authentication type for an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. If the token does not exist, no operation is performed. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner, authType or token. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.deleteAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData', 'xxxxx').then(() => {
    console.info('deleteAuthToken successfully');
  }).catch((err: BusinessError) => {
    console.error(\`deleteAuthToken failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`deleteAuthToken exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAuthTokenVisibility9+

setAuthTokenVisibility(name: string, authType: string, bundleName: string, isVisible: boolean, callback: AsyncCallback<void>): void

Sets the visibility of an authorization token to an application. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |
| isVisible | boolean | Yes | Whether the authorization token is visible to the application. The value **true** means the authorization token is visible to the application; the value **false** means the opposite. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, authType or bundleName. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |
| 12400005 | The size of authorization list reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo', true,
    (err: BusinessError) => {
      if (err) {
        console.error(\`setAuthTokenVisibility failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('setAuthTokenVisibility successfully');
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAuthTokenVisibility exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAuthTokenVisibility9+

setAuthTokenVisibility(name: string, authType: string, bundleName: string, isVisible: boolean): Promise<void>

Sets the visibility of an authorization token to an application. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |
| isVisible | boolean | Yes | Whether the authorization token is visible to the application. The value **true** means the authorization token is visible to the application; the value **false** means the opposite. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, authType or bundleName. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |
| 12400005 | The size of authorization list reaches the upper limit. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo', true).then(() => {
    console.info('setAuthTokenVisibility successfully');
  }).catch((err: BusinessError) => {
    console.error(\`setAuthTokenVisibility failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAuthTokenVisibility exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkAuthTokenVisibility9+

checkAuthTokenVisibility(name: string, authType: string, bundleName: string, callback: AsyncCallback<boolean>): void

Checks the visibility of an authorization token of the specified authentication type to an application. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |
| callback | AsyncCallback<boolean> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** can be **true** (the authorization token is visible to the application) or **false** (the authorization token is not visible to the application). If the operation fails, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, authType or bundleName. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.checkAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo',
    (err: BusinessError, isVisible: boolean) => {
      if (err) {
        console.error(\`checkAuthTokenVisibility failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('checkAuthTokenVisibility successfully, isVisible: ' + isVisible);
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkAuthTokenVisibility exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkAuthTokenVisibility9+

checkAuthTokenVisibility(name: string, authType: string, bundleName: string): Promise<boolean>

Checks the visibility of an authorization token of the specified authentication type to an application. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<boolean> | Promise used to return the result. The value **true** means the authorization token is visible to the application; the value **false** means the opposite. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, authType or bundleName. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.checkAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo').then((
    isVisible: boolean) => {
    console.info('checkAuthTokenVisibility successfully, isVisible: ' + isVisible);
  }).catch((err: BusinessError) => {
    console.error(\`checkAuthTokenVisibility failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkAuthTokenVisibility exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAllAuthTokens9+

getAllAuthTokens(name: string, owner: string, callback: AsyncCallback<Array<AuthTokenInfo>>): void

Obtains all tokens visible to the invoker for an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | AsyncCallback<Array<[AuthTokenInfo](#authtokeninfo9)\>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of all tokens visible to the invoker. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or owner. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAllAuthTokens('LiSi', 'com.example.accountjsdemo',
    (err: BusinessError, tokenArr: appAccount.AuthTokenInfo\[\]) => {
      if (err) {
        console.error(\`getAllAuthTokens failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('getAllAuthTokens successfully, tokenArr: ' + tokenArr);
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAllAuthTokens exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAllAuthTokens9+

getAllAuthTokens(name: string, owner: string): Promise<Array<AuthTokenInfo>>

Obtains all tokens visible to the invoker for an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AuthTokenInfo](#authtokeninfo9)\>> | Promise used to return the tokens obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or owner. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAllAuthTokens('LiSi', 'com.example.accountjsdemo').then((
    tokenArr: appAccount.AuthTokenInfo\[\]) => {
    console.info('getAllAuthTokens successfully, tokenArr: ' + JSON.stringify(tokenArr));
  }).catch((err: BusinessError) => {
    console.error(\`getAllAuthTokens failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAllAuthTokens exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAuthList9+

getAuthList(name: string, authType: string, callback: AsyncCallback<Array<string>>): void

Obtains the authorization list of the specified authentication type for an application account. The authorization list contains all authorized bundles. The token authorization list is set by [setAuthTokenVisibility](#setauthtokenvisibility9). This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| callback | AsyncCallback<Array<string>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of authorized bundles obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or authType. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAuthList('LiSi', 'getSocialData', (err: BusinessError, authList: string\[\]) => {
    if (err) {
      console.error(\`getAuthList failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('getAuthList successfully, authList: ' + authList);
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAuthList exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAuthList9+

getAuthList(name: string, authType: string): Promise<Array<string>>

Obtains the authorization list of the specified authentication type for an application account. The authorization list contains all authorized bundles. The token authorization list is set by [setAuthTokenVisibility](#setauthtokenvisibility9). This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<string>> | Promise used to return a list of authorized bundles. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or authType. |
| 12300003 | Account not found. |
| 12300107 | AuthType not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.getAuthList('LiSi', 'getSocialData').then((authList: string\[\]) => {
    console.info('getAuthList successfully, authList: ' + authList);
  }).catch((err: BusinessError) => {
    console.error(\`getAuthList failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getAuthList exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getAuthCallback9+

getAuthCallback(sessionId: string, callback: AsyncCallback<AuthCallback>): void

Obtains the authenticator callback for an authentication session. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| sessionId | string | Yes | ID of the authentication session. |
| callback | AsyncCallback<[AuthCallback](#authcallback9)\> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the authenticator callback object obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid sessionId. |
| 12300108 | Session not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, UIAbility, AbilityConstant } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, param: AbilityConstant.LaunchParam) { // Ability lifecycle function.
    let sessionId: string = want.parameters!\[appAccount.Constants.KEY\_SESSION\_ID\] as string;
    try {
      appAccountManager.getAuthCallback(sessionId, (err: BusinessError, callback: appAccount.AuthCallback) => {
        if (err != null) {
          console.error(\`getAuthCallback err: code is ${err.code}, message is ${err.message}\`);
          return;
        }
        let result: appAccount.AuthResult = {
          account: {
            name: 'Lisi',
            owner: 'com.example.accountjsdemo',
          },
          tokenInfo: {
            token: 'xxxxxx',
            authType: 'getSocialData'
          }
        };
        callback.onResult(0, result);
      });
    } catch (e) {
      const err = e as BusinessError;
      console.error(\`getAuthCallback exception: code is ${err.code}, message is ${err.message}\`);
    }
  }
}

#### \[h2\]getAuthCallback9+

getAuthCallback(sessionId: string): Promise<AuthCallback>

Obtains the authenticator callback for an authentication session. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| sessionId | string | Yes | ID of the authentication session. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<[AuthCallback](#authcallback9)\> | Promise used to return the authenticator callback obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid sessionId. |
| 12300108 | Session not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, UIAbility, AbilityConstant } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, param: AbilityConstant.LaunchParam) { // Ability lifecycle function.
    let sessionId: string = want.parameters!\[appAccount.Constants.KEY\_SESSION\_ID\] as string;
    try {
      appAccountManager.getAuthCallback(sessionId).then((callback: appAccount.AuthCallback) => {
      let result: appAccount.AuthResult = {
        account: {
          name: 'Lisi',
          owner: 'com.example.accountjsdemo',
        },
        tokenInfo: {
          token: 'xxxxxx',
          authType: 'getSocialData'
        }
      };
      callback.onResult(0, result);
      }).catch((err: BusinessError) => {
        console.error(\`getAuthCallback err: code is ${err.code}, message is ${err.message}\`);
      });
    } catch (e) {
      const err = e as BusinessError;
      console.error(\`getAuthCallback exception: code is ${err.code}, message is ${err.message}\`);
    }
  }
}

#### \[h2\]queryAuthenticatorInfo9+

queryAuthenticatorInfo(owner: string, callback: AsyncCallback<AuthenticatorInfo>): void

Obtains the authenticator information of an application. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | AsyncCallback<[AuthenticatorInfo](#authenticatorinfo8)\> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the authenticator information obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner. |
| 12300113 | Authenticator service not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.queryAuthenticatorInfo('com.example.accountjsdemo',
    (err: BusinessError, info: appAccount.AuthenticatorInfo) => {
      if (err) {
        console.error(\`queryAuthenticatorInfo failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('queryAuthenticatorInfo successfully, info: ' + JSON.stringify(info));
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`queryAuthenticatorInfo exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]queryAuthenticatorInfo9+

queryAuthenticatorInfo(owner: string): Promise<AuthenticatorInfo>

Obtains the authenticator information of an application. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<[AuthenticatorInfo](#authenticatorinfo8)\> | Promise used to return the authenticator information obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner. |
| 12300113 | Authenticator service not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.queryAuthenticatorInfo('com.example.accountjsdemo').then((
    info: appAccount.AuthenticatorInfo) => {
    console.info('queryAuthenticatorInfo successfully, info: ' + JSON.stringify(info));
  }).catch((err: BusinessError) => {
    console.error(\`queryAuthenticatorInfo failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`queryAuthenticatorInfo exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkAccountLabels9+

checkAccountLabels(name: string, owner: string, labels: Array<string>, callback: AsyncCallback<boolean>): void

Checks whether an application account has specific labels. This API uses an asynchronous callback to return the result. The labels are checked by the authenticator of the target application.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| labels | Array<string> | Yes | Labels to check. |
| callback | AsyncCallback<boolean> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** can be **true** or **false**. The value **true** means the application account has the labels; the value **false** means the opposite. If the operation fails, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner or labels. |
| 12300003 | Account not found. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let labels = \['student'\];
try {
  appAccountManager.checkAccountLabels('zhangsan', 'com.example.accountjsdemo', labels,
    (err: BusinessError, hasAllLabels: boolean) => {
      if (err) {
        console.error(\`checkAccountLabels failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('checkAccountLabels successfully, hasAllLabels: ' + hasAllLabels);
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkAccountLabels exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]checkAccountLabels9+

checkAccountLabels(name: string, owner: string, labels: Array<string>): Promise<boolean>

Checks whether an application account has specific labels. This API uses a promise to return the result. The labels are checked by the authenticator of the target application.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| labels | Array<string> | Yes | Labels to check. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<boolean> | Promise used to return the result. The value **true** means the application account has the labels; the value **false** means the opposite. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner or labels. |
| 12300003 | Account not found. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let labels = \['student'\];
try {
  appAccountManager.checkAccountLabels('zhangsan', 'com.example.accountjsdemo', labels).then((
    hasAllLabels: boolean) => {
    console.info('checkAccountLabels successfully: ' + hasAllLabels);
  }).catch((err: BusinessError) => {
    console.error(\`checkAccountLabels failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`checkAccountLabels exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]deleteCredential9+

deleteCredential(name: string, credentialType: string, callback: AsyncCallback<void>): void

Deletes the credential of the specified type from an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or credentialType. |
| 12300003 | Account not found. |
| 12300102 | Credential not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.deleteCredential('zhangsan', 'PIN\_SIX', (err: BusinessError) => {
    if (err) {
      console.error(\`deleteCredential failed, code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('deleteCredential successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`deleteCredential exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]deleteCredential9+

deleteCredential(name: string, credentialType: string): Promise<void>

Deletes the credential of the specified type from an application account. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or credentialType. |
| 12300003 | Account not found. |
| 12300102 | Credential not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.deleteCredential('zhangsan', 'PIN\_SIX').then(() => {
    console.info('deleteCredential successfully');
  }).catch((err: BusinessError) => {
    console.error(\`deleteCredential failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`deleteCredential exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]selectAccountsByOptions9+

selectAccountsByOptions(options: SelectAccountsOptions, callback: AsyncCallback<Array<AppAccountInfo>>): void

Selects the accounts that can be accessed by the invoker based on the options. This API uses an asynchronous callback to return the result. If the options contain label constraints, the authenticator of the target application provides the capability of checking the labels.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [SelectAccountsOptions](#selectaccountsoptions9) | Yes | Options for selecting accounts. |
| callback | AsyncCallback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of accounts selected. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid options. |
| 12300010 | Account service busy. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let options: appAccount.SelectAccountsOptions = {
  allowedOwners: \['com.example.accountjsdemo'\],
  requiredLabels: \['student'\]
};
try {
  appAccountManager.selectAccountsByOptions(options,
    (err: BusinessError, accountArr: appAccount.AppAccountInfo\[\]) => {
      if (err) {
        console.error(\`selectAccountsByOptions failed, code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('selectAccountsByOptions successfully, accountArr: ' + JSON.stringify(accountArr));
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`selectAccountsByOptions exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]selectAccountsByOptions9+

selectAccountsByOptions(options: SelectAccountsOptions): Promise<Array<AppAccountInfo>>

Selects the accounts that can be accessed by the invoker based on the options. This API uses a promise to return the result. If the options contain label constraints, the authenticator of the target application provides the capability of checking the labels.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [SelectAccountsOptions](#selectaccountsoptions9) | Yes | Options for selecting accounts. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AppAccountInfo](#appaccountinfo)\>> | Promise used to return the accounts selected. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid options. |
| 12300010 | Account service busy. |
| 12300114 | Authenticator service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let options: appAccount.SelectAccountsOptions = {
  allowedOwners: \['com.example.accountjsdemo'\]
};
try {
  appAccountManager.selectAccountsByOptions(options).then((accountArr: appAccount.AppAccountInfo\[\]) => {
    console.info('selectAccountsByOptions successfully, accountArr: ' + JSON.stringify(accountArr));
  }).catch((err: BusinessError) => {
    console.error(\`selectAccountsByOptions failed, code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`selectAccountsByOptions exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]verifyCredential9+

verifyCredential(name: string, owner: string, callback: AuthCallback): void

Verifies the credential of an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | [AuthCallback](#authcallback9) | Yes | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name or owner. |
| 12300003 | Account not found. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.verifyCredential('zhangsan', 'com.example.accountjsdemo', {
    onResult: (resultCode: number, result?: appAccount.AuthResult) => {
      console.info('verifyCredential onResult, resultCode: ' + JSON.stringify(resultCode));
      console.info('verifyCredential onResult, result: ' + JSON.stringify(result));
    },
    onRequestRedirected: (request: Want) => {
      console.info('verifyCredential onRequestRedirected, request: ' + JSON.stringify(request));
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`verifyCredential err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]verifyCredential9+

verifyCredential(name: string, owner: string, options: VerifyCredentialOptions, callback: AuthCallback): void

Verifies the user credential. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| options | [VerifyCredentialOptions](#verifycredentialoptions9) | Yes | Options for credential verification. |
| callback | [AuthCallback](#authcallback9) | Yes | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid name, owner or options. |
| 12300003 | Account not found. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let options: appAccount.VerifyCredentialOptions = {
  credentialType: 'pin',
  credential: '123456'
};
try {
  appAccountManager.verifyCredential('zhangsan', 'com.example.accountjsdemo', options, {
    onResult: (resultCode: number, result?: appAccount.AuthResult) => {
      console.info('verifyCredential onResult, resultCode: ' + JSON.stringify(resultCode));
      console.info('verifyCredential onResult, result: ' + JSON.stringify(result));
    },
    onRequestRedirected: (request: Want) => {
      console.info('verifyCredential onRequestRedirected, request: ' + JSON.stringify(request));
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`verifyCredential err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAuthenticatorProperties9+

setAuthenticatorProperties(owner: string, callback: AuthCallback): void

Sets the authenticator attributes of an application. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the authenticator. The value is the bundle name of the application. |
| callback | [AuthCallback](#authcallback9) | Yes | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  appAccountManager.setAuthenticatorProperties('com.example.accountjsdemo', {
    onResult: (resultCode: number, result?: appAccount.AuthResult) => {
      console.info('setAuthenticatorProperties onResult, resultCode: ' + JSON.stringify(resultCode));
      console.info('setAuthenticatorProperties onResult, result: ' + JSON.stringify(result));
    },
    onRequestRedirected: (request: Want) => {
      console.info('setAuthenticatorProperties onRequestRedirected, request: ' + JSON.stringify(request));
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAuthenticatorProperties err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setAuthenticatorProperties9+

setAuthenticatorProperties(owner: string, options: SetPropertiesOptions, callback: AuthCallback): void

Sets the authenticator properties. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the authenticator. The value is the bundle name of the application. |
| options | [SetPropertiesOptions](#setpropertiesoptions9) | Yes | Authenticator properties to set. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid owner or options. |
| 12300010 | Account service busy. |
| 12300113 | Authenticator service not found. |
| 12300114 | Authenticator service exception. |

**Example**

import { Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

let options: appAccount.SetPropertiesOptions = {
  properties: { prop1: 'value1' }
};
try {
  appAccountManager.setAuthenticatorProperties('com.example.accountjsdemo', options, {
    onResult: (resultCode: number, result?: appAccount.AuthResult) => {
      console.info('setAuthenticatorProperties onResult, resultCode: ' + JSON.stringify(resultCode));
      console.info('setAuthenticatorProperties onResult, result: ' + JSON.stringify(result));
    },
    onRequestRedirected: (request: Want) => {
      console.info('setAuthenticatorProperties onRequestRedirected, request: ' + JSON.stringify(request));
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setAuthenticatorProperties err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]addAccount(deprecated)

addAccount(name: string, callback: AsyncCallback<void>): void

Adds an application account with the given name. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/HFpnR5zzRxm9JAyVvTgzAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D37D3787A4016416B713ED34498A8B5F11735FA540F6902A939F76FA3818AD21)

This API is supported since API version 7 and deprecated since API version 9. Use [createAccount](#createaccount9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.addAccount('WangWu', (err: BusinessError) => {
  console.error(\`addAccount err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]addAccount(deprecated)

addAccount(name: string, extraInfo: string, callback: AsyncCallback<void>): void

Adds an application account name and additional information. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/7zLtePdsRgShIWHgf8Z62A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5E36B725FBB75A45096EC672D0A33D920763322500C137905FA454EDE205FCD2)

This API is supported since API version 7 and deprecated since API version 9. Use [createAccount](#createaccount9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| extraInfo | string | Yes | Additional information (information that can be converted to the string type). It cannot contain sensitive information, such as the application account password and token. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.addAccount('LiSi', 'token101', (err: BusinessError) => {
  console.error(\`addAccount err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]addAccount(deprecated)

addAccount(name: string, extraInfo?: string): Promise<void>

Adds an application account name and additional information. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/AJOKgFQNS7C10PvoNRMITg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0E69FB4DD38434D3C18982A9D014148EE4297B2F00B68F56030FA89872D22B65)

This API is supported since API version 7 and deprecated since API version 9. Use [createAccount](#createaccount9-2) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| extraInfo | string | No | 
Additional information (information that can be converted to the string type).

The additional information cannot be sensitive information (such as the password and token) of the application account.

By default, no value is passed, which means no additional information needs to be added for the account.

 |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.addAccount('LiSi', 'token101').then(()=> {
  console.info('addAccount Success');
}).catch((err: BusinessError) => {
  console.error(\`addAccount err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]addAccountImplicitly(deprecated)

addAccountImplicitly(owner: string, authType: string, options: {\[key: string\]: any;}, callback: AuthenticatorCallback): void

Adds an application account implicitly based on the specified owner. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/hYUAVgk6SaaognslUyJ7sQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=51FF723C829407190CF66DF5F6EA4674B644369B68B3FFA66ACE1C6439BD6122)

This API is supported since API version 8 and deprecated since API version 9. Use [createAccountImplicitly](#createaccountimplicitly9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. The authentication type is customized. |
| options | {\[key: string\]: any} | Yes | Options for the authentication, which can be set as required. |
| callback | [AuthenticatorCallback](#authenticatorcallbackdeprecated) | Yes | Authenticator callback used to return the result. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext

  onResultCallback(code: number, result: Record<string, Object>): void {
    console.info('resultCode: ' + code);
    console.info('result: ' + JSON.stringify(result));
  }

  onRequestRedirectedCallback(request: Want): void {
    let wantInfo: Want = {
      deviceId: '',
      bundleName: 'com.example.accountjsdemo',
      action: 'ohos.want.action.viewData',
      entities: \['entity.system.default'\],
    }
    this.context.startAbility(wantInfo).then(() => {
      console.info('startAbility successfully');
    }).catch((err: BusinessError) => {
      console.error(\`startAbility err: code is ${err.code}, message is ${err.message}\`);
    })
  }

  aboutToAppear(): void {
    appAccountManager.addAccountImplicitly('com.example.accountjsdemo', 'getSocialData', {}, {
      onResult: this.onResultCallback,
      onRequestRedirected: this.onRequestRedirectedCallback
    });
  }

  build() {}
}

#### \[h2\]deleteAccount(deprecated)

deleteAccount(name: string, callback: AsyncCallback<void>): void

Deletes an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/7xVmiNjLRYCfb3uxqJMmBQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A89A09EA443CC5BAF4F5450A598DC85D84F7DCA1C7607875F3C1755D8355FE2E)

This API is supported since API version 7 and deprecated since API version 9. Use [removeAccount](#removeaccount9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.deleteAccount('ZhaoLiu', (err: BusinessError) => {
  console.error(\`deleteAccount err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]deleteAccount(deprecated)

deleteAccount(name: string): Promise<void>

Deletes an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/cMp-rZBCRKClinBAxIYluQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=36BF6F5C99C196A66998CC372F04F9D522DDF7B26B247D9D0FBD199E72853403)

This API is supported since API version 7 and deprecated since API version 9. Use [removeAccount](#removeaccount9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.deleteAccount('ZhaoLiu').then(() => {
  console.info('deleteAccount Success');
}).catch((err: BusinessError) => {
  console.error(\`deleteAccount err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]disableAppAccess(deprecated)

disableAppAccess(name: string, bundleName: string, callback: AsyncCallback<void>): void

Disables an application account from accessing an application. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/Atbzw3DrTJ2CqSddyPwaIw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FE267E7326BAAB0ADA582782916C05F08871C247A5838E04E65FEF011527BCA3)

This API is supported since API version 7 and deprecated since API version 9. Use [setAppAccess](#setappaccess9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.disableAppAccess('ZhangSan', 'com.example.accountjsdemo', (err: BusinessError) => {
  console.error(\`disableAppAccess err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]disableAppAccess(deprecated)

disableAppAccess(name: string, bundleName: string): Promise<void>

Disables an application account from accessing an application. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/SrivDBweTdOXRnYJpu0r9g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1B0BF31CBDCFF7F7B63E76741CB91F6C16D8E73BE6B86911FEDAA062145C2A57)

This API is supported since API version 7 and deprecated since API version 9. Use [setAppAccess](#setappaccess9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the target application account. |
| bundleName | string | Yes | Bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.disableAppAccess('ZhangSan', 'com.example.accountjsdemo').then(() => {
  console.info('disableAppAccess Success');
}).catch((err: BusinessError) => {
  console.error(\`disableAppAccess err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]enableAppAccess(deprecated)

enableAppAccess(name: string, bundleName: string, callback: AsyncCallback<void>): void

Enables an application account to access an application. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/e1kmkVSqTz2thsmq-6UEWw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F70ED2FC684DEC1B23A3154DF947743603A8A372C8A6CFA00420669908AE57CC)

This API is supported since API version 7 and deprecated since API version 9. Use [setAppAccess](#setappaccess9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.enableAppAccess('ZhangSan', 'com.example.accountjsdemo', (err: BusinessError) => {
  if (err) {
    console.error(\`enableAppAccess err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('enableAppAccess successful.');
  }
});

#### \[h2\]enableAppAccess(deprecated)

enableAppAccess(name: string, bundleName: string): Promise<void>

Enables an application account to access an application. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/03IyAByTQGe8xtbwKxGUZg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F8E7AE62AE80B53C171873F2703173B03610C1469EB9829B193CFDF5B6E70F7C)

This API is supported since API version 7 and deprecated since API version 9. Use [setAppAccess](#setappaccess9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| bundleName | string | Yes | Bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.enableAppAccess('ZhangSan', 'com.example.accountjsdemo').then(() => {
  console.info('enableAppAccess Success');
}).catch((err: BusinessError) => {
  console.error(\`enableAppAccess err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]checkAppAccountSyncEnable(deprecated)

checkAppAccountSyncEnable(name: string, callback: AsyncCallback<boolean>): void

Checks whether data synchronization is enabled for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/TFWF6lhGTgWYoX2h9PO0_Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3F072D73F1FCE0674BA627F15B5F0997ACA65EB7ECBCA11DFF04C03EAEC19199)

This API is supported since API version 7 and deprecated since API version 9. Use [checkDataSyncEnabled](#checkdatasyncenabled9) instead.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<boolean> | Yes | Callback used to return the result. The value **true** means data synchronization is enabled for the application account; the value **false** means the opposite. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.checkAppAccountSyncEnable('ZhangSan', (err: BusinessError, result: boolean) => {
  if (err) {
    console.error(\`checkAppAccountSyncEnable code: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('checkAppAccountSyncEnable result: ' + result);
  }
});

#### \[h2\]checkAppAccountSyncEnable(deprecated)

checkAppAccountSyncEnable(name: string): Promise<boolean>

Checks whether data synchronization is enabled for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/uL4pwIYnQ2W8DNzUowkxHA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=47FD80EBBF92015068275B24BEFE1141883451BA3002DFF4E0C7E840EDC2BCA0)

This API is supported since API version 7 and deprecated since API version 9. Use [checkDataSyncEnabled](#checkdatasyncenabled9-1) instead.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<boolean> | Promise used to return the result. The value **true** means data synchronization is enabled for the application account; the value **false** means the opposite. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.checkAppAccountSyncEnable('ZhangSan').then((data: boolean) => {
  console.info('checkAppAccountSyncEnable, result: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`checkAppAccountSyncEnable err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setAccountCredential(deprecated)

setAccountCredential(name: string, credentialType: string, credential: string,callback: AsyncCallback<void>): void

Sets a credential for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/_vjSSdMxTRS7suZstm3sIw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=76E86AD10C566C5B97A09CD53742A269B8C2646CD3551C2751E7605182E532C5)

This API is supported since API version 7 and deprecated since API version 9. Use [setCredential](#setcredential9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| credential | string | Yes | Credential value. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAccountCredential('ZhangSan', 'credentialType001', 'credential001', (err: BusinessError) => {
  if (err) {
    console.error(\`setAccountCredential err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('setAccountCredential successful.');
  }
});

#### \[h2\]setAccountCredential(deprecated)

setAccountCredential(name: string, credentialType: string, credential: string): Promise<void>

Sets a credential for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/Es6cYySTSUq-aKGfZNaX8Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CF070DB162D18DD543E42BBEAF85137424587E52456AFF5A1304354C0D1D6E41)

This API is supported since API version 7 and deprecated since API version 9. Use [setCredential](#setcredential9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| credential | string | Yes | Credential value. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAccountCredential('ZhangSan', 'credentialType001', 'credential001').then(() => {
  console.info('setAccountCredential Success');
}).catch((err: BusinessError) => {
  console.error(\`setAccountCredential err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setAccountExtraInfo(deprecated)

setAccountExtraInfo(name: string, extraInfo: string, callback: AsyncCallback<void>): void

Sets additional information for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/O6FEe_V-QUWmrBUB27qBag/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=16280A808E63604B83B447DE032CD863235E9B5B5D53DEB5C5D944C61E75796D)

This API is supported since API version 7 and deprecated since API version 9. Use [setCustomData](#setcustomdata9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| extraInfo | string | Yes | Additional information (information that can be converted to the string type). It cannot contain sensitive information, such as the application account password and token. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAccountExtraInfo('ZhangSan', 'Tk002', (err: BusinessError) => {
  if (err) {
    console.error(\`setAccountExtraInfo err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('setAccountExtraInfo successful.');
  }
});

#### \[h2\]setAccountExtraInfo(deprecated)

setAccountExtraInfo(name: string, extraInfo: string): Promise<void>

Sets additional information for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/mRCtqdbvQymdzmFWzho_KQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BAF22383CF13B216CA7A70BD9D5674A86C93E7D4B4734A875B8A71775B39D338)

This API is supported since API version 7 and deprecated since API version 9. Use [setCustomData](#setcustomdata9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| extraInfo | string | Yes | Additional information (information that can be converted to the string type). It cannot contain sensitive information, such as the application account password and token. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAccountExtraInfo('ZhangSan', 'Tk002').then(() => {
  console.info('setAccountExtraInfo Success');
}).catch((err: BusinessError) => {
  console.error(\`setAccountExtraInfo err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setAppAccountSyncEnable(deprecated)

setAppAccountSyncEnable(name: string, isEnable: boolean, callback: AsyncCallback<void>): void

Sets data synchronization for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/UtIeoKvBQiuYjkNThQL6Pw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3FC848ECADF4B29F65C5BF5E36D8684DFF8A80471E0B228E4E02046A8376C759)

This API is supported since API version 7 and deprecated since API version 9. Use [setDataSyncEnabled](#setdatasyncenabled9) instead.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| isEnable | boolean | Yes | Whether to enable data synchronization. The value **true** means that data synchronization is enabled, and **false** means the opposite. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAppAccountSyncEnable('ZhangSan', true, (err: BusinessError) => {
  if (err) {
    console.error(\`setAppAccountSyncEnable err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('setAppAccountSyncEnable successful.');
  }
});

#### \[h2\]setAppAccountSyncEnable(deprecated)

setAppAccountSyncEnable(name: string, isEnable: boolean): Promise<void>

Sets data synchronization for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/UqAWseL1RpazTesVD62Cfw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8C719B584ED331F2AE884804A5A00A37B227293F138356D1DF60F4672087F74F)

This API is supported since API version 7 and deprecated since API version 9. Use [setDataSyncEnabled](#setdatasyncenabled9-1) instead.

**Required permissions**: ohos.permission.DISTRIBUTED\_DATASYNC

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| isEnable | boolean | Yes | Whether to enable data synchronization. The value **true** means that data synchronization is enabled, and **false** means the opposite. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAppAccountSyncEnable('ZhangSan', true).then(() => {
  console.info('setAppAccountSyncEnable Success');
}).catch((err: BusinessError) => {
  console.error(\`setAppAccountSyncEnable err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setAssociatedData(deprecated)

setAssociatedData(name: string, key: string, value: string, callback: AsyncCallback<void>): void

Sets data to be associated with an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/bGGUw3BWQaCnC-t2Oh-vYA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5772BB0C4837467F1198B506A3539E9FE32F23CFF90D4BA2C8C210F7D24E6B12)

This API is supported since API version 7 and deprecated since API version 9. Use [setCustomData](#setcustomdata9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the associated data. |
| value | string | Yes | Value of the data to set. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAssociatedData('ZhangSan', 'k001', 'v001', (err: BusinessError) => {
  if (err) {
    console.error(\`setAssociatedData err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('setAssociatedData successful.');
  }
});

#### \[h2\]setAssociatedData(deprecated)

setAssociatedData(name: string, key: string, value: string): Promise<void>

Sets data to be associated with an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/nVZQQzwVTyC3rO8v4SrQFA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CE1176CF118C5A6A603075A31F2D9A6B88B373E843204507E0F95039B3F86AF4)

This API is supported since API version 7 and deprecated since API version 9. Use [setCustomData](#setcustomdata9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the associated data. |
| value | string | Yes | Value of the data to set. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setAssociatedData('ZhangSan', 'k001', 'v001').then(() => {
  console.info('setAssociatedData Success');
}).catch((err: BusinessError) => {
  console.error(\`setAssociatedData err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAllAccessibleAccounts(deprecated)

getAllAccessibleAccounts(callback: AsyncCallback<Array<AppAccountInfo>>): void

Obtains information about all accessible application accounts. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/0GS_j8yCSMSeLIVjc7DEvA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3883BCCB3B9799A65766E5D54D22E93F6E9E6F0BEADCE366DCD65767BF7023F8)

This API is supported since API version 7 and deprecated since API version 9. Use [getAllAccounts](#getallaccounts9) instead.

**Required permissions**: ohos.permission.GET\_ALL\_APP\_ACCOUNTS (available only for system applications)

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| callback | AsyncCallback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of accessible application accounts. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAllAccessibleAccounts((err: BusinessError, data: appAccount.AppAccountInfo\[\])=>{
  if (err) {
    console.error(\`getAllAccessibleAccounts err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('getAllAccessibleAccounts data: ' + JSON.stringify(data));
  }
});

#### \[h2\]getAllAccessibleAccounts(deprecated)

getAllAccessibleAccounts(): Promise<Array<AppAccountInfo>>

Obtains information about all accessible application accounts. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/Dtx_CnnTQO-fjA3j6oe3bQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB2472E35C488D50959159A6E77B1559643FA50299D943CAC3A37E0CCE0F4D97)

This API is supported since API version 7 and deprecated since API version 9. Use [getAllAccounts](#getallaccounts9-1) instead.

**Required permissions**: ohos.permission.GET\_ALL\_APP\_ACCOUNTS (available only for system applications)

**System capability**: SystemCapability.Account.AppAccount

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AppAccountInfo](#appaccountinfo)\>> | Promise used to return information about all accessible accounts. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAllAccessibleAccounts().then((data: appAccount.AppAccountInfo\[\]) => {
  console.info('getAllAccessibleAccounts: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`getAllAccessibleAccounts err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAllAccounts(deprecated)

getAllAccounts(owner: string, callback: AsyncCallback<Array<AppAccountInfo>>): void

Obtains the application accounts that can be accessed by the invoker based on the application account owner. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/Pzgba8u3SJWf0HX7zrY5HQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=188897A98ACA6C3C72FF09A2E2FD81B5DC35B9073FA75E547568E62F3A5B2DE9)

This API is supported since API version 7 and deprecated since API version 9. Use [getAccountsByOwner](#getaccountsbyowner9) instead.

**Required permissions**: ohos.permission.GET\_ALL\_APP\_ACCOUNTS (available only for system applications)

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | AsyncCallback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback used to return information about all accessible application accounts. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const selfBundle = 'com.example.actsgetallaaccounts';
appAccountManager.getAllAccounts(selfBundle, (err: BusinessError, data: appAccount.AppAccountInfo\[\])=>{
  if (err) {
    console.error(\`getAllAccounts err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('getAllAccounts data:' + JSON.stringify(data));
  }
});

#### \[h2\]getAllAccounts(deprecated)

getAllAccounts(owner: string): Promise<Array<AppAccountInfo>>

Obtains the application accounts that can be accessed by the invoker based on the application account owner. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/PwqDeiYRRcSiPv3wEaKYJQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F726EC6BAFE79FC3C7A9349FAD0F3E26EA9A07BDC6A5F39DED0C764EA08A87E7)

This API is supported since API version 7 and deprecated since API version 9. Use [getAccountsByOwner](#getaccountsbyowner9-1) instead.

**Required permissions**: ohos.permission.GET\_ALL\_APP\_ACCOUNTS (available only for system applications)

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<[AppAccountInfo](#appaccountinfo)\>> | Promise used to return the application accounts that can be accessed by the invoker. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const selfBundle = 'com.example.actsgetallaaccounts';
appAccountManager.getAllAccounts(selfBundle).then((data: appAccount.AppAccountInfo\[\]) => {
  console.info('getAllAccounts: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`getAllAccounts err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAccountCredential(deprecated)

getAccountCredential(name: string, credentialType: string, callback: AsyncCallback<string>): void

Obtains the credential of an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/kXfTycOSQXeb4O4rJotnRQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=23EBD3BA47F1314C1389C9038D28B99127D9B12803071167322E287AEBC421A5)

This API is supported since API version 7 and deprecated since API version 9. Use [getCredential](#getcredential9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the credential obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAccountCredential('ZhangSan', 'credentialType001', (err: BusinessError, result: string) => {
  if (err) {
    console.error(\`getAccountCredential err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('getAccountCredential result: ' + result);
  }
});

#### \[h2\]getAccountCredential(deprecated)

getAccountCredential(name: string, credentialType: string): Promise<string>

Obtains the credential of an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/hNaQUxw2R_2HBvJ5YRUDDw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A69A320DC02AFBEFED5E37CA2F27D47EB3DDBCEE763F77C48268543A1B76D709)

This API is supported since API version 7 and deprecated since API version 9. Use [getCredential](#getcredential9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| credentialType | string | Yes | Credential type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the credential obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAccountCredential('ZhangSan', 'credentialType001').then((data: string) => {
  console.info('getAccountCredential, result: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`getAccountCredential err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAccountExtraInfo(deprecated)

getAccountExtraInfo(name: string, callback: AsyncCallback<string>): void

Obtains additional information of an application account. Additional information refers to other information that can be converted to the string type. It cannot contain sensitive information, such as the application account password and token. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/iF4VmuIvSIGLnTNXCaRHug/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=74710623621E6A11A5CB21B5B14948CB0D175D835BCE87F9176B06FB1B397076)

This API is supported since API version 7 and deprecated since API version 9. Use [getCustomData](#getcustomdata9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the additional information obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAccountExtraInfo('ZhangSan', (err: BusinessError, result: string) => {
  if (err) {
    console.error(\`getAccountExtraInfo err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('getAccountExtraInfo result: ' + result);
  }
});

#### \[h2\]getAccountExtraInfo(deprecated)

getAccountExtraInfo(name: string): Promise<string>

Obtains additional information of an application account. Additional information refers to other information that can be converted to the string type. It cannot contain sensitive information, such as the application account password and token. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/GV2zgq7bTIK_FVAeazHgfg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0F2FB0B706608B45C86A4EA8B2C4D370C1A329EF81D2E6624E7CBCD5643CBAF4)

This API is supported since API version 7 and deprecated since API version 9. Use [getCustomData](#getcustomdata9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the additional information obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAccountExtraInfo('ZhangSan').then((data: string) => {
  console.info('getAccountExtraInfo, result: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`getAccountExtraInfo err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAssociatedData(deprecated)

getAssociatedData(name: string, key: string, callback: AsyncCallback<string>): void

Obtains the associated data of an application account based on the specified key. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/zm_JHgwXSn6kCETb5XIzeA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CCD8D07CB7CA89701A76195D573C188F77D62FA504668481DC84F8B2B41C8218)

This API is supported since API version 7 and deprecated since API version 9. Use [getCustomData](#getcustomdata9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the associated data. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the data obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAssociatedData('ZhangSan', 'k001', (err: BusinessError, result: string) => {
  if (err) {
    console.error(\`getAssociatedData err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('getAssociatedData result: ' + result);
  }
});

#### \[h2\]getAssociatedData(deprecated)

getAssociatedData(name: string, key: string): Promise<string>

Obtains data associated with an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/SeXQhhKnTsO32gNjHn7diA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2C7B75D1C928711420FE16CDC1E332F74407031094BFDDAAD9AEE12FE8A4660F)

This API is supported since API version 7 and deprecated since API version 9. Use [getCustomData](#getcustomdata9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| key | string | Yes | Key of the associated data. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the data obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAssociatedData('ZhangSan', 'k001').then((data: string) => {
  console.info('getAssociatedData: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`getAssociatedData err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]on('change')(deprecated)

on(type: 'change', owners: Array<string>, callback: Callback<Array<AppAccountInfo>>): void

Subscribes to account information changes of apps.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/tYxG5mncTESHKRQ5xBylKg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A697D3C64E3BD7484B2632755938E7086FB03ED334CB4F8A120DBE7B5476E193)

This API is supported since API version 7 and deprecated since API version 9. Use [on('accountChange')](#onaccountchange9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | 'change' | Yes | Event type to subscribe to. The value is **'change'**. An event will be reported when the account information changes. |
| owners | Array<string> | Yes | Application bundle names of the account. |
| callback | Callback<Array<[AppAccountInfo](#appaccountinfo)\>> | Yes | Callback registered to return the list of changed application accounts. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

function changeOnCallback(data: appAccount.AppAccountInfo\[\]): void {
  console.info('receive change data:' + JSON.stringify(data));
}

try {
  appAccountManager.on('change', \['com.example.actsaccounttest'\], changeOnCallback);
} catch (e) {
  const err = e as BusinessError;
  console.error(\`on accountOnOffDemo code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]off('change')(deprecated)

off(type: 'change', callback?: Callback<Array<AppAccountInfo>>): void

Unsubscribes from account information changes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/vEbtvmfSQlmj3LXG7eHOyQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=167F897CA1908997F25B7A4DDF8D4F190371EE64C385B811794A756D1B15255A)

This API is supported since API version 7 and deprecated since API version 9. Use [off('accountChange')](#offaccountchange9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| type | 'change' | Yes | Event type to subscribe to. The value is **'change'**. An event will be reported when the account information changes. |
| callback | Callback<Array<[AppAccountInfo](#appaccountinfo)\>> | No | Callback to unregister. By default, no value is passed, which means to unregister all callbacks for the specified event. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

function changeOnCallback(data: appAccount.AppAccountInfo\[\]): void {
  console.info('receive change data: ' + JSON.stringify(data));
  appAccountManager.off('change', () => {
    console.info('off finish');
  })
}

try {
  appAccountManager.on('change', \['com.example.actsaccounttest'\], changeOnCallback);
} catch (e) {
  const err = e as BusinessError;
  console.error(\`on accountOnOffDemo err: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]authenticate(deprecated)

authenticate(name: string, owner: string, authType: string, options: {\[key: string\]: any;}, callback: AuthenticatorCallback): void

Authenticates an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/N0qtV713Sh20Ep915gOgcA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=345AADDE2A6E74D80702DF106DB7988E421DD35760D55C2BB8969FEE6012DA97)

This API is supported since API version 8 and deprecated since API version 9. Use [auth](#auth9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| options | {\[key: string\]: any} | Yes | Options for the authentication. |
| callback | [AuthenticatorCallback](#authenticatorcallbackdeprecated) | Yes | Authenticator callback used to return the result. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext; // UIAbilityContext

  onResultCallback(code: number, result: Record<string, Object>): void {
    console.info('resultCode: ' + code);
    console.info('result: ' + JSON.stringify(result));
  }

  onRequestRedirectedCallback(request: Want): void {
    let wantInfo: Want = {
      deviceId: '',
      bundleName: 'com.example.accountjsdemo',
      action: 'ohos.want.action.viewData',
      entities: \['entity.system.default'\],
    }
    this.context.startAbility(wantInfo).then(() => {
      console.info('startAbility successfully');
    }).catch((err: BusinessError) => {
      console.error(\`startAbility err: code is ${err.code}, message is ${err.message}\`);
    })
  }

  aboutToAppear(): void {
    appAccountManager.authenticate('LiSi', 'com.example.accountjsdemo', 'getSocialData', {}, {
      onResult: this.onResultCallback,
      onRequestRedirected: this.onRequestRedirectedCallback
    });
  }

  build() {}
}

#### \[h2\]getOAuthToken(deprecated)

getOAuthToken(name: string, owner: string, authType: string, callback: AsyncCallback<string>): void

Obtains the authorization token of the specified authentication type for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/5EHjW5ntTdqSmKuncb1Xhw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1C41ED694B4571CA79B325F1B3D1E72569CFC1544AF6EAA43D5ABDC4F6FEF653)

This API is supported since API version 8 and deprecated since API version 9. Use [getAuthToken](#getauthtoken9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| callback | AsyncCallback<string> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the authorization token value obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getOAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData',
  (err: BusinessError, data: string) => {
    if (err) {
      console.error(\`getOAuthToken err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('getOAuthToken token: ' + data);
    }
  });

#### \[h2\]getOAuthToken(deprecated)

getOAuthToken(name: string, owner: string, authType: string): Promise<string>

Obtains the authorization token of the specified authentication type for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/fv8w4kfITMeAJ5hlaWXIlg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EB73F83A8572C46F62AD54ED4A71BC0AF12B8A24EB964C33324D2C312F7B84D4)

This API is supported since API version 8 and deprecated since API version 9. Use [getAuthToken](#getauthtoken9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<string> | Promise used to return the authorization token obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getOAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData').then((data: string) => {
  console.info('getOAuthToken token: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`getOAuthToken err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setOAuthToken(deprecated)

setOAuthToken(name: string, authType: string, token: string, callback: AsyncCallback<void>): void

Sets an authorization token of the specific authentication type for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/ItDoQ2o3RlOW1a677yWbeg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CA8AFDAC47D2BF0CBEB70DEE7CD3D8E973F6205C247276859DD9283019DE7F70)

This API is supported since API version 8 and deprecated since API version 9. Use [setAuthToken](#setauthtoken9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setOAuthToken('LiSi', 'getSocialData', 'xxxx', (err: BusinessError) => {
  if (err) {
    console.error(\`setOAuthToken err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('setOAuthToken successful.');
  }
});

#### \[h2\]setOAuthToken(deprecated)

setOAuthToken(name: string, authType: string, token: string): Promise<void>

Sets an authorization token of the specific authentication type for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/lAoqd_SkSI6f7jzBnhFaoA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1ACA228831B21F751E1FDCB3566949838D3A0DFBC5B633F818EC0B71C3E380B8)

This API is supported since API version 8 and deprecated since API version 9. Use [setAuthToken](#setauthtoken9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setOAuthToken('LiSi', 'getSocialData', 'xxxx').then(() => {
  console.info('setOAuthToken successfully');
}).catch((err: BusinessError) => {
  console.error(\`setOAuthToken err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]deleteOAuthToken(deprecated)

deleteOAuthToken(name: string, owner: string, authType: string, token: string, callback: AsyncCallback<void>): void

Deletes the authorization token of the specified authentication type for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/cXD56MGhTbaA95JijjWRFQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CDA0B5624B2E2C1AB98134E5B30A88CC4B7C205A9AD44623313D90A75E2EB826)

This API is supported since API version 8 and deprecated since API version 9. Use [deleteAuthToken](#deleteauthtoken9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.deleteOAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData', 'xxxxx',
  (err: BusinessError) => {
    if (err) {
      console.error(\`deleteOAuthToken err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('deleteOAuthToken successful.');
    }
  });

#### \[h2\]deleteOAuthToken(deprecated)

deleteOAuthToken(name: string, owner: string, authType: string, token: string): Promise<void>

Deletes the authorization token of the specified authentication type for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/VfjD7eHpSHun94HOWkS60Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8216AE71A04F86818F3237C4FA2D9471B37B1F71C865463403FB162A624A1252)

This API is supported since API version 8 and deprecated since API version 9. Use [deleteAuthToken](#deleteauthtoken9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| authType | string | Yes | Authentication type. |
| token | string | Yes | Authorization token. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.deleteOAuthToken('LiSi', 'com.example.accountjsdemo', 'getSocialData', 'xxxxx').then(() => {
  console.info('deleteOAuthToken successfully');
}).catch((err: BusinessError) => {
  console.error(\`deleteOAuthToken err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setOAuthTokenVisibility(deprecated)

setOAuthTokenVisibility(name: string, authType: string, bundleName: string, isVisible: boolean, callback: AsyncCallback<void>): void

Sets the visibility of an authorization token to an application. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/tYkSxkGOT8m6BS0qIJtU_A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=19888EBE80F1F0CB147DE0CD7F21F7A962CF65B53C122EB885CA76018D46C34B)

This API is supported since API version 8 and deprecated since API version 9. Use [setAuthTokenVisibility](#setauthtokenvisibility9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |
| isVisible | boolean | Yes | Whether the authorization token is visible to the application. The value **true** means the authorization token is visible to the application; the value **false** means the opposite. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the operation is successful, **err** is **null**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setOAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo', true,
  (err: BusinessError) => {
    if (err) {
      console.error(\`setOAuthTokenVisibility err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('setOAuthTokenVisibility successful.');
    }
  });

#### \[h2\]setOAuthTokenVisibility(deprecated)

setOAuthTokenVisibility(name: string, authType: string, bundleName: string, isVisible: boolean): Promise<void>

Sets the visibility of an authorization token to an application. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/32Z4eO0GT5m-_Mqsn4EAvA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=74604392043AC987FCB9BBB71DF91C8A8AA08C5FB43A3DCC5D322CDCC2F828E4)

This API is supported since API version 8 and deprecated since API version 9. Use [setAuthTokenVisibility](#setauthtokenvisibility9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |
| isVisible | boolean | Yes | Whether the authorization token is visible to the application. The value **true** means the authorization token is visible to the application; the value **false** means the opposite. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.setOAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo', true).then(() => {
  console.info('setOAuthTokenVisibility successfully');
}).catch((err: BusinessError) => {
  console.error(\`setOAuthTokenVisibility err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]checkOAuthTokenVisibility(deprecated)

checkOAuthTokenVisibility(name: string, authType: string, bundleName: string, callback: AsyncCallback<boolean>): void

Checks the visibility of an authorization token of the specified authentication type to an application. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/PdEwg5vdT8-lNERHs03XMg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A6E435392B187959F12D15463D6602107E168C89D19D1D28904AB5D3E74FDC8B)

This API is supported since API version 8 and deprecated since API version 9. Use [checkAuthTokenVisibility](#checkauthtokenvisibility9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |
| callback | AsyncCallback<boolean> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** can be **true** (the authorization token is visible to the application) or **false** (the authorization token is not visible to the application). If the operation fails, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.checkOAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo',
  (err: BusinessError, data: boolean) => {
    if (err) {
      console.error(\`checkOAuthTokenVisibility err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('checkOAuthTokenVisibility isVisible: ' + data);
    }
  });

#### \[h2\]checkOAuthTokenVisibility(deprecated)

checkOAuthTokenVisibility(name: string, authType: string, bundleName: string): Promise<boolean>

Checks the visibility of an authorization token of the specified authentication type to an application. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/v35n8EXiQjCS6fJlNzRLQw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=916146AFA640B09F99501045C412E1C797DF5D90BEE3E9FFDBA90C593ED7705C)

This API is supported since API version 8 and deprecated since API version 9. Use [checkAuthTokenVisibility](#checkauthtokenvisibility9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| bundleName | string | Yes | Bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<boolean> | Promise used to return the result. The value **true** means the authorization token is visible to the application; the value **false** means the opposite. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.checkOAuthTokenVisibility('LiSi', 'getSocialData', 'com.example.accountjsdemo').then((
  data: boolean) => {
  console.info('checkOAuthTokenVisibility isVisible: ' + data);
}).catch((err: BusinessError) => {
  console.error(\`checkOAuthTokenVisibility err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAllOAuthTokens(deprecated)

getAllOAuthTokens(name: string, owner: string, callback: AsyncCallback<Array<OAuthTokenInfo>>): void

Obtains all tokens visible to the invoker for an application account. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/vh0vGV-dQGGxm85woKICLQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=320F08E4F5EAF50E865E47C5D7A14A8481791C3F8F5271E1502379F2F372163B)

This API is supported since API version 8 and deprecated since API version 9. Use [getAllAuthTokens](#getallauthtokens9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | AsyncCallback<Array<[OAuthTokenInfo](#oauthtokeninfodeprecated)\>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of all tokens visible to the invoker. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAllOAuthTokens('LiSi', 'com.example.accountjsdemo',
  (err: BusinessError, data: appAccount.OAuthTokenInfo\[\]) => {
    if (err) {
      console.error(\`getAllOAuthTokens err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('getAllOAuthTokens data: ' + JSON.stringify(data));
    }
  });

#### \[h2\]getAllOAuthTokens(deprecated)

getAllOAuthTokens(name: string, owner: string): Promise<Array<OAuthTokenInfo>>

Obtains all tokens visible to the invoker for an application account. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/YNi6koPwSMqGBF9s90WrTg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=60C79FEB8EFEBAE7BAEA5CA16EE8A93AD0DBA9FB96600E1BC218306A46ED1849)

This API is supported since API version 8 and deprecated since API version 9. Use [getAllAuthTokens](#getallauthtokens9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array< [OAuthTokenInfo](#oauthtokeninfodeprecated)\>> | Promise used to return the tokens obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAllOAuthTokens('LiSi', 'com.example.accountjsdemo').then((
  data: appAccount.OAuthTokenInfo\[\]) => {
  console.info('getAllOAuthTokens data: ' + JSON.stringify(data));
}).catch((err: BusinessError) => {
  console.error(\`getAllOAuthTokens err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getOAuthList(deprecated)

getOAuthList(name: string, authType: string, callback: AsyncCallback<Array<string>>): void

Obtains the authorization list of the specified authentication type for an application account. The authorization list contains all authorized bundles. The token authorization list is set by [setOAuthTokenVisibility](#setoauthtokenvisibilitydeprecated). This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/887e0MQfQ9WHCzdaLUy7gA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D8719A34A142FB2AEBB4F955FB3FB588310A9ABD8928B5A53EB7DCE6F298D2E7)

This API is supported since API version 8 and deprecated since API version 9. Use [getAuthList](#getauthlist9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| callback | AsyncCallback<Array<string>> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is a list of authorized bundles obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getOAuthList('LiSi', 'getSocialData', (err: BusinessError, data: string\[\]) => {
  if (err) {
    console.error(\`getOAuthList err: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('getOAuthList data: ' + JSON.stringify(data));
  }
});

#### \[h2\]getOAuthList(deprecated)

getOAuthList(name: string, authType: string): Promise<Array<string>>

Obtains the authorization list of the specified authentication type for an application account. The authorization list contains all authorized bundles. The token authorization list is set by [setOAuthTokenVisibility](#setoauthtokenvisibilitydeprecated). This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/aiddPWW9Teacp-edRH5RYw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FCF55B8CA9D644CC975279E952735FD625A8286E1675583A0063F5C592B4EEBE)

This API is supported since API version 8 and deprecated since API version 9. Use [getAuthList](#getauthlist9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<Array<string>> | Promise used to return a list of authorized bundles. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getOAuthList('LiSi', 'getSocialData').then((data: string\[\]) => {
  console.info('getOAuthList data: ' + JSON.stringify(data));
}).catch((err: BusinessError) => {
  console.error(\`getOAuthList err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]getAuthenticatorCallback(deprecated)

getAuthenticatorCallback(sessionId: string, callback: AsyncCallback<AuthenticatorCallback>): void

Obtains the authenticator callback for an authentication session. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Ede71WPQRE620CPzSEfOtg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD644828DD8D3D3FA0DD8E5AEB0DEDF2D745F10D89C0725E55B4B98A8E6656D3)

This API is supported since API version 8 and deprecated since API version 9. Use [getAuthCallback](#getauthcallback9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| sessionId | string | Yes | ID of the authentication session. |
| callback | AsyncCallback<[AuthenticatorCallback](#authenticatorcallbackdeprecated)\> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the authenticator callback obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, UIAbility, AbilityConstant } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, param: AbilityConstant.LaunchParam) { // Ability lifecycle function.
    let sessionId: string = want.parameters!\[appAccount.Constants.KEY\_SESSION\_ID\] as string;
    appAccountManager.getAuthenticatorCallback(sessionId,
        (err: BusinessError, callback: appAccount.AuthenticatorCallback) => {
        if (err.code != appAccount.ResultCode.SUCCESS) {
            console.error(\`getAuthenticatorCallback err: code is ${err.code}, message is ${err.message}\`);
            return;
        }
        callback.onResult(appAccount.ResultCode.SUCCESS, {
          name: 'LiSi',
          owner: 'com.example.accountjsdemo',
          authType: 'getSocialData',
          token: 'xxxxxx'
        });
      });
  }
}

#### \[h2\]getAuthenticatorCallback(deprecated)

getAuthenticatorCallback(sessionId: string): Promise<AuthenticatorCallback>

Obtains the authenticator callback for an authentication session. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/7dzdIN6ARU-gBbpA0ZK-fQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8822E1AC45448BE135BF4503F7D49BE42EEFF542A48357CB306480EE575260E6)

This API is supported since API version 8 and deprecated since API version 9. Use [getAuthCallback](#getauthcallback9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| sessionId | string | Yes | ID of the authentication session. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<[AuthenticatorCallback](#authenticatorcallbackdeprecated)\> | Promise used to return the authenticator callback obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';
import { Want, UIAbility, AbilityConstant } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, param: AbilityConstant.LaunchParam) { // Ability lifecycle function.
    let sessionId: string = want.parameters!\[appAccount.Constants.KEY\_SESSION\_ID\] as string;
    appAccountManager.getAuthenticatorCallback(sessionId).then((
      callback: appAccount.AuthenticatorCallback) => {
      callback.onResult(appAccount.ResultCode.SUCCESS, {
        name: 'LiSi',
        owner: 'com.example.accountjsdemo',
        authType: 'getSocialData',
        token: 'xxxxxx'
      });
    }).catch((err: BusinessError) => {
      console.error(\`getAuthenticatorCallback err: code is ${err.code}, message is ${err.message}\`);
    });
  }
}

#### \[h2\]getAuthenticatorInfo(deprecated)

getAuthenticatorInfo(owner: string, callback: AsyncCallback<AuthenticatorInfo>): void

Obtains the authenticator information of an application. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/im2CxLFOTLq0--piWAeD8A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4212676DF9F0189F686941BC1EEDE9E8FD3631BE9280A20715BA982FB570B5EB)

This API is supported since API version 8 and deprecated since API version 9. Use [queryAuthenticatorInfo](#queryauthenticatorinfo9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |
| callback | AsyncCallback<[AuthenticatorInfo](#authenticatorinfo8)\> | Yes | Callback used to return the result. If the operation is successful, **err** is **null** and **data** is the authenticator information obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAuthenticatorInfo('com.example.accountjsdemo',
  (err: BusinessError, data: appAccount.AuthenticatorInfo) => {
    if (err) {
      console.error(\`getAuthenticatorInfo err: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('getAuthenticatorInfo data: ' + JSON.stringify(data));
    }
  });

#### \[h2\]getAuthenticatorInfo(deprecated)

getAuthenticatorInfo(owner: string): Promise<AuthenticatorInfo>

Obtains the authenticator information of an application. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/Ayh-4jozSyGPS04C6YJ7kg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=94B48FF9AA0F17E0AD134883CE76E140677E9A32F4499DB0F182FEDCB53EA778)

This API is supported since API version 8 and deprecated since API version 9. Use [queryAuthenticatorInfo](#queryauthenticatorinfo9-1) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| owner | string | Yes | Owner of the application account. The value is the bundle name of the application. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<[AuthenticatorInfo](#authenticatorinfo8)\> | Promise used to return the authenticator information obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

appAccountManager.getAuthenticatorInfo('com.example.accountjsdemo').then((
  data: appAccount.AuthenticatorInfo) => {
  console.info('getAuthenticatorInfo: ' + JSON.stringify(data));
}).catch((err: BusinessError) => {
  console.error(\`getAuthenticatorInfo err: code is ${err.code}, message is ${err.message}\`);
});

#### AppAccountInfo

Defines application account information.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| owner | string | No | No | Owner of the application account. The value is the bundle name of the application. |
| name | string | No | No | Name of the application account. |

#### AuthTokenInfo9+

Defines authorization token information.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| authType | string | No | No | Authentication type. |
| token | string | No | No | Value of the authorization token. |
| account | [AppAccountInfo](#appaccountinfo) | No | Yes | Information about the account to which the token belongs. By default, no value is passed in. |

#### OAuthTokenInfo(deprecated)

Defines authorization token information.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/fyr8ZF6wQEmyxHgJqXGInA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=13986B2DAF334520B481275D7AF6CBE0393F3C68B99EBD7895656FF49394B138)

This API is supported since API version 8 and deprecated since API version 9. Use [AuthTokenInfo](#authtokeninfo9) instead.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| authType | string | No | No | Authentication type. |
| token | string | No | No | Value of the authorization token. |

#### AuthenticatorInfo8+

Defines OAuth authenticator information.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| owner | string | No | No | Owner of the authenticator. The value is the bundle name of the application. |
| iconId | number | No | No | ID of the authenticator icon. |
| labelId | number | No | No | ID of the authenticator label. |

#### AuthResult9+

Defines the authentication result.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| account | [AppAccountInfo](#appaccountinfo) | No | Yes | Information about the account to which the token belongs. By default, no value is passed in. |
| tokenInfo | [AuthTokenInfo](#authtokeninfo9) | No | Yes | Token information. By default, no value is passed in. |

#### CreateAccountOptions9+

Defines the options for creating an application account.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| customData | Record<string, string> | No | Yes | Custom data. By default, no value is passed in. |

#### CreateAccountImplicitlyOptions9+

Defines the options for implicitly creating an application account.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| requiredLabels | Array<string> | No | Yes | Required labels. By default, no value is passed in. |
| authType | string | No | Yes | Authentication type. By default, no value is passed in. |
| parameters | Record<string, Object> | No | Yes | Custom parameter object. By default, no value is passed in. |

#### SelectAccountsOptions9+

Defines the options for selecting accounts.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| allowedAccounts | Array<[AppAccountInfo](#appaccountinfo)\> | No | Yes | Array of allowed accounts. By default, no value is passed in. |
| allowedOwners | Array<string> | No | Yes | Array of the owners of the allowed accounts. By default, no value is passed in. |
| requiredLabels | Array<string> | No | Yes | Labels of the authenticator. By default, no value is passed in. |

#### VerifyCredentialOptions9+

Represents the options for verifying the user credential.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| credentialType | string | No | Yes | Credential type. By default, no value is passed in. |
| credential | string | No | Yes | Credential value. By default, no value is passed in. |
| parameters | Record<string, Object> | No | Yes | Custom parameter object. By default, no value is passed in. |

#### SetPropertiesOptions9+

Represents the options for setting authenticator properties.

**System capability**: SystemCapability.Account.AppAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| properties | Record<string, Object> | No | Yes | Property object. By default, no value is passed in. |
| parameters | Record<string, Object> | No | Yes | Custom parameter object. By default, no value is passed in. |

#### Constants8+

Enumerates the constants.

**System capability**: SystemCapability.Account.AppAccount

| Name | Value | Description |
| :-- | :-- | :-- |
| ACTION\_ADD\_ACCOUNT\_IMPLICITLY(deprecated) | 'addAccountImplicitly' | 
Operation of adding an account implicitly.

Note: This API is supported since API version 8 and deprecated since API version 9. Use **ACTION\_CREATE\_ACCOUNT\_IMPLICITLY** instead.

 |
| ACTION\_AUTHENTICATE(deprecated) | 'authenticate' | 

Authentication operation.

Note: This API is supported since API version 8 and deprecated since API version 9. Use **ACTION\_AUTH** instead.

 |
| ACTION\_CREATE\_ACCOUNT\_IMPLICITLY9+ | 'createAccountImplicitly' | Operation of creating an account implicitly. |
| ACTION\_AUTH9+ | 'auth' | Authentication operation. |
| ACTION\_VERIFY\_CREDENTIAL9+ | 'verifyCredential' | Operation of verifying credentials. |
| ACTION\_SET\_AUTHENTICATOR\_PROPERTIES9+ | 'setAuthenticatorProperties' | Operation of setting authenticator properties. |
| KEY\_NAME | 'name' | Name of the application account. |
| KEY\_OWNER | 'owner' | Bundle name of the application account owner. |
| KEY\_TOKEN | 'token' | Token. |
| KEY\_ACTION | 'action' | Operation. |
| KEY\_AUTH\_TYPE | 'authType' | Authentication type. |
| KEY\_SESSION\_ID | 'sessionId' | Session ID. |
| KEY\_CALLER\_PID | 'callerPid' | PID of the caller. |
| KEY\_CALLER\_UID | 'callerUid' | UID of the caller. |
| KEY\_CALLER\_BUNDLE\_NAME | 'callerBundleName' | Bundle name of the caller. |
| KEY\_REQUIRED\_LABELS9+ | 'requiredLabels' | Required labels. |
| KEY\_BOOLEAN\_RESULT9+ | 'booleanResult' | Return value of the Boolean type. |

#### ResultCode(deprecated)

Enumerates the result codes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/NP3asEGnQz2lJuj_36K1RA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EFCEE424BE3CF905AFC46777E05FE373DBFE4B58538F7501136975131819D7B0)

This API is supported since API version 8 and deprecated since API version 9. For details, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md).

**System capability**: SystemCapability.Account.AppAccount

| Name | Value | Description |
| :-- | :-- | :-- |
| SUCCESS | 0 | The operation is successful. |
| ERROR\_ACCOUNT\_NOT\_EXIST | 10001 | The application account does not exist. |
| ERROR\_APP\_ACCOUNT\_SERVICE\_EXCEPTION | 10002 | The **AppAccountManager** service is abnormal. |
| ERROR\_INVALID\_PASSWORD | 10003 | The password is invalid. |
| ERROR\_INVALID\_REQUEST | 10004 | The request is invalid. |
| ERROR\_INVALID\_RESPONSE | 10005 | The response is invalid. |
| ERROR\_NETWORK\_EXCEPTION | 10006 | The network is abnormal. |
| ERROR\_OAUTH\_AUTHENTICATOR\_NOT\_EXIST | 10007 | The authenticator does not exist. |
| ERROR\_OAUTH\_CANCELED | 10008 | The authentication is canceled. |
| ERROR\_OAUTH\_LIST\_TOO\_LARGE | 10009 | The size of the OAuth list exceeds the limit. |
| ERROR\_OAUTH\_SERVICE\_BUSY | 10010 | The OAuth service is busy. |
| ERROR\_OAUTH\_SERVICE\_EXCEPTION | 10011 | The OAuth service is abnormal. |
| ERROR\_OAUTH\_SESSION\_NOT\_EXIST | 10012 | The session to be authenticated does not exist. |
| ERROR\_OAUTH\_TIMEOUT | 10013 | The authentication timed out. |
| ERROR\_OAUTH\_TOKEN\_NOT\_EXIST | 10014 | The authorization token does not exist. |
| ERROR\_OAUTH\_TOKEN\_TOO\_MANY | 10015 | The number of OAuth tokens reaches the limit. |
| ERROR\_OAUTH\_UNSUPPORT\_ACTION | 10016 | The authentication operation is not supported. |
| ERROR\_OAUTH\_UNSUPPORT\_AUTH\_TYPE | 10017 | The authentication type is not supported. |
| ERROR\_PERMISSION\_DENIED | 10018 | The required permission is missing. |

#### AuthCallback9+

Implements authenticator callbacks.

#### \[h2\]onResult9+

onResult: (code: number, result?: AuthResult) => void

Called to return the result of an authentication request.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| code | number | Yes | Authentication result code. |
| result | [AuthResult](#authresult9) | No | Authentication result. By default, no value is passed, which means the authentication result is not received. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let appAccountManager: appAccount.AppAccountManager = appAccount.createAppAccountManager();
let sessionId = '1234';
appAccountManager.getAuthCallback(sessionId).then((callback: appAccount.AuthCallback) => {
  let result: appAccount.AuthResult = {
    account: {
      name: 'Lisi',
      owner: 'com.example.accountjsdemo',
    },
    tokenInfo: {
      token: 'xxxxxx',
      authType: 'getSocialData'
    }
  };
  callback.onResult(appAccount.ResultCode.SUCCESS, result);
}).catch((err: BusinessError) => {
  console.error(\`getAuthCallback err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]onRequestRedirected9+

onRequestRedirected: (request: Want) => void

Called to redirect a request.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| request | [Want](../../../../../../application-framework/ability-kit/arkts-apis/both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Request to be redirected. |

**Example**

import { Want } from '@kit.AbilityKit';

class MyAuthenticator extends appAccount.Authenticator {
  createAccountImplicitly(
    options: appAccount.CreateAccountImplicitlyOptions, callback: appAccount.AuthCallback) {
    let want: Want = {
      bundleName: 'com.example.accountjsdemo',
      abilityName: 'com.example.accountjsdemo.LoginAbility',
    };
    callback.onRequestRedirected(want);
  }

  auth(name: string, authType: string,
    options: Record<string, Object>, callback: appAccount.AuthCallback) {
    let result: appAccount.AuthResult = {
      account: {
        name: 'Lisi',
        owner: 'com.example.accountjsdemo',
      },
      tokenInfo: {
        token: 'xxxxxx',
        authType: 'getSocialData'
      }
    };
    callback.onResult(appAccount.ResultCode.SUCCESS, result);
  }
}

#### \[h2\]onRequestContinued9+

onRequestContinued?: () => void

Called to continue to process the request.

**System capability**: SystemCapability.Account.AppAccount

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let appAccountManager: appAccount.AppAccountManager = appAccount.createAppAccountManager();
let sessionId = '1234';
appAccountManager.getAuthCallback(sessionId).then((callback: appAccount.AuthCallback) => {
  if (callback.onRequestContinued != undefined) {
    callback.onRequestContinued();
  }
}).catch((err: BusinessError) => {
  console.error(\`getAuthCallback err: code is ${err.code}, message is ${err.message}\`);
});

#### AuthenticatorCallback(deprecated)

Provides OAuth authenticator callbacks.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/VJsmw5jTTzSeF6OJzA67xQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3D348187A0D4643681EECB505B856A2D8C27A4F52C515A20A6D4ECA314E0F8B9)

This API is supported since API version 8 and deprecated since API version 9. Use [AuthCallback](#authcallback9) instead.

#### \[h2\]onResult(deprecated)

onResult: (code: number, result: {\[key: string\]: any;}) => void

Called to return the result of an authentication request.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/I2HXpROXSfyS2VoOj1GQUQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D9F538333682D970B069F9DE4076836E33A85BF460AC0F99F22802195E4CECC1)

This API is supported since API version 8 and deprecated since API version 9. Use [onResult](#onresult9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| code | number | Yes | Authentication result code. |
| result | {\[key: string\]: any} | Yes | Authentication result. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

let appAccountManager: appAccount.AppAccountManager = appAccount.createAppAccountManager();
let sessionId = '1234';
appAccountManager.getAuthenticatorCallback(sessionId).then((callback: appAccount.AuthenticatorCallback) => {
  callback.onResult(appAccount.ResultCode.SUCCESS, {
    name: 'LiSi',
    owner: 'com.example.accountjsdemo',
    authType: 'getSocialData',
    token: 'xxxxxx'
  });
}).catch((err: BusinessError) => {
  console.error(\`getAuthenticatorCallback err: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]onRequestRedirected(deprecated)

onRequestRedirected: (request: Want) => void

Called to redirect a request.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/xWfrqexyTPSYWF3glGfKyw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6571C007FC927FD8C72E47A2309B995762501324B3686F27D95D4865A1D206C4)

This API is supported since API version 8 and deprecated since API version 9. Use [onRequestRedirected](#onrequestredirected9) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| request | [Want](../../../../../../application-framework/ability-kit/arkts-apis/both-models-recommended/ohos-app-ability-want-want/document.md) | Yes | Request to be redirected. |

**Example**

import { Want } from '@kit.AbilityKit';

class MyAuthenticator extends appAccount.Authenticator {
  addAccountImplicitly(authType: string, callerBundleName: string,
    options: Record<string, Object>, callback: appAccount.AuthenticatorCallback) {
    let want: Want = {
      bundleName: 'com.example.accountjsdemo',
      abilityName: 'com.example.accountjsdemo.LoginAbility',
    };
    callback.onRequestRedirected(want);
  }

  authenticate(name: string, authType: string, callerBundleName: string,
    options: Record<string, Object>, callback: appAccount.AuthenticatorCallback) {
    callback.onResult(appAccount.ResultCode.SUCCESS, {
      name: name,
      authType: authType,
      token: 'xxxxxx'
    });
  }
}

#### Authenticator8+

Provides APIs to operate the authenticator.

#### \[h2\]createAccountImplicitly9+

createAccountImplicitly(options: CreateAccountImplicitlyOptions, callback: AuthCallback): void

Creates an application account implicitly based on the specified account owner. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [CreateAccountImplicitlyOptions](#createaccountimplicitlyoptions9) | Yes | Options for implicitly creating the account. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

#### \[h2\]addAccountImplicitly(deprecated)

addAccountImplicitly(authType: string, callerBundleName: string, options: {\[key: string\]: any;}, callback: AuthenticatorCallback): void

Adds an application account implicitly based on the specified authentication type and options. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/xJ-6Z9_rT8amj-9sXYo55w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A51133BDDF9E31F33212336F9B672F76F16044806A50D6F4A561982E2F6C43C2)

This API is supported since API version 8 and deprecated since API version 9. Use [createAccountImplicitly](#createaccountimplicitly9-2) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| authType | string | Yes | Authentication type. |
| callerBundleName | string | Yes | Bundle name of the authentication requester. |
| options | {\[key: string\]: any} | Yes | Options for the authentication. |
| callback | [AuthenticatorCallback](#authenticatorcallbackdeprecated) | Yes | Authenticator callback used to return the result. |

#### \[h2\]auth9+

auth(name: string, authType: string, options: Record<string, Object>, callback: AuthCallback): void

Authenticates an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| options | Record<string, Object> | Yes | Options for the authentication. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

#### \[h2\]authenticate(deprecated)

authenticate(name: string, authType: string, callerBundleName: string, options: {\[key: string\]: any;}, callback: AuthenticatorCallback): void

Authenticates an application account to obtain the OAuth token. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/MjdpCiHPSU-z89NVhYmepw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D5054D33E29ECE30BDF3B94EE55854C9E43E82EB00592EA9DF6118203258B776)

This API is supported since API version 8 and deprecated since API version 9. Use [auth](#auth9-2) instead.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| authType | string | Yes | Authentication type. |
| callerBundleName | string | Yes | Bundle name of the authentication requester. |
| options | {\[key: string\]: any} | Yes | Options for the authentication. |
| callback | [AuthenticatorCallback](#authenticatorcallbackdeprecated) | Yes | Authenticator callback used to return the result. |

#### \[h2\]verifyCredential9+

verifyCredential(name: string, options: VerifyCredentialOptions, callback: AuthCallback): void

Verifies the credential of an application account. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| options | [VerifyCredentialOptions](#verifycredentialoptions9) | Yes | Options for credential verification. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Example**

This API must be used together with the **getRemoteObject** API. For details, see the example of the [getRemoteObject](#getremoteobject9) API.

#### \[h2\]setProperties9+

setProperties(options: SetPropertiesOptions, callback: AuthCallback): void

Sets the authenticator properties. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| options | [SetPropertiesOptions](#setpropertiesoptions9) | Yes | Authenticator properties to set. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Example**

This API must be used together with the **getRemoteObject** API. For details, see the example of the [getRemoteObject](#getremoteobject9) API.

#### \[h2\]checkAccountLabels9+

checkAccountLabels(name: string, labels: Array<string>, callback: AuthCallback): void

Checks the account labels. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| labels | Array<string> | Yes | Labels to check. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Example**

This API must be used together with the **getRemoteObject** API. For details, see the example of the [getRemoteObject](#getremoteobject9) API.

#### \[h2\]checkAccountRemovable9+

checkAccountRemovable(name: string, callback: AuthCallback): void

Checks whether an application account can be deleted. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.AppAccount

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Name of the application account. |
| callback | [AuthCallback](#authcallback9) | Yes | Authenticator callback used to return the result. |

**Example**

This API must be used together with the **getRemoteObject** API. For details, see the example of the [getRemoteObject](#getremoteobject9) API.

#### \[h2\]getRemoteObject9+

getRemoteObject(): rpc.RemoteObject

Obtains the remote object of an authenticator. This API cannot be overloaded.

**System capability**: SystemCapability.Account.AppAccount

**Return value**

| Type | Description |
| :-- | :-- |
| [rpc.RemoteObject](../../../../../../application-framework/ipc-kit/arkts-apis/ohos-rpc-rpc/document.md#remoteobject) | Remote object of the authenticator, which is used for inter-process communication. |

**Example**

This API must be used together with the **getRemoteObject** API. For details, see the example of the [getRemoteObject](#getremoteobject9) API.

**Example**

import { rpc } from '@kit.IPCKit';
import { Want } from '@kit.AbilityKit';

class MyAuthenticator extends appAccount.Authenticator {
  verifyCredential(name: string,
    options: appAccount.VerifyCredentialOptions, callback: appAccount.AuthCallback) {
      let want: Want = {
        bundleName: 'com.example.accountjsdemo',
        abilityName: 'com.example.accountjsdemo.VerifyAbility',
        parameters: {
          name: name
        }
      };
      callback.onRequestRedirected(want);
  }

  setProperties(options: appAccount.SetPropertiesOptions, callback: appAccount.AuthCallback) {
    let want: Want = {
      bundleName: 'com.example.accountjsdemo',
      abilityName: 'com.example.accountjsdemo.SetPropertiesAbility',
      parameters: {
        options: options
      }
    };
    callback.onRequestRedirected(want);
  }

  checkAccountLabels(name: string, labels: string\[\], callback: appAccount.AuthCallback) {
    callback.onResult(0);
  }

  checkAccountRemovable(name: string, callback: appAccount.AuthCallback) {
    callback.onResult(0);
  }
}

export default {
  onConnect(want: Want): rpc.RemoteObject { // serviceAbility lifecycle function, which needs to be placed in serviceAbility.
    let authenticator = new MyAuthenticator();
    return authenticator.getRemoteObject();
  }
}
