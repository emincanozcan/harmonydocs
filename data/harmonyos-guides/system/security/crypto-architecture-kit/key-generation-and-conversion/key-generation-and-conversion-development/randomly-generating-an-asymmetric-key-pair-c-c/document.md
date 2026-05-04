# Randomly Generating an Asymmetric Key Pair (C/C++)

This topic uses RSA and SM2 as an example to describe how to generate an asymmetric key pair (**OH\_CryptoKeyPair**) and obtain the binary data.

The asymmetric key pair may be used for subsequent operations such as encryption and decryption, and binary data may be used for storage or transmission.

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### Randomly Generating an RSA Key Pair

For details about the algorithm specifications, see [RSA](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa).

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) with the string parameter **'RSA1024|PRIMES\_2'** to create an asymmetric key generator (**OH\_CryptoAsymKeyGenerator**) for a 1024-bit RSA key with two primes.
    
2.  Call [OH\_CryptoAsymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) to randomly generate an asymmetric key object (**OH\_CryptoKeyPair**).
    
3.  Call [OH\_CryptoPubKey\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_encode) to obtain the binary data of the public key object.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"

static OH\_Crypto\_ErrCode randomGenerateAsymKey()
{
    OH\_CryptoAsymKeyGenerator \*ctx = nullptr;
    OH\_CryptoKeyPair \*keyPair = nullptr;
    OH\_Crypto\_ErrCode ret;

    ret = OH\_CryptoAsymKeyGenerator\_Create("RSA1024|PRIMES\_2", &ctx);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
        return ret;
    }

    ret = OH\_CryptoAsymKeyGenerator\_Generate(ctx, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        return ret;
    }

    OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyPair);
    Crypto\_DataBlob retBlob = { .data = nullptr, .len = 0 };
    ret = OH\_CryptoPubKey\_Encode(pubKey, CRYPTO\_PEM, "PKCS1", &retBlob);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        return ret;
    }

    OH\_Crypto\_FreeDataBlob(&retBlob);

    OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    return ret;
}

#### Randomly Generating an SM2 Key Pair

For details about the algorithm specifications, see [SM2](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#sm2).

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) with the string parameter **'SM2\_256'** to create an asymmetric key generator (**OH\_CryptoAsymKeyGenerator**) object for a 256-bit SM2 key.
    
2.  Call [OH\_CryptoAsymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) to randomly generate an asymmetric key object (**OH\_CryptoKeyPair**).
    
3.  Call [OH\_CryptoPubKey\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_encode) to obtain the binary data of the public key object.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"

static OH\_Crypto\_ErrCode randomGenerateSm2KeyPair()
{
    OH\_CryptoAsymKeyGenerator \*ctx = nullptr;
    OH\_CryptoKeyPair \*dupKeyPair = nullptr;
    OH\_Crypto\_ErrCode ret;

    ret = OH\_CryptoAsymKeyGenerator\_Create("SM2\_256", &ctx);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
        return ret;
    }

    ret = OH\_CryptoAsymKeyGenerator\_Generate(ctx, &dupKeyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
        OH\_CryptoKeyPair\_Destroy(dupKeyPair);
        return ret;
    }

    OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(dupKeyPair);
    Crypto\_DataBlob retBlob = { .data = nullptr, .len = 0 };
    ret = OH\_CryptoPubKey\_Encode(pubKey, CRYPTO\_DER, nullptr, &retBlob);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
        OH\_CryptoKeyPair\_Destroy(dupKeyPair);
        return ret;
    }

    OH\_Crypto\_FreeDataBlob(&retBlob);
    OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
    OH\_CryptoKeyPair\_Destroy(dupKeyPair);
    return ret;
}
