# Common action and entities Values (Not Recommended)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/Rc7lkpICQya45obnQEu-Gg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061915Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=088EFDCDD201A5E25E9A3AE426A753C80AA4CE489DB3C5E26374600B094C2C57)

Due to the generalized use of the fields **action** and **entities**, the system lacks control over the behavior of applications declaring **action** and **entities**. This loophole allows malicious applications to make false declarations, hijacking traffic and rendering post-redirection features inoperative. As such, the system intends to deprecate unnecessary **action** and **entities**. You are advised to [start an application of the specified type](../../../inter-application-redirection/starting-an-application-of-the-specified-type/overview-of-starting-an-application-of-the-specified-type/document.md).

The **action** field specifies the common operation (such as viewing, sharing, and application details) to be performed by the caller. In implicit [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want), you can define this field and use it together with **uri** or **parameters** to specify the operation to be performed on the data, for example, viewing URI data. For example, if the URI is a website and the action is **ACTION\_VIEW\_DATA**, the application component that supports access to the website is matched. Declaring the **action** field in Want indicates that the invoked application should support the declared operation. The **actions** field under [skills](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#skills) in the configuration file indicates the operations supported by the application. Common **actions** values are as follows. For details, see [action](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-ability-wantconstant#action).

**Common action values**

-   **ACTION\_HOME**: action of starting the application entry component. It must be used together with **ENTITY\_HOME**. The application icon on the home screen is an explicit entry component. Users can touch the icon to start the entry component. Multiple entry components can be configured for an application.
    
-   **ACTION\_CHOOSE**: action of selecting local resource data, such as Contacts and Gallery. Generally, the system has corresponding Picker applications for different types of data.
    
-   **ACTION\_VIEW\_DATA**: action of viewing data. A website URI indicates the action for opening the website. For details, see [Using startAbility to Start a File Application](../../../inter-application-redirection/starting-an-application-of-the-specified-type/using-startability-to-start-a-file-application/document.md).
    
-   **ACTION\_VIEW\_MULTIPLE\_DATA**: action of launching the UI for sending multiple data records.
    

The **entities** field specifies the additional category information (such as browser and video player) of the target component. It is a supplement to action in implicit [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want). You can define this field to filter application categories, for example, browser. Declaring the **entities** field in Want indicates that the invoked application should belong to the declared category. The **entities** field under [skills](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#skills) in the configuration file indicates the categories supported by the application. Common **entities** values are as follows. For details, see [entity](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-ability-wantconstant#entity).

**Common entities values**

-   **ENTITY\_DEFAULT**: default category, which is meaningless.
    
-   **ENTITY\_HOME**: application components with an icon displayed on the home screen.
    
-   **ENTITY\_BROWSABLE**: browser type.
