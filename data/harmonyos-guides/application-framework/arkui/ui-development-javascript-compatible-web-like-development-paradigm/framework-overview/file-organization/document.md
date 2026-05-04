# File Organization

#### Directory Structure

The following figure shows the typical directory structure of the JavaScript module (**entry/src/main/js/module**) for an application with feature abilities (FA) using JavaScript APIs.

**Figure 1** Directory structure

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/RW66xJxBSI-lJbUEiF-E1w/en-us_image_0000002568684611.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061941Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D4DD889AF0C407CD23FD2F74BBE57406FADA882C01E1193409DD779A0B5529C7)

**Figure 2** Directory structure for [multiple instances](../../../../ability-kit/fa-model-development/fa-model-application-components/pageability-component-development/pageability-launch-type/document.md) resource sharing

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/IabeWOk9RIat_X_vi-lpAQ/en-us_image_0000002568764621.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061941Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CAB3FFD0FDF0393984B5CAD95CB740A495A2A2114C7D0BAFFD90BACFA31D4B06)

Functions of the files are as follows:

-   **.hml** files describe the page layout.
    
-   **.css** files describe the page style.
    
-   **.js** files process interactions between pages.
    

Functions of the folders are as follows:

-   The **app.js** file manages global JavaScript logics and application lifecycle. For details, see [app.js](../app-js/document.md).
    
-   The **pages** directory stores all component pages.
    
-   The **common** directory stores public resource files, such as media resources, custom components, and **.js** files.
    
-   The **resources** directory stores resource configuration files, for example, for multi-resolution loading. For details, see [Resource Limitations and Access](../resource-limitations-and-access/document.md).
    
-   The **share** directory is used to configure resources shared by multiple instances. For example, images and JSON files in this directory can be shared by **default1** and **default2** instances.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/l_ElhfynQ4WtOmqK0N8asQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061941Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=219CD9E18385C99FCC0F2630CE7B64A7232F2577029B3CC66B2CB806D156867D)

-   The **i18n** and **resources** folders cannot be renamed.
    
-   If the same resource name and directory are used under the **share** directory and the instance (**default**) directory, the resource in the instance directory will be used when you reference the directory.
    
-   The **share** directory does not support **i18n**.
    
-   You should create the optional folders (shown in the directory structure) as needed after you create the project in DevEco Studio.
    

#### File Access Rules

Application resources can be accessed via an absolute or relative path. An absolute path starts with a slash (/), and a relative path starts with **./** or **../**. The rules are as follows:

-   To reference a code file, use a relative path, for example, **../common/utils.js**.
    
-   To reference a resource file, use an absolute path, for example: **/common/xxx.png**.
    
-   Store code files and resource files in the **common** directory and access the files in a required fashion.
    
-   In a **.css** file, use the **url()** function to create a URL, for example, **url(/common/xxx.png)**.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/1IeizlO8SeC-NLtmXJNacQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061941Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F6E26E163471BFEB0EEE6232A5C1E88C9E0F71B63F898E34496BC69282667ABA)

When code file A needs to reference code file B:

-   If code files A and B are in the same directory, you can use either a relative or absolute path in code file B to reference resource files.
    
-   If code files A and B are in different directories, you must use an absolute path in code file B to reference resource files. The reason is that the directory of code file B changes during Webpack packaging.
    
-   Use an absolute path if you want to dynamically change the resource file path through data binding in a **.js** file.
    

#### Media File Formats

**Table 1** Supported image formats

| Format | File Type |
| :-- | :-- |
| BMP | .bmp |
| GIF | .gif |
| JPEG | .jpg |
| PNG | .png |
| WebP | .webp |

**Table 2** Supported video formats

| Format | File Type |
| :-- | :-- |
| H.264 AVC | .3gp |
| Baseline Profile (BP) | .mp4 |
