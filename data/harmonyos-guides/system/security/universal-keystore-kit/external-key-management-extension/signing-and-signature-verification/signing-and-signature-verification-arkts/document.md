# Signing and Signature Verification (ArkTS)

This topic provides signing and signature verification development cases with the following algorithms:

-   [Key algorithm RSA, digest algorithm SHA-256, and padding mode PSS](#rsasha256pss)

For details about the scenarios and supported algorithm specifications, see [Signature and Signature Verification Overview and Algorithm Specifications](../signing-and-signature-verification-overview-and-algorithm-specifications/document.md).

#### How to Develop

**Signing**

1.  Obtain [keyUri](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certreference22) as **resourceId** and the key alias by calling the [certificate selection API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certificatemanagerdialogopenauthorizedialog22) provided by the certificate management system, [open the resource](../../resource-management/opening-and-closing-resources-c-c/document.md#opening-resources), and complete the PIN authentication.
    
2.  Specify the plaintext to be signed.
    
3.  Obtain the property parameter [HuksOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksoptions), which contains the **properties** and **inData** fields. **inData** indicates the plaintext data, and **properties** indicates the algorithm parameter configuration.
    
4.  Call [initSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksinitsession9) to initialize a key session and obtain the session handle.
    
5.  Use [finishSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksfinishsession9) to finish the key session and obtain a signature.
    

**Signature verification**

1.  Obtain [keyUri](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certreference22) as **resourceId** and the key alias by calling the [certificate selection API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certificatemanagerdialogopenauthorizedialog22) provided by the certificate management system, and [open the resource](../../resource-management/opening-and-closing-resources-c-c/document.md#opening-resources).
    
2.  Obtain the signature to be verified.
    
3.  Obtain the property parameter [HuksOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksoptions), which contains the **properties** and **inData** fields. **inData** indicates the signature, and **properties** indicates the algorithm parameter configuration.
    
4.  Call [initSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksinitsession9) to initialize a key session and obtain the session handle.
    
5.  Call [updateSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksupdatesession9) to update the key session.
    
6.  Call [finishSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksfinishsession9) to finish the key session and verify the signature.
    

#### Development Cases

## RSA/SHA256/PSS

/\*
 \* The key algorithm RSA, digest algorithm SHA-256, and padding mode PSS are used.
 \*/
import { huks } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

let handle: number;
let plaintext = '123456';
let signature: Uint8Array;

function StringToUint8Array(str: string) {
  let arr: number\[\] = \[\];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

function Uint8ArrayToString(fileData: Uint8Array) {
  let dataString = '';
  for (let i = 0; i < fileData.length; i++) {
    dataString += String.fromCharCode(fileData\[i\]);
  }
  return dataString;
}

function GetRsaSignProperties() {
  let properties: Array<huks.HuksParam> = \[{
    tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
    value: huks.HuksKeyAlg.HUKS\_ALG\_RSA
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
    value: huks.HuksKeySize.HUKS\_RSA\_KEY\_SIZE\_2048
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_PADDING,
    value: huks.HuksKeyPadding.HUKS\_PADDING\_PSS
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
    value: huks.HuksKeyDigest.HUKS\_DIGEST\_SHA256
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
    value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_SIGN
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_CLASS,
    value: huks.HuksKeyClassType.HUKS\_KEY\_CLASS\_EXTENSION
  }\];
  return properties;
}

function GetRsaVerifyProperties() {
  let properties: Array<huks.HuksParam> = \[{
    tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
    value: huks.HuksKeyAlg.HUKS\_ALG\_RSA
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
    value: huks.HuksKeySize.HUKS\_RSA\_KEY\_SIZE\_2048
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_PADDING,
    value: huks.HuksKeyPadding.HUKS\_PADDING\_PSS
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
    value: huks.HuksKeyDigest.HUKS\_DIGEST\_SHA256
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
    value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_VERIFY
  }, {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_CLASS,
    value: huks.HuksKeyClassType.HUKS\_KEY\_CLASS\_EXTENSION
  }\];
  return properties;
}

async function initSession(keyAlias: string, huksOptions: huks.HuksOptions) {
  console.info(\`promise: enter initSession\`);
  try {
    await huks.initSession(keyAlias, huksOptions)
      .then((data) => {
        handle = data.handle;
        console.info(\`promise: initSession success\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: initSession failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      })
  } catch (error) {
    console.error(\`promise: initSession input arg invalid\`);
  }
}

async function updateSession(handle: number, huksOptions: huks.HuksOptions) {
  console.info(\`promise: enter updateSession\`);
  try {
    await huks.updateSession(handle, huksOptions)
      .then((data) => {
        let outData = data.outData as Uint8Array;
        console.info(\`promise: updateSession success, data = ${Uint8ArrayToString(outData)}\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: updateSession failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      })
  } catch (error) {
    console.error(\`promise: updateSession input arg invalid\`);
  }
}

async function finishSession(handle: number, huksOptions: huks.HuksOptions) {
  console.info(\`promise: enter finishSession\`);
  try {
    await huks.finishSession(handle, huksOptions)
      .then((data) => {
        signature = data.outData as Uint8Array;
        console.info(\`promise: finishSession success, data = ${Uint8ArrayToString(signature)}\`);
      }).catch((error: BusinessError) => {
        console.error(\`promise: finishSession failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      })
  } catch (error) {
    console.error(\`promise: finishSession input arg invalid\`);
  }
}

async function Sign(keyAlias: string, plaintext: string) {
  console.info(\`enter Sign\`);
  let signProperties = GetRsaSignProperties();
  let options: huks.HuksOptions = {
    properties: signProperties,
  }
  await initSession(keyAlias, options);

  if (handle !== undefined) {
    options.inData = StringToUint8Array(plaintext);
    await finishSession(handle, options);
  }
}

async function Verify(keyAlias: string, plaintext: string, signature: Uint8Array) {
  console.info(\`enter Verify\`);
  let verifyProperties = GetRsaVerifyProperties();
  let options: huks.HuksOptions = {
    properties: verifyProperties,
  }

  await initSession(keyAlias, options);

  if (handle !== undefined) {
    options.inData = StringToUint8Array(plaintext);
    await updateSession(handle, options);
    options.inData = signature;
    await finishSession(handle, options);
  }
}

async function testSignVerify() {
  // Assume that \*\*keyAlias\*\* is the value of \*\*resourceId\*\* obtained.
  let keyAlias = JSON.stringify({
    providerName: "testProviderName",
    bundleName: "com.example.cryptoapplication",
    abilityName: "CryptoExtension",
    index: {
      key: "testKey"
    } as ESObject
  });
  await Sign(keyAlias, plaintext);
  await Verify(keyAlias, plaintext, signature);
}
