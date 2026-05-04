# @ohos.account.distributedAccount (Distributed Account Management)

The **distributedAccount** module provides APIs for managing distributed accounts, including querying and updating account login states.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/7q3gu_mATjuqKjRWhvTH1g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=160284BFAF9D646D39FF2CFDE5DD44D2FB028BEFE0813658ABC850CFE983FF27)

The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import { distributedAccount } from '@kit.BasicServicesKit';

#### distributedAccount.getDistributedAccountAbility

getDistributedAccountAbility(): DistributedAccountAbility

Obtains a **DistributedAccountAbility** instance.

**System capability**: SystemCapability.Account.OsAccount

**Return value**

| Type | Description |
| :-- | :-- |
| [DistributedAccountAbility](#distributedaccountability) | **DistributedAccountAbility** instance obtained. This instance provides APIs for querying and updating the login state of a distributed account. |

**Example**

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();

#### DistributedAccountAbility

Provides APIs for querying and updating the login state of a distributed account. You must obtain a **DistributedAccountAbility** instance first.

#### \[h2\]getOsAccountDistributedInfo9+

getOsAccountDistributedInfo(callback: AsyncCallback<DistributedInfo>): void

Obtains the distributed account information. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_DISTRIBUTED\_ACCOUNTS (for system applications only), ohos.permission.GET\_DISTRIBUTED\_ACCOUNTS (for system applications only), or ohos.permission.DISTRIBUTED\_DATASYNC

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| callback | AsyncCallback<[DistributedInfo](#distributedinfo)\> | Yes | Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the distributed account information obtained. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
try {
  accountAbility.getOsAccountDistributedInfo(
    (err: BusinessError, data: distributedAccount.DistributedInfo) => {
      if (err) {
        console.error(\`getOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
      } else {
        console.info('distributed information: ' + JSON.stringify(data));
      }
    });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]getOsAccountDistributedInfo9+

getOsAccountDistributedInfo(): Promise<DistributedInfo>

Obtains the distributed account information. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_DISTRIBUTED\_ACCOUNTS (for system applications only), ohos.permission.GET\_DISTRIBUTED\_ACCOUNTS (for system applications only), or ohos.permission.DISTRIBUTED\_DATASYNC

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<[DistributedInfo](#distributedinfo)\> | Promise used to return the distributed account information obtained. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 12300001 | System service exception. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
try {
  accountAbility.getOsAccountDistributedInfo().then((data: distributedAccount.DistributedInfo) => {
    console.info('distributed information: ' + JSON.stringify(data));
  }).catch((err: BusinessError) => {
    console.error(\`getOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`getOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]queryOsAccountDistributedInfo(deprecated)

queryOsAccountDistributedInfo(callback: AsyncCallback<DistributedInfo>): void

Queries the distributed account information. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/NyuNy01oScSBBJXn4_0Gaw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2C244460D495B797CE6B08F38ECB6FB28694DE4C4A33A46F1F8287935ACAF20A)

This API is supported since API version 7 and deprecated since API version 9. You are advised to use [getOsAccountDistributedInfo](#getosaccountdistributedinfo9) instead.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_LOCAL\_ACCOUNTS (for system applications only) or ohos.permission.DISTRIBUTED\_DATASYNC

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| callback | AsyncCallback<[DistributedInfo](#distributedinfo)\> | Yes | Callback used to return the result. If the operation is successful, **err** is **undefined** and **data** is the distributed account information obtained. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
accountAbility.queryOsAccountDistributedInfo(
  (err: BusinessError, data: distributedAccount.DistributedInfo) => {
    if (err) {
      console.error(\`queryOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('distributed information: ' + JSON.stringify(data));
    }
  });

#### \[h2\]queryOsAccountDistributedInfo(deprecated)

queryOsAccountDistributedInfo(): Promise<DistributedInfo>

Queries the distributed account information. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/ydQcKmPZSrqWXIQXWv7YSg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B04271C064ADF8383B3A0434D8BDBDECA0CE55E80662D1E8C8283EBA56E8E295)

This API is supported since API version 7 and deprecated since API version 9. You are advised to use [getOsAccountDistributedInfo](#getosaccountdistributedinfo9-1) instead.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_LOCAL\_ACCOUNTS (for system applications only) or ohos.permission.DISTRIBUTED\_DATASYNC

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<[DistributedInfo](#distributedinfo)\> | Promise used to return the distributed account information obtained. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
accountAbility.queryOsAccountDistributedInfo().then((data: distributedAccount.DistributedInfo) => {
  console.info('distributed information: ' + JSON.stringify(data));
}).catch((err: BusinessError) => {
  console.error(\`queryOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
});

#### \[h2\]setOsAccountDistributedInfo9+

setOsAccountDistributedInfo(accountInfo: DistributedInfo, callback: AsyncCallback<void>): void

Sets the distributed account information. This API uses an asynchronous callback to return the result.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_DISTRIBUTED\_ACCOUNTS (available only for system applications)

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| accountInfo | [DistributedInfo](#distributedinfo) | Yes | Distributed account information to set. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the distributed account information is set successfully, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Account Management Error Codes](../../../error-codes/account-management-error-codes/document.md) and [Universal Error Codes](../../../../../../api-reference-overview/universal-error-codes/document.md).

| ID | Error Message |
| :-- | :-- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 12300001 | System service exception. |
| 12300002 | Invalid accountInfo. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
let accountInfo: distributedAccount.DistributedInfo =
  { id: '12345', name: 'ZhangSan', event: 'Ohos.account.event.LOGIN' };
try {
  accountAbility.setOsAccountDistributedInfo(accountInfo, (err: BusinessError) => {
    if (err) {
      console.error(\`setOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
    } else {
      console.info('setOsAccountDistributedInfo successfully');
    }
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]setOsAccountDistributedInfo9+

setOsAccountDistributedInfo(accountInfo: DistributedInfo): Promise<void>

Sets the distributed account information. This API uses a promise to return the result.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_DISTRIBUTED\_ACCOUNTS (available only for system applications)

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| accountInfo | [DistributedInfo](#distributedinfo) | Yes | Distributed account information to set. |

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
| 12300002 | Invalid accountInfo. |
| 12300003 | Account not found. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
let accountInfo: distributedAccount.DistributedInfo =
  { id: '12345', name: 'ZhangSan', event: 'Ohos.account.event.LOGIN' };
try {
  accountAbility.setOsAccountDistributedInfo(accountInfo).then(() => {
    console.info('setOsAccountDistributedInfo successfully');
  }).catch((err: BusinessError) => {
    console.error(\`setOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
  });
} catch (e) {
  const err = e as BusinessError;
  console.error(\`setOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
}

#### \[h2\]updateOsAccountDistributedInfo(deprecated)

updateOsAccountDistributedInfo(accountInfo: DistributedInfo, callback: AsyncCallback<void>): void

Updates the distributed account information. This API uses an asynchronous callback to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/nrxPVVYzQxaIpSzPI_33cA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B5D21751C82F615505EA974EB3ECC912AC97D1CAE21964AB5E8E86672156356C)

This API is supported since API version 7 and deprecated since API version 9. You are advised to use [setOsAccountDistributedInfo](#setosaccountdistributedinfo9) instead.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_LOCAL\_ACCOUNTS (available only for system applications)

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| accountInfo | [DistributedInfo](#distributedinfo) | Yes | Distributed account information to update. |
| callback | AsyncCallback<void> | Yes | Callback used to return the result. If the distributed account information is updated successfully, **err** is **undefined**. Otherwise, **err** is an error object. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
let accountInfo: distributedAccount.DistributedInfo =
  { id: '12345', name: 'ZhangSan', event: 'Ohos.account.event.LOGIN' };
accountAbility.updateOsAccountDistributedInfo(accountInfo, (err: BusinessError) => {
  if (err) {
    console.error(\`updateOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
  } else {
    console.info('updateOsAccountDistributedInfo successfully');
  }
});

#### \[h2\]updateOsAccountDistributedInfo(deprecated)

updateOsAccountDistributedInfo(accountInfo: DistributedInfo): Promise<void>

Updates the distributed account information. This API uses a promise to return the result.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/6ZpIqbJZRSOm_kd7y4uaJA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062355Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F59410A9C318770A00FF48F6DCD2A2B5ECA698AEF83D7A9A95ADFEAE4DA1CE9F)

This API is supported since API version 7 and deprecated since API version 9. You are advised to use [setOsAccountDistributedInfo](#setosaccountdistributedinfo9-1) instead.

**System capability**: SystemCapability.Account.OsAccount

**Required permissions**: ohos.permission.MANAGE\_LOCAL\_ACCOUNTS (available only for system applications)

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| accountInfo | [DistributedInfo](#distributedinfo) | Yes | Distributed account information to update. |

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<void> | Promise that returns no value. |

**Example**

import { BusinessError } from '@kit.BasicServicesKit';

const accountAbility: distributedAccount.DistributedAccountAbility = distributedAccount.getDistributedAccountAbility();
let accountInfo: distributedAccount.DistributedInfo =
  { id: '12345', name: 'ZhangSan', event: 'Ohos.account.event.LOGIN' };
accountAbility.updateOsAccountDistributedInfo(accountInfo).then(() => {
  console.info('updateOsAccountDistributedInfo successfully');
}).catch((err: BusinessError) => {
  console.error(\`updateOsAccountDistributedInfo exception: code is ${err.code}, message is ${err.message}\`);
});

#### DistributedInfo

Represents the distributed information about a system account.

**System capability**: SystemCapability.Account.OsAccount

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| name | string | No | No | Name of the distributed account. It must be a non-null string. |
| id | string | No | No | UID of the distributed account. It must be a non-null string. |
| event | string | No | No | 
Login state of the distributed account. The state can be login, logout, token invalid, or logoff, which correspond to the following strings respectively:

\- Ohos.account.event.LOGIN

\- Ohos.account.event.LOGOUT

\- Ohos.account.event.TOKEN\_INVALID

\- Ohos.account.event.LOGOFF

 |
| nickname9+ | string | No | Yes | Nickname of the distributed account. By default, no value is passed in. |
| avatar9+ | string | No | Yes | Avatar of the distributed account. By default, no value is passed in. |
| status10+ | [DistributedAccountStatus](#distributedaccountstatus10) | Yes | Yes | Status of the distributed account. The value is of the enumerated type. The default status is unlogged. |
| scalableData8+ | object | No | Yes | Additional information about the distributed account, in the form of KV pairs. This parameter is left empty by default. |

#### DistributedAccountStatus10+

Enumerates the statuses of a distributed account.

**System capability**: SystemCapability.Account.OsAccount

| Name | Value | Description |
| :-- | :-- | :-- |
| NOT\_LOGGED\_IN | 0 | The account has not logged in. |
| LOGGED\_IN | 1 | The account has logged in. |
