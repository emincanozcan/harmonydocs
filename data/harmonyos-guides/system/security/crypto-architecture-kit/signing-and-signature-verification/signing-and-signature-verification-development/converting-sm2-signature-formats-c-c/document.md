# Converting SM2 Signature Formats (C/C++)

HarmonyOS supports the conversion between the DER and R|S formats.

You can specify SM2 ciphertext parameters and convert them to DER ciphertext. You can also extract SM2 ciphertext parameters from DER ciphertext.

**Converting Ciphertext Parameters to DER Ciphertext**

1.  Call [OH\_CryptoEccSignatureSpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_create) to create an [OH\_CryptoEccSignatureSpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptosignatureapi-oh-cryptoeccsignaturespec) object for setting SM2 ciphertext parameters.
    
2.  Call [OH\_CryptoEccSignatureSpec\_SetRAndS](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_setrands) to set the **R** and **S** parameters in the **OH\_CryptoEccSignatureSpec** object.
    
3.  Call [OH\_CryptoEccSignatureSpec\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_encode) to obtain the converted DER ciphertext.
    
4.  Call [OH\_CryptoEccSignatureSpec\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_destroy) to release the object.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"
#include "CryptoArchitectureKit/crypto\_signature.h"

static OH\_Crypto\_ErrCode doTestSm2DataChange()
{
    static unsigned char g\_rCoordinate\[\] = {
        107, 93,  198, 247, 119, 18,  40,  110, 90,  156, 193,
        158, 205, 113, 170, 128, 146, 109, 75,  17,  181, 109,
        110, 91,  149, 5,   110, 233, 209, 78,  229, 96};

    static unsigned char g\_sCoordinate\[\] = {
        45,  153, 88,  82,  104, 221, 226, 43,  174, 21,  122,
        248, 5,   232, 105, 41,  92,  95,  102, 224, 216, 149,
        85,  236, 110, 6,   64,  188, 149, 70,  70,  183};

    // Generate DER signature data using R and S.
    OH\_CryptoEccSignatureSpec \*spec = NULL;
    Crypto\_DataBlob r = {0};
    Crypto\_DataBlob s = {0};
    r.data = g\_rCoordinate;
    r.len = sizeof(g\_rCoordinate);
    s.data = g\_sCoordinate;
    s.len = sizeof(g\_sCoordinate);
    OH\_Crypto\_ErrCode ret = OH\_CryptoEccSignatureSpec\_Create(NULL, &spec);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoEccSignatureSpec\_Destroy(spec);
        return ret;
    }
    ret = OH\_CryptoEccSignatureSpec\_SetRAndS(spec, &r, &s);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoEccSignatureSpec\_Destroy(spec);
        return ret;
    }
    Crypto\_DataBlob sig = {0};
    ret = OH\_CryptoEccSignatureSpec\_Encode(spec, &sig);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoEccSignatureSpec\_Destroy(spec);
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&sig);
    OH\_CryptoEccSignatureSpec\_Destroy(spec);
    spec = NULL;
    return CRYPTO\_SUCCESS;

}

**Converting DER Ciphertext to the R and S Parameters**

1.  Call [OH\_CryptoEccSignatureSpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_create) to pass the signature data and create a [OH\_CryptoEccSignatureSpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptosignatureapi-oh-cryptoeccsignaturespec) object to obtain the converted data.
    
2.  Call [OH\_CryptoEccSignatureSpec\_GetRAndS](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_getrands) to obtain the converted **R** and **S** parameters.
    
3.  Call [OH\_CryptoEccSignatureSpec\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoeccsignaturespec_destroy) to free the memory.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"
#include "CryptoArchitectureKit/crypto\_signature.h"

static OH\_Crypto\_ErrCode doSm2GetRS() {
    uint8\_t signText\[\] = {
        0x30, 0x45, 0x02, 0x21, 0x00, 0xab, 0xf8, 0xe2, 0x96, 0x7d, 0x5b, 0x28, 0xfb, 0x9a, 0xbd, 0x05, 0xa6,
        0x81, 0xd6, 0xb1, 0x55, 0x69, 0x22, 0x25, 0xd2, 0xa3, 0x5d, 0xa8, 0xc0, 0x96, 0xe0, 0x1d, 0x38, 0x74,
        0xa0, 0xc9, 0x4f, 0x02, 0x20, 0x20, 0x27, 0x04, 0x7a, 0x31, 0x94, 0xe7, 0x32, 0x61, 0xc3, 0x55, 0xa6,
        0x5e, 0x1e, 0xdd, 0x3d, 0x04, 0x1c, 0x1e, 0x2d, 0x8d, 0x8d, 0x45, 0xca, 0xd9, 0x40, 0xe8, 0x97, 0xcd,
        0x01, 0x18, 0xc5,
    };
    Crypto\_DataBlob signBlob = {
        .data = reinterpret\_cast<uint8\_t \*>(signText),
        .len = sizeof(signText)};

    OH\_CryptoEccSignatureSpec \*eccSignSpec = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoEccSignatureSpec\_Create(&signBlob, &eccSignSpec);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }

    Crypto\_DataBlob r = {.data = nullptr, .len = 0};
    Crypto\_DataBlob s = {.data = nullptr, .len = 0};
    ret = OH\_CryptoEccSignatureSpec\_GetRAndS(eccSignSpec, &r, &s);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoEccSignatureSpec\_Destroy(eccSignSpec);
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&r);
    OH\_Crypto\_FreeDataBlob(&s);
    OH\_CryptoEccSignatureSpec\_Destroy(eccSignSpec);
    return CRYPTO\_SUCCESS;
}
