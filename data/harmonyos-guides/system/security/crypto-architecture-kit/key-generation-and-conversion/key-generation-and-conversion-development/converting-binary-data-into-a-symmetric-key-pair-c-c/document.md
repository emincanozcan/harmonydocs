# Converting Binary Data into a Symmetric Key Pair (C/C++)

This topic uses 3DES and HMAC as an example to describe how to convert binary data into a symmetric key (**OH\_CryptoSymKey**). That is, convert a piece of external or internal binary data into a key object for subsequent operations, such as encryption and decryption.

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### Converting Binary Data into a 3DES Key

For details, see [3DES](../../key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#section3des).

1.  Obtain the 3DES binary key data and encapsulate it into a [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) object.
    
2.  Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) with the string parameter **'3DES192'** to create a symmetric key generator (**OH\_CryptoSymKeyGenerator**) object for a 192-bit 3DES key.
    
3.  Call [OH\_CryptoSymKeyGenerator\_Convert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_convert) to convert the binary data into a symmetric key object (**OH\_CryptoSymKey**).
    
4.  Call [OH\_CryptoSymKey\_GetKeyData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkey_getkeydata) to obtain the binary data of the key object.
    

Example: Convert binary data into a 3DES key.

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_key.h"

static OH\_Crypto\_ErrCode doTestDataCovertSymKey() {
    const char \*algName = "3DES192";
    OH\_CryptoSymKeyGenerator \*ctx = nullptr;
    OH\_CryptoSymKey \*convertKeyCtx = nullptr;
    Crypto\_DataBlob out = {.data = nullptr, .len = 0};
    OH\_Crypto\_ErrCode ret;
    uint8\_t arr\[\] = {0xba, 0x3d, 0xc2, 0x71, 0x21, 0x1e, 0x30, 0x56, 0xad, 0x47, 0xfc, 0x5a,
                    0x46, 0x39, 0xee, 0x7c, 0xba, 0x3b, 0xc2, 0x71, 0xab, 0xa0, 0x30, 0x72};
    Crypto\_DataBlob convertBlob = {.data = arr, .len = sizeof(arr)};
    ret = OH\_CryptoSymKeyGenerator\_Create(algName, &ctx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoSymKeyGenerator\_Convert(ctx, &convertBlob, &convertKeyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoSymKeyGenerator\_Destroy(ctx);
        return ret;
    }
    ret = OH\_CryptoSymKey\_GetKeyData(convertKeyCtx, &out);
    OH\_CryptoSymKeyGenerator\_Destroy(ctx);
    OH\_CryptoSymKey\_Destroy(convertKeyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&out);
    return ret;
}

#### Converting Binary Data into an HMAC Key

For details, see [HMAC](../../key-generation-and-conversion-specifications/symmetric-key-generation-and-conversion-specifications/document.md#hmac).

1.  Obtain the HMAC binary key and encapsulate it into a [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) object.
    
2.  Call [OH\_CryptoSymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_create) with the string parameter **'HMAC'** to create a symmetric key generator (**OH\_CryptoSymKeyGenerator**) object for a 32768-bit HMAC key.
    
3.  Call [OH\_CryptoSymKeyGenerator\_Convert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkeygenerator_convert) to convert the binary data into a symmetric key object (**OH\_CryptoSymKey**).
    
4.  Call [OH\_CryptoSymKey\_GetKeyData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-sym-key-h#oh_cryptosymkey_getkeydata) to obtain the binary data of the key object.
    

Example: Convert binary data into an HMAC key.

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_sym\_key.h"
#include <string.h>

static OH\_Crypto\_ErrCode testConvertHmacKey() {
    const char \*algName = "HMAC";
    OH\_CryptoSymKeyGenerator \*ctx = nullptr;
    OH\_CryptoSymKey \*convertKeyCtx = nullptr;
    Crypto\_DataBlob out = {.data = nullptr, .len = 0};
    OH\_Crypto\_ErrCode ret;

    char \*arr = const\_cast<char \*>("12345678abcdefgh12345678abcdefgh12345678abcdefgh12345678abcdefgh");
    Crypto\_DataBlob convertBlob = {.data = (uint8\_t \*)(arr), .len = strlen(arr)};
    ret = OH\_CryptoSymKeyGenerator\_Create(algName, &ctx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoSymKeyGenerator\_Convert(ctx, &convertBlob, &convertKeyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoSymKeyGenerator\_Destroy(ctx);
        return ret;
    }
    ret = OH\_CryptoSymKey\_GetKeyData(convertKeyCtx, &out);
    OH\_CryptoSymKeyGenerator\_Destroy(ctx);
    OH\_CryptoSymKey\_Destroy(convertKeyCtx);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&out);
    return ret;
}
