# Encryption and Decryption by Segment with an RSA Asymmetric Key Pair (C/C++)

For details about the algorithm specifications, see [RSA](../../encryption-and-decryption-algorithm-specifications/asymmetric-key-encryption-and-decryption-algorithm-specifications/document.md#rsa).

**Encryption**

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) and [OH\_CryptoAsymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) to generate an asymmetric key pair (**keyPair**) of the RSA1024 type with two prime numbers. The **keyPair** object includes a public key (**PubKey**) and a private key (**PriKey**).
    
    For details about how to generate an RSA asymmetric key pair, see the following example. To learn more, see [RSA](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa) and [Randomly Generating an Asymmetric Key Pair](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-an-asymmetric-key-pair-arkts/document.md). There may be differences between the input parameters in the reference documents and those in the following example.
    
2.  Call [OH\_CryptoAsymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_create) with the string parameter **'RSA1024|PKCS1'** to create a **Cipher** instance for encryption. The key type is **RSA1024**, and the padding mode is **PKCS1**.
    
3.  Call [OH\_CryptoAsymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**keyPair**).
    
4.  Call [OH\_CryptoAsymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_final) for multiple times and pass the plaintext to obtain the encrypted data.
    
    -   The output of **OH\_CryptoAsymCipher\_Final** may be **NULL**. To avoid exceptions, always check whether the result is **NULL** before accessing specific data.
        
    -   In this example, the plaintext is split by 64 bytes and encrypted multiple times by a 1024-bit key. A 128-byte ciphertext is generated each time.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/CU0DUv_8QdGQx0Zaj8Z03w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062002Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=06BE84FC83C3BE8E3E50E8673CF8E7F8A465C9CE8BAE8837A7677FEC0367B8D1)
        
        Segment-based encryption and decryption of asymmetric keys means that when the plaintext is longer than the data length supported by a single encryption or decryption operation, the data to be encrypted or decrypted needs to be divided into segments of proper length. For details, see [Asymmetric Encryption and Decryption](../../encryption-and-decryption-algorithm-specifications/encryption-and-decryption-by-segment/document.md#asymmetric-encryption-and-decryption).
        

**Decryption**

1.  If RSA is used, the **Cipher** instance cannot be initialized repeatedly. Call [OH\_CryptoAsymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_create) to create a new **Cipher** instance.
    
2.  Call [OH\_CryptoAsymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the key for decryption (**keyPair**).
    
3.  Call [OH\_CryptoAsymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_final) for multiple times and pass the ciphertext to obtain the decrypted data.
    

-   Example (using asynchronous APIs):

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <algorithm>
#include <vector>
#include <string>

static std::vector<uint8\_t> doTestRsaEnc(OH\_CryptoKeyPair \*keyPair, std::vector<uint8\_t> &plainText)
{
    std::vector<uint8\_t> cipherText;
    OH\_CryptoAsymCipher \*cipher = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymCipher\_Create("RSA1024|PKCS1", &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        return std::vector<uint8\_t>{};
    }

    ret = OH\_CryptoAsymCipher\_Init(cipher, CRYPTO\_ENCRYPT\_MODE, keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        return std::vector<uint8\_t>{};
    }

    size\_t plainTextSplitLen = 64;
    for (size\_t i = 0; i < plainText.size(); i += plainTextSplitLen) {
        Crypto\_DataBlob in = {};
        in.data = plainText.data() + i;
        if (i + plainTextSplitLen > plainText.size()) {
            in.len = plainText.size() - i;
        } else {
            in.len = plainTextSplitLen;
        }
        Crypto\_DataBlob out = {};
        ret = OH\_CryptoAsymCipher\_Final(cipher, &in, &out);
        if (ret != CRYPTO\_SUCCESS) {
            OH\_CryptoAsymCipher\_Destroy(cipher);
            return std::vector<uint8\_t>{};
        }
        cipherText.insert(cipherText.end(), out.data, out.data + out.len);
        OH\_Crypto\_FreeDataBlob(&out);
    }

    OH\_CryptoAsymCipher\_Destroy(cipher);
    return cipherText;
}

static std::vector<uint8\_t> doTestRsaDec(OH\_CryptoKeyPair \*keyPair, std::vector<uint8\_t> &encryptText)
{
    std::vector<uint8\_t> decryptText;
    OH\_CryptoAsymCipher \*cipher = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymCipher\_Create("RSA1024|PKCS1", &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        return std::vector<uint8\_t>{};
    }

    ret = OH\_CryptoAsymCipher\_Init(cipher, CRYPTO\_DECRYPT\_MODE, keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        return std::vector<uint8\_t>{};
    }

    size\_t cipherTextSplitLen = 128; // Length of the ciphertext = Number of key bits/8
    for (size\_t i = 0; i < encryptText.size(); i += cipherTextSplitLen) {
        Crypto\_DataBlob in = {};
        in.data = encryptText.data() + i;
        if (i + cipherTextSplitLen > encryptText.size()) {
            in.len = encryptText.size() - i;
        } else {
            in.len = cipherTextSplitLen;
        }
        Crypto\_DataBlob out = {};
        ret = OH\_CryptoAsymCipher\_Final(cipher, &in, &out);
        if (ret != CRYPTO\_SUCCESS) {
            OH\_CryptoAsymCipher\_Destroy(cipher);
            return std::vector<uint8\_t>{};
        }
        decryptText.insert(decryptText.end(), out.data, out.data + out.len);
        OH\_Crypto\_FreeDataBlob(&out);
    }

    OH\_CryptoAsymCipher\_Destroy(cipher);
    return decryptText;
}

static OH\_Crypto\_ErrCode doTestRsaEncLongMessage()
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

    std::string message =
        "This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!"
        "This is a long plainTest! This is a long plainTest! This is a long plainTest! This is a long plainTest!";

    std::vector<uint8\_t> plainText(message.begin(), message.end());
    std::vector<uint8\_t> cipherText = doTestRsaEnc(keyPair, plainText);
    std::vector<uint8\_t> decryptText = doTestRsaDec(keyPair, cipherText);

    if ((plainText.size() != decryptText.size()) ||
        (!std::equal(plainText.begin(), plainText.end(), decryptText.begin()))) {
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return CRYPTO\_OPERTION\_ERROR;
    }

    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
    return CRYPTO\_SUCCESS;
}
