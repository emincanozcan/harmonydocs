# How do I encapsulate native functions into a class and export the class to ArkTS for use?

**Question**

There is a C++ library that provides class methods, which are functions defined within a class and bound to the class itself rather than to instances of the class. Can native functions be encapsulated in a class for ArkTS to call?

**Answer**

To enable the native functions to be called via the class, do as follows:

Sample code:

1.  Encapsulate the native functions in a class.
    
    #include "napi/native\_api.h" 
    #include <string> 
     
    static napi\_value Sub(napi\_env env, napi\_callback\_info info) { 
        size\_t requireArgc = 2; 
        size\_t argc = 2; 
        napi\_value args\[2\] = {nullptr}; 
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr); 
        napi\_valuetype valuetype0; 
        napi\_typeof(env, args\[0\], &valuetype0); 
        napi\_valuetype valuetype1; 
        napi\_typeof(env, args\[1\], &valuetype1); 
        double value0; 
        napi\_get\_value\_double(env, args\[0\], &value0); 
        double value1; 
        napi\_get\_value\_double(env, args\[1\], &value1); 
        napi\_value sub; 
        napi\_create\_double(env, value0 - value1, &sub); 
        return sub; 
    } 
    static napi\_value Sum(napi\_env env, napi\_callback\_info info) { 
        size\_t requireArgc = 2; 
        size\_t argc = 2; 
        napi\_value args\[2\] = {nullptr}; 
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr); 
        napi\_valuetype valuetype0; 
        napi\_typeof(env, args\[0\], &valuetype0); 
        napi\_valuetype valuetype1; 
        napi\_typeof(env, args\[1\], &valuetype1); 
        double value0; 
        napi\_get\_value\_double(env, args\[0\], &value0); 
        double value1; 
        napi\_get\_value\_double(env, args\[1\], &value1); 
        napi\_value sum; 
        napi\_create\_double(env, value0 + value1, &sum); 
        return sum; 
    } 
    napi\_value Constructor(napi\_env env, napi\_callback\_info info) { return nullptr; } 
    EXTERN\_C\_START 
    static napi\_value Init(napi\_env env, napi\_value exports) { 
        std::string class\_name = "TestEntryA"; 
        napi\_property\_descriptor desc\[\] = {{"sub", nullptr, Sub, nullptr, nullptr, nullptr, napi\_static, nullptr}, 
                                           {"sum", nullptr, Sum, nullptr, nullptr, nullptr, napi\_static, nullptr}}; 
        napi\_value defined\_class = nullptr; 
        napi\_define\_class(env, class\_name.c\_str(), class\_name.length(), Constructor, nullptr, 2, desc, &defined\_class); 
        const napi\_property\_descriptor exports\_desc\[\] = { 
            {class\_name.c\_str(), nullptr, nullptr, nullptr, nullptr, defined\_class, napi\_default, nullptr}, 
        }; 
        napi\_define\_properties(env, exports, 2, exports\_desc); 
        return exports; 
    } 
    EXTERN\_C\_END
    
2.  Export the class and its functions in the **Index.d.ts** file.
    
    export declare class TestEntryA {
      static sub (a: number, b: number) : number;
      static sum (a: number, b: number) : number;
    }
    
3.  Call the functions via the class from ArkTS.
    
    import { TestEntryA } from 'libfuncencapsulation.so';
    
    @Entry
    @Component
    struct Index {
      @State message: string = 'Function Encapsulation';
    
      build() {
        Row() {
          Column() {
            Text(this.message)
              .fontSize(50)
              .fontWeight(FontWeight.Bold)
              .onClick(() => {
                console.info(\`Test NAPI 2 + 3 = ${TestEntryA.sum(2, 3)}\`);
                console.info(\`Test NAPI 2 - 3 = ${TestEntryA.sub(2, 3)}\`);
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
