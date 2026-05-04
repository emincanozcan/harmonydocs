# Developing a Dynamic Shared Package

DevEco Studio supports the development of [HSPs](../../../../../getting-started/development-fundamentals/application-package-fundamentals/application-package-development-and-usage/hsp/document.md). They are designed to allow for dynamic, on-demand downloading of functionalities for apps/atomic services, and loading of required packages for atomic services. When there are multiple installation packages that require resource sharing, HSPs can also be utilized to reduce the repetitive packing of common resources and code.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/ORvdPj78S2S9GovDYFIkUQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1DF4C2845C48280F53EEE39BC54B5E859145A688C3C82BF05E1AEC482D813EE4)

-   In-app HSP: a type of HSP that is closely coupled with an application bundle name (**bundleName**) during compilation and can be used only by the specified application.
-   Integrated HSP: a type of HSP that is not coupled with any specific application bundle name during the build and release processes and whose bundle name can be automatically replaced by the toolchain with the host application bundle name.

#### Constraints

-   The HSP and its invoking modules must be in the stage model of API version 10 or later.
-   The HSP and its invoking modules must use the modular compilation mode. For details, see [Using Modular Compilation](../../../../../building-an-app/improving-build-efficiency/conducting-modular-compilation/document.md).
-   Since DevEco Studio 6.0.1 Beta1, you can specify the C++ language standard when creating an HSP module.

#### Developing a Dynamic Shared Package

## Creating an HSP Module

1.  Add a module to a project using either of the following methods:
    
    -   Right-click the top of the project directory and choose **New** > **Module** from the shortcut menu.
    -   Select any file in the project directory and choose **File** > **New** > **Module** on the menu bar.
    
2.  Set the template type to **Shared Library** and click **Next**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/8qrayy7ITdWsjailzzrASA/en-us_image_0000002500910136.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C00BFE4322F631EAC7A45D5BA88B4A50F1268D2D87D91D55297436E916B83FFD)
    
3.  On the **Configure New Module** page, set the following parameters and click **Finish** to create an HSP module. Since DevEco Studio 6.0.1 Beta1, you can specify the C++ language standard for your project.
    
    -   **Module name**: name of the new module.
    -   **Device type**: supported device type.
    -   **Enable native**: whether to create a module for invoking C++ code.
    -   **C++ Standard**: C++ standard library, which can be **Toolchain Default**, **C++11**, or **C++14**. This parameter is required only when **Enable native** is toggled on.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/RlzTRklfQhKqpBTOZAo-rg/en-us_image_0000002532750009.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A44D721BC24CE797982F753A53DEBD62F7A333521A47A8FAF6226EBE2F26CD02)
    
    After the creation is complete, the HSP module and related files are generated in the project directory.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ZxqXZJmfRt6WY0cjRAWUSQ/en-us_image_0000002532750011.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D38969DE4F312840885C9537CF903B21312899DB6A5ECEE799D10EE49F1D100D)
    

## Building an HSP Module

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/4w8i_JIXSiyFflRP4Eyocw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5EE92B0A4E24DA86C112765AF2B241BD130F7A26BF7F479296E3345B9D4AF6D1)

If [obfuscation](../../../../../building-an-app/using-obfuscation-for-code-hardening/document.md) is not enabled for the HSP, the HSP will not be obfuscated when it is integrated.

When you have developed the [in-app HSP module](../../../../../getting-started/development-fundamentals/application-package-fundamentals/application-package-development-and-usage/hsp/document.md), select the module name and choose **Build** > **Make Module _${libraryName}_** on the menu bar to build an HSP.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/UwyOE9fISAmUFKvYevqRPw/en-us_image_0000002532750005.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FC7856F3268D655E88EF300DFABB96BC1C4C89834AE012A457BFD6FD6AADF0C1)

By default, a HAR is created automatically with an HSP. Therefore, you can find the .har and .hsp files in the **build** folder of the module directory.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/_PjcOZeSTvq0xo2DEiYU8w/en-us_image_0000002500910138.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C7E3DB2DE32E352048BC0F2A53F07CB1127B9FA85ED9142976E0C00C2E0A89FC)

To share an HSP in an app, you must upload the .tgz file for it to a private repository (see [Obtaining Third-Party Libraries from ohpm-repo](../../ohpm-repo-private-repository-setup-tool/getting-started/document.md#en-us_topic_0000001792256157_%E4%BB%8Eohpm-repo%E8%8E%B7%E5%8F%96%E4%B8%89%E6%96%B9%E5%BA%93)). To generate a .tgz file for an HSP, perform the following:

1.  Click the ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/zruMSr7AT8-RBfJf0ePBSw/en-us_image_0000002500910134.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C064145BDD96379C20BF87FDC7CAD6C8E5775A8614703DAD34FC23390C17F5F8) icon on the toolbar to switch the build mode to release.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/DNWT4P6wT6WBXiKlWyGrKw/en-us_image_0000002500910140.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1C5BD4CA55C2A8F37A5142F90E296783AD53CF9D7EF0DF18D18ABFA5123B1E6D)
    
2.  Select the root directory of the HSP and choose **Build** > **Make Module ${_libraryName_}** to start the build.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/lFOotu6kSj6TALUNHjTqEw/en-us_image_0000002532750007.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=934D1F4A9ECFE25776295E629C6CAAD2656815CD9F148D0326F801040AA9D0C2)
    
    After the build is complete, the .tgz file is generated in the **build** folder. You can then upload it to a private repository for sharing in an app.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/61r3ohC_Q8qzMUzClweB4g/en-us_image_0000002500910130.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062136Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0EBC6855CC5DDE974A0486821B2FD0F65D45D84B38741514066BD05B475FBE15)
