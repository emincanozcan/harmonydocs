# How do I use the third-party library AKI to implement cross-language calls between ArkTS and C/C++?

The interaction between ArkTS and C/C++ involves data conversion during cross-language calling and cross-thread interactions, which can be implemented by using Node-API. For details about the Node-APIs supported by the system, see [Node-API Data Types and APIs](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/napi-data-types-interfaces).

You can also use the third-party library Alpha Kernel Interacting (AKI) to implement cross-language calls. It provides seamless calls between C/C++ and ArkTS using simplified syntactic sugar. AKI also shields the complex internal logic of Node-API, so you do not need to worry about the thread safety and garbage collection of native objects.

1.  Install the dependency.
    
    In the **/entry** directory of the project, run the following command to install the AKI:
    
    cd entry 
    ohpm install @ohos/aki
    
    Add the dependencies to **CMakeLists.txt** (for example, the dynamic library name is **libhello.so**).
    
    \# ...
    
    # 1. Set the AKI root path
    set(AKI\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR}/../../../oh\_modules/@ohos/aki)
    set(CMAKE\_MODULE\_PATH ${AKI\_ROOT\_PATH})
    find\_package(Aki REQUIRED)
    
    # ...
    
    add\_library(entry SHARED napi\_init.cpp)
    # 2. To link the binary dependencies & header file, you need to make sure that the target (e.g. entry) is the same as the target in the add\_library() method
    target\_link\_libraries(entry PUBLIC Aki::libjsbind)
    
    Click **Sync Now** in the upper right corner of the project.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/_b_JXLhxQNiRNaXPhlIGTg/en-us_image_0000002229604253.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=50E61C8E1FFC730DCBFD4135A648003F1662DC75D70C58ADE0DF5C9C9A5A7769)
    
2.  Define APIs in the **napi\_init.cpp** file and export the APIs to ArkTS.
    
    #include <aki/jsbind.h> 
    #include <string>
    // 1. User defined business
    std::string SayHello(std::string msg){  return msg + " too.";}  
     
    // 2. Export business interface
    // Step 1: Register the AKI plugin
    JSBIND\_ADDON(entry) // Register AKI plugin name: This is the compiled \*. so name, following the same rules as Node API
     
    // Step 2: Register FFI Features
    JSBIND\_GLOBAL() 
    { 
      JSBIND\_FUNCTION(SayHello); 
    }
    

The name of the registered AKI addon must be the same as **lib<AKI addon name>** (for example, **libentry.so**) in the **dependencies** field in the module-level oh-package.json5 file.

1.  Export the API of the .so file from **src/main/cpp/types/libentry/index.d.ts**.
    
    export const SayHello: (msg: string) => string;
    
2.  Call the API in the .so file in the ArkTS file.
    
    import aki from 'libentry.so' // \*. so compiled from the project
    
    @Entry
    @Component
    struct Index {
      @State message: string = 'Hello World';
    
      build() {
        Row() {
          Column() {
            Text(this.message)
              .fontSize(50)
              .fontWeight(FontWeight.Bold)
              .onClick(() => {
                console.info(aki.SayHello("hello world")); // Call the API in the .so file.
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    

**Reference**

[AKI](https://gitcode.com/openharmony-sig/aki)
