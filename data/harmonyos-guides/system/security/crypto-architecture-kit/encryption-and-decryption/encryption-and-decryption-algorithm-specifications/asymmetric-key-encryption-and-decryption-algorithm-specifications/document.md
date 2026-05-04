# Asymmetric Key Encryption and Decryption Algorithm Specifications

This topic describes the supported algorithms and their specifications,

including the cipher modes.

#### RSA

[RSA](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#rsa) is an asymmetric cipher, with fixed-length blocks. If the data length does not meet the requirement, padding is required.

The Crypto framework supports the following padding modes for RSA encryption and decryption:

-   [NoPadding](#nopadding): No padding is applied. Both the input and output data lengths must match the RSA key length, in bytes.
    
-   [PKCS1](#pkcs1): RSAES-PKCS1-V1\_5 mode in RFC3447, corresponding to RSA\_PKCS1\_PADDING in OpenSSL.
    
    During RSA operation, the source data D must be converted into an encryption block (EB). During encryption, the maximum length of the input data is the RSA key length minus 11 bytes. The length of the output data must match the RSA key length, in bytes.
    
-   [PKCS1\_OAEP](#pkcs1_oaep): RSAES-OAEP mode in RFC 3447, corresponding to RSA\_PKCS1\_OAEP\_PADDING in OpenSSL.
    
    In this mode, two digests (**md** and **mgf1\_md**) must be set. During encryption, the input data length must meet the following requirement:
    
    Input data length (bytes) < RSA key length – 2 \* MD length – 2
    
    The length of the output data must match the RSA key length, in bytes.
    
    In this mode, **pSource** byte stream can be set to define the encoding input of OAEP padding and obtain **PKCS1\_OAEP** parameters.
    
    | PKCS1\_OAEP Parameter | Description |
    | :-- | :-- |
    | md | MD algorithm. |
    | mgf | Mask generation function. Currently, only MGF1 is supported. |
    | mgf1\_md | MD algorithm used in MGF1. |
    | pSource | Byte stream, which is the source for encoding input P in OAEP padding. |
    
-   The following table uses RSA2048|SHA256 as an example to describe the relationship between the input data length and the algorithm.
    
    | Padding Mode | Maximum Input Data Length (Bytes) | Maximum Output Data Length (Bytes) |
    | :-- | :-- | :-- |
    | NoPadding | 256 (RSA key length) | 256 |
    | PKCS1 | 245 (RSA key length – 11) | 256 |
    | PKCS1\_OAEP | 190 (RSA key length - 2 \* MD length - 2) | 256 |
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/TXkH1meCReOiM5CR-Ilm_w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062001Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B6DD37D7251AC67C0C13CEDF4215DD5A014BB7DFBCD6CDF7427E2B9B46ACEB1F)

It takes time to generate an RSA2048, RSA3072, RSA4096, or RSA8192 asymmetric key pair or when the plaintext length exceeds 2048 bits.

The system has a time limit on the main thread. Time-consuming threads may cause failures. You are advised to use the asynchronous API or [multi-thread concurrency capability](../../../../../../application-framework/arkts/arkts-concurrency/multithreaded-concurrency/overview-of-multithreaded-concurrency/document.md) when generating a large-bit key.

## NoPadding

In this mode, RSA encryption and decryption are performed based on a string parameter. When creating a cipher instance, you need to specify the algorithm specifications in a string parameter, which consists of the asymmetric key type and padding mode "NoPadding" separated by a vertical bar (|).

| Asymmetric Key Type | String Parameter | API Version |
| :-- | :-- | :-- |
| RSA512 | RSA512|NoPadding | 9+ |
| RSA768 | RSA768|NoPadding | 9+ |
| RSA1024 | RSA1024|NoPadding | 9+ |
| RSA2048 | RSA2048|NoPadding | 9+ |
| RSA3072 | RSA3072|NoPadding | 9+ |
| RSA4096 | RSA4096|NoPadding | 9+ |
| RSA8192 | RSA8192|NoPadding | 9+ |
| RSA | RSA|NoPadding | 10+ |

As indicated by the last row in the preceding table, you can specify the RSA key type without the key length to ensure compatibility with the key generated based on the key parameter. In this case, the encryption or decryption operation varies depending on the actual key length.

## PKCS1

The RSA encryption and decryption can be implemented based a string parameter. When creating a cipher instance, you need to specify the algorithm specifications in a string parameter, which consists of the asymmetric key type and padding mode "PKCS1" separated by a vertical bar (|).

| Asymmetric Key Type | String Parameter | API Version |
| :-- | :-- | :-- |
| RSA512 | RSA512|PKCS1 | 9+ |
| RSA768 | RSA768|PKCS1 | 9+ |
| RSA1024 | RSA1024|PKCS1 | 9+ |
| RSA2048 | RSA2048|PKCS1 | 9+ |
| RSA3072 | RSA3072|PKCS1 | 9+ |
| RSA4096 | RSA4096|PKCS1 | 9+ |
| RSA8192 | RSA8192|PKCS1 | 9+ |
| RSA | RSA|PKCS1 | 10+ |

As indicated by the last row in the preceding table, you can specify the RSA key type without the key length to ensure compatibility with the key generated based on the key parameter. In this case, the encryption or decryption operation varies depending on the actual key length.

## PKCS1\_OAEP

In this mode, RSA encryption and decryption are performed based on a string parameter. When creating a cipher instance, you need to specify the algorithm specifications in a string parameter, which consists of the asymmetric key type, padding mode "PKCS1\_OAEP", digest, and mask digest, separated by vertical bars (|).

In the following table, the options included in the square brackets (\[\]) are mutually exclusive. You can use only one of them in a string parameter.

For example, if the asymmetric key type is **RSA2048**, the padding mode is **PKCS1\_OAEP**, the MD algorithm is **SHA256**, and the mask digest algorithm is **MGF1\_SHA256**, the string parameter is **RSA2048|PKCS1\_OAEP|SHA256|MGF1\_SHA256**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/1Xo3Kf4VTNeJ503shqzb5g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062001Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7EB570EE641D0459A092233BF20CE55CDAEAB2602AA6D26DE583362042F965A1)

The input data length must meet the following requirement: Input data length (bytes) < RSA key length – MD length – mgf1\_md length – 2

For example, if the RSA key is of 512 bits, **SHA512** cannot be used.

| Asymmetric Key Type | Padding Mode | MD Algorithm | Mask Digest Algorithm | API Version |
| :-- | :-- | :-- | :-- | :-- |
| RSA512 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256\] | 9+ |
| RSA512 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256\] | 9+ |
| RSA512 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256\] | 9+ |
| RSA768 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA768 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA768 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA768 | PKCS1\_OAEP | SHA256 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384\] | 9+ |
| RSA1024 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA1024 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA1024 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA1024 | PKCS1\_OAEP | SHA256 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA1024 | PKCS1\_OAEP | SHA384 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA2048 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA2048 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA2048 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA2048 | PKCS1\_OAEP | SHA256 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA2048 | PKCS1\_OAEP | SHA384 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA2048 | PKCS1\_OAEP | SHA512 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA3072 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA3072 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA3072 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA3072 | PKCS1\_OAEP | SHA256 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA3072 | PKCS1\_OAEP | SHA384 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA3072 | PKCS1\_OAEP | SHA512 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA4096 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA4096 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA4096 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA4096 | PKCS1\_OAEP | SHA256 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA4096 | PKCS1\_OAEP | SHA384 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA4096 | PKCS1\_OAEP | SHA512 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA8192 | PKCS1\_OAEP | MD5 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA8192 | PKCS1\_OAEP | SHA1 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA8192 | PKCS1\_OAEP | SHA224 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA8192 | PKCS1\_OAEP | SHA256 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA8192 | PKCS1\_OAEP | SHA384 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA8192 | PKCS1\_OAEP | SHA512 | \[MGF1\_MD5|MGF1\_SHA1|MGF1\_SHA224|MGF1\_SHA256|MGF1\_SHA384|MGF1\_SHA512\] | 9+ |
| RSA | PKCS1\_OAEP | MD algorithm that meets the length requirements | MGF1\_ MD algorithm that meets the length requirements | 10+ |

As indicated by the last row in the preceding table, you can specify the RSA key type without the key length to ensure compatibility with the key generated based on the key parameter. In this case, the encryption or decryption operation varies depending on the actual key length.

## Getting and Setting of OAEP Parameters

Since API version 10, OAEP parameters can be set and obtained when PKCS1\_OAEP is used with RSA. In ths following table, the symbol "√" indicates that the parameter can be obtained or set.

| OAEP Parameter | Value | Get | Set |
| :-- | :-- | :-- | :-- |
| md | OAEP\_MD\_NAME\_STR | √ | \- |
| mgf | OAEP\_MGF\_NAME\_STR | √ | \- |
| mgf1\_md | OAEP\_MGF1\_MD\_STR | √ | \- |
| pSource | OAEP\_MGF1\_PSRC\_UINT8ARR | √ | √ |

#### SM2

[SM2](../../../key-generation-and-conversion/key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#sm2) is an asymmetric encryption algorithm with a fixed length. Currently, the Crypto framework supports data encryption and decryption in the format defined in GM/T 0009-2012.

The SM2 asymmetric encryption result consists of C1, C2, and C3. C1 is the elliptic curve points calculated based on the random number generated. C2 is the ciphertext data. C3 is the value calculated using the specified MD algorithm.

SM2 encryption and decryption can be implemented based on a string parameter. When creating a cipher instance, you need to specify the algorithm specifications in a string parameter, which consists of the asymmetric key type (algorithm\_key length) and padding mode separated by a vertical bar (|).

In the following table, the options included in the square brackets (\[\]) are mutually exclusive. You can use only one of them in a string parameter. The SM2 algorithm and key length are separated by an underscore (\_).

For example, if the key length is 256 bits and the digest algorithm is MD5, the string parameter is **SM2\_256|MD5**.

| Asymmetric Key Type | MD Algorithm | API Version |
| :-- | :-- | :-- |
| SM2\_256 | \[MD5|SHA1|SHA224|SHA256|SHA384|SHA512|SM3\] | 10+ |
| SM2 | \[MD5|SHA1|SHA224|SHA256|SHA384|SHA512|SM3\] | 10+ |

As indicated by the last row in the preceding table, you can specify the SM2 key type without the key length to ensure compatibility with the key generated based on the key parameter. In this case, the encryption or decryption operation varies depending on the actual key length.

## SM2 MD Algorithm Parameter

Since API version 11, SM2 MD digest algorithm parameter can be obtained. The symbol "√" indicates that the parameter can be obtained or set.

| SM2 MD Algorithm Parameter | Value | Get | Set |
| :-- | :-- | :-- | :-- |
| md | SM2\_MD\_NAME\_STR | √ | \- |

## SM2 Ciphertext Format

Since API version 12, SM2 format conversion is supported. Currently, the SM2 ciphertext is in ASN.1 format, in which the parameters are in the **C1C3C2** order.

You can convert the SM2 ciphertext into ASN.1 format based on the SM2 parameters specified Similarly, you can extract SM2 ciphertext parameters from the ASN.1 ciphertext of the Chinese cryptographic standard to recombine them into SM2 ciphertext in other formats.

SM2 ciphertext consists of the following parameters:

-   **xCoordinate**: coordinate X of C1, that is, **C1\_X**.
    
-   **yCoordinate**: coordinate Y of C1, that is, **C1\_Y**. You can obtain **C1** based on **xCoordinate** and **yCoordinate**. **C1** is a point on the elliptic curve generated using a random number.
    
-   **cipherTextData**: ciphertext, that is, **C2**.
    
-   **hashData**: hash value, that is, **C3**.
    

A string parameter can be used to specify the SM2 ciphertext format conversion mode. In the following table, "√" indicates that the parameter can be obtained or set.

| SM2 Ciphertext Format Conversion Mode | Generate SM2 Ciphertext Based on Parameters | Obtain Parameters from SM2 Ciphertext |
| :-- | :-- | :-- |
| C1C3C2 | √ | √ |
