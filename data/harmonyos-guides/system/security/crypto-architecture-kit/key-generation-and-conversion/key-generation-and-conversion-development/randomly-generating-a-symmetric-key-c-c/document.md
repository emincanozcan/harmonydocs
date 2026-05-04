# Randomly Generating a Symmetric Key (C/C++)

The following uses AES and SM4 as an example to describe how to randomly generate a symmetric key (**OH\_CryptoSymKey**).

The symmetric key object may be used for subsequent encryption and decryption operations, and binary data may be used for storage or transmission.

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### Randomly Generating an AES Key

For details about the algorithm specifications, see [AES](../../key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#aes).

1.  Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) with the string parameter **'AES256'** to create a symmetric key generator (**OH\_CryptoSymKeyGenerator**) object for a 256-bit AES key.
    
2.  Call [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to randomly generate a symmetric key object (**OH\_CryptoSymKey**).
    
3.  Call [OH\_CryptoSymKey\_GetKeyData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkey_getkeydata) to obtain the binary data of the key object.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_key.h"

static OH\_Crypto\_ErrCode testGenerateSymKey()
{
    OH\_CryptoSymKeyGenerator \*ctx = nullptr;
    OH\_CryptoSymKey \*keyCtx = nullptr;
    Crypto\_DataBlob out = {.data = nullptr, .len = 0};
    OH\_Crypto\_ErrCode ret = OH\_CryptoSymKeyGenerator\_Create("AES256", &ctx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoSymKeyGenerator\_Generate(ctx, &keyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoSymKeyGenerator\_Destroy(ctx);
        return ret;
    }
    ret = OH\_CryptoSymKey\_GetKeyData(keyCtx, &out);
    OH\_CryptoSymKeyGenerator\_Destroy(ctx);
    OH\_CryptoSymKey\_Destroy(keyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&out);
    return ret;
}

#### Randomly Generating an SM4 Key

For details about the algorithm specifications, see [SM4](../../key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#sm4).

1.  Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) with the string parameter **'SM4\_128'** to create a symmetric key generator (**OH\_CryptoSymKeyGenerator**) object for a 128-bit SM4 key.
    
2.  Call [OH\_CryptoSymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_generate) to randomly generate a symmetric key object (**OH\_CryptoSymKey**).
    
3.  Call [OH\_CryptoSymKey\_GetKeyData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkey_getkeydata) to obtain the binary data of the key object.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_key.h"

static OH\_Crypto\_ErrCode testGenerateSM4Key()
{
    OH\_CryptoSymKeyGenerator \*ctx = nullptr;
    OH\_CryptoSymKey \*keyCtx = nullptr;
    Crypto\_DataBlob out = {.data = nullptr, .len = 0}; // Binary data of the symmetric key.
    OH\_Crypto\_ErrCode ret = OH\_CryptoSymKeyGenerator\_Create("SM4\_128", &ctx); // Create a symmetric key generator.
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoSymKeyGenerator\_Generate(ctx, &keyCtx); // Randomly generate a symmetric key object.
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoSymKeyGenerator\_Destroy(ctx);
        return ret;
    }
    ret = OH\_CryptoSymKey\_GetKeyData(keyCtx, &out); // Obtain the binary data of the symmetric key object.
    OH\_CryptoSymKeyGenerator\_Destroy(ctx);
    OH\_CryptoSymKey\_Destroy(keyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&out);
    return ret;
}
