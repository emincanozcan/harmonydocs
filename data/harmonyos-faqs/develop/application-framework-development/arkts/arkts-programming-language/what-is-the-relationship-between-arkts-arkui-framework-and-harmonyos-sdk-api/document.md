# What is the relationship between ArkTS, ArkUI framework, and HarmonyOS SDK/API?

-   **The relationship between ArkTS and ArkUI**
    
    In the HarmonyOS application development ecosystem, ArkTS and ArkUI form a collaborative system between the basic language framework and the upper-layer UI framework.
    
    1.  ArkTS is the official programming language for developing HarmonyOS applications. It features a static type system, modern syntax structure, and core programming paradigm, with a primary focus on service logic implementation and data processing.
    2.  ArkUI is a declarative UI development framework built on ArkTS, specializing in UI description, component-based building, and rendering optimization. By leveraging responsive decorators such as @State and @Prop, it implements automatic synchronization between UI and data.
    
    ArkTS and ArkUI have different positioning. ArkTS is the language base, and ArkUI is the upper-layer framework. ArkTS ensures type safety and provides efficient runtime support for ArkUI, while ArkUI enhances UI development efficiency through DSL extensions. They co-build a complete application development solution.
    
-   **The relationship between the ArkTS language and HarmonyOS SDK/API**
    
    In the HarmonyOS system architecture, ArkTS is the core development language. Its runtime environment and toolchains belong to the development support layer. Upper-layer frameworks such as ArkUI belong to the application framework layer. HarmonyOS SDK encapsulates capabilities provided by the system service layer into development APIs. The ArkTS language can load and call corresponding system capabilities using the import syntax, enabling developers to develop HarmonyOS applications more efficiently.
    
-   **The relationship between the ArkTS, ArkUI, and HarmonyOS SDK frameworks in the HarmonyOS architecture**
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/16AcsGXVRqSXidWT75nShQ/en-us_image_0000002328122873.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062540Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=232E01AC798FD7AFA2D835585151BBFC080BF58D4D7E883B784D0F36EA878867)
