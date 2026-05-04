# Developing a Static Shared Package

A HAR is a static shared package that can contain code, C++ libraries, resource files, and configuration files (also called profiles). It enables modules and projects to share code of ArkUI components, resources, and more. Unlike a HAP, a HAR cannot be installed or run independently on a device. Instead, it can only be referenced as a dependency of a module.

This section describes how to create a HAR module and compile a shared package. The following figure shows the project structure of a HAR module.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/E5jh9iaFQPWb3NzDF8n9Gw/en-us_image_0000002532750073.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B3861312048AFCB0FA7DC31940EA25BC7A51DDC27E68F5AB7687BB1E84706919)

The fields specific to the HAR module are as follows. Other fields are the same as those of the entry or feature module. For details, see [Project Overview](../../../project-overview/document.md).

-   **libs**: a collection of .so files.
-   **src > main > cpp > types**: a collection of C++ API description files. Subdirectories are divided by **.so**.
-   **src > main > cpp > types > liblibrary > Index.d.ts**: description of the method names, input parameters, and output parameters of C++ APIs.
-   **src > main > cpp > types > liblibrary > oh-package.json5**: descriptions of the entry to the third-party .so package declaration file and the .so package name.
-   **src > main > cpp > CMakeLists.txt**: CMake configuration file, which provides CMake build scripts.
-   **src > main > cpp > napi\_init.cpp**: C++ source code file of the HAR.
-   **Index.ets**: entry to the HAR export declaration.

Since DevEco Studio 6.0.1 Beta1, you can specify the C++ language standard when creating a HAR module.

#### Creating a HAR Module

1.  Right-click the top of the project directory and choose **New** > **Module** from the shortcut menu.
2.  On the **Choose Your Ability Template** page, select **Static Library** and click **Next**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/WSWm2CVPSKqymKoxhBIbiw/en-us_image_0000002500910202.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3C49F8BC9FD68376AD9C07ECF6470EFF519E1959F9EF709FF30338F08E30DB81)
    
3.  On the **Configure New Module** page, set the following parameters and click **Finish** to create a HAR module. Since DevEco Studio 6.0.1 Beta1, you can specify the C++ language standard for your project.
    
    -   **Module name**: name of the new module.
    -   **Device type**: supported device type.
    -   **Enable native**: whether to create a module for invoking C++ code.
    -   **C++ Standard**: C++ standard library, which can be **Toolchain Default**, **C++11**, or **C++14**. This parameter is required only when **Enable native** is toggled on.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/NRRHvzxGSsSfYyl4Ipomnw/en-us_image_0000002532670121.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F4732439F8F1F17F26C4F9994B1578DF71B6D79AC7384C340A3A029CBFAE960A)
    
    After the creation is complete, the HAR module and related files are generated in the project directory.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/n3J1M5anTJSKPISCfudFDQ/en-us_image_0000002532670119.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB061F213849771C40B209E667FAC6CE3B2AC2C89956D6AF2310E46930B2C6B4)
    

#### Building a HAR Module

When the development of a HAR module is complete, select the module name and choose **Build** > **Make Module _${libraryName}_** on the menu bar to compile and build the module into a HAR. The HAR can be referenced by other modules of the same project or be uploaded to the ohpm repository for access by other developers. If some source code files do not need to be packed into the HAR, [create an .ohpmignore file](../../../../../building-an-app/configuring-your-build/building-a-har/document.md#li5533646204511) to configure these files to be ignored.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/bGNexDfWQpOOWZeooBrbaQ/en-us_image_0000002501070038.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6A042923F938C3A242BF12275F638F8A23C8A509F43061769B3E0278A4E63ED8)

A HAR is in .har format and is accessible in the **build** folder of the module directory.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/4Hxo9m1ZSVGGvUu4oRVNLg/en-us_image_0000002500910204.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=307C7CA5C82D5497D1BA43A9622ED5E79BCF995CC80657AC031926873B558833)

During compilation and build, pay attention to the following:

-   C++ code in the HAR module is not directly packaged into the HAR. Instead, it is compiled into an .so file and stored in the **libs** directory of the HAR.
-   The **ResourceTable.txt** file, which enables the editor of DevEco Studio to associate the resource files in the HAR for intelligent code completion, is automatically created if compilation and build is conducted on DevEco Studio. This means that, if a HAR is not compiled and built on DevEco Studio, its resource files cannot be used by the editor for intelligent code completion.
-   If Hvigor 2.5.0-s or later is used, local dependencies (that is, dependencies specified by **dependencies**) in the module are also packaged into the HAR during compilation and build. If any local dependencies (for example, the **cpp/types** directory) are missing, see [FAQs](https://developer.huawei.com/consumer/en/doc/harmonyos-faqs/faqs-compiling-and-building-23).
