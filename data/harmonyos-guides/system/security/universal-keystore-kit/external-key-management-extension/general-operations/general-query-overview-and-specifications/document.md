# General Query Overview and Specifications

HUKS provides a property query API to support general query operations (such as querying Ukey device and PIN information) from external key management.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/VAZJZAzdS9uNJOgMFGN93A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062013Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=34D9CAD54DF23AC1525156DD1DEC297C5C51EFCAE9FFFFD7D3E8089422283649)

1.  **resourceId** of the [OH\_Huks\_GetProperty](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-api-h#oh_huks_getproperty) and [getProperty](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptogetproperty) APIs indicates the resource ID of the provider, which is used to identify the remote resource to be queried. The value must contain 1 to 1,024 bytes. The API property ID is the SKF function name defined in the GMT 0016-2023 standard. The length must be 1 to 100 bytes.
2.  Output parameters are carried by [HUKS\_EXT\_CRYPTO\_TAG\_EXTRA\_DATA](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huksexternalcrypto#huksexternalcryptotag). The application can extract the found property data and parse the data according to the agreement with the driver application (external key management extension provider).

#### Supported Property Function Names (Example)

The following are examples of property function names for reference (for more detailed and authoritative function names, see GMT 0016-2023):

| Function Name | Description |
| :-- | :-- |
| SKF\_GetDevInfo | Obtains device information. |
| SKF\_EnumDev | Enumerates devices. |
| SKF\_EnumContainer | Enumerates containers. |
| SKF\_EnumApplication | Enumerates applications. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/eBXZULzmTSiIu0XjqJ8D3w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062013Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0D8D2A79F3F9B0D56F8A550F4FF85558086CF28B19A250DAAA1998BC24682542)

The actual implementation must be the same as the function name specified in GMT 0016-2023. All parties (the caller and CryptoExtension implementation) must agree on the function name set and the parameter/return format.
