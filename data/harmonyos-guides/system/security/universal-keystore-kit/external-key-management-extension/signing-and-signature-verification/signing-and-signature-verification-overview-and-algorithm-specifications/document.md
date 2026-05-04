# Signing and Signature Verification Overview and Algorithm Specifications

After Ukey PIN authentication, an application can use **resourceId** to perform the signing operation on the corresponding key. This capability is implemented using the three-segment API provided by HUKS. The application only needs to specify the algorithm parameters (including the algorithm type, purpose, padding, and digest).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Ksc7dZH8SFSgVwoTqjavsA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062013Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8386D533DD61B5E7911D2B20E8F2ED2C8E107543B37524BC0D433D6830D6F766)

1.  [HUKS\_TAG\_KEY\_CLASS](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#hukstag) is used to specify the key managed by the external key management extension.
2.  During the signing phase in the three-segment operations, **keyAlias** must be set to the value of **resourceId**.
3.  The finish phase in the three-segment operations releases resources. If an exception occurs during the operation, **abort** is used to release the resources.

#### Specifications

The specifications are related to the implementation of the external hardware key management extension, which vary according to vendors.
