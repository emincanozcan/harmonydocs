# Registering and Unregistering a Provider (ArkTS)

From API version 22, **huksExternalCrypto** provides the APIs for registering and unregistering a Provider.

#### Registering a Provider

## How to Develop

1.  Construct registration parameters. You need to pass [HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptotag).
    
2.  Call [registerProvider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptoregisterprovider).
    

#### Development Cases

import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

function StringToUint8Array(str: string) {
  let arr: number\[\] = \[\];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

async function registerProvider(): Promise<void> {
  try {
    /\* 1. Construct registration parameters. \*/
    const providerName = "testProvider";
    const extProperties: Array<huksExternalCrypto.HuksExternalCryptoParam> = \[
      {
        tag: huksExternalCrypto.HuksExternalCryptoTag.HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME,
        value: StringToUint8Array("CryptoExtension")
      }
    \];

    /\* 2. Call registerProvider. \*/
    await huksExternalCrypto.registerProvider(providerName, extProperties)
      .then(() => {
        console.info(\`promise: registerProvider success\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: registerProvider failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      });
  } catch (error) {
    console.error(\`promise: registerProvider input arg invalid\`);
  }
}

async function TestRegisterProvider() {
  await registerProvider();
}

#### Unregistering a Provider

## How to Develop

1.  Construct unregistration parameters. To unregister a single ability, you need to pass [HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptotag). This parameter does not need to be passed for batch unregistration.
    
2.  Call [unregisterProvider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptounregisterprovider).
    

**Single unregistration**

import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

function StringToUint8Array(str: string) {
  let arr: number\[\] = \[\];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

async function unregisterProvider(): Promise<void> {
  try {
    /\* 1. Construct unregistration parameters. \*/
    const providerName = "testProvider";
    const extProperties: Array<huksExternalCrypto.HuksExternalCryptoParam> = \[
      {
        tag: huksExternalCrypto.HuksExternalCryptoTag.HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME,
        value: StringToUint8Array("CryptoExtension")
      }
    \];

    /\* 2. Call unregisterProvider. \*/
    await huksExternalCrypto.unregisterProvider(providerName, extProperties)
      .then(() => {
        console.info(\`promise: unregisterProvider success\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: unregisterProvider failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      });
  } catch (error) {
    console.error(\`promise: unregisterProvider input arg invalid\`);
  }
}

async function TestRegisterProvider() {
  await unregisterProvider();
}

**Batch unregistration**

import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function unregisterProvider(): Promise<void> {
  try {
    /\* 1. Construct unregistration parameters. \*/
    const providerName = "testProvider";
    const extProperties: Array<huksExternalCrypto.HuksExternalCryptoParam> = \[\];

    /\* 2. Call unregisterProvider. \*/
    await huksExternalCrypto.unregisterProvider(providerName, extProperties)
      .then(() => {
        console.info(\`promise: unregisterProvider success\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: unregisterProvider failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      });
  } catch (error) {
    console.error(\`promise: unregisterProvider input arg invalid\`);
  }
}

async function TestRegisterProvider() {
  await unregisterProvider();
}
