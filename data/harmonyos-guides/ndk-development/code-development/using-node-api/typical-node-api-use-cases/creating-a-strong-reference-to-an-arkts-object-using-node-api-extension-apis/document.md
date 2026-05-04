# Creating a Strong Reference to an ArkTS Object Using Node-API Extension APIs

HarmonyOS provides the **napi\_strong\_ref** APIs to create strong references, which is more efficient than the **napi\_ref** APIs.

#### When to Use

You can use the **napi\_create\_strong\_reference** API to create a strong reference to an ArkTS object and use the **napi\_get\_strong\_reference\_value** API to obtain the referenced ArkTS object.

#### Available APIs

| API | Description |
| :-- | :-- |
| napi\_create\_strong\_reference | Creates a strong reference to an ArkTS object. |
| napi\_delete\_strong\_reference | Deletes a strong reference. |
| napi\_get\_strong\_reference\_value | Obtains the ArkTS object value associated with a strong reference object. |

#### Sample Code

-   Register the modules.
    
    // napi\_init.cpp
    #include "napi/native\_api.h"
    #include <vector>
    
    // napi\_strong\_ref cannot be used across threads. The example is a single-thread scenario. Do not use this method to declare the reference in service code.
    static napi\_strong\_ref g\_strongRef {};
    static napi\_value NAPI\_Global\_saveOrReplaceObject(napi\_env env, napi\_callback\_info info)
    {
       napi\_value args\[1\]{};
       size\_t argc = 1;
       napi\_get\_cb\_info(env, info, &argc, args, /\* thisVar \*/ nullptr, /\* data \*/ nullptr);
       if (argc < 1) {
          return nullptr;
       }
    
       if (g\_strongRef != nullptr) {
          napi\_delete\_strong\_reference(env, g\_strongRef);
          g\_strongRef = nullptr;
       }
       napi\_create\_strong\_reference(env, args\[0\], &g\_strongRef);
       return nullptr;
    }
    
    static napi\_value NAPI\_Global\_releaseObject(napi\_env env, \[\[maybe\_unused\]\] napi\_callback\_info info)
    {
       if (g\_strongRef != nullptr) {
          napi\_delete\_strong\_reference(env, g\_strongRef);
          g\_strongRef = nullptr;
       }
       return nullptr;
    }
    
    static napi\_value NAPI\_Global\_queryObject(napi\_env env, \[\[maybe\_unused\]\] napi\_callback\_info info)
    {
       napi\_value result {};
       napi\_get\_strong\_reference\_value(env, g\_strongRef, &result);
       return result;
    }
    
    // Register the module.
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
       std::vector<napi\_property\_descriptor> desc{
          {"saveOrReplaceObject", nullptr, NAPI\_Global\_saveOrReplaceObject, nullptr, nullptr, nullptr, napi\_default, nullptr},
          {"releaseObject", nullptr, NAPI\_Global\_releaseObject, nullptr, nullptr, nullptr, napi\_default, nullptr},
          {"queryObject", nullptr, NAPI\_Global\_queryObject, nullptr, nullptr, nullptr, napi\_default, nullptr},
       };
       napi\_define\_properties(env, exports, desc.size(), desc.data());
       return exports;
    }
    EXTERN\_C\_END
    
    static napi\_module demoModule = {
       .nm\_version = 1,
       .nm\_flags = 0,
       .nm\_filename = nullptr,
       .nm\_register\_func = Init,
       .nm\_modname = "entry",
       .nm\_priv = ((void \*)0),
       .reserved = {0},
    };
    
    extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule(void)
    {
       napi\_module\_register(&demoModule);
    }
    
-   API declaration
    
    // index.d.ts
    export const saveOrReplaceObject: <T>(val: T) => void;
    export const queryObject: <T>() => T;
    export const releaseObject: () => void;
    
-   ArkTS sample code
    
    // index.ets
    import testNapi from "libentry.so"
    
    const makeTest = <T>(val: T) => {
       testNapi.saveOrReplaceObject(val);
       const result = testNapi.queryObject<T>();
       testNapi.releaseObject();
       if (val !== result) {
          throw new Error("result not equals to input");
       }
    }
    
    // The following calls are expected to be normal.
    makeTest(0);
    makeTest("0");
    makeTest(true);
    makeTest(BigInt("0"));
    makeTest(\[\]);
    makeTest(new Object());
    makeTest(undefined);
    makeTest(null);
