# Encryption and Decryption with a ChaCha20 Symmetric Key Pair (ArkTS)

The Crypto framework supports this algorithm since API version 22.

For details about the algorithm specifications, see [ChaCha20](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#chacha20).

#### How to Develop

**Creating an Object**

Call [cryptoFramework.createSymKeyGenerator](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatesymkeygenerator) and [SymKeyGenerator.generateSymKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#generatesymkey-1) to generate a symmetric key (**SymKey**) using ChaCha20.

For details about how to generate a ChaCha20 symmetric key, see the following example. To learn more, see [Symmetric Key Generation and Conversion Specifications: ChaCha20](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#chacha20) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-arkts/document.md). There may be differences between the input parameters in the reference documents and those in the following example.

**Encryption**

1.  Call [cryptoFramework.createCipher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatecipher) and specify the string parameter **'ChaCha20'** to create a **Cipher** instance of the symmetric key for encryption.
    
2.  Call [Cipher.init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#init-1) to initialize the **Cipher** instance. In the **Cipher.init** API, set **opMode** to **CryptoMode.ENCRYPT\_MODE** (encryption), **key** to **SymKey** (the key for encryption), and **params** to **IvParamsSpec**.
    
3.  Call [Cipher.update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#update-1) to pass in the data to be encrypted (plaintext).
    
4.  Call [Cipher.doFinal](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#dofinal-1) to obtain the encrypted data.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/sErXIQsdTmaiAcNuPzwGpw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062002Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=277B6AFBCA64F18477DDA55CB652910217149DEC3E95CCD71B73AB4DD8FF64D2)
    
    If data has been passed in by **Cipher.update**, pass in **null** in the **data** parameter of **Cipher.doFinal**.
    
    The output of **Cipher.doFinal** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.
    

**Decryption**

1.  Call [cryptoFramework.createCipher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatecipher) and specify the string parameter **'ChaCha20'** to create a **Cipher** instance of the symmetric key for decryption.
    
2.  Call [Cipher.init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#init-1) to initialize the **Cipher** instance. In the **Cipher.init** API, set **opMode** to **CryptoMode.DECRYPT\_MODE** (decryption), **key** to **SymKey** (the key for decryption), and **params** to **IvParamsSpec**.
    
3.  Call [Cipher.update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#update-1) to pass in the data to be decrypted (ciphertext).
    
4.  Call [Cipher.doFinal](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#dofinal-1) to obtain the decrypted data.
    

-   Example (using asynchronous APIs):
    
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { buffer } from '@kit.ArkTS';
    
    function generateRandom(len: number) {
      let rand = cryptoFramework.createRandom();
      let generateRandSync = rand.generateRandomSync(len);
      return generateRandSync;
    }
    
    function genIvParamsSpec() {
      let ivBlob = generateRandom(16);
      let ivParamsSpec: cryptoFramework.IvParamsSpec = {
        algName: "IvParamsSpec",
        iv: ivBlob
      };
      return ivParamsSpec;
    }
    let ivSpec = genIvParamsSpec();
    
    // Encrypt the message.
    async function encryptMessagePromise(symKey: cryptoFramework.SymKey, plainText: cryptoFramework.DataBlob) {
      let cipher = cryptoFramework.createCipher('ChaCha20');
      await cipher.init(cryptoFramework.CryptoMode.ENCRYPT\_MODE, symKey, ivSpec);
      let encryptUpdata = await cipher.doFinal(plainText);
      return encryptUpdata;
    }
    // Decrypt the message.
    async function decryptMessagePromise(symKey: cryptoFramework.SymKey, cipherText: cryptoFramework.DataBlob) {
      let decoder = cryptoFramework.createCipher('ChaCha20');
      await decoder.init(cryptoFramework.CryptoMode.DECRYPT\_MODE, symKey, ivSpec);
      let decryptUpdata = await decoder.doFinal(cipherText);
      return decryptUpdata;
    }
    async function genSymKeyByData(symKeyData: Uint8Array) {
      let symKeyBlob: cryptoFramework.DataBlob = { data: symKeyData };
      let chacha20Generator = cryptoFramework.createSymKeyGenerator('ChaCha20');
      let symKey = await chacha20Generator.convertKey(symKeyBlob);
      console.info('convertKey success');
      return symKey;
    }
    async function main() {
      let keyData = new Uint8Array(\[83, 217, 231, 76, 28, 113, 23, 219, 250, 71, 209, 210, 205, 97, 32, 159, 83,
                          217, 231, 76, 28, 113, 23, 219, 250, 71, 209, 210, 205, 97, 32, 159\]);
      let symKey = await genSymKeyByData(keyData);
      let message = "This is a test";
      let plainText: cryptoFramework.DataBlob = { data: new Uint8Array(buffer.from(message, 'utf-8').buffer) };
      let encryptText = await encryptMessagePromise(symKey, plainText);
      let decryptText = await decryptMessagePromise(symKey, encryptText);
      if (plainText.data.toString() === decryptText.data.toString()) {
        console.info('decrypt ok');
        console.info('decrypt plainText: ' + buffer.from(decryptText.data).toString('utf-8'));
      } else {
        console.error(\`decrypt failed, error info is ${error}, error code: ${error.code}\`);
      }
    }
    
-   Example (using synchronous APIs):
    
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { buffer } from '@kit.ArkTS';
    
    function generateRandom(len: number) {
      let rand = cryptoFramework.createRandom();
      let generateRandSync = rand.generateRandomSync(len);
      return generateRandSync;
    }
    
    function genIvParamsSpec() {
      let ivBlob = generateRandom(16);
      let ivParamsSpec: cryptoFramework.IvParamsSpec = {
        algName: "IvParamsSpec",
        iv: ivBlob
      };
      return ivParamsSpec;
    }
    let ivSpec = genIvParamsSpec();
    
    // Encrypt the message.
    function encryptMessage(symKey: cryptoFramework.SymKey, plainText: cryptoFramework.DataBlob) {
      let cipher = cryptoFramework.createCipher('ChaCha20');
      cipher.initSync(cryptoFramework.CryptoMode.ENCRYPT\_MODE, symKey, ivSpec);
      let encryptUpdata = cipher.doFinalSync(plainText);
      return encryptUpdata;
    }
    // Decrypt the message.
    function decryptMessage(symKey: cryptoFramework.SymKey, cipherText: cryptoFramework.DataBlob) {
      let decoder = cryptoFramework.createCipher('ChaCha20');
      decoder.initSync(cryptoFramework.CryptoMode.DECRYPT\_MODE, symKey, ivSpec);
      let decryptdata = decoder.updateSync(cipherText);
      return decryptdata;
    }
    function genSymKeyByData(symKeyData: Uint8Array) {
      let symKeyBlob: cryptoFramework.DataBlob = { data: symKeyData };
      let chacha20Generator = cryptoFramework.createSymKeyGenerator('ChaCha20');
      let symKey = chacha20Generator.convertKeySync(symKeyBlob);
      console.info('convertKeySync success');
      return symKey;
    }
    function main() {
      let keyData = new Uint8Array(\[83, 217, 231, 76, 28, 113, 23, 219, 250, 71, 209, 210, 205, 97, 32, 159, 83,
                          217, 231, 76, 28, 113, 23, 219, 250, 71, 209, 210, 205, 97, 32, 159\]);
      let symKey = genSymKeyByData(keyData);
      let message = "This is a test";
      let plainText: cryptoFramework.DataBlob = { data: new Uint8Array(buffer.from(message, 'utf-8').buffer) };
      let encryptText = encryptMessage(symKey, plainText);
      let decryptText = decryptMessage(symKey, encryptText);
      if (plainText.data.toString() === decryptText.data.toString()) {
        console.info('decrypt ok');
        console.info('decrypt plainText: ' + buffer.from(decryptText.data).toString('utf-8'));
      } else {
        console.error(\`decrypt failed, error info is ${error}, error code: ${error.code}\`);
      }
    }
