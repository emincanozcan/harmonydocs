# Signing and Signature Verification Overview and Algorithm Specifications

To ensure data integrity and non-repudiation, you can use the generated or imported key to perform signing and signature verification.

#### Supported Algorithms

The following table lists the supported specifications for signing and signature verification.

**Specifications\*\*\*\*Phones, tablets, PCs/2-in-1 devices, TVs, and wearables**

| Algorithm/MD Algorithm/Padding Mode | Description | API Version |
| :-- | :-- | :-- |
| 
RSA/SHA256/PKCS1\_V1\_5

RSA/SHA384/PKCS1\_V1\_5

RSA/SHA512/PKCS1\_V1\_5

RSA/SHA256/PSS

RSA/SHA384/PSS

RSA/SHA512/PSS

 | In PSS mode, the salt length can be set to the digest length or maximum length (Maximum length = Key length - Digest length - 2). For details, see [HuksRsaPssSaltLenType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksrsapsssaltlentype10). | 8+ |
| RSA/NoDigest/PKCS1\_V1\_5 | **TAG HuksKeyDigest.HUKS\_DIGEST\_NONE** must be specified with **NoDigest**. The service side hashes the plaintext and passes in the hashed data. The length of the hashed data must meet the MD algorithm specifications supported by RSA signing and signature verification. | 9+ |
| RSA/NoDigest/NoPadding | **TAG HuksKeyDigest.HUKS\_DIGEST\_NONE** must be specified with **NoDigest**. The plaintext length must be equal to the key length. | 20+ |
| 

ECC/SHA256

ECC/SHA384

ECC/SHA512

 | 

The signature is in the ASN1 format.

The ECC algorithm supports the following elliptic curve functions: P-256, P-384, and P-521.

 | 8+ |
| ED25519/NoDigest | **TAG HuksKeyDigest.HUKS\_DIGEST\_NONE** must be specified with **NoDigest**. | 8+ |
| SM2/SM3 | The signature is in the ASN1 format. | 9+ |
| SM2/NoDigest | 

The signature is in the ASN1 format.

**TAG HuksKeyDigest.HUKS\_DIGEST\_NONE** must be specified with **NoDigest**. The service side hashes the plaintext using SM3 and passes in the hashed data. The length of the hashed data must meet the MD algorithm specifications supported by SM2 signing and signature verification.

 | 22+ |

**Specifications\*\*\*\*Lite wearables**

| Algorithm/MD Algorithm/Padding Mode | Description | API Version |
| :-- | :-- | :-- |
| RSA/SHA256/PKCS1\_V1\_5 | \- | 12+ |
| RSA/SHA256/PSS | \- | 12+ |
| RSA/SHA1/ISO\_IEC\_9796\_2 | Minimum data length = Key length - 21 bytes | 12+ |
| RSA/NoDigest/NoPadding | **TAG HuksKeyDigest.HUKS\_DIGEST\_NONE** must be specified with **NoDigest**. The plaintext length must be equal to the key length. | 20+ |

**Specifications for Wearable Devices**

| Algorithm/MD Algorithm/Padding Mode | Description | API Version |
| :-- | :-- | :-- |
| RSA/SHA1/ISO\_IEC\_9796\_2 | The key length must be an integer multiple of 8, within the range of 1024 to 2048 bits (inclusive). Minimum data length = Key length - 21 bytes | 16+ |

#### Signature Type with Authentication Information

When to use: When using a key that contains digital shield password authentication for signing, you can select the signature type with authentication information. It adds 41-byte authentication information before the original data prior to signing. The authentication information is appended before the signature and returned together with it. During signature verification, the same authentication information needs to be appended before the original data prior to signing. The sequence is as follows.

Authentication information format: 4-byte version number, 4-byte user authentication type, 32-byte anonymous AuthId, and 1-byte indicator for whether to verify data hash.

Note: AuthId contains anonymized identity information. When using this API, you need to describe the purpose, retention policy, and destruction method of the anonymized data in your privacy policy.

How to use: Add the HUKS\_TAG\_KEY\_SECURE\_SIGN\_TYPE parameter to the signed parameter set. For details about the parameter value, see [HuksSecureSignType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#hukssecuresigntype9).
