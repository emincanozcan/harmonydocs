# Authentication Status Query (ArkTS)

From API version 22, **huksExternalCrypto** provides the API for querying the PIN authentication status. This API can be used by applications to query whether the PIN passes authentication. For details about the scenarios and specifications, see [Ukey PIN Authentication Management Overview and Specifications](../ukey-pin-authentication-overview-and-specifications/document.md).

#### How to Develop

1.  Obtain [keyUri](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certreference22) as **resourceId** by calling the [certificate selection API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certificatemanagerdialogopenauthorizedialog22) provided by the certificate management system.
    
2.  Call [getUkeyPinAuthState](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptogetukeypinauthstate) to verify the PIN.
    

#### Development Cases

import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function getUkeyPinAuthState(): Promise<huksExternalCrypto.HuksExternalPinAuthState> {
  let ret: huksExternalCrypto.HuksExternalPinAuthState = huksExternalCrypto.HuksExternalPinAuthState.HUKS\_EXT\_CRYPTO\_PIN\_NO\_AUTH;
  try {
    /\* 1. Construct parameters for querying the PIN status.\*/
    const testResourceId = JSON.stringify({
      providerName: "testProviderName",
      bundleName: "com.example.cryptoapplication",
      abilityName: "CryptoExtension",
      index: {
        key: "testKey"
      } as ESObject
    });
    const extProperties: Array<huksExternalCrypto.HuksExternalCryptoParam> = \[\];

    /\* 2. Call getUkeyPinAuthState. \*/
    await huksExternalCrypto.getUkeyPinAuthState(testResourceId, extProperties)
      .then((data) => {
        console.info(\`promise: getUkeyPinAuthState success , data : ${data}\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: getUkeyPinAuthState failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      });
  } catch (error) {
    console.error(\`promise: getUkeyPinAuthState input arg invalid\`);
  }
  return ret;
}

async function testGetUkeyPinAuthState() {
  let ret: huksExternalCrypto.HuksExternalPinAuthState = await getUkeyPinAuthState();
  if (ret != huksExternalCrypto.HuksExternalPinAuthState.HUKS\_EXT\_CRYPTO\_PIN\_AUTH\_SUCCEEDED) {
    console.error(\`getUkeyPinAuthState failed\`);
    return;
  }

  console.info(\`getUkeyPinAuthState success\`);
}
