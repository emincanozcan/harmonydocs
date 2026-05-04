# Encryption and Decryption with a ChaCha20 Symmetric Key Pair (Poly1305) (C/C++)

The Crypto framework supports this algorithm since API version 22.

For details about the algorithm specifications, see [ChaCha20](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#chacha20).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### How to Develop

**Creating an Object**

Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) and [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to generate a symmetric key (**OH\_CryptoSymKey**) with the key algorithm being ChaCha20.

For details about how to generate a ChaCha20 symmetric key, see the following example. To learn more, see [Symmetric Key Generation and Conversion Specifications: ChaCha20](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#chacha20) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-c-c/document.md). There may be differences between the input parameters in the reference documents and those in the following example.

**Encryption**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'ChaCha20|Poly1305'** to create a **Cipher** instance for encryption. The key type is ChaCha20, and the mode is Poly1305.
    
2.  Call [OH\_CryptoSymCipherParams\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_create) to create a parameter object and call [OH\_CryptoSymCipherParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_setparam) to set encryption parameters.
    
3.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**OH\_CryptoSymKey**) and the encryption parameter instance (**OH\_CryptoSymCipherParams**) corresponding to the Poly1305 mode.
    
4.  Call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) to update data (in plaintext).
    
5.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the encrypted data.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/JJIuoQwwSpK6JWjiCrf6Fw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062002Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7205295FA508F710173D5CDFD7C31449919616B9A365E49042957381613140AC)
    
    If data has been passed in by **Cipher.update**, pass in **null** in the **data** parameter of **Cipher.doFinal**.
    
    The output of **Cipher.doFinal** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.
    
6.  Call [OH\_CryptoSymCipherParams\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_create) to create a **Params** instance, and call [OH\_CryptoSymCipherParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_setparam) to set **authTag** as the authentication information for decryption. In Poly1305 mode, extract the last 16 bytes from the encrypted data as the authentication information for initializing the **Cipher** instance in decryption.
    
7.  Call [OH\_CryptoSymKeyGenerator\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_destroy), [OH\_CryptoSymCipher\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_destroy), and [OH\_CryptoSymCipherParams\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_destroy) to destroy the objects.
    

**Decryption**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'ChaCha20|Poly1305'** to create a **Cipher** instance for decryption. The key type is ChaCha20, and the mode is Poly1305.
    
2.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the decryption key (**OH\_CryptoSymKey**) and the decryption parameter instance (**OH\_CryptoSymCipherParams**) corresponding to the Poly1305 mode.
    
3.  Call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) to update data (in ciphertext).
    
4.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the decrypted data.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_cipher.h"
#include <string.h>

static OH\_Crypto\_ErrCode doTestChaCha20Poly1305()
{
    OH\_CryptoSymKeyGenerator \*genCtx = nullptr;
    OH\_CryptoSymCipher \*encCtx = nullptr;
    OH\_CryptoSymCipher \*decCtx = nullptr;
    OH\_CryptoSymKey \*keyCtx = nullptr;
    OH\_CryptoSymCipherParams \*params = nullptr;

    Crypto\_DataBlob outUpdate = {.data = nullptr, .len = 0};
    Crypto\_DataBlob decUpdate = {.data = nullptr, .len = 0};

    uint8\_t aad\[8\] = {1, 2, 3, 4, 5, 6, 7, 8};
    uint8\_t tag\[16\] = {0};
    uint8\_t iv\[16\] = {1, 2, 4, 12, 3, 4, 2, 3, 3, 2, 0, 4, 2, 4, 12, 3}; // iv is generated from an array of secure random numbers.
    Crypto\_DataBlob ivData = {.data = iv, .len = sizeof(iv)};
    Crypto\_DataBlob aadData = {.data = aad, .len = sizeof(aad)};
    Crypto\_DataBlob tagData = {.data = tag, .len = sizeof(tag)};
    Crypto\_DataBlob tagOutPut = {.data = nullptr, .len = 0};
    char \*plainText = const\_cast<char \*>("this is test!");
    Crypto\_DataBlob msgBlob = {.data = (uint8\_t \*)(plainText), .len = strlen(plainText)};
    // Generate a symmetric key.
    OH\_Crypto\_ErrCode ret;
    ret = OH\_CryptoSymKeyGenerator\_Create("ChaCha20", &genCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymKeyGenerator\_Generate(genCtx, &keyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Set parameters.
    ret = OH\_CryptoSymCipherParams\_Create(&params);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_IV\_DATABLOB, &ivData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_AAD\_DATABLOB, &aadData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_TAG\_DATABLOB, &tagData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Encrypt data.
    ret = OH\_CryptoSymCipher\_Create("ChaCha20|Poly1305", &encCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(encCtx, CRYPTO\_ENCRYPT\_MODE, keyCtx, params);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Update(encCtx, &msgBlob, &outUpdate);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Final(encCtx, nullptr, &tagOutPut);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Decrypt data.
    ret = OH\_CryptoSymCipher\_Create("ChaCha20|Poly1305", &decCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_TAG\_DATABLOB, &tagOutPut);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(decCtx, CRYPTO\_DECRYPT\_MODE, keyCtx, params);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Final(decCtx, &outUpdate, &decUpdate);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Release the instance.
end:
    OH\_CryptoSymCipherParams\_Destroy(params);
    OH\_CryptoSymCipher\_Destroy(encCtx);
    OH\_CryptoSymCipher\_Destroy(decCtx);
    OH\_CryptoSymKeyGenerator\_Destroy(genCtx);
    OH\_CryptoSymKey\_Destroy(keyCtx);
    OH\_Crypto\_FreeDataBlob(&outUpdate);
    OH\_Crypto\_FreeDataBlob(&decUpdate);
    OH\_Crypto\_FreeDataBlob(&tagOutPut);
    return ret;
}
