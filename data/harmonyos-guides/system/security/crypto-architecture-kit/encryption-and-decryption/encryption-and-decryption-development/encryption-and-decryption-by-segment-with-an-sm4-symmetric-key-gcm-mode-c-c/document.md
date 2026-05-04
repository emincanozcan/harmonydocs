# Encryption and Decryption by Segment with an SM4 Symmetric Key (GCM Mode) (C/C++)

For details about the algorithm specifications, see [SM4](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#sm4).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

**Encryption**

1.  Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) and [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to generate a symmetric key (**OH\_CryptoSymKey**) with the key algorithm being SM4 and the key length being 128 bits.
    
    In addition to the example in this topic, [SM4](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#sm4) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-c-c/document.md) may help you better understand how to generate an SM4 symmetric key. Note that the input parameters in the reference documents may be different from those in the example below.
    
2.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'SM4\_128|GCM|PKCS7'** to create a **Cipher** instance for encryption. The symmetric key type is **SM4\_128**, block cipher mode is **GCM**, and the padding mode is **PKCS7**.
    
3.  Call [OH\_CryptoSymCipherParams\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_create) to create a parameter object and call [OH\_CryptoSymCipherParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_setparam) to set encryption parameters.
    
4.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**OH\_CryptoSymKey**) and the encryption parameter instance (**OH\_CryptoSymCipherParams**) corresponding to the GCM mode.
    
5.  Set the size of the data to be passed in each time to 20 bytes, and call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) multiple times to pass in the data (plaintext) to be encrypted.
    
    -   Currently, the amount of the data to be passed in by a single **OH\_CryptoSymCipher\_Update()** is not limited. You can determine how to pass in data based on the data volume.
        
    -   You are advised to check the result of each **OH\_CryptoSymCipher\_Update()**. If the result is not **null**, obtain the data and combine the data segments into complete ciphertext. The **OH\_CryptoSymCipher\_Update()** result may vary with the key specifications.
        
        If a block cipher mode (ECB or CBC) is used, data is encrypted and output based on the block size. That is, if the data of an **OH\_CryptoSymCipher\_Update()** operation matches the block size, the ciphertext is output. Otherwise, **null** is output, and the plaintext will be combined with the input data of the next **OH\_CryptoSymCipher\_Update()** to form a block. When **doFinal** is called, the unencrypted data is padded to the block size based on the specified padding mode, and then encrypted. The **OH\_CryptoSymCipher\_Update()** API works in the same way in decryption.
        
        If a stream cipher mode (CTR or OFB) is used, the ciphertext length is usually the same as the plaintext length.
        
6.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the encrypted data.
    
    -   If data has been passed in by **OH\_CryptoSymCipher\_Update()**, pass in **null** in the **data** parameter of **OH\_CryptoSymCipher\_Final**.
    -   The output of **OH\_CryptoSymCipher\_Final** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.
7.  Call [OH\_CryptoSymCipherParams\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_create) to create a **Params** instance, and call [OH\_CryptoSymCipherParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_setparam) to set **authTag** as the authentication information for decryption.
    
    In GCM mode, extract the last 16 bytes from the encrypted data as the authentication information for initializing the **Cipher** instance in decryption. In the example, **authTag** is of 16 bytes.
    
8.  Call [OH\_CryptoSymKeyGenerator\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_destroy), [OH\_CryptoSymCipher\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_destroy), and [OH\_CryptoSymCipherParams\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_destroy) to destroy the objects.
    

**Decryption**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'SM4\_128|GCM|PKCS7'** to create a **Cipher** instance for decryption. The symmetric key type is **SM4\_128**, block cipher mode is **GCM**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the decryption key (**OH\_CryptoSymKey**) and the decryption parameter instance (**OH\_CryptoSymCipherParams**) corresponding to the GCM mode.
    
3.  Set the size of the data to be passed in each time to 20 bytes, and call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) multiple times to pass in the data (ciphertext) to be encrypted.
    
4.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the decrypted data.
    

#include <string.h>
#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_cipher.h"

#define OH\_CRYPTO\_GCM\_TAG\_LEN 16
#define OH\_CRYPTO\_MAX\_TEST\_DATA\_LEN 128
static OH\_Crypto\_ErrCode doTestSm4GcmSeg()
{
    OH\_CryptoSymKeyGenerator \*genCtx = nullptr;
    OH\_CryptoSymCipher \*encCtx = nullptr;
    OH\_CryptoSymCipher \*decCtx = nullptr;
    OH\_CryptoSymKey \*keyCtx = nullptr;
    OH\_CryptoSymCipherParams \*params = nullptr;

    char \*plainText = const\_cast<char \*>("aaaaa.....bbbbb.....ccccc.....ddddd.....eee");
    Crypto\_DataBlob msgBlob = {.data = (uint8\_t \*)(plainText), .len = strlen(plainText)};
    uint8\_t aad\[8\] = {1, 2, 3, 4, 5, 6, 7, 8};
    uint8\_t tagArr\[16\] = {0};
    uint8\_t iv\[12\] = {1, 2, 4, 12, 3, 4, 2, 3, 3, 2, 0, 4}; // iv is generated from an array of secure random numbers.
    Crypto\_DataBlob tag = {.data = nullptr, .len = 0};
    Crypto\_DataBlob ivBlob = {.data = iv, .len = sizeof(iv)};
    Crypto\_DataBlob aadBlob = {.data = aad, .len = sizeof(aad)};
    Crypto\_DataBlob outUpdate = {.data = nullptr, .len = 0};
    Crypto\_DataBlob decUpdate = {.data = nullptr, .len = 0};
    Crypto\_DataBlob tagInit = {.data = tagArr, .len = sizeof(tagArr)};
    int32\_t cipherLen = 0;
    int blockSize = 20;
    int32\_t randomLen = strlen(plainText);
    int cnt = randomLen / blockSize;
    int rem = randomLen % blockSize;
    uint8\_t cipherText\[OH\_CRYPTO\_MAX\_TEST\_DATA\_LEN\] = {0};
    Crypto\_DataBlob cipherBlob;

    // Generate a key.
    OH\_Crypto\_ErrCode ret;
    ret = OH\_CryptoSymKeyGenerator\_Create("SM4\_128", &genCtx);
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
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_IV\_DATABLOB, &ivBlob);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_AAD\_DATABLOB, &aadBlob);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_TAG\_DATABLOB, &tagInit);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Encrypt the message.
    ret = OH\_CryptoSymCipher\_Create("SM4\_128|GCM|PKCS7", &encCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(encCtx, CRYPTO\_ENCRYPT\_MODE, keyCtx, params);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    for (int i = 0; i < cnt; i++) {
        msgBlob.len = blockSize;
        ret = OH\_CryptoSymCipher\_Update(encCtx, &msgBlob, &outUpdate);
        if (ret != CRYPTO\_SUCCESS) {
            goto end;
        }
        msgBlob.data += blockSize;
        memcpy(&cipherText\[cipherLen\], outUpdate.data, outUpdate.len);
        cipherLen += outUpdate.len;
    }
    if (rem > 0) {
        msgBlob.len = rem;
        ret = OH\_CryptoSymCipher\_Update(encCtx, (Crypto\_DataBlob \*)&msgBlob, &outUpdate);
        if (ret != CRYPTO\_SUCCESS) {
            goto end;
        }
        memcpy(&cipherText\[cipherLen\], outUpdate.data, outUpdate.len);
        cipherLen += outUpdate.len;
    }
    ret = OH\_CryptoSymCipher\_Final(encCtx, nullptr, &tag);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    
    // Decrypt the message.
    cipherBlob = {.data = reinterpret\_cast<uint8\_t \*>(cipherText), .len = (size\_t)cipherLen};
    msgBlob.data -= strlen(plainText) - rem;
    msgBlob.len = strlen(plainText);
    ret = OH\_CryptoSymCipher\_Create("SM4\_128|GCM|PKCS7", &decCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipherParams\_SetParam(params, CRYPTO\_TAG\_DATABLOB, &tag);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(decCtx, CRYPTO\_DECRYPT\_MODE, keyCtx, params);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Final(decCtx, &cipherBlob, &decUpdate);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
end:
    OH\_CryptoSymCipherParams\_Destroy(params);
    OH\_CryptoSymCipher\_Destroy(encCtx);
    OH\_CryptoSymCipher\_Destroy(decCtx);
    OH\_CryptoSymKeyGenerator\_Destroy(genCtx);
    OH\_CryptoSymKey\_Destroy(keyCtx);
    OH\_Crypto\_FreeDataBlob(&outUpdate);
    OH\_Crypto\_FreeDataBlob(&tag);
    OH\_Crypto\_FreeDataBlob(&decUpdate);
    return ret;
}
