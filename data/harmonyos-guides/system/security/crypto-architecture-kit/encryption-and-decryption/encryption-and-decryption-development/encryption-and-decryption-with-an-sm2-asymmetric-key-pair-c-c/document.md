# Encryption and Decryption with an SM2 Asymmetric Key Pair (C/C++)

For details about the algorithm specifications, see [SM2](../../encryption-and-decryption-algorithm-specifications/asymmetric-key-encryption-and-decryption-algorithm-specifications/document.md#sm2).

**Encryption**

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) and [OH\_CryptoAsymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) to generate an asymmetric key pair (**keyPair**) of the SM2\_256 type. The **keyPair** object includes a public key (**PubKey**) and a private key (**PriKey**).
    
    For details about how to generate an SM2 asymmetric key pair, see the following example. To learn more, see [SM2](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#sm2) and [Randomly Generating an Asymmetric Key Pair](../../../key-generation-and-conversion/key-generation-and-conversion-development/randomly-generating-an-asymmetric-key-pair-c-c/document.md). There may be differences between the input parameters in the reference documents and those in the following example.
    
2.  Call [OH\_CryptoAsymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_create) with the string parameter **'SM2\_256|SM3'** to create a **Cipher** instance for encryption. The key type is **SM2\_256**, and the digest algorithm is **SM3**.
    
3.  Call [OH\_CryptoAsymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_ENCRYPT\_MODE**, and specify the key for encryption (**keyPair**).
    
4.  Call [OH\_CryptoAsymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_final) and pass the plaintext to obtain the encrypted data.
    
    The output of **OH\_CryptoAsymCipher\_Final** may be **NULL**. To avoid exceptions, always check whether the result is **NULL** before accessing specific data.
    

**Decryption**

1.  If SM2 is used, the **Cipher** instance cannot be initialized repeatedly. Call [OH\_CryptoAsymCipher\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_create) to create a new **Cipher** instance.
    
2.  Call [OH\_CryptoAsymCipher\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_init) to initialize the **Cipher** instance. Specifically, set **mode** to **CRYPTO\_DECRYPT\_MODE**, and specify the key for decryption (**keyPair**).
    
3.  Call [OH\_CryptoAsymCipher\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-cipher-h#oh_cryptoasymcipher_final) and pass the ciphertext to obtain the decrypted data.
    

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <algorithm>
#include <vector>
#include <string>

static std::vector<uint8\_t> doTestSm2Enc(OH\_CryptoKeyPair \*keyPair, std::vector<uint8\_t> &plainText)
{
    std::vector<uint8\_t> cipherText;
    OH\_CryptoAsymCipher \*cipher = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymCipher\_Create("SM2\_256|SM3", &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        return std::vector<uint8\_t>{};
    }

    ret = OH\_CryptoAsymCipher\_Init(cipher, CRYPTO\_ENCRYPT\_MODE, keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        return std::vector<uint8\_t>{};
    }

    Crypto\_DataBlob in = {};
    in.data = plainText.data();
    in.len = plainText.size();
    Crypto\_DataBlob out = {};
    ret = OH\_CryptoAsymCipher\_Final(cipher, &in, &out);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        return std::vector<uint8\_t>{};
    }
    cipherText.insert(cipherText.end(), out.data, out.data + out.len);
    OH\_Crypto\_FreeDataBlob(&out);

    OH\_CryptoAsymCipher\_Destroy(cipher);
    return cipherText;
}

static std::vector<uint8\_t> doTestSm2Dec(OH\_CryptoKeyPair \*keyPair, std::vector<uint8\_t> &encryptText)
{
    std::vector<uint8\_t> decryptText;
    OH\_CryptoAsymCipher \*cipher = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymCipher\_Create("SM2\_256|SM3", &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        return std::vector<uint8\_t>{};
    }

    ret = OH\_CryptoAsymCipher\_Init(cipher, CRYPTO\_DECRYPT\_MODE, keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        return std::vector<uint8\_t>{};
    }

    Crypto\_DataBlob in = {};
    in.data = encryptText.data();
    in.len = encryptText.size();
    Crypto\_DataBlob out = {};
    ret = OH\_CryptoAsymCipher\_Final(cipher, &in, &out);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymCipher\_Destroy(cipher);
        return std::vector<uint8\_t>{};
    }
    decryptText.insert(decryptText.end(), out.data, out.data + out.len);
    OH\_Crypto\_FreeDataBlob(&out);

    OH\_CryptoAsymCipher\_Destroy(cipher);
    return decryptText;
}

static OH\_Crypto\_ErrCode doTestSm2EncMessage()
{
    OH\_CryptoAsymKeyGenerator \*keyGen = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeyGenerator\_Create("SM2\_256", &keyGen);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_CryptoKeyPair \*keyPair = nullptr;
    ret = OH\_CryptoAsymKeyGenerator\_Generate(keyGen, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    std::string message = "This is a test";
    std::vector<uint8\_t> plainText(message.begin(), message.end());
    std::vector<uint8\_t> cipherText = doTestSm2Enc(keyPair, plainText);
    std::vector<uint8\_t> decryptText = doTestSm2Dec(keyPair, cipherText);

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
