# Converting a Compressed or Uncompressed ECC Public Key (C/C++)

You can generate a public key object [PubKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptoasymkeyapi-oh-cryptopubkey) from ECC public key data or obtain the ECC public key data from a public key (**PubKey**) object.

Currently, the system supports only the X.509-certified compressed or uncompressed ECC public key data, which must be complete. The public key data mentioned in this topic is a complete X.509 public key. For details about the operations on point data, see [Converting Compressed or Uncompressed ECC Point Data](../converting-compressed-or-uncompressed-ecc-point-data-arkts/document.md).

For details, see the ECC section of [Asymmetric Key Generation and Conversion Specifications](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md).

You can pass in the string parameter to set the format of the ECC public key to obtain. To obtain a compressed public key that complies with the X.509 standard, pass in **X509|COMPRESSED**. To obtain an uncompressed public key, pass in **X509|UNCOMPRESSED**.

#### Converting Uncompressed Public Key Data to Compressed Public Key Data

1.  Specify uncompressed ECC public key data of the uint8\_t type and encapsulate the data into a [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) object.
    
    The public key and private key can be passed separately. In this example, the non-compressed public key is passed.
    
2.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) with the string parameter **'ECC\_BrainPoolP256r1'** to create an asymmetric key generator (**OH\_CryptoAsymKeyGenerator**) object for a 256-bit ECC key.
3.  Call [OH\_CryptoAsymKeyGenerator\_Convert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_convert) and pass the encapsulated [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) to generate an asymmetric key object (**OH\_CryptoKeyPair**).
4.  Call [OH\_CryptoPubKey\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_encode) with the parameter set to **'X509|COMPRESSED'** to obtain the byte stream of the compressed public key data.

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"

static OH\_Crypto\_ErrCode doTestEccDataCovert()
{
    OH\_CryptoAsymKeyGenerator \*generator = nullptr;
    OH\_CryptoKeyPair \*keyPair = nullptr;
    Crypto\_DataBlob returnBlob = { .data = nullptr, .len = 0 };
    OH\_Crypto\_ErrCode ret = CRYPTO\_INVALID\_PARAMS;

    ret = OH\_CryptoAsymKeyGenerator\_Create("ECC\_BrainPoolP256r1", &generator);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    uint8\_t pubKeyBlobData\[\] = {
        48, 90, 48, 20, 6, 7, 42, 134, 72, 206, 61, 2, 1, 6, 9, 43, 36, 3, 3, 2,
        8, 1, 1, 7, 3, 66, 0, 4, 143, 39, 57, 249, 145, 50, 63, 222, 35, 70, 178,
        121, 202, 154, 21, 146, 129, 75, 76, 63, 8, 195, 157, 111, 40, 217, 215,
        148, 120, 224, 205, 82, 83, 92, 185, 21, 211, 184, 5, 19, 114, 33, 86, 85,
        228,123, 242, 206, 200, 98, 178, 184, 130, 35, 232, 45, 5, 202, 189, 11,
        46, 163, 156, 152
    };
    Crypto\_DataBlob pubKeyUncompressedBlob = {
        .data = pubKeyBlobData,
        .len = sizeof(pubKeyBlobData),
    };
    ret = OH\_CryptoAsymKeyGenerator\_Convert(generator, CRYPTO\_DER, &pubKeyUncompressedBlob, nullptr, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(generator);
        return ret;
    }

    OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyPair);
    ret = OH\_CryptoPubKey\_Encode(pubKey, CRYPTO\_DER, "X509|COMPRESSED", &returnBlob);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(generator);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        return ret;
    }
    OH\_CryptoAsymKeyGenerator\_Destroy(generator);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_Crypto\_FreeDataBlob(&returnBlob);
    return ret;
}
