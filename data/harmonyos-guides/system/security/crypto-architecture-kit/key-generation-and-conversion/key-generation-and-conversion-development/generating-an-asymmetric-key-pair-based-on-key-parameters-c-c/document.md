# Generating an Asymmetric Key Pair Based on Key Parameters (C/C++)

This topic walks you through on how to generate an RSA, an ECC, and an SM2 asymmetric key pair (**KeyPair**) based on the specified key parameters and obtain the key parameter properties.

The **KeyPair** object created can be used for subsequent operations, such as encryption and decryption. The obtained key parameter properties can be used for key storage and transfer.

#### Generating an RSA Key Pair Based on Key Parameters

For details about the algorithm specifications, see [RSA](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa).

1.  Call [OH\_CryptoAsymKeySpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_create) to set the algorithm name to **RSA** and the key parameter type to **CRYPTO\_ASYM\_KEY\_KEY\_PAIR\_SPEC** to create a parameter object (**keySpec**).
    
2.  Specify the RSA key pair data (**pk**, **sk**, and **n**) of the uint8\_t type and encapsulate them into [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob).
    
3.  Call [OH\_CryptoAsymKeySpec\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_setparam) to set the parameter types to **CRYPTO\_RSA\_E\_DATABLOB (pk)**, **CRYPTO\_RSA\_D\_DATABLOB (sk)**, and **CRYPTO\_RSA\_N\_DATABLOB (n)** respectively, and pass the encapsulated [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) in sequence to set the parameter object (**keySpec**).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/BWzgtf00TPyB0aOJ0ZqfLA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062000Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E8D753444C76BA9D12F915C6E9CCBC0EA15A1C53C4AF7878E233821A4391D87E)
    
    The values of **pk**, **sk**, and **n** must be positive numbers entered in big-endian mode.
    
4.  Call [OH\_CryptoAsymKeyGeneratorWithSpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygeneratorwithspec_create) to pass the parameter object (**keySpec**) and create an asymmetric key generator (**generatorSpec**).
    
5.  Call [OH\_CryptoAsymKeyGeneratorWithSpec\_GenKeyPair](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygeneratorwithspec_genkeypair) to generate an RSA key pair (**keyPair**).
    
6.  Pass the private key and public key in the key pair, and call [OH\_CryptoPrivKey\_GetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoprivkey_getparam) and [OH\_CryptoPubKey\_GetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_getparam) to obtain the key parameters of the private key and public key in the RSA algorithm.
    

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <string>

static OH\_Crypto\_ErrCode GetRsaKeyParams(OH\_CryptoKeyPair \*keyCtx, Crypto\_DataBlob \*pubKeyData,
                                         Crypto\_DataBlob \*dataN)
{
    OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyCtx);
    if (pubKey == nullptr) {
        return CRYPTO\_OPERTION\_ERROR;
    }
    OH\_Crypto\_ErrCode ret = OH\_CryptoPubKey\_GetParam(pubKey, CRYPTO\_RSA\_E\_DATABLOB, pubKeyData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    return OH\_CryptoPubKey\_GetParam(pubKey, CRYPTO\_RSA\_N\_DATABLOB, dataN);
}

static void FreeRsaKeyParams(Crypto\_DataBlob \*pubKeyData, Crypto\_DataBlob \*dataN)
{
    OH\_Crypto\_FreeDataBlob(pubKeyData);
    OH\_Crypto\_FreeDataBlob(dataN);
}

size\_t ConvertHex(uint8\_t\* dest, size\_t count, const char\* src)
{
    size\_t i;
    int value;

    for (i = 0; i < count && sscanf(src + i \* 2, "%2x", &value) == 1; i++) {
        dest\[i\] = value;
    }
    return i;
}

static OH\_Crypto\_ErrCode doTestRsaGenKeyPairBySpec()
{
    std::string nStr = "9260d0750ae117eee55c3f3deaba74917521a262ee76007cdf8a56755ad73a1598a1408410a01434c3f5bc54a88b57fa19fc4328daea0750a4c44e88cff3b2382621b80f670464433e4336e6d003e8cd65bff211da144b88291c2259a00a72b711c116ef7686e8fee34e4d933c868187bdc26f7be071493c86f7a5941c3510806ad67b0f94d88f5cf5c02a092821d8626e8932b65c5bd8c92049c210932b7afa7ac59c0e886ae5c1edb00d8ce2c57633db26bd6639bff73cee82be9275c402b4cf2a4388da8cf8c64eefe1c5a0f5ab8057c39fa5c0589c3e253f0960332300f94bea44877b588e1edbde97cf2360727a09b775262d7ee552b3319b9266f05a25";
    std::string eStr = "010001";
    uint8\_t n\[1024\] = {};
    uint8\_t e\[20\] = {};
    size\_t nLen = ConvertHex(n, nStr.size() / 2, nStr.c\_str());
    size\_t eLen = ConvertHex(e, eStr.size() / 2, eStr.c\_str());
    Crypto\_DataBlob nData = {.data = n, .len = nLen};
    Crypto\_DataBlob eData = {.data = e, .len = eLen};

    OH\_CryptoAsymKeySpec \*keySpec = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeySpec\_Create("RSA", CRYPTO\_ASYM\_KEY\_PUBLIC\_KEY\_SPEC, &keySpec);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_RSA\_E\_DATABLOB, &eData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_RSA\_N\_DATABLOB, &nData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }

    OH\_CryptoAsymKeyGeneratorWithSpec \*generatorSpec = nullptr;
    ret = OH\_CryptoAsymKeyGeneratorWithSpec\_Create(keySpec, &generatorSpec);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    OH\_CryptoKeyPair \*keyPair = nullptr;
    ret = OH\_CryptoAsymKeyGeneratorWithSpec\_GenKeyPair(generatorSpec, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }

    Crypto\_DataBlob dataE = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataN = {.data = nullptr, .len = 0};
    ret = GetRsaKeyParams(keyPair, &dataE, &dataN);
    if (ret != CRYPTO\_SUCCESS) {
        FreeRsaKeyParams(&dataE, &dataN);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    FreeRsaKeyParams(&dataE, &dataN);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
    OH\_CryptoAsymKeySpec\_Destroy(keySpec);
    return ret;
}

#### Generating an ECC Key Pair Based on Key Parameters

For details about the algorithm specifications, see [ECC](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#ecc).

1.  Call [OH\_CryptoAsymKeySpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_create) to set the algorithm name to **ECC** and the key parameter type to **CRYPTO\_ASYM\_KEY\_COMMON\_PARAMS\_SPEC** to create a parameter object (**keySpec**).
    
2.  Specify the common parameters (**p**, **a**, **b**, **gx**, **gy**, **n**, and **h**) contained in the ECC public and private keys of the uint8\_t type and encapsulate them into [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob).
    
3.  Call [OH\_CryptoAsymKeySpec\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_setparam) to set the parameter types to **CRYPTO\_ECC\_FP\_P\_DATABLOB (p)**, **CRYPTO\_ECC\_A\_DATABLOB (a)**, **CRYPTO\_ECC\_B\_DATABLOB (b)**, **CRYPTO\_ECC\_G\_X\_DATABLOB (gx)**, **CRYPTO\_ECC\_G\_Y\_DATABLOB (gy)**, **CRYPTO\_ECC\_N\_DATABLOB (n)**, and **CRYPTO\_ECC\_H\_INT (h)**, respectively, and pass the encapsulated [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) in sequence to the parameter object (**keySpec**).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/G6Wo-TwsR-yWvBoT1bZnDw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062000Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1404CE9079CDFD9A906E2DC8D6ED0DC8C66810B9F46D629E63EBFFC2F8D49FBE)
    
    **p**, **a**, **b**, **gx**, **gy**, **n**, and **h** must be positive numbers entered in big-endian mode.
    
4.  Call [OH\_CryptoAsymKeyGeneratorWithSpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygeneratorwithspec_create) to pass the parameter object (**keySpec**) and create an asymmetric key generator (**generatorSpec**).
    
5.  Call [OH\_CryptoAsymKeyGeneratorWithSpec\_GenKeyPair](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygeneratorwithspec_genkeypair) to generate an ECC key pair (**keyPair**).
    
6.  Pass the private key and public key in the key pair, and call [OH\_CryptoPrivKey\_GetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoprivkey_getparam) and [OH\_CryptoPubKey\_GetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_getparam) to obtain the key parameters of the private key and public key in the ECC algorithm.
    

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <string>

static OH\_Crypto\_ErrCode GetEccKeyParams(OH\_CryptoKeyPair \*keyCtx, Crypto\_DataBlob \*pubKeyXData,
                                         Crypto\_DataBlob \*pubKeyYData, Crypto\_DataBlob \*privKeyData)
{
    OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyCtx);
    if (pubKey == nullptr) {
        return CRYPTO\_OPERTION\_ERROR;
    }
    OH\_Crypto\_ErrCode ret = OH\_CryptoPubKey\_GetParam(pubKey, CRYPTO\_ECC\_PK\_X\_DATABLOB, pubKeyXData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPubKey\_GetParam(pubKey, CRYPTO\_ECC\_PK\_Y\_DATABLOB, pubKeyYData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }

    OH\_CryptoPrivKey \*privKey = OH\_CryptoKeyPair\_GetPrivKey(keyCtx);
    if (privKey == nullptr) {
        return CRYPTO\_OPERTION\_ERROR;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_SK\_DATABLOB, privKeyData);
    return ret;
}

static void FreeEccKeyParams(Crypto\_DataBlob \*pubKeyXData, Crypto\_DataBlob \*pubKeyYData, Crypto\_DataBlob \*privKeyData)
{
    OH\_Crypto\_FreeDataBlob(pubKeyXData);
    OH\_Crypto\_FreeDataBlob(pubKeyYData);
    OH\_Crypto\_FreeDataBlob(privKeyData);
}

static OH\_Crypto\_ErrCode GetEccCommonParams(OH\_CryptoKeyPair \*keyCtx, Crypto\_DataBlob \*pData,
                                         Crypto\_DataBlob \*aData, Crypto\_DataBlob \*bData, Crypto\_DataBlob \*gxData,
                                         Crypto\_DataBlob \*gyData, Crypto\_DataBlob \*nData, Crypto\_DataBlob \*hData)
{
    OH\_CryptoPrivKey \*privKey = OH\_CryptoKeyPair\_GetPrivKey(keyCtx);
    if (privKey == nullptr) {
        return CRYPTO\_OPERTION\_ERROR;
    }
    OH\_Crypto\_ErrCode ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_FP\_P\_DATABLOB, pData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_A\_DATABLOB, aData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_B\_DATABLOB, bData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_G\_X\_DATABLOB, gxData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_G\_Y\_DATABLOB, gyData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_N\_DATABLOB, nData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_H\_INT, hData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    return ret;
}

static void FreeEccCommonParams(Crypto\_DataBlob \*pData, Crypto\_DataBlob \*aData, Crypto\_DataBlob \*bData,
                                Crypto\_DataBlob \*gxData, Crypto\_DataBlob \*gyData, Crypto\_DataBlob \*nData,
                                Crypto\_DataBlob \*hData)
{
    OH\_Crypto\_FreeDataBlob(pData);
    OH\_Crypto\_FreeDataBlob(aData);
    OH\_Crypto\_FreeDataBlob(bData);
    OH\_Crypto\_FreeDataBlob(gxData);
    OH\_Crypto\_FreeDataBlob(gyData);
    OH\_Crypto\_FreeDataBlob(nData);
    OH\_Crypto\_FreeDataBlob(hData);
}

size\_t ConvertHex(uint8\_t\* dest, size\_t count, const char\* src)
{
    size\_t i;
    int value;

    for (i = 0; i < count && sscanf(src + i \* 2, "%2x", &value) == 1; i++) {
        dest\[i\] = value;
    }
    return i;
}

static OH\_Crypto\_ErrCode doTestEccGenKeyPairBySpec()
{
    std::string pStr = "ffffffffffffffffffffffffffffffff000000000000000000000001";
    std::string gxStr = "b70e0cbd6bb4bf7f321390b94a03c1d356c21122343280d6115c1d21";
    std::string gyStr = "bd376388b5f723fb4c22dfe6cd4375a05a07476444d5819985007e34";
    std::string aStr = "fffffffffffffffffffffffffffffffefffffffffffffffffffffffe";
    std::string bStr = "b4050a850c04b3abf54132565044b0b7d7bfd8ba270b39432355ffb4";
    std::string nStr = "ffffffffffffffffffffffffffff16a2e0b8f03e13dd29455c5c2a3d";
    uint8\_t p\[256\] = {};
    uint8\_t gx\[256\] = {};
    uint8\_t gy\[256\] = {};
    uint8\_t a\[256\] = {};
    uint8\_t b\[256\] = {};
    uint8\_t n\[256\] = {};
    uint8\_t h\[\] = {0x00, 0x00, 0x00, 0x01}; // Digit 1 in big-endian mode
    size\_t pLen = ConvertHex(p, pStr.size() / 2, pStr.c\_str());
    size\_t gxLen = ConvertHex(gx, gxStr.size() / 2, gxStr.c\_str());
    size\_t gyLen = ConvertHex(gy, gyStr.size() / 2, gyStr.c\_str());
    size\_t aLen = ConvertHex(a, aStr.size() / 2, aStr.c\_str());
    size\_t bLen = ConvertHex(b, bStr.size() / 2, bStr.c\_str());
    size\_t nLen = ConvertHex(n, nStr.size() / 2, nStr.c\_str());
    Crypto\_DataBlob pData = {.data = p, .len = pLen};
    Crypto\_DataBlob aData = {.data = a, .len = aLen};
    Crypto\_DataBlob bData = {.data = b, .len = bLen};
    Crypto\_DataBlob gxData = {.data = gx, .len = gxLen};
    Crypto\_DataBlob gyData = {.data = gy, .len = gyLen};
    Crypto\_DataBlob nData = {.data = n, .len = nLen};
    Crypto\_DataBlob hData = {.data = h, .len = sizeof(h)};

    OH\_CryptoAsymKeySpec \*keySpec = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeySpec\_Create("ECC", CRYPTO\_ASYM\_KEY\_COMMON\_PARAMS\_SPEC, &keySpec);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_FP\_P\_DATABLOB, &pData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_A\_DATABLOB, &aData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_B\_DATABLOB, &bData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_G\_X\_DATABLOB, &gxData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_G\_Y\_DATABLOB, &gyData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_N\_DATABLOB, &nData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_H\_INT, &hData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }

    OH\_CryptoAsymKeyGeneratorWithSpec \*generatorSpec = nullptr;
    ret = OH\_CryptoAsymKeyGeneratorWithSpec\_Create(keySpec, &generatorSpec);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    OH\_CryptoKeyPair \*keyPair = nullptr;
    ret = OH\_CryptoAsymKeyGeneratorWithSpec\_GenKeyPair(generatorSpec, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }

    Crypto\_DataBlob dataPkX = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataPkY = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataSk = {.data = nullptr, .len = 0};
    ret = GetEccKeyParams(keyPair, &dataPkX, &dataPkY, &dataSk);
    if (ret != CRYPTO\_SUCCESS) {
        FreeEccKeyParams(&dataPkX, &dataPkY, &dataSk);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        return ret;
    }
    FreeEccKeyParams(&dataPkX, &dataPkY, &dataSk);
    Crypto\_DataBlob dataP = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataA = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataB = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataGx = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataGy = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataN = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataH = {.data = nullptr, .len = 0};
    ret = GetEccCommonParams(keyPair, &dataP, &dataA, &dataB, &dataGx, &dataGy, &dataN, &dataH);
    if (ret != CRYPTO\_SUCCESS) {
        FreeEccCommonParams(&dataP, &dataA, &dataB, &dataGx, &dataGy, &dataN, &dataH);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        return ret;
    }
    FreeEccCommonParams(&dataP, &dataA, &dataB, &dataGx, &dataGy, &dataN, &dataH);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_CryptoAsymKeySpec\_Destroy(keySpec);
    OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
    return ret;
}

#### Generating an SM2 Key Pair Based on the Elliptic Curve Name

For details about the algorithm specifications, see [SM2](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#sm2).

1.  Call [OH\_CryptoAsymKeySpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_create) to set the algorithm name to **SM2** and the key parameter type to **CRYPTO\_ASYM\_KEY\_KEY\_PAIR\_SPEC** to create a key parameter object (**keySpec**).
    
2.  Call [OH\_CryptoAsymKeySpec\_GenEcCommonParamsSpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_geneccommonparamsspec) to generate an SM2 common parameter object (**sm2CommonSpec**) with the curve name set to **NID\_sm2**.
    
3.  Call [OH\_CryptoAsymKeySpec\_SetCommonParamsSpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_setcommonparamsspec) to set the generated **sm2CommonSpec** to the key parameter object (**keySpec**).
    
4.  Specify the SM2 key pair data (**pkx**, **pky**, and **sk**) of the uint8\_t type and encapsulate them into [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob).
    
5.  Call [OH\_CryptoAsymKeySpec\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeyspec_setparam) to set the parameter types to **CRYPTO\_ECC\_PK\_X\_DATABLOB (pkx)**, **CRYPTO\_ECC\_PK\_Y\_DATABLOB (pky)**, and **CRYPTO\_ECC\_SK\_DATABLOB (sk)** respectively, and pass the encapsulated [Crypto\_DataBlob](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptocommonapi-crypto-datablob) in sequence to set the parameter object (**keySpec**).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/XFdIH4UKQu-ZFCyq7X6Xzw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062000Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=32784298E4642E8922F04BF8D9D21CDE4D94A4BE2A581C42D7DAEB41EC223D31)
    
    The values of **pkx**, **pky**, and **sk** must be positive numbers entered in big-endian mode.
    
6.  Call [OH\_CryptoAsymKeyGeneratorWithSpec\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygeneratorwithspec_create) to pass the parameter object (**keySpec**) and create an asymmetric key generator (**generatorSpec**).
    
7.  Call [OH\_CryptoAsymKeyGeneratorWithSpec\_GenKeyPair](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygeneratorwithspec_genkeypair) to generate an SM2 key pair (**keyPair**).
    
8.  Pass the private key and public key in the key pair, and call [OH\_CryptoPrivKey\_GetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoprivkey_getparam) and [OH\_CryptoPubKey\_GetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_getparam) to obtain the key parameters of the private key and public key in the SM2 algorithm.
    

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <string>

static OH\_Crypto\_ErrCode GetEccKeyParams(OH\_CryptoKeyPair \*keyCtx, Crypto\_DataBlob \*pubKeyXData,
                                         Crypto\_DataBlob \*pubKeyYData, Crypto\_DataBlob \*privKeyData)
{
    OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyCtx);
    if (pubKey == nullptr) {
        return CRYPTO\_OPERTION\_ERROR;
    }
    OH\_Crypto\_ErrCode ret = OH\_CryptoPubKey\_GetParam(pubKey, CRYPTO\_ECC\_PK\_X\_DATABLOB, pubKeyXData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    ret = OH\_CryptoPubKey\_GetParam(pubKey, CRYPTO\_ECC\_PK\_Y\_DATABLOB, pubKeyYData);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }

    OH\_CryptoPrivKey \*privKey = OH\_CryptoKeyPair\_GetPrivKey(keyCtx);
    if (privKey == nullptr) {
        return CRYPTO\_OPERTION\_ERROR;
    }
    ret = OH\_CryptoPrivKey\_GetParam(privKey, CRYPTO\_ECC\_SK\_DATABLOB, privKeyData);
    return ret;
}

static void FreeEccKeyParams(Crypto\_DataBlob \*pubKeyXData, Crypto\_DataBlob \*pubKeyYData, Crypto\_DataBlob \*privKeyData)
{
    OH\_Crypto\_FreeDataBlob(pubKeyXData);
    OH\_Crypto\_FreeDataBlob(pubKeyYData);
    OH\_Crypto\_FreeDataBlob(privKeyData);
}

size\_t ConvertHex(uint8\_t\* dest, size\_t count, const char\* src)
{
    size\_t i;
    int value;

    for (i = 0; i < count && sscanf(src + i \* 2, "%2x", &value) == 1; i++) {
        dest\[i\] = value;
    }
    return i;
}

static OH\_Crypto\_ErrCode doTestSm2GenKeyPairBySpec()
{
    std::string pkXStr = "67F3B850BDC0BA5D3A29D8A0883C4B17612AB84F87F18E28F77D824A115C02C4";
    std::string pkYStr = "D48966CE754BBBEDD6501A1385E1B205C186E926ADED44287145E8897D4B2071";
    std::string skStr = "6330B599ECD23ABDC74B9A5B7B5E00E553005F72743101C5FAB83AEB579B7074";
    uint8\_t pkX\[256\] = {};
    uint8\_t pkY\[256\] = {};
    uint8\_t sk\[256\] = {};
    size\_t pkXLen = ConvertHex(pkX, pkXStr.size() / 2, pkXStr.c\_str());
    size\_t pkYLen = ConvertHex(pkY, pkYStr.size() / 2, pkYStr.c\_str());
    size\_t skLen = ConvertHex(sk, skStr.size() / 2, skStr.c\_str());
    Crypto\_DataBlob pkXData = {.data = pkX, .len = pkXLen};
    Crypto\_DataBlob pkYData = {.data = pkY, .len = pkYLen};
    Crypto\_DataBlob skData = {.data = sk, .len = skLen};

    OH\_CryptoAsymKeySpec \*keySpec = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeySpec\_Create("SM2", CRYPTO\_ASYM\_KEY\_KEY\_PAIR\_SPEC, &keySpec);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_CryptoAsymKeySpec \*sm2CommonSpec = nullptr;
    ret = OH\_CryptoAsymKeySpec\_GenEcCommonParamsSpec("NID\_sm2", &sm2CommonSpec);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetCommonParamsSpec(keySpec, sm2CommonSpec);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_PK\_X\_DATABLOB, &pkXData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_PK\_Y\_DATABLOB, &pkYData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    ret = OH\_CryptoAsymKeySpec\_SetParam(keySpec, CRYPTO\_ECC\_SK\_DATABLOB, &skData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }

    OH\_CryptoAsymKeyGeneratorWithSpec \*generatorSpec = nullptr;
    ret = OH\_CryptoAsymKeyGeneratorWithSpec\_Create(keySpec, &generatorSpec);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    OH\_CryptoKeyPair \*keyPair = nullptr;
    ret = OH\_CryptoAsymKeyGeneratorWithSpec\_GenKeyPair(generatorSpec, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }

    Crypto\_DataBlob dataPkX = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataPkY = {.data = nullptr, .len = 0};
    Crypto\_DataBlob dataSk = {.data = nullptr, .len = 0};
    ret = GetEccKeyParams(keyPair, &dataPkX, &dataPkY, &dataSk);
    if (ret != CRYPTO\_SUCCESS) {
        FreeEccKeyParams(&dataPkX, &dataPkY, &dataSk);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
        OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
        OH\_CryptoAsymKeySpec\_Destroy(keySpec);
        return ret;
    }
    FreeEccKeyParams(&dataPkX, &dataPkY, &dataSk);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_CryptoAsymKeyGeneratorWithSpec\_Destroy(generatorSpec);
    OH\_CryptoAsymKeySpec\_Destroy(sm2CommonSpec);
    OH\_CryptoAsymKeySpec\_Destroy(keySpec);
    return ret;
}
