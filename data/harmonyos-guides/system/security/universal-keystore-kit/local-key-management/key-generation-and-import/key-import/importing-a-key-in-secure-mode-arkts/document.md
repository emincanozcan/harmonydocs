# Importing a Key in Secure Mode (ArkTS)

This topic walks you through on how to import an ECDH key pair in secure mode. However, the example does not cover the operations such as [key generation](../../key-generation/key-generation-overview-and-algorithm-specifications/document.md) and [key agreement](../../../key-use/key-agreement/key-agreement-overview-and-algorithm-specifications/document.md) of the service side.

For details about the scenarios and supported algorithm specifications, see [Supported Algorithms](../key-import-overview-and-algorithm-specifications/document.md#supported-algorithms).

#### How to Develop

1.  Convert the key to be imported from device A (device from which the key is imported) to [HUKS key material format](../../../basic-concepts-of-local-key-management/document.md#key-material-format) **To\_Import\_Key**. (This step applies only to asymmetric key pairs. If the key to be imported is a symmetric key, skip over this step.)
    
2.  Generate an asymmetric key pair **Wrapping\_Key** (public key **Wrapping\_Pk** and private key **Wrapping\_Sk**) for secure import on device B (device to which the key is imported), export the public key **Wrapping\_Pk** of **Wrapping\_Key**, and send it to device A.
    
3.  Use the same algorithm to generate an asymmetric key pair **Caller\_Key** (public key **Caller\_Pk** and private key **Caller\_Sk**) on device A, and export the public key **Caller\_Pk** of **Caller\_Key** and save it. **Caller\_Key** is used for key agreement.
    
4.  Generate a symmetric key **Caller\_Kek** on device A. This key is used to encrypt **To\_Import\_Key** to generate **To\_Import\_Key\_Enc**.
    
5.  Perform key agreement with the private key **Caller\_Sk** in **Caller\_Key** of device A and the public key **Wrapping\_Pk** in **Wrapping\_Key** of device B to negotiate a **Shared\_Key**. Encrypt **Caller\_Kek** using **Shared\_Key** to generate **Caller\_Kek\_Enc**.
    
6.  Encapsulate the key material **Caller\_Pk**, **Caller\_Kek\_Enc**, and **To\_Import\_Key\_Enc** of device A, and send it to device B. For details about the format of the key material to be imported, see [Key Material Format for Secure Import](../key-import-overview-and-algorithm-specifications/document.md#key-material-format-for-secure-import).
    
7.  Import the encrypted key material to device B.
    
8.  Delete the intermediate keys (keys used for secure import) from devices A and B.
    

#### Development Cases

Construct parameter sets for ECDH key agreement, AES-GCM encryption, and wrapped key import.

import { huks } from '@kit.UniversalKeystoreKit';

let IV = '0000000000000000';
let AAD = 'abababababababab';
let NONCE = 'hahahahahaha';
let TAG\_SIZE = 16;
let FILED\_LENGTH = 4;
let importedAes192PlainKey = 'The aes192 key to import';
let callerAes256Kek = 'The is kek to encrypt aes192 key';
let callerKeyAlias = 'test\_caller\_key\_ecdh\_aes192';
let callerKekAliasAes256 = 'test\_caller\_kek\_ecdh\_aes256';
let callerAgreeKeyAliasAes256 = 'test\_caller\_agree\_key\_ecdh\_aes256';
let importedKeyAliasAes192 = 'test\_import\_key\_ecdh\_aes192';
let huksPubKey: Uint8Array;
let callerSelfPublicKey: Uint8Array;
let outSharedKey: Uint8Array;
let outPlainKeyEncData: Uint8Array;
let outKekEncData: Uint8Array;
let outKekEncTag: Uint8Array;
let outAgreeKeyEncTag: Uint8Array;
let mask = \[0x000000FF, 0x0000FF00, 0x00FF0000, 0xFF000000\];

function subUint8ArrayOf(arrayBuf: Uint8Array, start: number, end: number) {
  let arr: number\[\] = \[\];
  for (let i = start; i < end && i < arrayBuf.length; ++i) {
    arr.push(arrayBuf\[i\]);
  }
  return new Uint8Array(arr);
}

function stringToUint8Array(str: string) {
  let arr: number\[\] = \[\];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

function assignLength(length: number, arrayBuf: Uint8Array, startIndex: number) {
  let index = startIndex;
  for (let i = 0; i < 4; i++) {
    arrayBuf\[index++\] = (length & mask\[i\]) >> (i \* 8);
  }
  return 4;
}

function assignData(data: Uint8Array, arrayBuf: Uint8Array, startIndex: number) {
  let index = startIndex;
  for (let i = 0; i < data.length; i++) {
    arrayBuf\[index++\] = data\[i\];
  }
  return data.length;
}

let genWrappingKeyParams: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_ECC
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_UNWRAP
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_CURVE25519\_KEY\_SIZE\_256
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PADDING,
      value: huks.HuksKeyPadding.HUKS\_PADDING\_NONE
    }
  \]
}

let genCallerEcdhParams: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_ECC
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_AGREE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_CURVE25519\_KEY\_SIZE\_256
    }
  \]
}

let importParamsCallerKek: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_AES
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_ENCRYPT
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_AES\_KEY\_SIZE\_256
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PADDING,
      value: huks.HuksKeyPadding.HUKS\_PADDING\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_BLOCK\_MODE,
      value: huks.HuksCipherMode.HUKS\_MODE\_GCM
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
      value: huks.HuksKeyDigest.HUKS\_DIGEST\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_IV,
      value: stringToUint8Array(IV)
    }
  \],
  inData: stringToUint8Array(callerAes256Kek)
}

Construct the parameter set for generating the ECC key for unwrapping, performing ECDH key agreement, and importing the AES-GCM encrypted key.

let importParamsAgreeKey: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_AES
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_ENCRYPT
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_AES\_KEY\_SIZE\_256
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PADDING,
      value: huks.HuksKeyPadding.HUKS\_PADDING\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_BLOCK\_MODE,
      value: huks.HuksCipherMode.HUKS\_MODE\_GCM
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
      value: huks.HuksKeyDigest.HUKS\_DIGEST\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_IV,
      value: stringToUint8Array(IV)
    }
  \],
}

let callerAgreeParams: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_ECDH
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_AGREE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_CURVE25519\_KEY\_SIZE\_256
    }
  \]
}

let encryptKeyCommonParams: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_AES
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_ENCRYPT
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_AES\_KEY\_SIZE\_256
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PADDING,
      value: huks.HuksKeyPadding.HUKS\_PADDING\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_BLOCK\_MODE,
      value: huks.HuksCipherMode.HUKS\_MODE\_GCM
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_NONCE,
      value: stringToUint8Array(NONCE)
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_ASSOCIATED\_DATA,
      value: stringToUint8Array(AAD)
    }
  \],
}

let importWrappedAes192Params: huks.HuksOptions = {
  properties: \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_AES
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_ENCRYPT |
      huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_DECRYPT
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_AES\_KEY\_SIZE\_192
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_PADDING,
      value: huks.HuksKeyPadding.HUKS\_PADDING\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_BLOCK\_MODE,
      value: huks.HuksCipherMode.HUKS\_MODE\_CBC
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
      value: huks.HuksKeyDigest.HUKS\_DIGEST\_NONE
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_UNWRAP\_ALGORITHM\_SUITE,
      value: huks.HuksUnwrapSuite.HUKS\_UNWRAP\_SUITE\_ECDH\_AES\_256\_GCM\_NOPADDING
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_IV,
      value: stringToUint8Array(IV)
    }
  \]
}

Generate, import, and delete keys, import wrapped keys, and perform session operations.

async function publicGenerateItemFunc(keyAlias: string, huksOptions: huks.HuksOptions) {
  console.info(\`enter promise generateKeyItem\`);
  try {
    await huks.generateKeyItem(keyAlias, huksOptions)
      .then(data => {
        console.info(\`promise: generateKeyItem success, data = ${JSON.stringify(data)}\`);
      })
      .catch((err: Error) => {
        console.error(\`promise: generateKeyItem failed, ${JSON.stringify(err)}\`);
        throw (err as Error);
      })
  } catch (err) {
    console.error(\`promise: generateKeyItem invalid, ${JSON.stringify(err)}\`);
    throw (err as Error);
  }
}

async function publicImportKeyItemFunc(keyAlias: string, huksOptions: huks.HuksOptions) {
  console.info(\`enter promise importKeyItem\`);
  try {
    await huks.importKeyItem(keyAlias, huksOptions)
      .then(data => {
        console.info(\`promise: importKeyItem success, data = ${JSON.stringify(data)}\`);
      }).catch((err: Error) => {
        console.error(\`promise: importKeyItem failed, ${JSON.stringify(err)}\`);
        throw (err as Error);
      })
  } catch (err) {
    console.error(\`promise: importKeyItem input arg invalid, ${JSON.stringify(err)}\`);
    throw (err as Error);
  }
}

async function publicDeleteKeyItemFunc(keyAlias: string, huksOptions: huks.HuksOptions) {
  console.info(\`enter promise deleteKeyItem\`);
  try {
    await huks.deleteKeyItem(keyAlias, huksOptions)
      .then(data => {
        console.info(\`promise: deleteKeyItem key success, data = ${JSON.stringify(data)}\`);
      })
      .catch((err: Error) => {
        console.error(\`promise: deleteKeyItem failed, ${JSON.stringify(err)}\`);
        throw (err as Error);
      })
  } catch (err) {
    console.error(\`promise: deleteKeyItem input arg invalid, ${JSON.stringify(err)}\`);
    throw (err as Error);
  }
}

function importWrappedKeyItem(keyAlias: string, wrappingKeyAlias: string, huksOptions: huks.HuksOptions) {
  return new Promise<void>((resolve, reject) => {
    try {
      huks.importWrappedKeyItem(keyAlias, wrappingKeyAlias, huksOptions, (error, data) => {
        if (error) {
          reject(error);
        } else {
          resolve(data);
        }
      });
    } catch (error) {
      throw (error as Error);
    }
  });
}

async function publicImportWrappedKeyFunc(keyAlias: string, wrappingKeyAlias: string, huksOptions: huks.HuksOptions) {
  console.info(\`enter promise importWrappedKeyItem\`);
  for (let i = 0; i < huksOptions.inData!.length; i++) {
    console.error(\`${i}: ${huksOptions.inData!\[i\]}\`);
  }
  try {
    await importWrappedKeyItem(keyAlias, wrappingKeyAlias, huksOptions)
      .then((data) => {
        console.info(\`promise: importWrappedKeyItem success, data = ${JSON.stringify(data)}\`);
      })
      .catch((error: Error) => {
        console.error(\`promise: importWrappedKeyItem failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: importWrappedKeyItem input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
}

async function publicImportWrappedKeyPromise(keyAlias: string, wrappingKeyAlias: string,
  huksOptions: huks.HuksOptions) {
  console.info(\`enter promise importWrappedKeyItem\`);
  try {
    await huks.importWrappedKeyItem(keyAlias, wrappingKeyAlias, huksOptions)
      .then((data) => {
        console.info(\`promise: importWrappedKeyItem success, data = ${JSON.stringify(data)}\`);
      })
      .catch((error: Error) => {
        console.error(\`promise: importWrappedKeyItem failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: importWrappedKeyItem input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
}

async function publicInitFunc(srcKeyAlias: string, huksOptions: huks.HuksOptions) {
  let handle: number = 0;
  console.info(\`enter promise doInit\`);
  try {
    await huks.initSession(srcKeyAlias, huksOptions)
      .then((data) => {
        console.info(\`promise: doInit success, data = ${JSON.stringify(data)}\`);
        handle = data.handle;
      })
      .catch((error: Error) => {
        console.error(\`promise: doInit key failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: doInit input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
  return handle;
}

async function publicUpdateSessionFunction(handle: number, huksOptions: huks.HuksOptions) {
  const maxUpdateSize = 64;
  const inData = huksOptions.inData!;
  const lastInDataPosition = inData.length - 1;
  let inDataSegSize = maxUpdateSize;
  let inDataSegPosition = 0;
  let isFinished = false;
  let outData: number\[\] = \[\];

  while (inDataSegPosition <= lastInDataPosition) {
    if (inDataSegPosition + maxUpdateSize > lastInDataPosition) {
      isFinished = true;
      inDataSegSize = lastInDataPosition - inDataSegPosition + 1;
      console.info(\`enter promise doUpdate\`);
      break;
    }
    huksOptions.inData = new Uint8Array(
      Array.from(inData).slice(inDataSegPosition, inDataSegPosition + inDataSegSize)
    );
    console.info(\`enter promise doUpdate\`);
    try {
      await huks.updateSession(handle, huksOptions)
        .then((data) => {
          console.info(\`promise: doUpdate success, data = ${JSON.stringify(data)}\`);
          outData = outData.concat(Array.from(data.outData!));
        })
        .catch((error: Error) => {
          console.error(\`promise: doUpdate failed, ${JSON.stringify(error)}\`);
          throw (error as Error);
        });
    } catch (error) {
      console.error(\`promise: doUpdate input arg invalid, ${JSON.stringify(error)}\`);
      throw (error as Error);
    }
    if ((!isFinished) && (inDataSegPosition + maxUpdateSize > lastInDataPosition)) {
      console.error(\`update size invalid isFinished = ${isFinished}\`);
      console.error(\`inDataSegPosition = ${inDataSegPosition}\`);
      console.error(\`lastInDataPosition = ${lastInDataPosition}\`);
      return;
    }
    inDataSegPosition += maxUpdateSize;
  }
  return outData;
}

async function publicFinishSession(handle: number, huksOptions: huks.HuksOptions, inData: number\[\]) {
  let outData: number\[\] = \[\];
  console.info(\`enter promise doFinish\`);
  try {
    await huks.finishSession(handle, huksOptions)
      .then((data) => {
        console.info(\`promise: doFinish success, data = ${JSON.stringify(data)}\`);
        outData = inData.concat(Array.from(data.outData!));
      })
      .catch((error: Error) => {
        console.error(\`promise: doFinish key failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: doFinish input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
  return new Uint8Array(outData);
}

Core functions for key agreement, encryption, and data encapsulation

async function cipherFunction(keyAlias: string, huksOptions: huks.HuksOptions) {
  let handle = await publicInitFunc(keyAlias, huksOptions);
  let tmpData = await publicUpdateSessionFunction(handle, huksOptions);
  let outData = await publicFinishSession(handle, huksOptions, tmpData!);
  return outData;
}

async function agreeFunction(keyAlias: string, huksOptions: huks.HuksOptions, huksPublicKey: Uint8Array) {
  let handle = await publicInitFunc(keyAlias, huksOptions);
  let outSharedKey: Uint8Array = new Uint8Array;
  huksOptions.inData = huksPublicKey;
  console.info(\`enter promise doUpdate\`);
  try {
    await huks.updateSession(handle, huksOptions)
      .then((data) => {
        console.error(\`promise: doUpdate success, data = ${JSON.stringify(data)}\`);
      })
      .catch((error: Error) => {
        console.error(\`promise: doUpdate failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: doUpdate input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
  console.info(\`enter promise doInit\`);
  try {
    await huks.finishSession(handle, huksOptions)
      .then((data) => {
        console.info(\`promise: doInit success, data = ${JSON.stringify(data)}\`);
        outSharedKey = data.outData as Uint8Array;
      })
      .catch((error: Error) => {
        console.error(\`promise: doInit key failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: doInit input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
  return outSharedKey;
}

async function importKekAndAgreeSharedSecret(callerKekAlias: string, importKekParams: huks.HuksOptions,
  callerKeyAlias: string, huksPublicKey: Uint8Array, agreeParams: huks.HuksOptions) {
  await publicImportKeyItemFunc(callerKekAlias, importKekParams);
  outSharedKey = await agreeFunction(callerKeyAlias, agreeParams, huksPublicKey);
  importParamsAgreeKey.inData = outSharedKey;
  await publicImportKeyItemFunc(callerAgreeKeyAliasAes256, importParamsAgreeKey);
}

async function generateAndExportPublicKey(keyAlias: string, huksOptions: huks.HuksOptions, caller: Boolean) {
  await publicGenerateItemFunc(keyAlias, huksOptions);
  try {
    await huks.exportKeyItem(keyAlias, huksOptions)
      .then((data) => {
        console.info(\`promise: exportKeyItem success, data = ${JSON.stringify(data)}\`);
        if (caller) {
          callerSelfPublicKey = data.outData as Uint8Array;
        } else {
          huksPubKey = data.outData as Uint8Array;
        }
      })
      .catch((error: Error) => {
        console.error(\`promise: exportKeyItem failed, ${JSON.stringify(error)}\`);
        throw (error as Error);
      });
  } catch (error) {
    console.error(\`promise: generate pubKey failed, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
}

async function encryptImportedPlainKeyAndKek(keyAlias: string) {
  encryptKeyCommonParams.inData = stringToUint8Array(keyAlias)
  let plainKeyEncData = await cipherFunction(callerKekAliasAes256, encryptKeyCommonParams);
  outKekEncTag = subUint8ArrayOf(plainKeyEncData, plainKeyEncData.length - TAG\_SIZE, plainKeyEncData.length)
  outPlainKeyEncData = subUint8ArrayOf(plainKeyEncData, 0, plainKeyEncData.length - TAG\_SIZE)
  encryptKeyCommonParams.inData = stringToUint8Array(callerAes256Kek)
  let kekEncData = await cipherFunction(callerAgreeKeyAliasAes256, encryptKeyCommonParams)
  outAgreeKeyEncTag = subUint8ArrayOf(kekEncData, kekEncData.length - TAG\_SIZE, kekEncData.length)
  outKekEncData = subUint8ArrayOf(kekEncData, 0, kekEncData.length - TAG\_SIZE)
}

async function buildWrappedDataAndImportWrappedKey(plainKey: string) {
  let plainKeySizeBuff = new Uint8Array(4);
  assignLength(plainKey.length, plainKeySizeBuff, 0);
  let wrappedData = new Uint8Array(
    FILED\_LENGTH + huksPubKey.length +
      FILED\_LENGTH + AAD.length +
      FILED\_LENGTH + NONCE.length +
      FILED\_LENGTH + TAG\_SIZE +
      FILED\_LENGTH + outKekEncData.length +
      FILED\_LENGTH + AAD.length +
      FILED\_LENGTH + NONCE.length +
      FILED\_LENGTH + TAG\_SIZE +
      FILED\_LENGTH + plainKeySizeBuff.length +
      FILED\_LENGTH + outPlainKeyEncData.length
  );
  let index = 0;
  let aadUint8Array = stringToUint8Array(AAD);
  let nonceArray = stringToUint8Array(NONCE);
  index += assignLength(callerSelfPublicKey.length, wrappedData, index); // 4
  index += assignData(callerSelfPublicKey, wrappedData, index); // 91
  index += assignLength(aadUint8Array.length, wrappedData, index); // 4
  index += assignData(aadUint8Array, wrappedData, index); // 16
  index += assignLength(nonceArray.length, wrappedData, index); // 4
  index += assignData(nonceArray, wrappedData, index); // 12
  index += assignLength(outAgreeKeyEncTag.length, wrappedData, index); // 4
  index += assignData(outAgreeKeyEncTag, wrappedData, index); // 16
  index += assignLength(outKekEncData.length, wrappedData, index); // 4
  index += assignData(outKekEncData, wrappedData, index); // 32
  index += assignLength(aadUint8Array.length, wrappedData, index); // 4
  index += assignData(aadUint8Array, wrappedData, index); // 16
  index += assignLength(nonceArray.length, wrappedData, index); // 4
  index += assignData(nonceArray, wrappedData, index); // 12
  index += assignLength(outKekEncTag.length, wrappedData, index); // 4
  index += assignData(outKekEncTag, wrappedData, index); // 16
  index += assignLength(plainKeySizeBuff.length, wrappedData, index); // 4
  index += assignData(plainKeySizeBuff, wrappedData, index); // 4
  index += assignLength(outPlainKeyEncData.length, wrappedData, index); // 4
  index += assignData(outPlainKeyEncData, wrappedData, index); // 24
  return wrappedData;
}

Complete secure import process

/\* Simulate the secure key import scenario. Import a key from device A (remote device) to device B (local device). \*/
async function ImportWrappedKey() {
  /\*\*
   \* 1. If the key to be imported from device A is an asymmetric key pair, convert it into the HUKS key material format To\_Import\_Key. Skip over this step if the key is a symmetric key.
   \* This example uses a 256-bit AES key (symmetric key) as an example.
   \*/
  /\*\*
   \* 2. Generate an asymmetric key pair Wrapping\_Key (comprising the public key Wrapping\_Pk and private key Wrapping\_Sk) on device B for secure import and negotiation.
   \* Export the public key Wrapping\_Pk of Wrapping\_Key and store it in the variable huksPubKey.
   \*/
  const srcKeyAliasWrap = 'HUKS\_Basic\_Capability\_Import\_0200';
  await generateAndExportPublicKey(srcKeyAliasWrap, genWrappingKeyParams, false);

  /\*\*
   \* 3. Use the same algorithm as device B to generate an asymmetric key pair Caller\_Key (comprising the public key Caller\_Pk and private key Caller\_Sk) on device A for negotiation.
   \* Export the public key Caller\_Pk of Caller\_Key and store the public key in the variable callerSelfPublicKey.
   \*/
  await generateAndExportPublicKey(callerKeyAlias, genCallerEcdhParams, true);

  /\*\*
   \* 4. Generate a symmetric key Caller\_Kek for device A. This key is used to encrypt To\_Import\_Key.
   \* Perform key agreement with the private key \*\*Caller\_Sk\*\* in \*\*Caller\_Key\*\* of device A and the public key \*\*Wrapping\_Pk\*\* in \*\*Wrapping\_Key\*\* of device B to yield a \*\*Shared\_Key\*\*.
   \*/
  await importKekAndAgreeSharedSecret(callerKekAliasAes256, importParamsCallerKek, callerKeyAlias, huksPubKey,
    callerAgreeParams);

  /\*\*
   \* 5. Use Caller\_Kek to encrypt To\_Import\_Key of device A and generate To\_Import\_Key\_Enc.
   \* Use \*\*Shared\_Key\*\* to encrypt \*\*Caller\_Kek\*\* of device A and generate \*\*Caller\_Kek\_Enc\*\*.
   \*/
  await encryptImportedPlainKeyAndKek(importedAes192PlainKey);

  /\*\*
   \* 6. Encapsulate the key materials Caller\_Pk, To\_Import\_Key\_Enc, and Caller\_Kek\_Enc of device A, and send them to device B.
   \* In this example, Caller\_Pk is placed in callerSelfPublicKey, To\_Import\_Key\_Enc in PlainKeyEncData, and Caller\_Kek\_Enc in KekEncData.
   \*/
  let wrappedData = await buildWrappedDataAndImportWrappedKey(importedAes192PlainKey);
  importWrappedAes192Params.inData = wrappedData;

  /\* 7. Import the encapsulated key materials to device B. \*/
  await publicImportWrappedKeyFunc(importedKeyAliasAes192, srcKeyAliasWrap, importWrappedAes192Params);

  /\* 8. Delete the intermediate keys (keys used for secure import) from devices A and B.
  await publicDeleteKeyItemFunc(srcKeyAliasWrap, genWrappingKeyParams);
  await publicDeleteKeyItemFunc(callerKeyAlias, genCallerEcdhParams);
  await publicDeleteKeyItemFunc(importedKeyAliasAes192, importWrappedAes192Params);
  await publicDeleteKeyItemFunc(callerKekAliasAes256, callerAgreeParams);
}

/\*
 \* Set the key alias and encapsulate the key property set.
 \*/
let keyAlias = 'test\_import\_key\_ecdh\_aes192';
let isKeyExist: Boolean;
let keyProperties: huks.HuksParam\[\] = \[{
  tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
  value: huks.HuksKeyAlg.HUKS\_ALG\_AES,
}\];
let huksOptions: huks.HuksOptions = {
  properties: keyProperties, // It cannot be empty.
  inData: new Uint8Array(\[\]) // It cannot be empty.
}

function Check() {
  try {
    huks.isKeyItemExist(keyAlias, huksOptions, (error, data) => {
      if (error) {
        console.error(\`callback: isKeyItemExist failed, ${JSON.stringify(error)}\`);
      } else {
        if (data !== null && data.valueOf() !== null) {
          isKeyExist = data.valueOf();
          console.info(\`callback: isKeyItemExist success, isKeyExist = ${isKeyExist}\`);
        }
      }
    });
  } catch (error) {
    console.error(\`callback: isKeyItemExist input arg invalid, ${JSON.stringify(error)}\`);
    throw (error as Error);
  }
}

#### Verification

Use [huks.isKeyItemExist](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksiskeyitemexist9) to check whether the key exists. If the key exists, the key is successfully imported.

import { huks } from '@kit.UniversalKeystoreKit';
import { BusinessError } from "@kit.BasicServicesKit";

/\*
 \* Set the key alias and encapsulate the key property set.
 \*/
let keyAlias = 'test\_import\_key\_ecdh\_aes192';
let isKeyExist: Boolean;
let keyProperties: Array<huks.HuksParam> = \[{
  tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
  value: huks.HuksKeyAlg.HUKS\_ALG\_AES,
}\];
let huksOptions: huks.HuksOptions = {
  properties: keyProperties, // It cannot be empty.
  inData: new Uint8Array(new Array()) // It cannot be empty.
}

async function isKeyItemExist(keyAlias: string, options: huks.HuksOptions): Promise<boolean> {
  console.info(\`promise: enter isKeyItemExist\`);
  let ret: boolean = false;
  try {
    await huks.isKeyItemExist(keyAlias, options)
      .then((data) => {
        console.info(\`promise: isKeyItemExist success, data = ${data}\`);
        ret = true;
      }).catch((error: BusinessError) => {
        console.error(\`promise: isKeyItemExist failed, errCode : ${error.code}, errMsg : ${error.message}\`);
      })
  } catch (error) {
    console.error(\`promise: isKeyItemExist input arg invalid\`);
  }
  return ret;
}

async function importWrappedKeyExistTest() {
  let retImp = await isKeyItemExist(keyAlias, huksOptions);
  if (retImp == false) {
    console.error("importWrappedKeyExistTest failed");
    return;
  }
  console.error("importWrappedKeyExistTest success");
}
