# Encryption and Decryption with an RSA Asymmetric Key Pair (PKCS1) (C/C++)

For details about the algorithm specifications, see [RSA](../../encryption-and-decryption-algorithm-specifications/asymmetric-key-encryption-and-decryption-algorithm-specifications/document.md#rsa).

**Encryption**

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) and [OH\_CryptoAsymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) to generate an asymmetric key pair (**keyPair**) of the RSA1024 type with two prime numbers. The **keyPair** object includes a public key (**PubKey**) and a private key (**PriKey**).
    
    For details about how to generate an RSA asymmetric key pair, see the following example. To learn more, see [RSA](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa) and [Randomly Generating an Asymmetric Key Pair](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-an-asymmetric-key-pair-arkts/document.md). There may be differences between the input parameters in the reference documents and those in the following example.
    
2.  Call [OH\_CryptoAsymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_create) with the string parameter **'RSA1024|PKCS1'** to create a **Cipher** instance for encryption. The key type is **RSA1024**, and the padding mode is **PKCS1**.
    
3.  Call [OH\_CryptoAsymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**keyPair**).
    
4.  Call [OH\_CryptoAsymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_final) and pass the plaintext to obtain the encrypted data.
    
    -   The output of **OH\_CryptoAsymCipher\_Final** may be **NULL**. To avoid exceptions, always check whether the result is **NULL** before accessing specific data.
    -   If the data to be encrypted is considerably long, you can call **OH\_CryptoAsymCipher\_Final** multiple times to [pass in and encrypt the data by segment](../encryption-and-decryption-by-segment-with-an-rsa-asymmetric-key-pair-c-c/document.md).

**Decryption**

1.  If RSA is used, the **Cipher** instance cannot be initialized repeatedly. Call [OH\_CryptoAsymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_create) to create a new **Cipher** instance.
    
2.  Call [OH\_CryptoAsymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the key for decryption (**keyPair**).
    
3.  Call [OH\_CryptoAsymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_final) and pass the ciphertext to obtain the decrypted data.
    

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <string.h>

static OH\_Crypto\_ErrCode doTestRsaEncDec()
{
    OH\_CryptoAsymKeyGenerator \*keyGen = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeyGenerator\_Create("RSA1024", &keyGen);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }

    OH\_CryptoKeyPair \*keyPair = nullptr;
    ret = OH\_CryptoAsymKeyGenerator\_Generate(keyGen, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    OH\_CryptoAsymCipher \*cipher = nullptr;
    ret = OH\_CryptoAsymCipher\_Create("RSA1024|PKCS1", &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    ret = OH\_CryptoAsymCipher\_Init(cipher, CRYPTO\_ENCRYPT\_MODE, keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    const char \*testData = "Hello, RSA!";
    Crypto\_DataBlob in = {
        .data = (uint8\_t \*)testData,
        .len = strlen(testData)
    };

    Crypto\_DataBlob out = { 0 };
    ret = OH\_CryptoAsymCipher\_Final(cipher, &in, &out);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    OH\_CryptoAsymCipher\_Destroy(cipher);
    cipher = nullptr;
    ret = OH\_CryptoAsymCipher\_Create("RSA1024|PKCS1", &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_Crypto\_FreeDataBlob(&out);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    ret = OH\_CryptoAsymCipher\_Init(cipher, CRYPTO\_DECRYPT\_MODE, keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        OH\_Crypto\_FreeDataBlob(&out);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }
    Crypto\_DataBlob decrypted = { 0 };
    ret = OH\_CryptoAsymCipher\_Final(cipher, &out, &decrypted);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        OH\_Crypto\_FreeDataBlob(&out);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }
    if ((decrypted.len != strlen(testData)) || (memcmp(decrypted.data, testData, decrypted.len) != 0)) {
        OH\_Crypto\_FreeDataBlob(&decrypted);
        OH\_CryptoAsymCipher\_Destroy(cipher);
        OH\_Crypto\_FreeDataBlob(&out);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return CRYPTO\_OPERTION\_ERROR;
    }

    OH\_Crypto\_FreeDataBlob(&decrypted);
    OH\_CryptoAsymCipher\_Destroy(cipher);
    OH\_Crypto\_FreeDataBlob(&out);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
    return ret;
}
