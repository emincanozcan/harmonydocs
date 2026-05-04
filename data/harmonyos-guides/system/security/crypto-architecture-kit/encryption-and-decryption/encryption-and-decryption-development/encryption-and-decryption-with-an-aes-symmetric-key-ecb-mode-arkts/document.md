# Encryption and Decryption with an AES Symmetric Key (ECB Mode) (ArkTS)

For details, see [AES](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#aes).

**Encryption**

1.  Call [cryptoFramework.createSymKeyGenerator](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatesymkeygenerator) and [SymKeyGenerator.generateSymKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#generatesymkey-1) to generate a 128-bit AES symmetric key (**SymKey**).
    
    For details about how to generate an AES symmetric key, see the following example. To learn more, see [Symmetric Key Generation and Conversion Specifications: AES](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#aes) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-arkts/document.md). There may be differences between the input parameters in the reference documents and those in the following example.
    
2.  Call [cryptoFramework.createCipher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatecipher) with the string parameter **'AES128|ECB|PKCS7'** to create a **Cipher** instance for encryption. The key type is **AES128**, block cipher mode is **ECB**, and the padding mode is **PKCS7**.
    
3.  Call [Cipher.init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#init-1) to initialize the **Cipher** instance. In the **Cipher.init** API, set **opMode** to **CryptoMode.ENCRYPT\_MODE** (encryption), **key** to **SymKey** (the key for encryption), and **params** to **null** for the ECB mode.
    
4.  If a small amount of data is to be encrypted, you can use [Cipher.doFinal](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#dofinal-1) after **Cipher.init** to obtain the encrypted data.
    

**Decryption**

1.  Call [cryptoFramework.createCipher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreatecipher) with the string parameter **'AES128|ECB|PKCS7'** to create a **Cipher** instance for decryption. The key type is **AES128**, block cipher mode is **ECB**, and the padding mode is **PKCS7**.
    
2.  Call [Cipher.init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#init-1) to initialize the **Cipher** instance. In the **Cipher.init** API, set **opMode** to **CryptoMode.DECRYPT\_MODE** (decryption), **key** to **SymKey** (the key for decryption), and **params** to **null** for the ECB mode.
    
3.  If a small amount of data is to be decrypted, you can use [Cipher.doFinal](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#dofinal-1) after **Cipher.init** to obtain the decrypted data.
    

-   Example (using asynchronous APIs):
    
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { buffer } from '@kit.ArkTS';
    
    // Encrypt the message.
    async function encryptMessagePromise(symKey: cryptoFramework.SymKey, plainText: cryptoFramework.DataBlob) {
      let cipher = cryptoFramework.createCipher('AES128|ECB|PKCS7');
      await cipher.init(cryptoFramework.CryptoMode.ENCRYPT\_MODE, symKey, null); // If ECB mode is used, set params to null.
      let cipherData = await cipher.doFinal(plainText);
      return cipherData;
    }
    // Decrypt the message.
    async function decryptMessagePromise(symKey: cryptoFramework.SymKey, cipherText: cryptoFramework.DataBlob) {
      let decoder = cryptoFramework.createCipher('AES128|ECB|PKCS7');
      await decoder.init(cryptoFramework.CryptoMode.DECRYPT\_MODE, symKey, null); // If ECB mode is used, set params to null.
      let decryptData = await decoder.doFinal(cipherText);
      return decryptData;
    }
    
    async function genSymKeyByData(symKeyData: Uint8Array) {
      let symKeyBlob: cryptoFramework.DataBlob = { data: symKeyData };
      let aesGenerator = cryptoFramework.createSymKeyGenerator('AES128');
      let symKey = await aesGenerator.convertKey(symKeyBlob);
      console.info('convertKey success');
      return symKey;
    }
    
    async function aesECB() {
      try {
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
      } catch (error) {
        console.error(\`AES ECB "${error}", error code: ${error.code}\`);
      }
    }
    
-   Example (using synchronous APIs):
    
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { buffer } from '@kit.ArkTS';
    
    // Encrypt the message.
    function encryptMessage(symKey: cryptoFramework.SymKey, plainText: cryptoFramework.DataBlob) {
      let cipher = cryptoFramework.createCipher('AES128|ECB|PKCS7');
      cipher.initSync(cryptoFramework.CryptoMode.ENCRYPT\_MODE, symKey, null); // If ECB mode is used, set params to null.
      let cipherData = cipher.doFinalSync(plainText);
      return cipherData;
    }
    // Decrypt the message.
    function decryptMessage(symKey: cryptoFramework.SymKey, cipherText: cryptoFramework.DataBlob) {
      let decoder = cryptoFramework.createCipher('AES128|ECB|PKCS7');
      decoder.initSync(cryptoFramework.CryptoMode.DECRYPT\_MODE, symKey, null); // If ECB mode is used, set params to null.
      let decryptData = decoder.doFinalSync(cipherText);
      return decryptData;
    }
    
    function genSymKeyByData(symKeyData: Uint8Array) {
      let symKeyBlob: cryptoFramework.DataBlob = { data: symKeyData };
      let aesGenerator = cryptoFramework.createSymKeyGenerator('AES128');
      let symKey = aesGenerator.convertKeySync(symKeyBlob);
      console.info('convertKeySync success');
      return symKey;
    }
    
    function main() {
      try {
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
      } catch (error) {
        console.error(\`AES ECB "${error}", error code: ${error.code}\`);
      }
    }
