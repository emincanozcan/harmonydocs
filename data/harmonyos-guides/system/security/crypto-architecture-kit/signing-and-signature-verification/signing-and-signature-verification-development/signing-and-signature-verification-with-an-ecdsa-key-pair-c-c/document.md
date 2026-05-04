# Signing and Signature Verification with an ECDSA Key Pair (C/C++)

For details about the algorithm specifications, see [ECDSA](../../signing-and-signature-verification-overview-and-algorithm-specifications/document.md#ecdsa).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### Signing Data

1.  Call [OH\_CryptoSign\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_create) with the string parameter **'RSA2048|PSS|SHA256|MGF1\_SHA256'** to create a **Sign** instance. As indicated by the string parameter, the asymmetric key type is **RSA2048**, the padding mode is **PSS**, the MD algorithm is **SHA256**, and mask algorithm is **MGF1\_SHA256**.
    
2.  Call [OH\_CryptoSign\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_init) to initialize the **Sign** instance using [OH\_CryptoPrivKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-cryptoasymkeyapi-oh-cryptoprivkey).
    
3.  Call [OH\_CryptoSign\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_update) to pass in the data to be signed. Currently, the amount of data to be passed in by a single **OH\_CryptoVerify\_Update** is not limited. You can determine how to pass in data based on the data volume. If a small amount of data is to be verified, you can directly call **OH\_CryptoSign\_Final** after **OH\_CryptoVerify\_Init()**.
    
4.  Call [OH\_CryptoSign\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_final) to sign the data.
    
5.  Call [OH\_CryptoSign\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_destroy) to free the memory.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_signature.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"

static OH\_Crypto\_ErrCode doTestRsaPssSignSeg() {
   OH\_CryptoAsymKeyGenerator \*keyCtx = nullptr;
   OH\_CryptoKeyPair \*keyPair = nullptr;
   OH\_CryptoSign \*sign = nullptr;
   Crypto\_DataBlob signData = {.data = nullptr, .len = 0};

   uint8\_t plainText\[\] = {
      0xe4, 0x2b, 0xcc, 0x08, 0x11, 0x79, 0x16, 0x1b, 0x35, 0x7f, 0xb3, 0xaf, 0x40, 0x3b, 0x3f, 0x7c
   }; // Data to be signed, for reference only.
   Crypto\_DataBlob msgBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(plainText),
      .len = sizeof(plainText)
   };

   OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeyGenerator\_Create((const char \*)"ECC256", &keyCtx);
   if (ret != CRYPTO\_SUCCESS) {
      return ret;
   }
   ret = OH\_CryptoAsymKeyGenerator\_Generate(keyCtx, &keyPair);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return ret;
   }

   OH\_CryptoPrivKey \*privKey = OH\_CryptoKeyPair\_GetPrivKey(keyPair);
   ret = OH\_CryptoSign\_Create((const char \*)"ECC256|SHA256", &sign);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      OH\_CryptoKeyPair\_Destroy(keyPair);
      return ret;
   }

   ret = OH\_CryptoSign\_Init(sign, privKey);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoSign\_Destroy(sign);
      OH\_CryptoKeyPair\_Destroy(keyPair);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return ret;
   }
   ret = OH\_CryptoSign\_Update(sign, &msgBlob);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoSign\_Destroy(sign);
      OH\_CryptoKeyPair\_Destroy(keyPair);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return ret;
   }
   ret = OH\_CryptoSign\_Final(sign, nullptr, &signData);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoSign\_Destroy(sign);
      OH\_CryptoKeyPair\_Destroy(keyPair);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return ret;
   }

   OH\_CryptoSign\_Destroy(sign);
   OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
   OH\_CryptoKeyPair\_Destroy(keyPair);
   return CRYPTO\_SUCCESS;
}

#### Verifying the Signature

1.  Call [OH\_CryptoVerify\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_create) with the string parameter **'ECC256|SHA256'** to create a **Verify** instance. The key type is **ECC256**, and MD algorithm is **SHA256**.
    
2.  Call [OH\_CryptoVerify\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_init) to initialize the **Verify** instance by using the public key (**OH\_CryptoPubKey**).
    
3.  Call [OH\_CryptoVerify\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_update) to pass in the data to be verified. Currently, the amount of data to be passed in by a single **OH\_CryptoVerify\_Update** is not limited. You can determine how to pass in data based on the data volume. If a small amount of data is to be verified, you can call **OH\_CryptoVerify\_Final** immediately after **OH\_CryptoVerify\_Init()**.
    
4.  Call [OH\_CryptoVerify\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_final) to verify the signature.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_signature.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"

static bool doTestEcdsaSignature()
{
   OH\_CryptoAsymKeyGenerator \*keyCtx = nullptr;
   OH\_CryptoKeyPair \*keyPair = nullptr;
   OH\_CryptoVerify \*verify = nullptr;

   uint8\_t plainText\[\] = {
      0xe4, 0x2b, 0xcc, 0x08, 0x11, 0x79, 0x16, 0x1b, 0x35, 0x7f, 0xb3, 0xaf, 0x40, 0x3b, 0x3f, 0x7c
   }; // Data to be verified, for reference only.
   Crypto\_DataBlob msgBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(plainText),
      .len = sizeof(plainText)
   };

   uint8\_t pubKeyText\[\] = {
      0x30, 0x39, 0x30, 0x13, 0x06, 0x07, 0x2a, 0x86, 0x48, 0xce, 0x3d, 0x02, 0x01, 0x06, 0x08, 0x2a,
      0x86, 0x48, 0xce, 0x3d, 0x03, 0x01, 0x07, 0x03, 0x22, 0x00, 0x03, 0x4d, 0xe4, 0xbb, 0x11, 0x10,
      0x1a, 0xd2, 0x05, 0x74, 0xf1, 0x0b, 0xb4, 0x75, 0x57, 0xf4, 0x3e, 0x55, 0x14, 0x17, 0x05, 0x4a,
      0xb2, 0xfb, 0x8c, 0x84, 0x64, 0x38, 0x02, 0xa0, 0x2a, 0xa6, 0xf0
   }; // Public key in DER format, for reference only.

   Crypto\_DataBlob keyBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(pubKeyText),
      .len = sizeof(pubKeyText)
   };

   uint8\_t signText\[\] = {
      0x30, 0x44, 0x02, 0x20, 0x21, 0x89, 0x99, 0xb1, 0x56, 0x4e, 0x3a, 0x2c, 0x16, 0x08, 0xb5, 0x8a,
      0x06, 0x6f, 0x67, 0x47, 0x1b, 0x04, 0x18, 0x7d, 0x53, 0x2d, 0xba, 0x00, 0x38, 0xd9, 0xe3, 0xe7,
      0x8c, 0xcf, 0x76, 0x83, 0x02, 0x20, 0x13, 0x54, 0x84, 0x9d, 0x73, 0x40, 0xc3, 0x92, 0x66, 0xdc,
      0x3e, 0xc9, 0xf1, 0x4c, 0x33, 0x84, 0x2a, 0x76, 0xaf, 0xc6, 0x61, 0x84, 0x5c, 0xae, 0x4b, 0x0d,
      0x3c, 0xb0, 0xc8, 0x04, 0x89, 0x71
   }; // Signature data, for reference only.

   Crypto\_DataBlob signBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(signText),
      .len = sizeof(signText)
   };
   
   OH\_Crypto\_ErrCode ret = CRYPTO\_SUCCESS;

   ret = OH\_CryptoAsymKeyGenerator\_Create((const char \*)"ECC256", &keyCtx);
   if (ret != CRYPTO\_SUCCESS) {
      return false;
   }
   ret = OH\_CryptoAsymKeyGenerator\_Convert(keyCtx, CRYPTO\_DER, &keyBlob, nullptr, &keyPair); // Convert the public key in DER format to OH\_CryptoKeyPair.
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }
   OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyPair); // Obtain the public key object.
   // verify
   ret = OH\_CryptoVerify\_Create((const char \*)"ECC256|SHA256", &verify); // Create a Verify instance.
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoVerify\_Destroy(verify);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }
   ret = OH\_CryptoVerify\_Init(verify, pubKey);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoVerify\_Destroy(verify);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }
   bool res = OH\_CryptoVerify\_Final(verify, &msgBlob, &signBlob);
   if (res != true) {
      OH\_CryptoVerify\_Destroy(verify);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }

   OH\_CryptoVerify\_Destroy(verify);
   OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
   OH\_CryptoKeyPair\_Destroy(keyPair);
   return res;
}
