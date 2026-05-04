# DataAbility Component Configuration

#### URI Introduction

A Uniform Resource Identifier (URI) is used to identify a specific data item, such as a table in the database or a file on the disk. URIs used comply with the commonly used URI standard. A URI consists of the components:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/k36G3tQfQMOufLKPVGC_bQ/en-us_image_0000002568684083.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061918Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4E7A288E697C651B23E5375B16C422F8862B6925AA2564B4173CF8C8FF0A97BD)

-   **scheme**: name of the scheme used by the DataAbility. The value is fixed at **dataability**.
    
-   **authority**: device ID. To access data on a remote device, set this component to the ID of the remote device. To access data on the local device, leave this component empty.
    
-   **path**: location of the specific resource to access.
    
-   **query**: query parameters.
    
-   **fragment**: subordinate resources to access.
    

Example URIs:

-   Cross-device scenario: dataability://device\_id/com.domainname.dataability.persondata/person/10
    
-   Local device scenario: dataability:///com.domainname.dataability.persondata/person/1
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TLSLGFqHTiGi8KtpO1wbxA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061918Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5C440E333C9623C68BC6C417A95D63CD7EF369A973E5ABB3F4C2365A48E5A6C0)

In the case of local-device communication, **device\_id** is empty, and therefore, there are three slashes (/) after **dataability:**.

#### Introduction to Certain Configuration Items

Similar to a PageAbility, a DataAbility is configured in **abilities** under **module** of the **config.json** file. The difference between a DataAbility and PageAbility lies in the **type** and **uri** fields.

**Table 1** DataAbility configuration items

| Name | Description |
| :-- | :-- |
| "name" | Ability name. |
| "type" | Type of the ability. The value **data** indicates a DataAbility. |
| "uri" | URI used for communication. |
| "visible" | Whether the ability is visible to other applications. Data sharing is allowed only when the value is **true**. |

The following is an example **config.json** file:

"abilities": \[
  ...
  {
    "name": ".DataAbility",
    "srcLanguage": "ets",
    "srcPath": "DataAbility",
    "icon": "$media:icon",
    "description": "$string:DataAbility\_desc",
    "type": "data",
    "visible": true,
    "uri": "dataability://com.samples.famodelabilitydevelop.DataAbility",
    "readPermission": "ohos.permission.READ\_CONTACTS",
    "writePermission": "ohos.permission.WRITE\_CONTACTS"
  },
  ...
\]

For details about the configuration items, see [Internal Structure of module](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-fa-model/structure-of-the-module-tag/document.md).
