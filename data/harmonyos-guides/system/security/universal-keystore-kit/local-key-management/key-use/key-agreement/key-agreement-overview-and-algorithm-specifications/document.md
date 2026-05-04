# Key Agreement Overview and Algorithm Specifications

Generally, keys cannot be directly transmitted between devices. Key agreement allows two or more parties to jointly establish a shared key in a non-secure environment. During key agreement, only the public key is transmitted, and the private key is still stored on the device, which ensures data security and confidentiality.

For the key agreement between two devices, each device generates an asymmetric key and uses the public key of the peer device and its own private key to agree on a shared key.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/fQpEeyXfRcaG22A1RTxrYQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062010Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB0E926826695D63825CC86F42965E15B8B06C57B2B7B385A74DFA04CAB25A2D)

-   Lite wearables do not support key agreement.
-   Using an existing key alias as the alias of the key generated from agreement will overwrite the existing key.

#### Supported Algorithms

The following table lists the supported key agreement specifications.

| Algorithm | Description | Key Size | Available Algorithms | API Level |
| :-- | :-- | :-- | :-- | :-- |
| ECDH | The key type must be ECC. | 256 | 
AES/256

HMAC/256

 | 8+ |
| DH | The key type must be DH. | 2048 | 

AES/128/192/256

HMAC/8-1024

SM4/128

DES/64

3DES/128/192

 | 8+ |
| X25519 | The key type must be X25519. | 256 | 

AES/256

HMAC/256

 | 8+ |
