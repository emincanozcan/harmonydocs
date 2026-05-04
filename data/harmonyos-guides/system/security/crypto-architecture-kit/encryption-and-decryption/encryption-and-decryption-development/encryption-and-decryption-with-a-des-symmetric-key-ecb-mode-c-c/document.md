# Encryption and Decryption with a DES Symmetric Key (ECB Mode) (C/C++)

For details about the algorithm specifications, see [DES](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#des).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### How to Develop

**Creating an Object**

Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) and [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to generate a symmetric key (**OH\_CryptoSymKey**) with the key algorithm being DES and the key length being 64 bits.

In addition to the example in this topic, [DES](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#des) and [Converting Binary Data into a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/converting-binary-data-into-a-symmetric-key-pair-c-c/document.md) may help you better understand how to generate a DES symmetric key pair. Note that the input parameters in the reference documents may be different from those in the example below.

**Encryption**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'DES64|ECB|PKCS7'** to create a **Cipher** instance for encryption. The key type is **DES64**, block cipher mode is **ECB**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**OH\_CryptoSymKey**).
    
    If ECB mode is used, set **params** to **null**.
    
3.  Call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) to update data (in plaintext).
    
    -   If a small amount of data is to be encrypted, you can use **OH\_CryptoSymCipher\_Final()** immediately after **OH\_CryptoSymCipher\_Init()**.
    -   If a large amount of data is to be encrypted, you can call **OH\_CryptoSymCipher\_Update** multiple times to pass in the data by segment.
4.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the encrypted data.
    
    -   If **OH\_CryptoSymCipher\_Update** is used to pass in data, set **data** to **null**. If **OH\_CryptoSymCipher\_Final** is used to pass in data, pass in the plaintext via **data**.
    -   The output of **OH\_CryptoSymCipher\_Final** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.

**Decryption**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'DES64|ECB|PKCS7'** to create a **Cipher** instance for decryption. The key type is **DES64**, block cipher mode is **ECB**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the key for decryption (**OH\_CryptoSymKey**). If ECB mode is used, pass in **null**.
    
3.  Call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) to update data (in ciphertext).
    
    -   If a small amount of data is to be encrypted, you can use **OH\_CryptoSymCipher\_Final()** immediately after **OH\_CryptoSymCipher\_Init()**.
    -   If a large amount of data is to be encrypted, you can call **OH\_CryptoSymCipher\_Update** multiple times to pass in the data by segment.
    -   You can determine the method to use based on the data size. For example, if the message is greater than 20 bytes, use **Cipher.update**.
4.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the decrypted data.
    
    -   If **OH\_CryptoSymCipher\_Update** is used to pass in data, set **data** to **null**. If **OH\_CryptoSymCipher\_Final** is used to pass in data, pass in the ciphertext via **data**.
    -   The output of **OH\_CryptoSymCipher\_Final** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.

**Destroying Objects**

Call [OH\_CryptoSymKeyGenerator\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_destroy), [OH\_CryptoSymCipher\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_destroy), [OH\_CryptoSymKey\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkey_destroy), and [OH\_Crypto\_FreeDataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-common-h#oh_crypto_freedatablob) to release the allocated memory and destroy the object.

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_cipher.h"
#include <string.h>

static OH\_Crypto\_ErrCode doTestDesEcb()
{
    OH\_CryptoSymKeyGenerator \*genCtx = nullptr;
    OH\_CryptoSymCipher \*encCtx = nullptr;
    OH\_CryptoSymCipher \*decCtx = nullptr;
    OH\_CryptoSymKey \*keyCtx = nullptr;
    char \*plainText = const\_cast<char \*>("this is test!");
    Crypto\_DataBlob input = {.data = (uint8\_t \*)(plainText), .len = strlen(plainText)};
    Crypto\_DataBlob encData = {.data = nullptr, .len = 0};
    Crypto\_DataBlob decData = {.data = nullptr, .len = 0};

    // Generate a symmetric key randomly.
    OH\_Crypto\_ErrCode ret;
    ret = OH\_CryptoSymKeyGenerator\_Create("DES64", &genCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymKeyGenerator\_Generate(genCtx, &keyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Encrypt the message.
    ret = OH\_CryptoSymCipher\_Create("DES64|ECB|PKCS7", &encCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(encCtx, CRYPTO\_ENCRYPT\_MODE, keyCtx, nullptr);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Final(encCtx, &input, &encData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Decrypt the message.
    ret = OH\_CryptoSymCipher\_Create("DES64|ECB|PKCS7", &decCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(decCtx, CRYPTO\_DECRYPT\_MODE, keyCtx, nullptr);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Final(decCtx, &encData, &decData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

end:
    OH\_CryptoSymCipher\_Destroy(encCtx);
    OH\_CryptoSymCipher\_Destroy(decCtx);
    OH\_CryptoSymKeyGenerator\_Destroy(genCtx);
    OH\_CryptoSymKey\_Destroy(keyCtx);
    OH\_Crypto\_FreeDataBlob(&encData);
    OH\_Crypto\_FreeDataBlob(&decData);
    return ret;
}
