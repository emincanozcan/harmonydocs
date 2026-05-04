# Converting Compressed or Uncompressed ECC Point Data (C/C++)

You can convert compressed or uncompressed point data into a **Point** object for generating a key object, or convert a **Point** object into compressed or uncompressed point data.

For details about the ECC algorithm specifications, see [ECC](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#ecc).

You can pass in the string parameter **format** to specify the format of the point data to obtain. To obtain compressed point data, set **format** to **COMPRESSED**. To obtain uncompressed point data, set **format** to **UNCOMPRESSED**.

#### Converting Uncompressed Point Data into Compressed Point Data

1.  Pass the uncompressed ECC point data of the uint8\_t type, and call [OH\_CryptoEcPoint\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoecpoint_create) to construct a [OH\_CryptoEcPoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptoasymkeyapi-oh-cryptoecpoint) object for generating point data.
2.  Call [OH\_CryptoEcPoint\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoecpoint_encode) to obtain the compressed point data.

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"

static OH\_Crypto\_ErrCode doTestEccPointUncompressedToCompressed()
{
    uint8\_t pk\[\] = {
        4, 143, 39, 57, 249, 145, 50, 63, 222, 35, 70, 178, 121, 202, 154, 21, 146, 129, 75, 76, 63, 8, 195, 157, 111,
        40, 217, 215, 148, 120, 224, 205, 82, 83, 92, 185, 21, 211, 184, 5, 19, 114, 33, 86, 85, 228, 123, 242, 206,
        200, 98, 178, 184, 130, 35, 232, 45, 5, 202, 189, 11, 46, 163, 156, 152
    };
    Crypto\_DataBlob pkData = {pk, sizeof(pk)};
    OH\_CryptoEcPoint \*point = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoEcPoint\_Create("NID\_brainpoolP256r1", &pkData, &point);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    Crypto\_DataBlob returnPointBlobData = {0};
    ret = OH\_CryptoEcPoint\_Encode(point, "COMPRESSED", &returnPointBlobData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoEcPoint\_Destroy(point);
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&returnPointBlobData);
    OH\_CryptoEcPoint\_Destroy(point);
    return ret;
}

#### Converting Compressed Point Data into a Key Object

1.  Pass the compressed ECC point data of the uint8\_t type, and call [OH\_CryptoEcPoint\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoecpoint_create) to construct a [OH\_CryptoEcPoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptoasymkeyapi-oh-cryptoecpoint) object for generating point data.
2.  Call [OH\_CryptoEcPoint\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoecpoint_encode) to obtain the uncompressed point data.

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"

static OH\_Crypto\_ErrCode doTestEccPointCompressedToPoint()
{
    uint8\_t pk\[\] = {
        2, 143, 39, 57, 249, 145, 50, 63, 222, 35, 70, 178, 121, 202, 154, 21, 146, 129, 75, 76, 63, 8, 195, 157, 111,
        40, 217, 215, 148, 120, 224, 205, 82
    };
    Crypto\_DataBlob pkData = {pk, sizeof(pk)};
    OH\_CryptoEcPoint \*point = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoEcPoint\_Create("NID\_brainpoolP256r1", &pkData, &point);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    Crypto\_DataBlob returnPointBlobData = {0};
    ret = OH\_CryptoEcPoint\_Encode(point, "UNCOMPRESSED", &returnPointBlobData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoEcPoint\_Destroy(point);
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&returnPointBlobData);
    OH\_CryptoEcPoint\_Destroy(point);
    return ret;
}
