# Signing and Signature Verification by Segment with an RSA Key Pair (PKCS1 Mode) (C/C++)

For details about the algorithm specifications, see [RSA](../../signing-and-signature-verification-overview-and-algorithm-specifications/document.md#rsa).

#### Adding the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libohcrypto.so)

#### Signing Data

1.  Call [OH\_CryptoSign\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_create) and specify the string parameter **'RSA1024|PKCS1|SHA256'** to create a **Sign** instance for signing.
    
2.  Call [OH\_CryptoSign\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_init) to initialize the **Sign** instance by using the private key (**OH\_CryptoPrivKey**).
    
3.  Call [OH\_CryptoSign\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_update) to pass in the data to be signed. Currently, the amount of data to be passed in by a single **update** is not limited. You can determine how to pass in data based on the data volume. If the data size is small, you can simply call **OH\_CryptoSign\_Final** to pass in the full data.
    
4.  Call [OH\_CryptoSign\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_final) to obtain the signed data.
    
5.  Call [OH\_CryptoSign\_Destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptosign_destroy) to free the memory.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"
#include "CryptoArchitectureKit/crypto\_signature.h"

static OH\_Crypto\_ErrCode doTestRsaSignSeg() {
   OH\_CryptoAsymKeyGenerator \*keyCtx = nullptr;
   OH\_CryptoKeyPair \*keyPair = nullptr;
   OH\_CryptoSign \*sign = nullptr;
   Crypto\_DataBlob signData = {.data = nullptr, .len = 0};

   uint8\_t plainText\[\] = {
      0x43, 0x31, 0x7d, 0xb5, 0x85, 0x2e, 0xd4, 0xef, 0x08, 0x7a, 0x17, 0x96, 0xbc, 0x7c, 0x8f, 0x80,
      0x8c, 0xa7, 0x63, 0x7f, 0x26, 0x89, 0x8f, 0xf0, 0xfa, 0xa7, 0x51, 0xbd, 0x9c, 0x69, 0x17, 0xf3,
      0xd1, 0xb5, 0xc7, 0x12, 0xbf, 0xcf, 0x91, 0x25, 0x82, 0x23, 0x6b, 0xd6, 0x64, 0x52, 0x77, 0x93,
      0x01, 0x9d, 0x70, 0xa3, 0xf4, 0x92, 0x16, 0xec, 0x3f, 0xa7, 0x3c, 0x83, 0x8d, 0x40, 0x41, 0xfc,
   };
   Crypto\_DataBlob msgBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(plainText),
      .len = sizeof(plainText)
   };

   OH\_Crypto\_ErrCode ret = OH\_CryptoAsymKeyGenerator\_Create((const char \*)"RSA2048", &keyCtx);
   if (ret != CRYPTO\_SUCCESS) {
      return ret;
   }
   ret = OH\_CryptoAsymKeyGenerator\_Generate(keyCtx, &keyPair);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return ret;
   }

   OH\_CryptoPrivKey \*privKey = OH\_CryptoKeyPair\_GetPrivKey(keyPair);
   ret = OH\_CryptoSign\_Create((const char \*)"RSA1024|PKCS1|SHA256", &sign);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      OH\_CryptoKeyPair\_Destroy(keyPair);
      return ret;
   }

   int blockSize = 20;
   int cnt\_s = 64 / blockSize;
   int rem\_s = 64 % blockSize;
   ret = OH\_CryptoSign\_Init(sign, privKey);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoSign\_Destroy(sign);
      OH\_CryptoKeyPair\_Destroy(keyPair);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return ret;
   }
   for (int i = 0; i < cnt\_s; i++) {
      msgBlob.len = blockSize;
      ret = OH\_CryptoSign\_Update(sign, &msgBlob);
      if (ret != CRYPTO\_SUCCESS) {
         OH\_CryptoSign\_Destroy(sign);
         OH\_CryptoKeyPair\_Destroy(keyPair);
         OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
         return ret;
      }
      msgBlob.data += blockSize;
   }
   if (rem\_s > 0) {
      msgBlob.len = rem\_s;
      ret = OH\_CryptoSign\_Final(sign, &msgBlob, &signData);
      if (ret != CRYPTO\_SUCCESS) {
         OH\_CryptoSign\_Destroy(sign);
         OH\_CryptoKeyPair\_Destroy(keyPair);
         OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
         return ret;
      }
   }

   msgBlob.data -=  64 - rem\_s;
   msgBlob.len = 64;
   OH\_CryptoSign\_Destroy(sign);
   OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
   OH\_CryptoKeyPair\_Destroy(keyPair);
   return CRYPTO\_SUCCESS;
}

#### Verifying the Signature

1.  Call [OH\_CryptoVerify\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_create) with the string parameter **'RSA1024|PKCS1|SHA256'** to create a **Verify** instance. The string parameter must be the same as that used to create the **Sign** instance.
    
2.  Call [OH\_CryptoVerify\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_init) to initialize the **Verify** instance by using the public key (**OH\_CryptoPubKey**).
    
3.  Call [OH\_CryptoVerify\_Update](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_update) to pass in the data to be verified. Currently, the amount of data to be passed in by a single **OH\_CryptoVerify\_Update** is not limited. You can determine how to pass in data based on the data volume. If a small amount of data is to be verified, you can call **OH\_CryptoVerify\_Final** immediately after **OH\_CryptoVerify\_Init()**.
    
4.  Call [OH\_CryptoVerify\_Final](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-crypto-signature-h#oh_cryptoverify_final) to verify the signature.
    

#include "CryptoArchitectureKit/crypto\_common.h"
#include "CryptoArchitectureKit/crypto\_asym\_key.h"
#include "CryptoArchitectureKit/crypto\_signature.h"

static bool doTestRsaSignatureSeg()
{
   OH\_CryptoAsymKeyGenerator \*keyCtx = nullptr;
   OH\_CryptoKeyPair \*keyPair = nullptr;
   OH\_CryptoVerify \*verify = nullptr;

   uint8\_t plainText\[\] = {
      0x43, 0x31, 0x7d, 0xb5, 0x85, 0x2e, 0xd4, 0xef, 0x08, 0x7a, 0x17, 0x96, 0xbc, 0x7c, 0x8f, 0x80,
      0x8c, 0xa7, 0x63, 0x7f, 0x26, 0x89, 0x8f, 0xf0, 0xfa, 0xa7, 0x51, 0xbd, 0x9c, 0x69, 0x17, 0xf3,
      0xd1, 0xb5, 0xc7, 0x12, 0xbf, 0xcf, 0x91, 0x25, 0x82, 0x23, 0x6b, 0xd6, 0x64, 0x52, 0x77, 0x93,
      0x01, 0x9d, 0x70, 0xa3, 0xf4, 0x92, 0x16, 0xec, 0x3f, 0xa7, 0x3c, 0x83, 0x8d, 0x40, 0x41, 0xfc,
   };
   Crypto\_DataBlob msgBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(plainText),
      .len = sizeof(plainText)
   };

   uint8\_t pubKeyText\[\] = {
      0x2d, 0x2d, 0x2d, 0x2d, 0x2d, 0x42, 0x45, 0x47, 0x49, 0x4e, 0x20, 0x52, 0x53, 0x41, 0x20, 0x50,
      0x55, 0x42, 0x4c, 0x49, 0x43, 0x20, 0x4b, 0x45, 0x59, 0x2d, 0x2d, 0x2d, 0x2d, 0x2d, 0x0a, 0x4d,
      0x49, 0x47, 0x4a, 0x41, 0x6f, 0x47, 0x42, 0x41, 0x4d, 0x78, 0x63, 0x44, 0x4d, 0x6f, 0x61, 0x59,
      0x52, 0x58, 0x6f, 0x78, 0x65, 0x69, 0x33, 0x49, 0x6d, 0x33, 0x33, 0x78, 0x4a, 0x76, 0x61, 0x73,
      0x63, 0x43, 0x62, 0x77, 0x31, 0x6f, 0x73, 0x63, 0x32, 0x56, 0x56, 0x69, 0x47, 0x6a, 0x56, 0x47,
      0x47, 0x4a, 0x37, 0x6c, 0x75, 0x4e, 0x41, 0x58, 0x6b, 0x6a, 0x73, 0x56, 0x46, 0x64, 0x35, 0x0a,
      0x58, 0x37, 0x4c, 0x4d, 0x6c, 0x46, 0x34, 0x63, 0x35, 0x5a, 0x75, 0x59, 0x2f, 0x61, 0x69, 0x57,
      0x77, 0x70, 0x54, 0x69, 0x63, 0x62, 0x67, 0x49, 0x33, 0x43, 0x66, 0x50, 0x6f, 0x32, 0x6a, 0x6c,
      0x52, 0x74, 0x67, 0x41, 0x46, 0x6b, 0x44, 0x71, 0x7a, 0x4b, 0x53, 0x46, 0x62, 0x46, 0x47, 0x51,
      0x6b, 0x43, 0x6e, 0x64, 0x63, 0x2b, 0x54, 0x59, 0x6b, 0x5a, 0x42, 0x32, 0x70, 0x45, 0x6f, 0x72,
      0x0a, 0x7a, 0x73, 0x61, 0x56, 0x58, 0x77, 0x5a, 0x47, 0x45, 0x34, 0x41, 0x43, 0x70, 0x59, 0x35,
      0x79, 0x65, 0x66, 0x49, 0x44, 0x6c, 0x45, 0x57, 0x49, 0x51, 0x4f, 0x6a, 0x59, 0x4b, 0x2f, 0x6c,
      0x58, 0x71, 0x7a, 0x48, 0x47, 0x69, 0x4f, 0x69, 0x32, 0x75, 0x4a, 0x45, 0x75, 0x44, 0x43, 0x50,
      0x6a, 0x51, 0x64, 0x6a, 0x54, 0x41, 0x67, 0x4d, 0x42, 0x41, 0x41, 0x45, 0x3d, 0x0a, 0x2d, 0x2d,
      0x2d, 0x2d, 0x2d, 0x45, 0x4e, 0x44, 0x20, 0x52, 0x53, 0x41, 0x20, 0x50, 0x55, 0x42, 0x4c, 0x49,
      0x43, 0x20, 0x4b, 0x45, 0x59, 0x2d, 0x2d, 0x2d, 0x2d, 0x2d, 0x0a,
   };

   Crypto\_DataBlob keyBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(pubKeyText),
      .len = sizeof(pubKeyText)
   };

   uint8\_t signText\[\] = {
      0x68, 0x2f, 0x3b, 0xe6, 0xa6, 0x5c, 0xb8, 0x60, 0xd4, 0xe1, 0x64, 0xa7, 0xd8, 0x0c, 0x9c, 0x89,
      0x39, 0xb4, 0xf0, 0xb7, 0xad, 0xb5, 0x8a, 0x71, 0x04, 0xf1, 0xa5, 0x63, 0xdd, 0x32, 0x6a, 0x44,
      0xeb, 0xff, 0xb7, 0xe6, 0x85, 0xe5, 0xa5, 0x55, 0x5d, 0x5b, 0x28, 0x53, 0x63, 0xe4, 0xb3, 0xb9,
      0xa8, 0x70, 0xc8, 0x8f, 0xcd, 0x21, 0x8d, 0xe6, 0x1f, 0xe5, 0x78, 0x34, 0xd3, 0x45, 0x0c, 0x9c,
      0x7a, 0x22, 0x1b, 0x63, 0x55, 0xca, 0x14, 0xa5, 0x0c, 0x7a, 0x40, 0x8e, 0xa1, 0x14, 0x78, 0xa1,
      0xf1, 0x36, 0x78, 0xbd, 0xba, 0x37, 0x3b, 0x5b, 0xb0, 0x8e, 0xb3, 0x4a, 0x9b, 0x1b, 0x0c, 0xfa,
      0xfa, 0xc7, 0x9f, 0xb1, 0x35, 0x48, 0x82, 0x73, 0xf8, 0x6b, 0xd4, 0x76, 0x33, 0x5c, 0xed, 0x9c,
      0xd8, 0x4b, 0xc9, 0x92, 0xa0, 0x3f, 0x6e, 0xba, 0x78, 0x2e, 0x80, 0x78, 0x1e, 0x74, 0xa0, 0x47,
   };

   Crypto\_DataBlob signBlob = {
      .data = reinterpret\_cast<uint8\_t \*>(signText),
      .len = sizeof(signText)
   };
   
   // keypair
   OH\_Crypto\_ErrCode ret = CRYPTO\_SUCCESS;
   ret = OH\_CryptoAsymKeyGenerator\_Create((const char \*)"RSA2048", &keyCtx);
   if (ret != CRYPTO\_SUCCESS) {
      return false;
   }
   ret = OH\_CryptoAsymKeyGenerator\_Convert(keyCtx, CRYPTO\_PEM, &keyBlob, nullptr, &keyPair);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }
   OH\_CryptoPubKey \*pubKey = OH\_CryptoKeyPair\_GetPubKey(keyPair);
   // verify
   ret = OH\_CryptoVerify\_Create((const char \*)"RSA1024|PKCS1|SHA256", &verify);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoVerify\_Destroy(verify);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }
   int blockSize = 20;
   int cnt\_s = 64 / blockSize;
   int rem\_s = 64 % blockSize;
   ret = OH\_CryptoVerify\_Init(verify, pubKey);
   if (ret != CRYPTO\_SUCCESS) {
      OH\_CryptoVerify\_Destroy(verify);
      OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
      return false;
   }
   for (int i = 0; i < cnt\_s; i++) {
      msgBlob.len = blockSize;
      ret = OH\_CryptoVerify\_Update(verify, (Crypto\_DataBlob \*)&msgBlob);
      if (ret != CRYPTO\_SUCCESS) {
         OH\_CryptoVerify\_Destroy(verify);
         OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
         return false;
      }
      msgBlob.data += blockSize;
   }
   bool res = false;
   if (rem\_s > 0) {
      msgBlob.len = rem\_s;
      res = OH\_CryptoVerify\_Final(verify, (Crypto\_DataBlob \*)&msgBlob, (Crypto\_DataBlob \*)&signBlob);
      if (res != true) {
         OH\_CryptoVerify\_Destroy(verify);
         OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
         return false;
      }
   }

   msgBlob.data -=  64 - rem\_s;
   msgBlob.len = 64;

   OH\_CryptoVerify\_Destroy(verify);
   OH\_CryptoAsymKeyGenerator\_Destroy(keyCtx);
   OH\_CryptoKeyPair\_Destroy(keyPair);
   return res;
}
