# Encoding and Decoding with an RSA Private Key (C/C++)

**Encoding**

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) and [OH\_CryptoAsymKeyGenerator\_Generate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_generate) to generate an asymmetric key pair (**keyPair**) of the RSA2048 type with two prime numbers. The **keyPair** object includes a public key (**PubKey**) and a private key (**PriKey**).
    
    For details about how to generate an RSA asymmetric key pair, see the following example. To learn more, see [RSA](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa) and [Randomly Generating an Asymmetric Key Pair (C/C++)](../randomly-generating-an-asymmetric-key-pair-c-c/document.md). There may be differences between the input parameters in the reference documents and those in the following example.
    
2.  Call [OH\_CryptoPrivKeyEncodingParams\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoprivkeyencodingparams_create) to create a parameter object (**params**), and call [OH\_CryptoPrivKeyEncodingParams\_SetParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoprivkeyencodingparams_setparam) to set the encryption algorithm and password.
    
3.  Call [OH\_CryptoPrivKey\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoprivkey_encode) and pass **CRYPTO\_PEM/CRYPTO\_DER**, **PKCS1/PKCS8**, and the parameter object (**params**) to generate the encoded private key string.
    

**Decoding**

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) to generate an RSA asymmetric key generator (**keyGen**).
    
    For details about how to generate an RSA asymmetric key pair, see the following example and [RSA](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa).
    
2.  Call \[OH\_CryptoAsymKeyGenerator\_SetPassword\] to pass the encoded private key string and encoding password.
    
3.  Call \[OH\_CryptoAsymKeyGenerator\_Convert\] and pass the **CRYPTO\_PEM** parameter and the encoded private key string. The RSA key pair is returned.
    

-   Encoding example:

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"

static OH\_Crypto\_ErrCode doTestPriKeyPkcs1Encoded()
{
    OH\_CryptoAsymKeyGenerator \*keyGen = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeyGenerator\_Create("RSA2048", &keyGen);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }
    OH\_CryptoKeyPair \*keyPair = nullptr;
    ret = OH\_CryptoAsymKeyGenerator\_Generate(keyGen, &keyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    OH\_CryptoPrivKey \*privKey = OH\_CryptoKeyPair\_GetPrivKey(keyPair);
    if (privKey == nullptr) {
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return CRYPTO\_OPERTION\_ERROR;
    }
    OH\_CryptoPrivKeyEncodingParams \*params = nullptr;
    ret = OH\_CryptoPrivKeyEncodingParams\_Create(&params);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    Crypto\_DataBlob password = {(uint8\_t \*)"1234567890", 10};
    Crypto\_DataBlob cipher = {(uint8\_t \*)"AES-128-CBC", 11};
    ret = OH\_CryptoPrivKeyEncodingParams\_SetParam(params, CRYPTO\_PRIVATE\_KEY\_ENCODING\_PASSWORD\_STR, &password);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoPrivKeyEncodingParams\_Destroy(params);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }
    ret = OH\_CryptoPrivKeyEncodingParams\_SetParam(params, CRYPTO\_PRIVATE\_KEY\_ENCODING\_SYMMETRIC\_CIPHER\_STR, &cipher);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoPrivKeyEncodingParams\_Destroy(params);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }

    Crypto\_DataBlob pemData = {0};
    ret = OH\_CryptoPrivKey\_Encode(privKey, CRYPTO\_PEM, "PKCS1", params, &pemData);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoPrivKeyEncodingParams\_Destroy(params);
        OH\_CryptoKeyPair\_Destroy(keyPair);
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }
    OH\_Crypto\_FreeDataBlob(&pemData);
    OH\_CryptoPrivKeyEncodingParams\_Destroy(params);
    OH\_CryptoKeyPair\_Destroy(keyPair);
    OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
    return ret;
}

-   Decoding example:

#include "CryptoArchitectureKit/crypto\_architecture\_kit.h"
#include <string>

static OH\_Crypto\_ErrCode doTestConvertPemKeyByPromise()
{
    std::string priKeyPkcs1EncodingStr = "-----BEGIN RSA PRIVATE KEY-----\\n"
                                         "Proc-Type: 4,ENCRYPTED\\n"
                                         "DEK-Info: AES-128-CBC,815A066131BF05CF87CE610A59CC69AE\\n\\n"
                                         "7Jd0vmOmYGFZ2yRY8fqRl3+6rQlFtNcMILvcb5KWHDSrxA0ULmJE7CW0DSRikHoA\\n"
                                         "t0KgafhYXeQXh0dRy9lvVRAFSLHCLJVjchx90V7ZSivBFEq7+iTozVp4AlbgYsJP\\n"
                                         "vx/1sfZD2WAcyMJ7IDmJyft7xnpVSXsyWGTT4f3eaHJIh1dqjwrso7ucAW0FK6rp\\n"
                                         "/TONyOoXNfXtRbVtxNyCWBxt4HCSclDZFvS9y8fz9ZwmCUV7jei/YdzyQI2wnE13\\n"
                                         "W8cKlpzRFL6BWi8XPrUtAw5MWeHBAPUgPWMfcmiaeyi5BJFhQCrHLi+Gj4EEJvp7\\n"
                                         "mP5cbnQAx6+paV5z9m71SKrI/WSc4ixsYYdVmlL/qwAK9YliFfoPl030YJWW6rFf\\n"
                                         "T7J9BUlHGUJ0RB2lURNNLakM+UZRkeE9TByzCzgTxuQtyv5Lwsh2mAk3ia5x0kUO\\n"
                                         "LHg3Eoabhdh+YZA5hHaxnpF7VjspB78E0F9Btq+A41rSJ6zDOdToHey4MJ2nxdey\\n"
                                         "Z3bi81TZ6Fp4IuROrvZ2B/Xl3uNKR7n+AHRKnaAO87ywzyltvjwSh2y3xhJueiRs\\n"
                                         "BiYkyL3/fnocD3pexTdN6h3JgQGgO5GV8zw/NrxA85mw8o9im0HreuFObmNj36T9\\n"
                                         "k5N+R/QIXW83cIQOLaWK1ThYcluytf0tDRiMoKqULiaA6HvDMigExLxuhCtnoF8I\\n"
                                         "iOLN1cPdEVQjzwDHLqXP2DbWW1z9iRepLZlEm1hLRLEmOrTGKezYupVv306SSa6J\\n"
                                         "OA55lAeXMbyjFaYCr54HWrpt4NwNBX1efMUURc+1LcHpzFrBTTLbfjIyq6as49pH\\n"
                                         "-----END RSA PRIVATE KEY-----\\n";

    OH\_CryptoAsymKeyGenerator \*keyGen = nullptr;
    OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeyGenerator\_Create("RSA2048", &keyGen);
    if (ret != CRYPTO\_SUCCESS) {
        return ret;
    }

    OH\_CryptoKeyPair \*dupKeyPair = nullptr;
    Crypto\_DataBlob priKeyPkcs1EncodingData = {};
    priKeyPkcs1EncodingData.data = reinterpret\_cast<uint8\_t \*>(const\_cast<char \*>(priKeyPkcs1EncodingStr.c\_str()));
    priKeyPkcs1EncodingData.len = strlen(priKeyPkcs1EncodingStr.c\_str());
    std::string password = "123456";
    ret = OH\_CryptoAsymKeyGenerator\_SetPassword(keyGen, reinterpret\_cast<const unsigned char \*>(password.c\_str()),
        password.size());
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }
    ret = OH\_CryptoAsymKeyGenerator\_Convert(keyGen, CRYPTO\_PEM, nullptr, &priKeyPkcs1EncodingData, &dupKeyPair);
    if (ret != CRYPTO\_SUCCESS) {
        OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
        return ret;
    }
    OH\_CryptoKeyPair\_Destroy(dupKeyPair);
    OH\_CryptoAsymKeyGenerator\_Destroy(keyGen);
    return ret;
}
