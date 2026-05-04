# Releasing a Resource Package Download Task

You can create a game resource package download task in AppGallery Connect and choose to use a Huawei CDN or a third-party CDN for this task.

#### Prerequisites

-   You have prepared and encrypted game resource packages. Ensure that these packages are available for use. For details about the supported resource package formats, click [here](../../../faqs/game-resource-acceleration-service/what-types-of-resource-package-formats-are-supported-for-upload-to-huawei-cdns/document.md).
-   Game resource packages can be hosted on a Huawei CDN or third-party CDN. If you want to use a third-party CDN, upload your resource packages to third-party CDN servers in advance. If you want to use a Huawei CDN, you need to upload the resource packages to AppGallery Connect. The size of each resource package in a download task cannot exceed 2 GB, and the total size of resource packages in all tasks cannot exceed 150 GB.

#### Going to the Request Page

Sign in to [AppGallery Connect](https://developer.huawei.com/consumer/en/service/josp/agc/index.html), click **Apps and atomic services**, and click your game from the game list. Go to **Distribute** > **Services** > **Resource package background download** and click **Request** on the right of the page.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/cw_eAcVpRqee4ZI36zI60Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=78A20947D7750FD83CE10E10B944C8CEE90702295F93C4DBFA284F286FE5364F)

-   If any resource package download task is in reviewing, ready, released, or suspended state, the **Request** button will be disabled. You can click the button only after stopping the task.
-   For details about the task statuses, please refer to [Download Task Status Description](#en-us_topic_0000002179265860_en-us_topic_0000002177341213_section136921536143919).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/S2ADR-HlRHiuPaPIXaST7w/en-us_image_0000002517956387.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BB1A5E9F5E08BA7EB6CEC6C378B873B87C5B93B6EDBE5788F87B8460387840C2)

#### Creating a Download Task

## Resource Package Download Method 1: Using a Third-Party CDN

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/ZNBtY_F4REmRi3gdj0RdRA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99F8BF2B21A8BC44DA14D2A1FA8A3500CC8F291AE875CDD7FEE00D5CF724302D)

Ensure that your resource packages have been uploaded to third-party CDN servers.

On the resource package background download page, configure the resource package information and click **Submit** to submit the download task. Alternatively, you can click **Save draft** to save the task as draft and edit it later.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/y9fI83m4Q6WAVVV4CPLQ-g/en-us_image_0000002518036423.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1AC5675FA92FCCBD6E759A7645A48E8DDDCE7DCBB25E090FDD0353FB8968AB86)

| 
Parameter

 | 

Description

 |
| :-- | :-- |
| 

Download type

 | 

Select the downloader to be used.

-   If your app does not have a downloader, select **Extension-initiated system-managed download**. The system's downloader provided by Huawei will be used to download game resource packages.
-   If your app has a downloader, select **Extension-initiated coordinated download**. Your app's downloader will be used to download game resource packages.

 |
| 

CDN

 | 

Select **Use third-party CDN**.

 |
| 

Specify time period

 | 

Time period for users to request downloading game resource packages from third-party CDN servers. The setting procedure is as follows:

1.  Toggle on the **Specify time period** switch.
2.  Click **Add time period** and specify the start time and end time. You can add up to 20 time periods that do not overlap with each other.

 |
| 

Package size

 | 

Enter the size of resource packages that have been uploaded to the third-party CDN servers.

 |
| 

CDN domain name trustlist

 | 

You can add up to 20 values separated by commas (,).

 |

## Resource Package Download Method 2: Using a Huawei CDN

On the resource package background download page, configure the resource package information. The procedure is as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/OqScpvpOQ6imiIhYvQSvNQ/en-us_image_0000002518036549.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5A98DF727F13F164F9D45EA94135839D7137FF087E9518D13F2D1BB593A8F043)

1.  Set **Download type** to **Extension-initiated system-managed download**.
2.  Set **CDN** to **Use Huawei CDN**.
3.  **Set the start time and end time for resource package download**. The following table lists detailed requirements.
    
    | 
    Requirement
    
     | 
    
    Example
    
     |
    | :-- | :-- |
    | 
    
    Both the start time and end time take effect based on the local time on user devices.
    
     | 
    
    \-
    
     |
    | 
    
    Both the start time and end time are accurate to day.
    
     | 
    
    -   If the start time is set to April 2, 2024, the default start time is 00:00 on April 2, 2024.
    -   If the end time is set to April 10, 2024, the default end time is 23:59 on April 10, 2024.
    
     |
    | 
    
    The maximum interval between the start time and end time is 14 days.
    
     | 
    
    \-
    
     |
    | 
    
    A resource package download task can be released only after your request is approved by Huawei operations personnel. Therefore, submit your request one to three days in advance to allow Huawei operations personnel sufficient time for review.
    
     | 
    
    When requesting a resource package download task, you set the start time to April 2, 2024 and end time to April 10, 2024.
    
    If the resource package download task was officially released on April 5, 2024 after being approved by Huawei operations personnel, the actual start time of the task was April 5, 2024.
    
     |
    | 
    
    Game resource packages can be retained on user devices for a maximum of 14 days. Set the start time properly based on the initial release time or version update time of your game.
    
     | 
    
    When requesting a resource package download task, you set the start time to April 2, 2024 and end time to April 10, 2024.
    
    The task was approved and officially released on April 2, 2024. Then, user devices that meet specified conditions would download the resource packages until the task ended on April 10, 2024.
    
    If you released the latest game version to HUAWEI AppGallery on April 25, the game resource packages downloaded to user devices would have been automatically deleted because they could be retained on user devices for a maximum of 14 days. As a result, users with the latest game version would be unable to load these packages.
    
     |
    | 
    
    If the start time is set but later changed, the end time will be automatically cleared. You need to set the start time and end time again.
    
     | 
    
    \-
    
     |
    | 
    
    If the approval time is later than the end time of a resource package download task, the task status will directly change to **Task finished** after the approval.
    
     | 
    
    \-
    
     |
    
4.  **Enter the resource package version number:** The version number is used to trace download tasks of different resource packages. The version number must be an integer containing a maximum of nine digits and must be greater than the version numbers of created tasks. When you edit a resource package download task in **Draft**, **Ready**, or **Task finished** state, the resource package version number cannot be lower than the existing version number.
5.  **Upload resource packages:** Click **Upload** next to **Resource package** and upload prepared game resource packages.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/D4eVuQ8HQ2eTRxLkFLoG0A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C6904498887EC1EFD359B3DB4055827DD47033B2A31191605906C4922AA5E4F5)
    
    -   The total size of resource packages that can be uploaded to a Huawei CDN by each developer cannot exceed 150 GB, and the resource package files of historical tasks can be retained for a maximum of six months.
    -   If a message is displayed during resource package upload, indicating that the Huawei CDN storage is full, you can free up space by deleting obsolete resource packages or download tasks.
    
    The following table lists the resource package statuses during the upload process.
    
    | 
    Resource Package Status
    
     | 
    
    Handling Description
    
     |
    | :-- | :-- |
    | 
    
    Uploading... Progress: x%
    
     | 
    
    Wait until the resource package upload is complete. To stop the upload, click **Cancel upload**.
    
     |
    | 
    
    Upload failed
    
     | 
    
    Check whether the network is normal and whether the resource package is too large. If everything is normal, click **Delete** to delete the resource package and upload it again.
    
     |
    | 
    
    Scanning
    
     | 
    
    Wait until the resource package scanning is complete.
    
     |
    | 
    
    May contain virus
    
     | 
    
    Click **Delete** to delete the resource package, check whether the package contains viruses, repair the resource package, and upload it again.
    
     |
    | 
    
    No risks detected
    
     | 
    
    This indicates that the resource package is uploaded successfully.
    
     |
    
6.  (Optional) Set **hotversion**. You can use **hotversion** to specify the subdirectories for resource package files.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/5PNDpr8FQQSplxHu1TWBJQ/en-us_image_0000002485676768.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8480D454D617DCBC574166A31CD7BC348511A144F4A69E5B6A3F17E85F23F8FE)
    
    For example, if the resource package version number is 2.1 and **hotversion** is set to **2.1.0**, the storage paths of resource package files are as follows:
    
    └──appid  10035                              // Game app ID.
       ├──v2.1/                                  // Resource package version number.
       │  ├──v2.1.0/                              // Value of **hotversion**.
       │  │  ├──button.png?v=20240223            // Resource package file.
       │  │  ├──font.ttf?v=20240210              // Resource package file.
       │  │  └──font.ttf?v=20240213              // Resource package file.
       │  └──v2.1.1/                             // Value of **hotversion**.
       │     └──font.ttf?v=20240214             // Resource package file.
       └──v2.0/ 
    
7.  **Submit the resource package download task:** You can click **Submit** to submit the task now. Alternatively, you can click **Save draft** to save the task as draft and edit it later.

#### Submitting a Download Task

For a task that has been submitted in [Creating a Download Task](#en-us_topic_0000002179265860_en-us_topic_0000002177341213_section1494105011355), skip this section.

For a task that has been saved as draft in [Creating a Download Task](#en-us_topic_0000002179265860_en-us_topic_0000002177341213_section1494105011355), continue to edit and submit it as follows:

1.  Find a task in **Draft** state from the list and click **Edit** in the **Operation** column. The request details page is displayed.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/nxJ4NxSqRnqc0azMKuhlZA/en-us_image_0000002517992159.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0BBD34FCA60AABB8FC3B03AB2BD9FE541191773E6EA76BDDEA8DEE80909BE802)
    
2.  Configure the resource package information. For details, please refer to [Creating a Download Task](#en-us_topic_0000002179265860_en-us_topic_0000002177341213_section1494105011355). Then, click **Submit** to submit the task. The task status will change to **Ready**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/VQ4Z4IKYSbGG-ObnPNGpYQ/en-us_image_0000002485836792.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8DE27CE7E80B8FD755810EEA08D1914F112D6D3BC915A107377C85ACAC6DA88C)
    

#### Testing the Download Functions

Before releasing a resource package download task in **Ready** state, test whether its resource packages can be successfully downloaded.

## Enabling the Resource Package Auto Update Function

On a test device running HarmonyOS 5.1.0 or later, open **GameCentre**, go to **Me** > **Settings** > **Manage service** > **Games Services**, and toggle on **Auto-update resource packages**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/4i8W7nKZQASwGHVEytqcTg/en-us_image_0000002518072287.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6B4584C2C97B34B10375B02895EB8C2071F17FD98851148D54C1486AA69159C9 "Click to enlarge")

## Configuring Test Device UDIDs

1.  Run the following command to obtain the UDID of a test device:
    
    hdc shell bm get --udid
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/k_xNE3hzT4qjufQVHGAyRg/en-us_image_0000002517957269.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5077BD53E7694404FF93119D75B77720D38E1C4BFC43727BA24298EC0EC7E39A)
    
2.  Click **Edit** next to **Test devices** in AppGallery Connect.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/B61QvMYdTj-LTIj9FZR-WA/en-us_image_0000002485677440.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C439035E1890029CC5169B71741B7350F82C9F0D8E7495E69C2BAC7A1F43270A)
    
3.  Enter up to 10 test device UDIDs separated by commas (,) in the text box. Then, click **Save**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/GHFVWBApS22UVvWVPPnHNg/en-us_image_0000002517957409.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A40DD9136BFCA5287AC6168B34ADBB1A32A02726FC7B4374B1A610FA65599F3D)
    

## Testing Procedure

1.  If the game has not been installed, install it.
    
    // Run the following command to install the game:
    // The package name **entry-default-signed.hap** is only an example. Replace it with the actual package name of your project.
    hdc install .\\entry-default-signed.hap
    
2.  If the game has been installed, simulate a scenario where the test device is idle.
    
    // Run the following command to make the test device meet the idle conditions:
    hdc shell hidumper -s 1904 -a "-s 66272 7800"
    
3.  Test whether resource package download in the system background is triggered in the preceding two scenarios by checking the notification panel of the test device. If the notification panel shows a download task, the system background download function passes the test.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/y4Un-Fj_S9iI7FNrS3N7hQ/en-us_image_0000002485837502.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8FFCF4B87558CF72B7CD67E650E7E9322AA270CB6633D0E94AF7D5AEA31A1BB6 "Click to enlarge")
    

#### Releasing a Download Task

1.  To release a download task in **Ready** state, click **Release** in the **Operation** column.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/djTd1MTSSSi1_mc2Hh--Lg/en-us_image_0000002485837552.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A1DA93D9473064D1F1247AAC785F234ED0EFFA39B080597BD49F922CA0A0A8FA)
    
    Click **OK** in the displayed dialog box.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/AlAKfJw9Q8KGND7qpDUOiQ/en-us_image_0000002485677594.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2679B2C80B2E3D859E691456DED94F9C5E8E596EB9DBC51FC18A3A4061453DA6)
    
    After the task is released, Huawei operations personnel will review the task within one to three working days.
    
    After the task is approved, the game resource packages will be pushed to user devices that meet specific requirements within the specified period.
    
2.  To stop a released task, click **Stop** in the task list.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/RF8ltS7eTSqtyZZ3DalK9A/en-us_image_0000002485837596.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062052Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=137E8D06CAF8AC729F3C1581D6FF432CFC998DAC2FDD8FAFD4FFFBD7A45A50EB)
    
    After a task is stopped, the system will no longer automatically download the resource packages. Game resource packages that have been downloaded on user devices will not be deleted immediately. Instead, downloaded game resource packages that have been retained for more than 7 x 24 hours will be deleted during the next automatic update.
    

#### Download Task Status Description

| 
No.

 | 

Status

 | 

Description

 |
| :-- | :-- | :-- |
| 

1

 | 

Draft

 | 

After you configure the resource package information about a task and save it as draft, the task enters the **Draft** state and can be edited or deleted.

 |
| 

2

 | 

Ready

 | 

After you submit a task, it enters the **Ready** state. For such a task, you can test the resource package download functions. A task in **Ready** state can be released or stopped.

 |
| 

3

 | 

Reviewing

 | 

After you click **Release** for a task in **Ready** state, the task enters the **Reviewing** state. No operation can be performed on a task in **Reviewing** state.

 |
| 

4

 | 

Rejected

 | 

After Huawei operations personnel reject a task submitted for review, the task enters the **Rejected** state. A task in **Rejected** state can be edited.

 |
| 

5

 | 

Released

 | 

After Huawei operations personnel approve a task submitted for review, the task enters the **Released** state. A task in **Released** state can only be stopped.

 |
| 

6

 | 

Task finished

 | 

After the execution of a task is complete or the task is stopped by Huawei operation personnel, the task enters the **Task finished** state.

 |
| 

7

 | 

Task suspended

 | 

After Huawei operations personnel suspend a task, the task enters the **Task suspended** state.

 |
