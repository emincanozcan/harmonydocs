# Encryption and Decryption with an AES Symmetric Key (CCM Mode) (ArkTS)

For details, see [AES](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#aes).

**Encryption**

1.  Call [cryptoFramework.createSymKeyGenerator](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatesymkeygenerator) and [SymKeyGenerator.generateSymKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#generatesymkey-1) to generate a 128-bit AES symmetric key (**SymKey**).
    
    In addition to the example in this topic, [AES](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#aes) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-arkts/document.md) may help you better understand how to generate an AES symmetric key. Note that the input parameters in the reference documents may be different from those in the example below.
    
2.  Call [cryptoFramework.createCipher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatecipher) with the string parameter **'AES128|CCM'** to create a **Cipher** instance for encryption. The key type is AES128, and the block cipher mode is CCM.
    
3.  Call [Cipher.init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#init-1) to initialize the **Cipher** instance. In the **Cipher.init** API, set **opMode** to **CryptoMode.ENCRYPT\_MODE** (encryption), **key** to **SymKey**, and **params** to **CcmParamsSpec** corresponding to the CCM mode.
    
4.  Call [Cipher.update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#update-1) to pass in the data to be encrypted (plaintext).
    
    Currently, there is no length limit for a single update. You can call **Cipher.update** based on the data volume.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/eNC4cAztSaqxQHNzaM3rZw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062001Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=277080E49A5B3958B69D110343D6CEDEB01EEAB60C0FEB280D8B39E047847756)
    
    The CCM mode does not support segment-based encryption and decryption.
    
5.  Call [Cipher.doFinal](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#dofinal-1) to obtain the encrypted data.
    
    -   If data has been passed in by **Cipher.update**, pass in **null** in this step.
    -   The output of **Cipher.doFinal** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.
6.  Obtain [CcmParamsSpec.authTag](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#ccmparamsspec) as the authentication information for decryption.
    
    In CCM mode, the algorithm library supports only 12-byte **authTag**, which is used for initialization authentication during decryption. In the following example, **authTag** is of 12 bytes.
    

**Decryption**

1.  Call [cryptoFramework.createCipher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatecipher) with the string parameter **'AES128|CCM'** to create a **Cipher** instance for decryption. The key type is AES128, and the block cipher mode is CCM.
    
2.  Call [Cipher.init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#init-1) to initialize the **Cipher** instance. In the **Cipher.init** API, set **opMode** to **CryptoMode.DECRYPT\_MODE** (decryption), **key** to **SymKey**, and **params** to **CcmParamsSpec** corresponding to the CCM mode.
    
3.  Call [Cipher.doFinal](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#dofinal-1) to obtain the decrypted data.
    

-   Example (using asynchronous APIs):
    
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { buffer } from '@kit.ArkTS';
    
    function genCcmParamsSpec() {
      let rand: cryptoFramework.Random = cryptoFramework.createRandom();
      let ivBlob: cryptoFramework.DataBlob = rand.generateRandomSync(7);
      let aadBlob: cryptoFramework.DataBlob = rand.generateRandomSync(8);
      let arr = \[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0\]; // 12 bytes
      let dataTag = new Uint8Array(arr);
      let tagBlob: cryptoFramework.DataBlob = {
        data: dataTag
      };
      // Obtain the CCM authTag from the Cipher.doFinal result in encryption and fill it in the params parameter of Cipher.init in decryption.
      let ccmParamsSpec: cryptoFramework.CcmParamsSpec = {
        iv: ivBlob,
        aad: aadBlob,
        authTag: tagBlob,
        algName: "CcmParamsSpec"
      };
      return ccmParamsSpec;
    }
    let ccmParams = genCcmParamsSpec();
    
    // Encrypt the message.
    async function encryptMessagePromise(symKey: cryptoFramework.SymKey, plainText: cryptoFramework.DataBlob) {
      let cipher = cryptoFramework.createCipher('AES128|CCM');
      await cipher.init(cryptoFramework.CryptoMode.ENCRYPT\_MODE, symKey, ccmParams);
      let encryptUpdate = await cipher.update(plainText);
      // In CCM mode, pass in null in Cipher.doFinal in encryption. Obtain the tag data and fill it in the ccmParams object.
      ccmParams.authTag = await cipher.doFinal(null);
      return encryptUpdate;
    }
    // Decrypt the message.
    async function decryptMessagePromise(symKey: cryptoFramework.SymKey, cipherText: cryptoFramework.DataBlob) {
      let decoder = cryptoFramework.createCipher('AES128|CCM');
      await decoder.init(cryptoFramework.CryptoMode.DECRYPT\_MODE, symKey, ccmParams);
      let decryptUpdate = await decoder.doFinal(cipherText);
      return decryptUpdate;
    }
    async function genSymKeyByData(symKeyData: Uint8Array) {
      let symKeyBlob: cryptoFramework.DataBlob = { data: symKeyData };
      let aesGenerator = cryptoFramework.createSymKeyGenerator('AES128');
      let symKey = await aesGenerator.convertKey(symKeyBlob);
      console.info('convertKey success');
      return symKey;
    }
    async function main() {
      let keyData = new Uint8Array(\[83, 217, 231, 76, 28, 113, 23, 219, 250, 71, 209, 210, 205, 97, 32, 159\]);
      let symKey = await genSymKeyByData(keyData);
      let message = "This is a test";
      let plainText: cryptoFramework.DataBlob = { data: new Uint8Array(buffer.from(message, 'utf-8').buffer) };
      let encryptText = await encryptMessagePromise(symKey, plainText);
      let decryptText = await decryptMessagePromise(symKey, encryptText);
      if (plainText.data.toString() === decryptText.data.toString()) {
        console.info('decrypt ok');
        console.info('decrypt plainText: ' + buffer.from(decryptText.data).toString('utf-8'));
      } else {
        console.error('decrypt failed');
      }
    }
    
-   Example (using synchronous APIs):
    
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { buffer } from '@kit.ArkTS';
    
    
    function genCcmParamsSpec() {
      let rand: cryptoFramework.Random = cryptoFramework.createRandom();
      let ivBlob: cryptoFramework.DataBlob = rand.generateRandomSync(7);
      let aadBlob: cryptoFramework.DataBlob = rand.generateRandomSync(8);
      let arr = \[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0\]; // 12 bytes
      let dataTag = new Uint8Array(arr);
      let tagBlob: cryptoFramework.DataBlob = {
        data: dataTag
      };
      // Obtain the CCM authTag from the Cipher.doFinal result in encryption and fill it in the params parameter of Cipher.init in decryption.
      let ccmParamsSpec: cryptoFramework.CcmParamsSpec = {
        iv: ivBlob,
        aad: aadBlob,
        authTag: tagBlob,
        algName: "CcmParamsSpec"
      };
      return ccmParamsSpec;
    }
    
    let ccmParams = genCcmParamsSpec();
    
    // Encrypt the message.
    function encryptMessage(symKey: cryptoFramework.SymKey, plainText: cryptoFramework.DataBlob) {
      let cipher = cryptoFramework.createCipher('AES128|CCM');
      cipher.initSync(cryptoFramework.CryptoMode.ENCRYPT\_MODE, symKey, ccmParams);
      let encryptUpdate = cipher.updateSync(plainText);
      // In CCM mode, pass in null in Cipher.doFinal in encryption. Obtain the tag data and fill it in the ccmParams object.
      ccmParams.authTag = cipher.doFinalSync(null);
      return encryptUpdate;
    }
    // Decrypt the message.
    function decryptMessage(symKey: cryptoFramework.SymKey, cipherText: cryptoFramework.DataBlob) {
      let decoder = cryptoFramework.createCipher('AES128|CCM');
      decoder.initSync(cryptoFramework.CryptoMode.DECRYPT\_MODE, symKey, ccmParams);
      let decryptUpdate = decoder.doFinalSync(cipherText);
      return decryptUpdate;
    }
    function genSymKeyByData(symKeyData: Uint8Array) {
      let symKeyBlob: cryptoFramework.DataBlob = { data: symKeyData };
      let aesGenerator = cryptoFramework.createSymKeyGenerator('AES128');
      let symKey = aesGenerator.convertKeySync(symKeyBlob);
      console.info('convertKeySync success');
      return symKey;
    }
    function main() {
      let keyData = new Uint8Array(\[83, 217, 231, 76, 28, 113, 23, 219, 250, 71, 209, 210, 205, 97, 32, 159\]);
      let symKey = genSymKeyByData(keyData);
      let message = "This is a test";
      let plainText: cryptoFramework.DataBlob = { data: new Uint8Array(buffer.from(message, 'utf-8').buffer) };
      let encryptText = encryptMessage(symKey, plainText);
      let decryptText = decryptMessage(symKey, encryptText);
      if (plainText.data.toString() === decryptText.data.toString()) {
        console.info('decrypt ok');
        console.info('decrypt plainText: ' + buffer.from(decryptText.data).toString('utf-8'));
      } else {
        console.error('decrypt failed');
      }
    }
