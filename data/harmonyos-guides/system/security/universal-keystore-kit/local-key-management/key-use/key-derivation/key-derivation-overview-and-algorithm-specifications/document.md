# Key Derivation Overview and Algorithm Specifications

To stretch keys into longer keys or to obtain keys in the required format, you can use the HUKS APIs to derive one or more secret keys from a key (base key) by using a pseudorandom function.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/_MvcHCXQQAK9bhigalEBvg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062011Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4A1AADA7BB8B485E2374D2D3492D5EB2E6CDCCE35AEE2823DDB5960632AB2A5E)

-   In HUKS, only the keys managed by HUKS can be used for key derivation.
-   Key derivation is not supported by lite wearables.
-   Using an existing key alias as the alias of the key generated from derivation will overwrite the existing key.

#### Supported Algorithms

The following table lists the supported key derivation specifications.

The derived key is the key session result obtained by the service based on the three-segment mode. The service can determine whether the derived key is managed by the HUKS (that is, the key never leaves the [TEE](../../../basic-concepts-of-local-key-management/document.md#tee)) or independent service management.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/3P4e91q0TH6Y889ogWN6ow/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062011Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4265C41585BE3AA3AB05C5B3335C873CEB0F2042F7FA563FB2657D7FE51D0082)

PBKDF2 and HKDF do not support derivation based on non-HUKS-managed keys, for example, user passwords. For details about key escrow, see [Key Import Overview and Algorithm Specifications](../../../key-generation-and-import/key-import/key-import-overview-and-algorithm-specifications/document.md).

| Algorithm/MD | Algorithm/Length of the Base Key | Available Algorithm/Length of the Derived Key | API Version |
| :-- | :-- | :-- | :-- |
| HKDF/SHA256 | AES/192/256 | 
AES/128/192/256

HMAC/8-1024

SM4/128

 | 8+ |
| HKDF/SHA384 | AES/256 | 

AES/128/192/256

HMAC/8-1024

SM4/128

 | 8+ |
| HKDF/SHA512 | AES/256 | 

AES/128/192/256

HMAC/8-1024

SM4/128

 | 8+ |
| PBKDF2/SHA256 | AES/192/256 | 

AES/128/192/256

HMAC/8-1024

SM4/128

 | 8+ |
| PBKDF2/SHA384 | AES/256 | 

AES/128/192/256

HMAC/8-1024

SM4/128

 | 8+ |
| PBKDF2/SHA512 | AES/256 | 

AES/128/192/256

HMAC/8-1024

SM4/128

 | 8+ |
| Algorithm/MD | Algorithm/Length of the Derived Key | Available Algorithm/Length of the Derived Key | API Version |
| \-------- | \-------- | \-------- | \-------- |
| HMAC/SHA-256 | AES/192/256 | 

AES/256

HMAC/256

 | 12+ |
| HMAC/SHA-384 | AES/256 | HMAC/384 | 12+ |
| HMAC/SHA-512 | AES/256 | HMAC/512 | 12+ |
| HKDF/SHA-256 | X25519/256 | X25519/256 | 12+ |
| HKDF/SHA-384 | X25519/256 | X25519/256 | 12+ |
| HKDF/SHA-512 | X25519/256 | X25519/256 | 12+ |
