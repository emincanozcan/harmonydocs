# Encryption and Decryption with an AES Symmetric Key (ECB Mode) (C/C++)

For details about the algorithm specifications, see [AES](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#aes).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### How to Develop

**Creating an Object**

Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) and [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to generate a symmetric key (**OH\_CryptoSymKey**) with the key algorithm being AES and the key length being 128 bits.

In addition to the example in this topic, [AES](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#aes) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-c-c/document.md) may help you better understand how to generate an AES symmetric key. Note that the input parameters in the reference documents may be different from those in the example below.

**Encrypting a Message**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'AES128|ECB|PKCS7'** to create a **Cipher** instance for encryption. The key type is **AES128**, block cipher mode is **ECB**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**OH\_CryptoSymKey**).
    
3.  If the content to be encrypted is short, call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the encrypted data, without calling [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update).
    

**Decrypting a Message**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'AES128|ECB|PKCS7'** to create a **Cipher** instance for decryption. The key type is **AES128**, block cipher mode is **ECB**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the key for decryption (**OH\_CryptoSymKey**).
    
3.  If the content to be decrypted is short, call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the decrypted data, without calling [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update).
    

**Destroying Objects**

Call [OH\_CryptoSymKeyGenerator\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_destroy) to destroy the key generator. Call [OH\_CryptoSymCipher\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_destroy) to destroy the cipher object.

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_cipher.h"
#include <string.h>

static OH\_Crypto\_ErrCode doTestAesEcb()
{
    OH\_CryptoSymKeyGenerator \*genCtx = nullptr;
    OH\_CryptoSymCipher \*encCtx = nullptr;
    OH\_CryptoSymCipher \*decCtx = nullptr;
    OH\_CryptoSymKey \*keyCtx = nullptr;
    char \*plainText = const\_cast<char \*>("this is test");
    Crypto\_DataBlob input = {.data = (uint8\_t \*)(plainText), .len = strlen(plainText)};
    Crypto\_DataBlob encData = {.data = nullptr, .len = 0};
    Crypto\_DataBlob decData = {.data = nullptr, .len = 0};

    // Generate a symmetric key randomly.
    OH\_Crypto\_ErrCode ret;
    ret = OH\_CryptoSymKeyGenerator\_Create("AES128", &genCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymKeyGenerator\_Generate(genCtx, &keyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Encrypt the message.
    ret = OH\_CryptoSymCipher\_Create("AES128|ECB|PKCS7", &encCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(encCtx, CRYPTO\_ENCRYPT\_MODE, keyCtx, nullptr); // If ECB is used, set params to null.
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Final(encCtx, &input, &encData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Decrypt the message.
    ret = OH\_CryptoSymCipher\_Create("AES128|ECB|PKCS7", &decCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(decCtx, CRYPTO\_DECRYPT\_MODE, keyCtx, nullptr); // If ECB is used, set params to null.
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
