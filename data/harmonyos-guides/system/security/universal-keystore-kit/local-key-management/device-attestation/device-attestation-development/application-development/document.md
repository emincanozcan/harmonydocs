# Application Development

#### Available APIs

[Universal Keystore Kit](../../../../about-this-kit/document.md) provides the APIs. For details about the related operations, see:

-   [Universal Keystore Kit Overview](../../../../about-this-kit/document.md)
-   [Checking a Key (ArkTS)](../../../other-operations/checking-key-existence/checking-a-key-arkts/document.md)
-   [Checking a Key (C/C++)](../../../other-operations/checking-key-existence/checking-a-key-c-c/document.md)
-   [Generating a Key (ArkTS)](../../../key-generation-and-import/key-generation/generating-a-key-arkts/document.md)
-   [Generating a Key (C/C++)](../../../key-generation-and-import/key-generation/generating-a-key-c-c/document.md)
-   [Anonymous Key Attestation (ArkTS)](../../../key-attestation/anonymous-key-attestation-arkts/document.md)
-   [Anonymous Key Attestation (C/C++)](../../../key-attestation/anonymous-key-attestation-c-c/document.md)
-   [Signing and Signature Verification (ArkTS)](../../../key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md)
-   [Signing and Signature Verification (C/C++)](../../../key-use/signing-and-signature-verification/signing-and-signature-verification-c-c/document.md)

#### Checking the Public/Private Key Pair of an Application

Check whether there is a public/private key pair for device attestation of the application in the universal keystore. If the public/private key pair already exists, you do not need to create it again.

**Sample code:**

import { huks } from '@kit.UniversalKeystoreKit';

let keyAlias = 'serviceKey';  // Service key alias.
let isKeyExist: Boolean;
 
let huksOptions: huks.HuksOptions = {
  properties: \[\]
}
try {
  huks.hasKeyItem(keyAlias, huksOptions, (error, data) => {
    if (error) {
      console.error(\`callback: hasKeyItem failed, \` + JSON.stringify(error));
    } else {
      if (data !== null && data.valueOf() !== null) {
        isKeyExist = data.valueOf();
        console.info(\`callback: hasKeyItem success, isKeyExist = ${isKeyExist}\`);
      }
    }
  });
} catch (error) {
  console.error(\`callback: hasKeyItem input arg invalid, \` + JSON.stringify(error));
}

#### Creating a Public/Private Key Pair for an Application

Create an asymmetric key pair (including a public key and a private key), for example, an RSA or EC key pair, for device attestation. The key pairs are generated and stored in a hardware-backed secure environment using Universal Keystore Kit.

**For security purposes, generate a unique key pair for each user who logs in to the device, and store the mappings between each user and the public key of the application in the application server for the applications involved user logins.**

**Sample code:**

import { huks } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';

let keyAlias = 'serviceKey'; // Service key alias.

function GetGenerateProperties() {
  let properties: Array<huks.HuksParam> = new Array();
  let index = 0;
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
    value: huks.HuksKeyAlg.HUKS\_ALG\_ECC
  };
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
    value: huks.HuksKeySize.HUKS\_AES\_KEY\_SIZE\_256
  };
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
    value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_SIGN |
    huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_VERIFY
  };
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
    value: huks.HuksKeyDigest.HUKS\_DIGEST\_SHA256
  }
  return properties;
}

async function GenerateKey(keyAlias: string) {
  let genProperties = GetGenerateProperties();
  let options: huks.HuksOptions = {
    properties: genProperties
  }
  await huks.generateKeyItem(keyAlias, options)
    .then(() => {
      console.info(\`promise: generate Key success.\`);
    }).catch((err: BusinessError) => {
      console.error(\`promise: generate Key failed, error: \` + err.message);
    })
}

#### Attesting an Application Public Key

The application calls the Universal Keystore Kit API to attest the generated application public key and the application identity. Universal Keystore Kit uses the hardware-based device certificate to attest that the public key is from a real device.

Universal Keystore Kit returns a certificate chain in X.509 format.

**For security purposes, prevent replay attacks when the key attestation certificate chain is sent to the application server, it is recommended that the application obtain a one-time challenge value from the application server in advance. The application server uses a random number to generate a challenge value and caches it to the server.**

**Sample code:**

import { huks } from '@kit.UniversalKeystoreKit';

class HuksProperties {
  tag: huks.HuksTag = huks.HuksTag.HUKS\_TAG\_ALGORITHM;
  value: huks.HuksKeyAlg | huks.HuksKeySize | huks.HuksKeyPurpose | huks.HuksKeyDigest |
  huks.HuksKeyStorageType | huks.HuksKeyPadding | huks.HuksKeyGenerateType |
  huks.HuksCipherMode | Uint8Array = huks.HuksKeyAlg.HUKS\_ALG\_ECC;
}

let challenge = stringToUint8Array('challenge\_data'); // Challenge obtained from the server
let keyAlias = 'serviceKey'; // Service key alias.

function stringToUint8Array(str: string): Uint8Array {
  let arr: number\[\] = \[\];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  let tmpUint8Array = new Uint8Array(arr);
  return tmpUint8Array;
}

async function anonAttestKey(): Promise<void> {
  let aliasString = keyAlias;

  let properties: HuksProperties\[\] = \[
    {
      tag: huks.HuksTag.HUKS\_TAG\_ATTESTATION\_CHALLENGE,
      value: challenge
    }
  \];

  let options: huks.HuksOptions = {
    properties: properties
  };

  try {
    let data = await huks.anonAttestKeyItem(aliasString, options);
    // TODO: Send the certificate chain information (variable data) to the cloud server. The following sample code logs the certificate chain for debugging. Commercial code does not need to log the certificate chain.
    console.info(\`anonAttestKeyItem success\`);
    data.certChains?.forEach(cert => {
      console.info(cert);
    });
  } catch (error) {
    console.error(\`promise: anonAttestKeyItem fail\`);
  }
}

#### Signing Service Request Data Using the Application Private Key

After the key attestation is successful, the application can use the attested key to protect the service request in some security-sensitive device-cloud services.

An application can call the Universal Keystore Kit API to sign service request data (such as the body of an HTTP request) using the application private key, and then add the signature data to the request (such as the header field of the HTTP request). To facilitate the application server to search for the application public key for signature verification, the application public key ID can be carried in the service request (for example, a hash value is calculated for the application public key).

**For security purposes, prevent replay attacks when sending service requests, you are advised to obtain a one-off challenge value from the application server in advance. The application server uses a random number to generate a challenge value and caches it to the server.**

**Sample code:**

import { huks } from '@kit.UniversalKeystoreKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { util } from '@kit.ArkTS';

let keyAlias = 'serviceKey'; // Service key alias.
let handle: number;
let plaintext = '123456'; // Plaintext data to be signed, which contains the challenge returned by the server.
let signature: Uint8Array; // Variable for storing the signature data.

function StringToUint8Array(str: String) {
  let arr: number\[\] = new Array();
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

function GetSignProperties() {
  let properties: Array<huks.HuksParam> = new Array();
  let index = 0;
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
    value: huks.HuksKeyAlg.HUKS\_ALG\_ECC
  };
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
    value: huks.HuksKeySize.HUKS\_AES\_KEY\_SIZE\_256
  };
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
    value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_SIGN
  };
  properties\[index++\] = {
    tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
    value: huks.HuksKeyDigest.HUKS\_DIGEST\_SHA256
  }
  return properties;
}

async function Sign(keyAlias: string, plaintext: string) {
  let signProperties = GetSignProperties();
  let options: huks.HuksOptions = {
    properties: signProperties,
    inData: StringToUint8Array(plaintext)
  }
  await huks.initSession(keyAlias, options)
    .then((data) => {
      handle = data.handle;
    }).catch((err: BusinessError) => {
      console.error(\`promise: init sign failed, error: \` + err.message);
    })
  await huks.finishSession(handle, options)
    .then((data) => {
      signature = data.outData as Uint8Array;

      let base64 = new util.Base64Helper();
      let signatureBase64 = base64.encodeToStringSync(signature);
      // TODO: Send the Base64-encoded signature (variable signatureBase64) to the cloud server. The following sample code logs the signature for debugging. Commercial code does not need to log the signature.
      console.info(\`sign success, result:\` + signatureBase64);

    }).catch((err: BusinessError) => {
      console.error(\`promise: sign failed, error: \` + err.message);
    })
}
