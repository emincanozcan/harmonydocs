# Resource Management Overview and Specifications

It is agreed that **resourceId** is used to uniquely identify a resource in external key management extensions (such as Ukey). Currently, **resourceId** can be returned through [certification query](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certificatemanagerdialogopenauthorizedialog22). Each certificate chain corresponds to one **resourceId**. After obtaining **resourceId**, the application need to [open the resource](../opening-and-closing-resources-c-c/document.md#opening-resources) before performing subsequent key operations. After the operations are complete, the application need to [close the resource](../opening-and-closing-resources-c-c/document.md#closing-resources).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Z1mR-F-BSJ-uMft8qSVp1w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062013Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B64D9C4B69922C738096A71A49DD2BB01DE39D6B78857B1BF815AB73525ADA87)

1.  Before operating a key, the resource must be opened. To perform high-permission operations such as private key signing, you must complete the PIN verification. Otherwise, the resource status is abnormal.
2.  After user operations are complete, the application must close the resource to avoid resource leakage.
