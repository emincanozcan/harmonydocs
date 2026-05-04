# Converting a PEM String into an Asymmetric Key Pair (C/C++)

This topic walks you through on how to convert a string in PEM format into an RSA asymmetric key pair (**OH\_CryptoKeyPair**).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/YjoogrfRSfmoxl62Ftw0vw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062001Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B23A167544646D0FABF24839D71E4DD2DE239B0FFFDE8FBE35E141F94845FBBE)

The **convertPemKey** operation must comply with the following requirements:

-   The public key must comply with X.509 specifications, PKCS#1 specifications, and PEM encoding format.
    
-   The private key must comply with the PKCS#8, PKCS#1 specifications, and the PEM encoding format.
    

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### Converting a String in PEM Format into an RSA Key Pair

For details about the algorithm specifications, see [RSA](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa).

1.  Call [OH\_CryptoAsymKeyGenerator\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_create) with the string parameter **'RSA1024'** to create an asymmetric key generator (**OH\_CryptoAsymKeyGenerator**) object for a 1024-bit RSA key with two primes.
    
    The default number of primes for creating an RSA asymmetric key is **2**. The **PRIMES\_2** parameter is omitted in the string parameter here.
    
2.  Call [OH\_CryptoAsymKeyGenerator\_Convert](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptoasymkeygenerator_convert) to convert the binary data into an asymmetric key pair (**OH\_CryptoKeyPair**).
    
3.  Call [OH\_CryptoPubKey\_Encode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-asym-key-h#oh_cryptopubkey_encode) to convert the public key in the asymmetric key object into the PKCS #1 or X.509 format.
    

-   Example: Convert binary data into an RSA key pair.

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"

static OH\_Crypto\_ErrCode doTestPemDataCovertAsymKey()
{
   OH\_CryptoAsymKeyGenerator \*ctx = nullptr;
   OH\_Crypto\_ErrCode ret;

   ret = OH\_CryptoAsymKeyGenerator\_Create("RSA1024", &ctx);
   if (ret != CRYPTO\_SUCCESS) {
      return ret;
   }

   uint8\_t pubKeyBlobData\[\] = { 48,129,159,48,13,6,9,42,134,72,134,247,13,1,1,1,5,0,3,129,
      141,0,48,129,137,2,129,129,0,235,184,151,247,130,216,140,187,64,124,219,137,140,184,53,
      137,216,105,156,141,137,165,30,80,232,55,96,46,23,237,197,123,121,27,240,190,14,111,237,
      172,67,42,47,164,226,248,211,157,213,194,131,109,181,41,173,217,127,252,121,126,26,130,
      55,4,134,104,73,5,132,91,214,146,232,64,99,87,33,222,155,159,9,59,212,144,46,183,83,89,
      220,189,148,13,176,5,139,156,230,143,16,152,79,36,8,112,40,174,35,83,82,57,137,87,123,
      215,99,199,66,131,150,31,143,56,252,2,73,41,70,159,2,3,1,0,1 };

   OH\_CryptoKeyPair \*dupKeyPair = nullptr;
   Crypto\_DataBlob pubBlob = { .data = pubKeyBlobData, .len = sizeof(pubKeyBlobData) };
   ret = OH\_CryptoAsymKeyGenerator\_Convert(ctx, CRYPTO\_DER, &pubBlob, nullptr, &dupKeyPair);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(ctx);
      return ret;
   }

   OH\_CryptoPubKey \*pubKey1 = OH\_CryptoKeyPair\_GetPubKey(dupKeyPair);
   Crypto\_DataBlob retBlob = { .data = nullptr, .len = 0 };
   ret = OH\_CryptoPubKey\_Encode(pubKey1, CRYPTO\_PEM, "PKCS1", &retBlob);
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
