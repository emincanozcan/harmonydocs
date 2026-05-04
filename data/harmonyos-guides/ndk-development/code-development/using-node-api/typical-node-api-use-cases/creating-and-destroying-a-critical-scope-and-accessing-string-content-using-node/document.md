# Creating and Destroying a Critical Scope and Accessing String Content Using Node-API Extension APIs

The Node-API extension APIs **napi\_open\_critical\_scope** and **napi\_close\_critical\_scope** are used to open and close a critical scope, respectively.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/Y3ye3RVtQhyKBQqQtv6RaA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062132Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=591E8EC7487E93BF813E22E2F13400B8AD6B2E98DCDDCA0ED22F3FB54FC7CB14)

Non-critical APIs cannot be used in a critical scope, and only one critical scope can be opened in an execution environment. You are advised to open a critical scope only when critical APIs are required, and close the scope in a timely manner after the APIs are used.

#### When to Use

Before calling critical APIs, you must open a critical scope using **napi\_open\_critical\_scope** and call the APIs in the critical scope.

After the critical scope is closed, do not use the critical API or its return result. Otherwise, the program may crash or data may be damaged.

#### Opening and Closing a Critical Scope and Using Critical APIs

| API | Description | Status Code for Executions Outside the Critical Scope |
| :-- | :-- | :-- |
| napi\_open\_critical\_scope | Opens a critical scope. | NA |
| napi\_close\_critical\_scope | Closes a critical scope. | napi\_generic\_failure |
| napi\_get\_buffer\_string\_utf16\_in\_critical\_scope | Obtains the UTF-16 encoding memory buffer data of an ArkTS string. | napi\_generic\_failure |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/D8QIk3HOR2m4m8wU9sY-ow/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062132Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F2C09A831A1AF90932B80A4733D4C84FBE7396989B36BF8519CCEF0748B0833C)

1.  To obtain the memory buffer of an ArkTS string stored in UTF-16-encoding format, use **napi\_get\_buffer\_string\_utf16\_in\_critical\_scope**. Otherwise, an error will be returned.
    
2.  **napi\_create\_string\_utf16** and **napi\_create\_string\_utf8** are used to pass the input data to the VM in the specified encoding format. These functions do not control the internal storage encoding format of strings in the VM.
    

#### Sample Code

-   Register the modules.
    
    // napi\_init.cpp
    #include <string>
    #include <string\_view>
    #include <vector>
    
    #include "napi/native\_api.h"
    
       // Use the C++ RAII mechanism to manage the critical scope, ensuring that the critical scope is closed.
       // This is only an example. You can also use other encapsulation methods or the original API.
       class MyCriticalScope
    {
       napi\_env env\_{};
       napi\_critical\_scope scope\_{};
    
    public:
       explicit MyCriticalScope(napi\_env env) : env\_(env)
       {
          if (napi\_open\_critical\_scope(env, &scope\_) != napi\_ok)
          {
                // If the operation fails, perform necessary error handling or maintenance information supplementation. Details are omitted here.
                // Common failure cause: env is not a valid Node-API execution context (for example, env is nullptr).
          }
       }
       ~MyCriticalScope()
       {
          Close();
       }
       inline void Close()
       {
          if (scope\_ == nullptr)
          {
                return;
          }
          // Close the critical scope in the destructor.
          if (napi\_close\_critical\_scope(env\_, scope\_) != napi\_ok)
          {
                // If the operation fails, perform necessary error handling or maintenance information supplementation. Details are omitted here.
                // Common causes:
                // 1. The critical scope is closed repeatedly.
                // 2. env is not a valid Node-API execution context (for example, env is a null pointer).
                // 3. scope is not a valid critical scope handle (for example, scope is a null pointer).
          }
          scope\_ = nullptr;
       }
    };
    
    // Secondary encapsulation method, which is used to copy the underlying buffer of an ArkTS string if failing to obtain the buffer.
    static std::vector<char16\_t> GetValueStringUtf16(napi\_env env, napi\_value value)
    {
       size\_t strLength{};
       if (napi\_get\_value\_string\_utf16(env, value, nullptr, 0, &strLength) != napi\_ok) {
          return {};
       }
       /\* The Node-API requires that the buffer length be greater than the string length, which is used to write the end flag of the C string.
          Therefore, to obtain the complete string, the buffer size must be the string length plus 1.\*/
       std::vector<char16\_t> result(strLength + 1);
       if (napi\_get\_value\_string\_utf16(env, value, result.data(), result.size(), &strLength) != napi\_ok) {
          return {};
       }
       return result;
    }
    
    static napi\_value NAPI\_Global\_getBufferStringUtf16(napi\_env env, napi\_callback\_info info)
    {
       napi\_value args\[1\]{};
       size\_t argc = 1;
       napi\_get\_cb\_info(env, info, &argc, args, /\* thisVar \*/ nullptr, /\* data \*/ nullptr);
       // The number of passed-in parameters is less than the minimum number of required parameters.
       if (argc < 1) {
          return nullptr;
       }
       napi\_valuetype argType;
    
       // The parameter is not a string.
       if (napi\_typeof(env, args\[0\], &argType) != napi\_ok || argType != napi\_string) {
          return nullptr;
       }
    
       uint32\_t returnCode = 0;
       {
          \[\[maybe\_unused\]\] MyCriticalScope scope(env);
          size\_t bufSize{};
          const char16\_t \*buf{};
          std::vector<char16\_t> copied{}; // Reserved for fallback when the buffer fails to be obtained
          std::u16string\_view str;
    
          if (napi\_get\_buffer\_string\_utf16\_in\_critical\_scope(env, args\[0\], &buf, &bufSize) == napi\_ok)
          {
                str = std::u16string\_view(buf, bufSize);
          } else {
                scope.Close();
                copied = GetValueStringUtf16(env, args\[0\]);
                str = std::u16string\_view(copied.data(), copied.size());
                returnCode |= (1 << 1);
          }
    
          // do something with str
          if (str == u"测试字符串") {
                returnCode |= 1;
          }
       }
    
       napi\_value returnResult{};
       napi\_create\_int32(env, returnCode, &returnResult);
       return returnResult;
    }
    
    // Register the module.
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
       std::vector<napi\_property\_descriptor> desc{{"getBufferStringUtf16", nullptr, NAPI\_Global\_getBufferStringUtf16,
                                                    nullptr, nullptr, nullptr, napi\_default, nullptr}};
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
    export const getBufferStringUtf16: (str: string) => number;
    
-   ArkTS sample code
    
    // index.ets
    import testNapi from "libentry.so"
    
    const makeTest = (str: string) => {
       console.info(\`status code of get buffer on "${str}": ${testNapi.getBufferStringUtf16(str)}\`);
    }
    
    makeTest("hello world"); // Expected result: 2 or 0
    makeTest("你好");        // Expected result: 0 or 2
    makeTest("测试字符串");   // Expected result: 1 or 3
