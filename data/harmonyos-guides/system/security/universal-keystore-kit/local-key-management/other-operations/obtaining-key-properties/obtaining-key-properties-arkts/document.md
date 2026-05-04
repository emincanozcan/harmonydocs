# Obtaining Key Properties (ArkTS)

This topic describes how to obtain properties of a key. Before the operation, ensure that the key exists in HUKS.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ZDOSbBIrTtSMq3WEnJ6Mag/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062012Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C62407BDABB98EE9ADF58AD6292FE2271101E4ED50BDE17123D3096F42F15DFF)

Lite wearables do not allow for obtaining key properties.

#### How to Develop

1.  Set the key alias (**keyAlias**), which cannot exceed 128 bytes.
    
2.  Use [getKeyItemProperties](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksgetkeyitemproperties9) to obtain the properties of the key based on **keyAlias** and **options**. **options** is a reserved parameter and is left empty currently.
    
3.  You can find the key properties in the **properties** field in the [HuksReturnResult](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksreturnresult9) object.
    

import { huks } from '@kit.UniversalKeystoreKit';

/\* 1. Set the key alias. \*/
let keyAlias = 'keyAlias';
/\* Leave options empty. \*/
let emptyOptions: huks.HuksOptions = {
  properties: \[\]
};
let properties1: huks.HuksParam\[\] = \[
  {
    tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
    value: huks.HuksKeyAlg.HUKS\_ALG\_DH
  },
  {
    tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
    value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_AGREE
  },
  {
    tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
    value: huks.HuksKeySize.HUKS\_DH\_KEY\_SIZE\_2048
  }
\];

let huksOptions: huks.HuksOptions = {
  properties: properties1,
  inData: new Uint8Array(\[\])
}

/\* 3. Generate a key. \*/
function generateKeyItem(keyAlias: string, huksOptions: huks.HuksOptions) {
  return new Promise<void>((resolve, reject) => {
    try {
      huks.generateKeyItem(keyAlias, huksOptions, (error, data) => {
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

async function publicGenKeyFunc(keyAlias: string, huksOptions: huks.HuksOptions): Promise<string> {
  console.info(\`enter promise generateKeyItem\`);
  try {
    await generateKeyItem(keyAlias, huksOptions)
      .then((data) => {
        console.info(\`promise: generateKeyItem success, data = ${JSON.stringify(data)}\`);
      })
      .catch((error: Error) => {
        console.error(\`promise: generateKeyItem failed, ${JSON.stringify(error)}\`);
      });
    return 'Success';
  } catch (error) {
    console.error(\`promise: generateKeyItem input arg invalid, ${JSON.stringify(error)}\`);
    return 'Failed';
  }
}

async function testGenKey(): Promise<string> {
  let ret = await publicGenKeyFunc(keyAlias, huksOptions);
  return ret;
}

function check(): string {
  try {
    /\* 1. Generate a key. \*/
    testGenKey();
    /\* 2. Obtain key properties. \*/
    huks.getKeyItemProperties(keyAlias, emptyOptions, (error, data) => {
      if (error) {
        console.error(\`callback: getKeyItemProperties failed, ${JSON.stringify(error)}\`);
      } else {
        console.info(\`callback: getKeyItemProperties success, data = ${JSON.stringify(data)}\`);
      }
    });
    return 'Success';
  } catch (error) {
    console.error(\`callback: getKeyItemProperties input arg invalid, ${JSON.stringify(error)}\`);
    return 'Failed';
  }
}
