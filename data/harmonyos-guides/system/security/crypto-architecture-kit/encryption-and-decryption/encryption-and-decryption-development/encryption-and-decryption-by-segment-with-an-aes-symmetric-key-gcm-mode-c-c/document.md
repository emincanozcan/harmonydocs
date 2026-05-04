# Encryption and Decryption by Segment with an AES Symmetric Key (GCM Mode) (C/C++)

For details about the algorithm specifications, see [AES](../../encryption-and-decryption-algorithm-specifications/symmetric-key-encryption-and-decryption-algorithm-specifications/document.md#aes).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### How to Develop

**Creating an Object**

Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) and [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to generate a symmetric key (**OH\_CryptoSymKey**) with the key algorithm being AES and the key length being 128 bits.

For details about how to generate an AES symmetric key, see the following example. To learn more, see [Symmetric Key Generation and Conversion Specifications: AES](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#aes) and [Randomly Generating a Symmetric Key](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-a-symmetric-key-c-c/document.md). There may be differences between the input parameters in the reference documents and those in the following example.

**Encrypting a Message**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the string parameter **'AES128|GCM|PKCS7'** to create a **Cipher** instance for encryption. The key algorithm is **AES128**, block cipher mode is **GCM**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipherParams\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_create) to create a parameter object and call [OH\_CryptoSymCipherParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_setparam) to set encryption parameters.
    
3.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the symmetric key (**OH\_CryptoSymKey**) and the encryption parameter instance (**OH\_CryptoSymCipherParams**) of the GCM mode.
    
4.  Set the size of the data to be passed in each time to 20 bytes, and call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) multiple times to pass in the data (plaintext) to be encrypted.
    
    -   Currently, there is no length limit for a single update. You can call **OH\_CryptoSymCipher\_Update** based on the data volume.
        
    -   You are advised to check the result of each **OH\_CryptoSymCipher\_Update()**. If the result is not **null**, obtain the ciphertext and combine the data segments into complete ciphertext. The **OH\_CryptoSymCipher\_Update()** result may vary with the key specifications.
        
        If a block cipher mode (ECB or CBC) is used, data is encrypted and output based on the block size. When the update operation fills a block, the ciphertext is output. If the block is not filled, the update operation outputs **null**, and the unencrypted data is concatenated with the data input next time, and then the data is output by block. When **OH\_CryptoSymCipher\_Final()** is called, the unencrypted data is padded to the block size based on the specified padding mode, and then encrypted. The **Cipher.update** API works in the same way in decryption.
        
        If a stream cipher mode (CTR or OFB) is used, the ciphertext length is usually the same as the plaintext length.
        
5.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the ciphertext.
    
    -   If data has been passed in by **update**, pass **null** in this step.
    -   The output of **OH\_CryptoSymCipher\_Final** may be **null**. To avoid exceptions, always check whether the result is **null** before accessing specific data.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/rGfqBo3TQeikE2Djo0Hj-w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062001Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FE0B11ABE1E4853A29513580BA0E23606802EB1283DF9FC4232C878564EAC4F2)
        
        If GCM mode is used, **authTag** returned by **OH\_CryptoSymCipher\_Final()** will be used to initialize the authentication information during decryption and needs to be saved.
        
        In GCM mode, **authTag** must be of 16 bytes. It is used as the authentication information during decryption. In the example, **authTag** is of 16 bytes.
        

**Decrypting a Message**

1.  Call [OH\_CryptoSymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_create) with the parameter **'AES128|GCM|PKCS7'** to create a **Cipher** instance for decryption. The key type is **AES128**, block cipher mode is **GCM**, and the padding mode is **PKCS7**.
    
2.  Call [OH\_CryptoSymCipherParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_setparam) to set **authTag** as the authentication information for decryption.
    
    In GCM mode, extract the last 16 bytes from the encrypted data as the authentication information for initializing the **Cipher** instance in decryption. In the example, **authTag** is of 16 bytes.
    
3.  Call [OH\_CryptoSymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the decryption key (**OH\_CryptoSymKey**) and the decryption parameter instance (**OH\_CryptoSymCipherParams**) corresponding to the GCM mode.
    
4.  Set the size of the data to be passed in each time to 20 bytes, and call [OH\_CryptoSymCipher\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_update) multiple times to pass in the data (ciphertext) to be encrypted.
    
5.  Call [OH\_CryptoSymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_final) to obtain the decrypted data.
    

**Destroying Objects**

Call [OH\_CryptoSymKeyGenerator\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_destroy), [OH\_CryptoSymCipher\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipher_destroy), and [OH\_CryptoSymCipherParams\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-cipher-h#oh_cryptosymcipherparams_destroy) to destroy the objects.

#include <string.h>
#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_cipher.h"

#define OH\_CRYPTO\_GCM\_TAG\_LEN 16
#define OH\_CRYPTO\_MAX\_TEST\_DATA\_LEN 128
static OH\_Crypto\_ErrCode doTestAesGcmSeg()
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
    Crypto\_DataBlob encData = {.data = nullptr, .len = 0};
    Crypto\_DataBlob decData = {.data = nullptr, .len = 0};
    Crypto\_DataBlob tagInit = {.data = tagArr, .len = sizeof(tagArr)};
    int32\_t cipherLen = 0;
    int blockSize = 20;
    int32\_t randomLen = strlen(plainText);
    Crypto\_DataBlob cipherBlob;
    // Define the encryption variables.
    int cnt = randomLen / blockSize;
    int rem = randomLen % blockSize;
    uint8\_t cipherText\[OH\_CRYPTO\_MAX\_TEST\_DATA\_LEN\] = {0};

    // Define the decryption variables.
    int decCnt = cipherLen / blockSize;
    int decRem = cipherLen % blockSize;
    int32\_t plantLen = 0;
    uint8\_t plantText\[OH\_CRYPTO\_MAX\_TEST\_DATA\_LEN\] = {0};
    
    // Generate a key.
    OH\_Crypto\_ErrCode ret;
    ret = OH\_CryptoSymKeyGenerator\_Create("AES128", &genCtx);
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
    ret = OH\_CryptoSymCipher\_Create("AES128|GCM|PKCS7", &encCtx);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    ret = OH\_CryptoSymCipher\_Init(encCtx, CRYPTO\_ENCRYPT\_MODE, keyCtx, params);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }
    
    for (int i = 0; i < cnt; i++) {
        msgBlob.len = blockSize;
        ret = OH\_CryptoSymCipher\_Update(encCtx, &msgBlob, &encData);
        if (ret != CRYPTO\_SUCCESS) {
            goto end;
        }
        msgBlob.data += blockSize;
        memcpy(&cipherText\[cipherLen\], encData.data, encData.len);
        cipherLen += encData.len;
    }
    if (rem > 0) {
        msgBlob.len = rem;
        ret = OH\_CryptoSymCipher\_Update(encCtx, (Crypto\_DataBlob \*)&msgBlob, &encData);
        if (ret != CRYPTO\_SUCCESS) {
            goto end;
        }
        memcpy(&cipherText\[cipherLen\], encData.data, encData.len);
        cipherLen += encData.len;
    }
    ret = OH\_CryptoSymCipher\_Final(encCtx, nullptr, &tag);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

    // Decrypt the message.
    cipherBlob = {.data = reinterpret\_cast<uint8\_t \*>(cipherText), .len = (size\_t)cipherLen};
    ret = OH\_CryptoSymCipher\_Create("AES128|GCM|PKCS7", &decCtx);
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
    for (int i = 0; i < decCnt; i++) {
        cipherBlob.len = blockSize;
        ret = OH\_CryptoSymCipher\_Update(decCtx, &cipherBlob, &decData);
        if (ret != CRYPTO\_SUCCESS) {
            goto end;
        }
        cipherBlob.data += blockSize;
        memcpy(&plantText\[plantLen\], decData.data, decData.len);
        plantLen += decData.len;
    }
    if (decRem > 0) {
        cipherBlob.len = decRem;
        ret = OH\_CryptoSymCipher\_Update(decCtx, &cipherBlob, &decData);
        if (ret != CRYPTO\_SUCCESS) {
            goto end;
        }
        memcpy(&plantText\[plantLen\], decData.data, decData.len);
        plantLen += decData.len;
    }
    ret = OH\_CryptoSymCipher\_Final(decCtx, nullptr, &decData);
    if (ret != CRYPTO\_SUCCESS) {
        goto end;
    }

end:
    OH\_CryptoSymCipherParams\_Destroy(params);
    OH\_CryptoSymCipher\_Destroy(encCtx);
    OH\_CryptoSymCipher\_Destroy(decCtx);
    OH\_CryptoSymKeyGenerator\_Destroy(genCtx);
    OH\_CryptoSymKey\_Destroy(keyCtx);
    OH\_Crypto\_FreeDataBlob(&encData);
    OH\_Crypto\_FreeDataBlob(&tag);
    OH\_Crypto\_FreeDataBlob(&decData);
    return ret;
}
