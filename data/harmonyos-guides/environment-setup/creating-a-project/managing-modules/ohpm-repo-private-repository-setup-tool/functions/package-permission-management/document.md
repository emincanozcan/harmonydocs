# Package Permission Management

Since version 5.3.0, ohpm-repo supports package-level permission management, enabling fine-grained permission control over the configuration of individual third-party packages, including the package owner, maintainer, and viewer.

The system administrator can set the package to **Authorization Readable** in the [Visibility Configuration](../repository-management/document.md#li183931814142614) dialog box of the repository management page, and add viewers through [whitelist configuration](../repository-management/document.md#li174331117117). When attempting to download/publish/unpublish a package, or edit package tags, a user must have both the corresponding [repository-level permission](../repository-management/document.md#en-us_topic_0000001792256181_%E7%AE%A1%E7%90%86%E4%BB%93%E5%BA%93) and the specific package-level permission. Neither alone is sufficient.

| 
Package Permission Role

 | 

Operations Allowed

 | 

Scenario

 |
| :-- | :-- | :-- |
| 

Owner

 | 

-   Downloading packages
-   Publishing new packages
-   Unpublishing packages
-   Editing package tags

 | 

Package administrator, who requires all control permissions

 |
| 

Maintainer

 | 

-   Downloading packages
-   Publishing packages
-   Editing package tags

 | 

Core developer, who is allowed to update but not delete packages (unpublish packages)

 |
| 

Viewer

 | 

-   Downloading packages

 | 

Members or external collaborators who only need the access permission

 |

On the **Package permissions** page, you can manage the owner, maintainer, and transfer the ownership of the packages you own. You can also view the owner and maintainer of the packages you maintain.

#### Packages Owned

On the **Package Owned** page, you can perform the following operations:

1.  Filtering
2.  Viewing all versions of a package
3.  Managing owners
4.  Managing maintainers
5.  Transferring ownership

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/uWvvCR3yQ6Ws3KyrocJ7Dg/en-us_image_0000002532668747.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BD75FDEA22B27BC097632D7FB103910DADA7F4D27006B1D8E20650C277CEBDF6 "Click to enlarge")

-   Area 1: data filtering area. You can click the funnel icon next to the list title to filter package data. Fuzzy search based on the package name and repository name is supported. For example, you can filter packages whose package name contains **group3** and repository name is **ohpma**. The following figure shows the data filtering result.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/8QSGgFK6TS-KEwT-PrYrBw/en-us_image_0000002532668733.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=63BA812779C3C680653F0A35871505CA95B3EABE9C045F38BEC31429DA7E1FF1 "Click to enlarge")
    
-   Area 2: package version viewing area. You can click the value in the **Number of versions** column to view all versions of the current package.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/dHCZvrR2SqGDrcnagH2v1g/en-us_image_0000002532668741.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD576F6BCE0F5E6B4920A291B8E2E04C600D9261D3216A82BEED4E000B245315 "Click to enlarge")
    
-   Area 3: owner management area. Package owners have permissions to download/publish/unpublish packages and edit package tags. In this area, you can add and delete package owners.
    
    Deletion is prohibited if a package has only one remaining owner. A user cannot be added as an owner if they are already a maintainer of the package. You cannot remove your own owner permissions.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/31AmVAM5Qw63fxbJYbGifg/en-us_image_0000002532668751.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4CB07C0E21CC00D1FB9148792F98A1EF0B40CCA98C80F53E2638EDC2B137DED5 "Click to enlarge")
    
-   Area 4: maintainer management area. Package maintainers have permissions to download/publish packages and edit package tags. In this area, you can add and delete package maintainers. A user cannot be added as a maintainer if they are already an owner of the package.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/2m4Opvh6RVezBWxCm-YJRA/en-us_image_0000002500908842.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=04678AFB155E92A0A4BFA29B2295A14B6F73B2577F3EFFAA080A697EA2C84B18 "Click to enlarge")
    
-   Area 5: ownership transferring area. You can transfer package ownership to another user who is not the current owner or maintainer of the package.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Gppmrqu4R6WtIvYWbgkv1A/en-us_image_0000002532668737.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8B6551504896A9BE39D4226DD7117CD7F9303AEF7F32660818CBAFE30188ECEA "Click to enlarge")
    

#### Packages Maintained

On the **Package Maintained** page, you can perform the following operations:

1.  Filtering
2.  Viewing all versions of a package
3.  Viewing package owners
4.  Viewing package maintainers

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/QHeB8E9DSw-0LLHmEZ1eIg/en-us_image_0000002500908836.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5313947568734BDF558D7BA90E3DD94C5D7F2C2D15296973CEB14E9216C9B154 "Click to enlarge")

-   Area 1: data filtering area. You can click the funnel icon next to the list title to filter package data. Fuzzy search based on the package name and repository name is supported. For example, you can filter packages whose package name contains **a1** and repository name is **ohpm**. The following figure shows the data filtering result.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/6B_spYpmQEqE6LuPUjyzKA/en-us_image_0000002501068694.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9CCE07C7C9032EDCE721C38A84D407638041129AAEA0574D8EA77BF7CC5EDB64 "Click to enlarge")
    
-   Area 2: package version viewing area. You can click the value in the **Number of versions** column to view all versions of the current package.
-   Area 3: package owner viewing area.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/l42D0YVsTLasePBhPX9DHw/en-us_image_0000002501068690.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F76C600EE06CF48DFEAE1E18C54269E05978A8988A3066139C9B3E3A8BD9EF4C "Click to enlarge")
    
-   Area 4: package maintainer viewing area.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/NPAfmHy2TMyK_PPSqZNIRg/en-us_image_0000002501068678.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=455B1277ED1626498A9EA403C4475B429FF77B1CC9124FF23E9CC231FBF416AF "Click to enlarge")
