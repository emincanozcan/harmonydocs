# Developer Verification

#### Introduction

During development, after completing the required [adaptation process](../../adaptation-process/document.md), you can import the prepared APK application sandbox data and verify the HarmonyOS application data migration and adaptation.

After the HarmonyOS application adaptation is complete and the application is released to HUAWEI AppGallery, you still need to upgrade the device from HarmonyOS to HarmonyOS NEXT to perform [E2E verification](../e2e-verification/document.md) of the application data migration.

#### Process of Developer Verification

## Preparing Application Sandbox Data

Construct the APK application sandbox data and pack the constructed APK application sandbox data into **{APK package name}.zip** in the specified format.

| 
**APK Sandbox Directory**

 | 

**{_APK package name_}.zip Directory**

 |
| :-- | :-- |
| 

/data/user\_de/{userId}/{_APK package name_}/

 | 

{_APK package name_}/de

 |
| 

/data/user/{userId}/{_APK package name_}/

 | 

{_APK package name_}/ce

 |
| 

/data/media/{userId}/Android/data/{_APK package name_}/

 | 

{_APK package name_}/A/data

 |
| 

/data/media/{userId}/Android/obb/{_APK package name_}/

 | 

{_APK package name_}/A/obb

 |

After the **{_APK package name_}.zip** package is decompressed, a root directory that contains the APK package name must exist, and the root directory must contain the corresponding sandbox directory folder. The file structure is as follows:

─com.demo.demo
    ├─A
    │  ├─data
    │  └─obb
    ├─ce
    └─de

1.  Push the **{_APK package name_}.zip** package to an external storage device (USB flash drive or removable disk) and connect the device to the external storage device.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/sj5yCsYQToitSlOe3Q8wwQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8732757E757327EEF4D71718585082985F499923691644FB9401AE335214F81D)
    
    The current device can identify external storage devices in NTFS format. Choose an external storage device in NTFS format to connect to the device.
    
2.  On the device, open Files, touch and hold **{_APK package name_}.zip** on the external storage device.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/EaC_tE_RSQWp_kuCRpu5Nw/en-us_image_0000002529714135.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=841F5ABFE17C76B6EB7E4A5AB39A263936B0BA15C82A4EBBFF644781A0F40810 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/NYYi20w1RZuZF0uefVar5g/en-us_image_0000002497754194.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0A6E4B3A9F042BC12F947BE6F5A8AA0F3E649D79BBD11C611348E10034CB6612 "Click to enlarge")
    
3.  Touch **Copy** to copy the data to the **Downloads** directory of the file manager as the test data source for subsequent self-verification.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Z0_knrXMRPyL8Ovu5YGaLQ/en-us_image_0000002529594167.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=274C1B2C98257AE3C84932E5EC49AA0C2E589AF99110105387500D18A5750811 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/ZET4ehViR_2v_kmOi71GeQ/en-us_image_0000002497914164.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D80E46899FC514369818032B23239615CD396480BAEA463721561153B4C83BA7 "Click to enlarge")
    

#### Simulating and Verifying Application Data Migration on HarmonyOS NEXT

After the application sandbox data is prepared, you need to complete the required [adaptation process](../../adaptation-process/document.md) and then simulate and verify the application data migration.

1.  Install the target HarmonyOS application on the device.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/3T28oKzkROGsz2ZpYfw3wA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3D22A31CD9830D0DD425ED843FE9E6B719C182DEB5F826D2AE02371B2EB79C57)
    
    For the migration debugging tool with the version earlier than 205.0.0.110, only applications with **release** signatures can be debugged.
    
    For the migration debugging tool of 205.0.0.110 or a later version, only applications with **debug** signatures can be debugged. Upgrade the tool to the latest version and use the package with the **debug** signature for verification.
    
    To view the version of the migration debugging tool, choose **Settings** > **Apps & services** > **MigrateTool** > **Version**.
    
2.  Open the migration debugging tool. The following figure shows the icon of the migration debugging tool.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/UU5opK67Sem-5NON6csFkg/en-us_image_0000002497914168.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D7A7ADEB72D316C10CC936FC00968B7A762713B1C7FF04D3976DA49E8AA0FAC2 "Click to enlarge")
    
3.  On the home page of MigrateTool, touch **select** to go to the device file management page.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/aqEsrnMSQXGjGEZHRZ0x8w/en-us_image_0000002529594159.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=88CAAF48DE23C658CEEBA952100FC20A6BF849FAB2F56BFBF1CBE8E08B4E3B0B "Click to enlarge")
    
4.  On the device file management page, touch **Browse** to check the internal storage of the mobile phone. Touch **Phone**, go to the corresponding path of the mobile phone storage based on the path of the imported data, and select the **.zip** package of the APK application data to be imported.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/vf74QHJSQ_Saon3o5OLC8A/en-us_image_0000002497754192.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=113494DE8B3DA41876D5070244F46D16336B2025098965D82C630D7F40F87C39 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/NJQ2tIcrRru_cwQdcB5HoA/en-us_image_0000002529714133.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6CDBB02BD4F2B8FCB24D7BFF083C113B27D6D5BE9A24D64B8D40A3020D48FD60 "Click to enlarge")
    
5.  After the target **.zip** package is selected, the home page of MigrateTool is displayed and the selected APK application data to be imported is displayed in the first column.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/Z-KySGB0SsyxqLwU3T6nRg/en-us_image_0000002529594161.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B5163C4AD13FBFC50E63CD406CA5ED846CCCF93A76DD1C5A6FC80DF8A03C5270 "Click to enlarge")
    
6.  Touch **Enter an app bundle name**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/m5KlAMeOQI67gT8q_eLnVQ/en-us_image_0000002529714131.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A734DBEAE1641A1220257550C52AA6C4A6CCFFA0B62950A0A27BDB3A00667B90 "Click to enlarge")
    
7.  Enter the name of the target HarmonyOS application package to be verified. The target application is displayed in the second column on the home page.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/6OSYJ4-1QsOkS391Lap3Pg/en-us_image_0000002497914162.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FAA6EA5477220DBB5A5921B9D49CBBEEAA54D433AF4893E73B8F26D275C7ABA9 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/V5jmEWL8TluInTj1Ck1vVA/en-us_image_0000002497914160.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FE3E4DF468F16BAD618774D07403F323E6DC6A1E43D38B229BAE4AF30D7048C7 "Click to enlarge")
    
8.  Touch **Start Migrate** to simulate data migration. The data optimization page is displayed, on which there is a data migration progress bar for users to view the application data migration progress.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/Rsau6suqRFSWVw8iQaIlsA/en-us_image_0000002497754190.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2292C701B26C423573ADE7EC5929548056D28AB8659514A9AFBEF95FB6F2542F "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/zRrfwrnMQmOL901bVKvKww/en-us_image_0000002529594173.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B931F9D0990F60E8A02A6B2D868FEBE6DEE293548BC50BAFD045A5E82CE613AD "Click to enlarge")
    
9.  After the application data migration is complete, **Optimization complete** is displayed above the data migration progress bar, and the progress reaches **100%**. If the data migration is successful, no error message is displayed. Touch **Complete** to switch back to the home page of MigrateTool. The detailed migration information is displayed in the **Migration log** area. The **result** field indicates the data migration result, and the **costTime** field indicates the data migration duration (unit: ms).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/2r82rXeKRqCmHmkkshTvCg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FEBFB6C3448987097B91CC4474163B286964D8C8885AF397F66E89699F5E785E)
    
    **1\. If the data migration is successful, the backup and restore framework is successfully connected and the APK application data is successfully migrated to the specified directory required by the backup and restore framework. You still need to obtain data from the application sandbox and parse the data to determine whether the application adapts to the backup and restore framework.**
    
    **2\. If the data migration process for a single application exceeds 15 minutes (the preconfigured maximum time limit for single-app data migration), the task will fail. You must optimize the code implementation of BackupExtensionAbility to ensure application data migration completes within the 15-minute threshold.**
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/3k7CMKBfS3uX42CErKP7UA/en-us_image_0000002529594169.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=47144DABA5951B9A435F6035753CC8DCEED6FAF9FD2AF0340D34C638AAA2D906 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/17FDZd75RTS_cLkek-VTag/en-us_image_0000002497914166.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AA559E3F713C17E7FDACB1390EE596237B658E99EEF62030B57315B7E960A554 "Click to enlarge")
    
10.  If the data migration fails, **Failed (Reinstallation required)** is displayed above the application icon. Touch **Complete** to switch back to the home page of MigrateTool. The detailed migration information is displayed in the **Migration log** area. The **result** field indicates the data migration result, and the **costTime** field indicates the data migration duration (unit: ms).
     
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/XcQkZVcFTiut4Lyz3EbFqA/en-us_image_0000002497914170.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=74318096A12841C775C5CB95D9E5F7D915765DB6DB3D227239FA9D364A04B058 "Click to enlarge")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/Y-sIxdJFTZCpUZic77NLjw/en-us_image_0000002529594165.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0F5D672E5EE4A385CD6CBEB183BA13D9F28F02E91A0E4B944290A7EED991459F "Click to enlarge")
