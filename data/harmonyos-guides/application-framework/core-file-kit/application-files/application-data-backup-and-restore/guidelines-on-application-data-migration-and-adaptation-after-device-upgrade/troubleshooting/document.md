# Troubleshooting

#### Application Data Migration Is Suspended

**Symptom 1**

On the data loading page, application data migration is suspended.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/rjQof9XEShKP13ebWx-HVA/en-us_image_0000002529714125.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CDE3051A2B595CEBE311CC7E53C4C39C11D9755AD0C1FAC2BAF9B04CCCAF022C)

**Possible cause**

Network access is required during application data migration. However, the network of the current device is unavailable. As a result, data migration is suspended.

**Solution**

Touch **Load data later**, and the home screen is displayed. Connect to an available network, and the application data migration resumes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/jevQ3hhaT-WGOLu71HATPQ/en-us_image_0000002529714129.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E00F221F0FCC137387B57075339A30D7285C5251A6632DBBEE73B55330D3758A)

**Symptom 2**

If the dual-to-single system upgrade with data migration is not complete after you access the home screen, you can enter the application loading page via the notification panel to view the progress.

On the application loading page, application data migration is suspended.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Xlx24-HlSLObeju_Px0zDA/en-us_image_0000002529714127.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7112D199846B40D3C3BD33251157A5CF74EB2112C3630A4ED1F8526248EB52BB)

**Possible cause**

Network access is required during application data migration. However, the network of the current device is unavailable. As a result, data migration is suspended.

**Solution**

Touch **Wait for WLAN**, and the home screen is displayed. Connect to an available network, and the application data migration resumes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/bnl7e-sVS362P_c335Lu5Q/en-us_image_0000002497754186.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=23E18F92BCBDDA310D193BFD0D26D0AC734029289FE639B325A7B5252FC8CAF1)

#### Application Data Migration Fails After 15-Minute Execution

**Symptom**

Application data migration fails after it has been executed for 15 minutes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/t_3AcPjbTlmfER4EdpoQqQ/en-us_image_0000002497754188.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=513CAD73F84CA46FBEB8DC25A40E531F08CF5361676124EA35FEF0D5AE48489B "Click to enlarge")

**Possible cause**

The maximum data migration duration of a single application is set to 15 minutes. The data migration task fails if it takes more than 15 minutes.

**Solution**

Optimize the code implementation of **BackupExtensionAbility** to complete application data migration within 15 minutes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/_Dz2IfhqQtO3zGnF0ZOLmA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061951Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5122227BEF411DBA6FD33D93593331908560901A296095EDAF9981DF617D0A4C)

Applications that have been connected to the data migration framework can be used only after data migration is complete. Application data can be migrated as quickly as possible to improve user experience.
