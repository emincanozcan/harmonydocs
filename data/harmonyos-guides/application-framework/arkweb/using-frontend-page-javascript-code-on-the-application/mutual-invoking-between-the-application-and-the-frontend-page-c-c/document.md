# Mutual Invoking Between the Application and the Frontend Page (C/C++)

This guide applies to the communication between ArkWeb applications and frontend pages. You can use the ArkWeb native APIs to conduct the service communication mechanism (native JSBridge for short) based on the application architecture.

For details about how to optimize the performance of JSBridge, see [JSBridge Optimization Solution](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-web-develop-optimization#section58781855115017).

#### Applicable Application Architecture

If an application is developed using ArkTS and C++ language, or if its architecture is close to that of an applet and has a built-in C++ environment, you are advised to use [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi) and [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi) provided by ArkWeb on the native side to implement the JSBridge capabilities.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/LPPeomVOQiu2apaoOkYVdQ/en-us_image_0000002537765002.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061947Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D3694F02106353306A8E3C0605E29C26EC5A8EB070F3312596499434E5A779BC)

The preceding figure shows a general architecture of applets with universal applicability. In this architecture, the logical layer depends on a JavaScript runtime built in an application, and the runtime runs in an existing C++ environment. The logic layer can communicate with the view layer (in which ArkWeb as the renderer) in the C++ environment through the native API, instead of using the ArkTS **JSBridge** API in the ArkTS environment.

The figure on the left shows that the application needs to invoke the ArkTS environment and then the C++ environment to build an applet using the ArkTS **JSBridge** API. Using the native **JSBridge** API is more efficient because the switching between the ArkTS and C++ environments is not required, as shown in the figure on the right.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/eSXG0jeGTJa5MzIv-3zSoQ/en-us_image_0000002537924942.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061947Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72A0783530C719A7D879F1FEE9B60413BE937B0A864538F7A7A3FE8D5A239A98)

The native JSBridge APIs are provided to avoid unnecessary switching to the ArkTS environment and allow callback to run in non-UI threads to avoid UI blocking.

#### Using Native APIs to Implement JSBridge Communication (Recommended)

In the previous version, the return value of native synchronization APIs is fixed to void. However, to meet service requirements, alternative APIs are introduced since API version 18 to support return values of the Boolean and string types.

In addition, the [permission](#invoking-application-functions-on-the-frontend-page) field is added for the synchronous API [registerJavaScriptProxyEx](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#registerjavascriptproxyex) and asynchronous API [registerAsyncJavaScriptProxyEx](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#registerasyncjavascriptproxyex) to control the invoking permission.

## Substitute APIs

| Unrecommended API | Substitute API | Description |
| :-- | :-- | :-- |
| ArkWeb\_OnJavaScriptProxyCallback | ArkWeb\_OnJavaScriptProxyCallbackWithResult | Defines a callback used when the proxy method is executed. |
| ArkWeb\_ProxyMethod | ArkWeb\_ProxyMethodWithResult | Defines a proxy method. |
| ArkWeb\_ProxyObject | ArkWeb\_ProxyObjectWithResult | Defines a proxy object. |
| registerJavaScriptProxy | registerJavaScriptProxyEx | Registers a JavaScript object with the window. Synchronous APIs of this object can then be invoked in the window. |
| registerAsyncJavaScriptProxy | registerAsyncJavaScriptProxyEx | Registers a JavaScript object with the window. Asynchronous APIs of this object can then be invoked in the window. |

## Binding the Native API to ArkWeb

-   The **ArkWeb** component is declared on the ArkTS side. You need to define a **webTag** and transfer it to the native application side using Node-API. The **webTag** is used as a unique identifier of the corresponding component when an ArkWeb native API is used.
    
-   ArkTS side:
    
    // Define a webTag and transfer it as an input parameter when WebviewController is created to establish the mapping between controller and webTag.
    webTag: string = 'ArkWeb1';
    controller: webview.WebviewController = new webview.WebviewController(this.webTag);
    // ...
    // In the aboutToAppear method, pass webTag to the C++ side through the Node-API. The C++ side uses webTag to uniquely identify the Web component.
    aboutToAppear() {
      console.info('aboutToAppear');
      // Initialize the web Native Development Kit.
      testNapi.nativeWebInit(this.webTag);
    }
    
-   C++ Side:
    
    // Parse and store the webTag.
    static napi\_value NativeWebInit(napi\_env env, napi\_callback\_info info)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit NativeWebInit start");
        size\_t argc = 1;
        napi\_value args\[1\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit NativeWebInit webTag:%{public}s", webTagValue);
    
        // Save the webTag in the instance object.
        jsbridge\_object\_ptr = std::make\_shared<JSBridgeObject>(webTagValue);
        // ...
    }
    

## Obtaining API Struct Using the Native API

On the ArkWeb native side, you need to obtain the API struct before invoking the native API in the struct. Through [OH\_ArkWeb\_GetNativeAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-interface-h#oh_arkweb_getnativeapi), you can obtain the structs of [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi) and [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi) based on the input parameter **type**. [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi) corresponds to [web\_webview.WebviewController API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webviewcontroller) on the ArkTS side, and [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi) corresponds to [ArkWeb Component API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-basic-components-web) on the ArkTS side.

static ArkWeb\_ControllerAPI \*controller = nullptr;
static ArkWeb\_ComponentAPI \*component = nullptr;
// ...
controller = reinterpret\_cast<ArkWeb\_ControllerAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_CONTROLLER));
component = reinterpret\_cast<ArkWeb\_ComponentAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_COMPONENT));

## Registering Component Lifecycle Callback on the Native Side

Register the component lifecycle callback using [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi). Before calling the API, you are advised to use [ARKWEB\_MEMBER\_MISSING](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-type-h#macros) to check whether the function struct has the corresponding pointer to avoid crash caused by mismatch between the SDK and the device ROM.

if (!ARKWEB\_MEMBER\_MISSING(component, onControllerAttached)) {
    component->onControllerAttached(
        webTagValue, ValidCallback, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onControllerAttached func not exist");
}

if (!ARKWEB\_MEMBER\_MISSING(component, onPageBegin)) {
    component->onPageBegin(webTagValue, LoadStartCallback, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageBegin func not exist");
}

if (!ARKWEB\_MEMBER\_MISSING(component, onPageEnd)) {
    component->onPageEnd(webTagValue, LoadEndCallback, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageEnd func not exist");
}

if (!ARKWEB\_MEMBER\_MISSING(component, onDestroy)) {
    component->onDestroy(webTagValue, DestroyCallback, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onDestroy func not exist");
}

## Invoking Application Functions on the Frontend Page

Register the application functions with the frontend page through [registerJavaScriptProxyEx](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#registerjavascriptproxyex). The registration takes effect after the next loading or reloading.

// Register an object.
OH\_LOG\_Print(
    LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit RegisterJavaScriptProxy begin");
ArkWeb\_ProxyMethodWithResult method1 = {
    "method1", ProxyMethod1, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
ArkWeb\_ProxyMethodWithResult method2 = {
    "method2", ProxyMethod2, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
ArkWeb\_ProxyMethodWithResult methodList\[2\] = {method1, method2};
// Call the Native Development Kit API to register an object.
// In this case, you can use proxy.method1 and proxy.method2 to call ProxyMethod1 and ProxyMethod2 in this file on HTML5 pages.
ArkWeb\_ProxyObjectWithResult proxyObject = {"ndkProxy", methodList, 2};
controller->registerJavaScriptProxyEx(webTag, &proxyObject, "");

-   The **permission** parameter is a JSON string as follows:

{
  "javascriptProxyPermission": {
    "urlPermissionList": \[       // Object-level permission. If it is granted, all methods are available.
      {
        "scheme": "resource",    // Exact match. The value cannot be empty.
        "host": "rawfile",       // Exact match. The value cannot be empty.
        "port": "",              // Exact match. If the value is empty, it is not checked.
        "path": ""               // Prefix match. If the value is empty, it is not checked.
      },
      {
        "scheme": "https",       // Exact match. The value cannot be empty.
        "host": "xxx.com",       // Exact match. The value cannot be empty.
        "port": "8080",          // Exact match. If the value is empty, it is not checked.
        "path": "a/b/c"          // Prefix match. If the value is empty, it is not checked.
      }
    \],
    "methodList": \[
      {
        "methodName": "test",
        "urlPermissionList": \[   // Method-level permission.
          {
            "scheme": "https",   // Exact match. The value cannot be empty.
            "host": "xxx.com",   // Exact match. The value cannot be empty.
            "port": "",          // Exact match. If the value is empty, it is not checked.
            "path": ""           // Prefix match. If the value is empty, it is not checked.
          },
          {
            "scheme": "resource",// Exact match. The value cannot be empty.
            "host": "rawfile",   // Exact match. The value cannot be empty.
            "port": "",          // Exact match. If the value is empty, it is not checked.
            "path": ""           // Prefix match. If the value is empty, it is not checked.
          }
        \]
      },
      {
        "methodName": "test11",
        "urlPermissionList": \[   // Method-level permission.
          {
            "scheme": "q",       // Exact match. The value cannot be empty.
            "host": "r",         // Exact match. The value cannot be empty.
            "port": "",          // Exact match. If the value is empty, it is not checked.
            "path": "t"          // Prefix match. If the value is empty, it is not checked.
          },
          {
            "scheme": "u",       // Exact match. The value cannot be empty.
            "host": "v",         // Exact match. The value cannot be empty.
            "port": "",          // Exact match. If the value is empty, it is not checked.
            "path": ""           // Prefix match. If the value is empty, it is not checked.
          }
        \]
      }
    \]
  }
}

## Invoking Frontend Page Functions on the Application

Use [runJavaScript](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#runjavascript) to call the frontend page function.

// Construct a struct executed in runJS.
char\* jsCode = "runJSRetStr()";
ArkWeb\_JavaScriptObject object = {(uint8\_t \*)jsCode, bufferSize, &JSBridgeObject::StaticRunJavaScriptCallback,
                                     static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
// Call runJSRetStr() of the frontend page.
controller->runJavaScript(webTagValue, &object);

## Sample Code

-   Frontend page code:
    
    <!-- entry/src/main/resources/rawfile/runJS.html -->
    <!-- runJS.html -->
    <!DOCTYPE html>
    <html lang="en-gb">
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>run javascript demo</title>
    </head>
    <body>
    <h1>run JavaScript Ext demo</h1>
    <p id="webDemo"></p>
    <br>
    <button type="button" style="height:30px;width:200px" onclick="testNdkProxyObjMethod1()">test ndk method1 ! </button>
    <br>
    <br>
    <button type="button" style="height:30px;width:200px" onclick="testNdkProxyObjMethod2()">test ndk method2 ! </button>
    <br>
    
    </body>
    <script type="text/javascript">
    
    function testNdkProxyObjMethod1() {
          if (window.ndkProxy == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy undefined"
                return "objName undefined"
          }
    
          if (window.ndkProxy.method1 == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy method1 undefined"
                return "objName  test undefined"
          }
    
          let retStr = window.ndkProxy.method1("hello", "world", \[1.2, -3.4, 123.456\], \["Saab", "Volvo", "BMW", undefined\], 1.23456, 123789, true, false, 0,  undefined);
          console.info("ndkProxy and method1 is ok, " + retStr + ", type:" + typeof(retStr));
    }
    
    function testNdkProxyObjMethod2() {
          if (window.ndkProxy == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy undefined"
                return "objName undefined"
          }
    
          if (window.ndkProxy.method2 == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy method2 undefined"
                return "objName  test undefined"
          }
    
        var student = {
                name:"zhang",
                sex:"man",
                age:25
        };
        var cars = \[student, 456, false, 4.567\];
        let params = "\[\\"{\\\\\\"scope\\\\\\"\]";
    
        let retStr = window.ndkProxy.method2("hello", "world", false, cars, params);
        console.info("ndkProxy and method2 is ok, " + retStr + ", type:" + typeof(retStr));
    }
    
    function runJSRetStr(data) {
        const d = new Date();
        let time = d.getTime();
        return JSON.stringify(time)
    }
    </script>
    </html>
    
-   Code in ArkTS:
    
    // entry/src/main/ets/pages/Index.ets
    import testNapi from 'libentry.so';
    import { webview } from '@kit.ArkWeb';
    
    class testObj {
      constructor() {
      }
    
      test(): string {
        console.info('ArkUI Web Component');
        return "ArkUI Web Component";
      }
    
      toString(): void {
        console.info('Web Component toString');
      }
    }
    
    @Entry
    @Component
    struct Index {
      webTag: string = 'ArkWeb1';
      controller: webview.WebviewController = new webview.WebviewController(this.webTag);
      @State testObjtest: testObj = new testObj();
    
      aboutToAppear() {
        console.info("aboutToAppear")
        // Initialize the web NDK.
        testNapi.nativeWebInit(this.webTag);
      }
    
      build() {
        Column() {
          Row() {
            Button('runJS hello')
              .fontSize(12)
              .onClick(() => {
                testNapi.runJavaScript(this.webTag, "runJSRetStr(\\"" + "hello" + "\\")");
              })
          }.height('20%')
    
          Row() {
            Web({ src: $rawfile('runJS.html'), controller: this.controller })
              .javaScriptAccess(true)
              .fileAccess(true)
              .onControllerAttached(() => {
                console.error("ndk onControllerAttached webId: " + this.controller.getWebId());
              })
          }.height('80%')
        }
      }
    }
    
-   ArkTS APIs exposed on the Node-API side:
    
    export const nativeWebInit: (webName: string) => void;
    export const runJavaScript: (webName: string, jsCode: string) => void;
    
-   Compilation configuration on the Node-API side in **entry/src/main/cpp/CMakeLists.txt**.
    
    \# the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.4.1)
    project(NDKJSBridge)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_library(entry SHARED hello.cpp jsbridge\_object.cpp)
    
    find\_library(
        # Sets the name of the path variable.
        hilog-lib
        # Specifies the name of the NDK library that
        # you want CMake to locate.
        hilog\_ndk.z
    )
    
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so ${hilog-lib} libohweb.so)
    
-   Node-API layer code:
    
    // entry/src/main/cpp/hello.cpp
    #include "napi/native\_api.h"
    #include <bits/alltypes.h>
    #include <memory>
    #include <string>
    #include <sys/types.h>
    #include <thread>
    
    #include "hilog/log.h"
    #include "web/arkweb\_interface.h"
    #include "jsbridge\_object.h"
    
    constexpr unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
    std::shared\_ptr<JSBridgeObject> jsbridge\_object\_ptr = nullptr;
    static ArkWeb\_ControllerAPI \*controller = nullptr;
    static ArkWeb\_ComponentAPI \*component = nullptr;
    ArkWeb\_JavaScriptValueAPI \*javaScriptValueApi = nullptr;
    
    // Send the JS script to the HTML5 side for execution. This method is a callback of the execution result.
    static void RunJavaScriptCallback(const char \*webTag, const char \*result, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RunJavaScriptCallback webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RunJavaScriptCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->RunJavaScriptCallback(result);
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "ndk RunJavaScriptCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    // This example registers one object and two methods.
    static ArkWeb\_JavaScriptValuePtr ProxyMethod1(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*dataArray, size\_t arraySize, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod1 webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod1 userData is nullptr");
            return nullptr;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->ProxyMethod1(dataArray, arraySize);
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod1 jsb\_weak\_ptr lock failed");
        }
    
        bool boolValue = true;
        return javaScriptValueApi->createJavaScriptValue(ArkWeb\_JavaScriptValueType::ARKWEB\_JAVASCRIPT\_BOOL, (void\*)(&boolValue), 1);
    }
    
    static ArkWeb\_JavaScriptValuePtr ProxyMethod2(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*dataArray, size\_t arraySize, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod2 webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod2 userData is nullptr");
            return nullptr;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
    
        std::string jsCode = "runJSRetStr()";
        ArkWeb\_JavaScriptObject object = {(uint8\_t \*)jsCode.c\_str(), jsCode.size(),
                                         &JSBridgeObject::StaticRunJavaScriptCallback,
                                         static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        controller->runJavaScript(webTag, &object);
    
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->ProxyMethod2(dataArray, arraySize);
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod2 jsb\_weak\_ptr lock failed");
        }
    
        std::string str = "this is a string";
        return javaScriptValueApi->createJavaScriptValue(ArkWeb\_JavaScriptValueType::ARKWEB\_JAVASCRIPT\_STRING, (void\*)str.c\_str(), str.length() + 1);
    }
    
    void ValidCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ValidCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ValidCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("ValidCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ValidCallback jsb\_weak\_ptr lock failed");
        }
    
        // Register an object.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk registerJavaScriptProxyEx begin");
        ArkWeb\_ProxyMethodWithResult method1 = {"method1", ProxyMethod1, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        ArkWeb\_ProxyMethodWithResult method2 = {"method2", ProxyMethod2, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        ArkWeb\_ProxyMethodWithResult methodList\[2\] = {method1, method2};
        // Call the NDK API to register an object.
        // In this case, you can use proxy.method1 and proxy.method2 to call ProxyMethod1 and ProxyMethod2 in this file on HTML5 pages.
        ArkWeb\_ProxyObjectWithResult proxyObject = {"ndkProxy", methodList, 2};
        controller->registerJavaScriptProxyEx(webTag, &proxyObject, "");
    
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk registerJavaScriptProxyEx end");
    }
    
    void LoadStartCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadStartCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadStartCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("LoadStartCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadStartCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void LoadEndCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadEndCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadEndCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("LoadEndCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadEndCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void DestroyCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk DestroyCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk DestroyCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("DestroyCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk DestroyCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void SetComponentCallback(ArkWeb\_ComponentAPI \* component, const char\* webTagValue) {
        if (!ARKWEB\_MEMBER\_MISSING(component, onControllerAttached)) {
            component->onControllerAttached(webTagValue, ValidCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onControllerAttached func not exist");
        }
    
        if (!ARKWEB\_MEMBER\_MISSING(component, onPageBegin)) {
            component->onPageBegin(webTagValue, LoadStartCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageBegin func not exist");
        }
    
        if (!ARKWEB\_MEMBER\_MISSING(component, onPageEnd)) {
            component->onPageEnd(webTagValue, LoadEndCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageEnd func not exist");
        }
    
        if (!ARKWEB\_MEMBER\_MISSING(component, onDestroy)) {
            component->onDestroy(webTagValue, DestroyCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onDestroy func not exist");
        }
    }
    
    // Parse and store the webTag.
    static napi\_value NativeWebInit(napi\_env env, napi\_callback\_info info) {
      OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit start");
      size\_t argc = 1;
      napi\_value args\[1\] = {nullptr};
      napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
      // Obtain the first parameter webTag.
      size\_t webTagSize = 0;
      napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
      char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
      size\_t webTagLength = 0;
      napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
      OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit webTag:%{public}s", webTagValue);
    
      jsbridge\_object\_ptr = std::make\_shared<JSBridgeObject>(webTagValue);
      if (jsbridge\_object\_ptr)
          jsbridge\_object\_ptr->Init();
    
      controller = reinterpret\_cast<ArkWeb\_ControllerAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_CONTROLLER));
      if (controller)
          OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_ControllerAPI success");
    
      component = reinterpret\_cast<ArkWeb\_ComponentAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_COMPONENT));
      if (component)
          OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_ComponentAPI success");
    
      javaScriptValueApi =
          reinterpret\_cast<ArkWeb\_JavaScriptValueAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_JAVASCRIPT\_VALUE));
      if (javaScriptValueApi)
          OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_JavaScriptValueAPI success");
      else
          OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_JavaScriptValueAPI failed");
    
      SetComponentCallback(component, webTagValue);
    
      OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit end");
    
      delete\[\] webTagValue;
    
      return nullptr;
    }
    
    // Send the JS script to the HTML5 side for execution.
    static napi\_value RunJavaScript(napi\_env env, napi\_callback\_info info) {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk OH\_NativeArkWeb\_RunJavaScript webTag:%{public}s",
                     webTagValue);
    
        // Obtain the second parameter jsCode.
        size\_t bufferSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[1\], nullptr, 0, &bufferSize);
        char \*jsCode = new (std::nothrow) char\[bufferSize + 1\];
        size\_t byteLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[1\], jsCode, bufferSize + 1, &byteLength);
    
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                     "ndk OH\_NativeArkWeb\_RunJavaScript jsCode len:%{public}zu", strlen(jsCode));
    
        // Construct a struct executed in runJS.
        ArkWeb\_JavaScriptObject object = {(uint8\_t \*)jsCode, bufferSize, &JSBridgeObject::StaticRunJavaScriptCallback,
                                         static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        controller->runJavaScript(webTagValue, &object);
    
        delete\[\] webTagValue;
    
        delete\[\] jsCode;
    
        return nullptr;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports) {
        napi\_property\_descriptor desc\[\] = {
            {"nativeWebInit", nullptr, NativeWebInit, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"runJavaScript", nullptr, RunJavaScript, nullptr, nullptr, nullptr, napi\_default, nullptr},
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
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
    
    extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule(void) { napi\_module\_register(&demoModule); }
    
-   Native service code:
    
    // entry/src/main/cpp/jsbridge\_object.h
    #include "web/arkweb\_type.h"
    #include <string>
    
    class JSBridgeObject : public std::enable\_shared\_from\_this<JSBridgeObject> {
    public:
        JSBridgeObject(const char\* webTag);
        ~JSBridgeObject() = default;
        void Init();
        std::weak\_ptr<JSBridgeObject>\* GetWeakPtr();
        static void StaticRunJavaScriptCallback(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*data, void \*userData);
        void RunJavaScriptCallback(const char \*result);
        void ProxyMethod1(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize);
        void ProxyMethod2(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize);
        void SaySomething(const char\* say);
    
    private:
        std::string webTag\_;
        std::weak\_ptr<JSBridgeObject> weak\_ptr\_;
    };
    
    // entry/src/main/cpp/jsbridge\_object.cpp
    #include "jsbridge\_object.h"
    
    #include "hilog/log.h"
    
    constexpr unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
    
    JSBridgeObject::JSBridgeObject(const char \*webTag) : webTag\_(webTag) {}
    
    void JSBridgeObject::Init() { weak\_ptr\_ = shared\_from\_this(); }
    
    std::weak\_ptr<JSBridgeObject> \*JSBridgeObject::GetWeakPtr() { return &weak\_ptr\_; }
    
    void JSBridgeObject::StaticRunJavaScriptCallback(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*data,
                                                     void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                     "JSBridgeObject StaticRunJavaScriptCallback webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject StaticRunJavaScriptCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            std::string result((char \*)data->buffer, data->size);
            jsb\_ptr->RunJavaScriptCallback(result.c\_str());
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject StaticRunJavaScriptCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void JSBridgeObject::RunJavaScriptCallback(const char \*result) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                     "JSBridgeObject OH\_NativeArkWeb\_RunJavaScript result:%{public}s", result);
    }
    
    void JSBridgeObject::ProxyMethod1(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "JSBridgeObject ProxyMethod1 argc:%{public}d",
                     arraySize);
        for (int i = 0; i < arraySize; i++) {
            std::string result((char \*)dataArray\[i\].buffer, dataArray\[i\].size);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject ProxyMethod1 argv\[%{public}d\]:%{public}s, size:%{public}d", i, result.c\_str(),
                         dataArray\[i\].size);
        }
    }
    
    void JSBridgeObject::ProxyMethod2(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "JSBridgeObject ProxyMethod2 argc:%{public}d",
                     arraySize);
        for (int i = 0; i < arraySize; i++) {
            std::string result((char \*)dataArray\[i\].buffer, dataArray\[i\].size);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject ProxyMethod2 argv\[%{public}d\]:%{public}s, size:%{public}d", i, result.c\_str(),
                         dataArray\[i\].size);
        }
    }
    
    void JSBridgeObject::SaySomething(const char \*say) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "JSBridgeObject SaySomething argc:%{public}s", say);
    }
    

#### Using the Native API to Implement JSBridge

## Binding the Native API to ArkWeb

-   The **ArkWeb** component is declared on the ArkTS side. You need to define a **webTag** and transfer it to the native application side using Node-API. The **webTag** is used as a unique identifier of the corresponding component when an ArkWeb native API is used.
    
-   ArkTS side:
    
    // Define a webTag and transfer it as an input parameter when WebviewController is created to establish the mapping between controller and webTag.
    webTag: string = 'ArkWeb1';
    controller: webview.WebviewController = new webview.WebviewController(this.webTag);
    // ...
    // Use aboutToAppear() to pass webTag to C++ through Node-API. The webTag uniquely identifies the C++ ArkWeb component.
    aboutToAppear() {
      console.info("aboutToAppear")
      // Initialize the web NDK.
      testNapi.nativeWebInit(this.webTag);
    }
    // ...
    
-   C++ Side:
    
    // Parse and store the webTag.
    static napi\_value NativeWebInit(napi\_env env, napi\_callback\_info info) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit start");
        size\_t argc = 1;
        napi\_value args\[1\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit webTag:%{public}s", webTagValue);
    
        // Save the webTag in the instance object.
        jsbridge\_object\_ptr = std::make\_shared<JSBridgeObject>(webTagValue);
        // ...
    }
    

## Obtaining API Struct Using the Native API

To invoke the native APIs, obtain the API structs on the ArkWeb native side first. Through [OH\_ArkWeb\_GetNativeAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-interface-h#oh_arkweb_getnativeapi), you can obtain the pointer structs of [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi) and [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi) based on the input parameter **type**. [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi) corresponds to [web\_webview.WebviewController API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webviewcontroller) on the ArkTS side, and [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi) corresponds to [ArkWeb Component API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-basic-components-web) on the ArkTS side.

static ArkWeb\_ControllerAPI \*controller = nullptr;
static ArkWeb\_ComponentAPI \*component = nullptr;
// ...
controller = reinterpret\_cast<ArkWeb\_ControllerAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_CONTROLLER));
component = reinterpret\_cast<ArkWeb\_ComponentAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_COMPONENT));

## Registering Component Lifecycle Callback on the Native Side

Register the component lifecycle callback using [ArkWeb\_ComponentAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-componentapi). Before calling the API, you are advised to use [ARKWEB\_MEMBER\_MISSING](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-type-h#macros) to check whether the function struct has the corresponding pointer to avoid crash caused by mismatch between the SDK and the device ROM.

if (!ARKWEB\_MEMBER\_MISSING(component, onControllerAttached)) {
    component->onControllerAttached(webTagValue, ValidCallback,
                                    static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onControllerAttached func not exist");
}

if (!ARKWEB\_MEMBER\_MISSING(component, onPageBegin)) {
    component->onPageBegin(webTagValue, LoadStartCallback,
                                    static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageBegin func not exist");
}

if (!ARKWEB\_MEMBER\_MISSING(component, onPageEnd)) {
    component->onPageEnd(webTagValue, LoadEndCallback,
                                    static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageEnd func not exist");
}

if (!ARKWEB\_MEMBER\_MISSING(component, onDestroy)) {
    component->onDestroy(webTagValue, DestroyCallback,
                                    static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
} else {
    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onDestroy func not exist");
}

## Invoking Application Functions on the Frontend Page

Register the application functions with the frontend page through [registerJavaScriptProxy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#registerjavascriptproxy). The registration takes effect after the next loading or reloading.

// Register an object.
OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RegisterJavaScriptProxy begin");
ArkWeb\_ProxyMethod method1 = {"method1", ProxyMethod1, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
ArkWeb\_ProxyMethod method2 = {"method2", ProxyMethod2, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
ArkWeb\_ProxyMethod methodList\[2\] = {method1, method2};
// Call the NDK API to register an object.
// In this case, you can use proxy.method1 and proxy.method2 to call ProxyMethod1 and ProxyMethod2 in this file on HTML5 pages.
ArkWeb\_ProxyObject proxyObject = {"ndkProxy", methodList, 2};
controller->registerJavaScriptProxy(webTag, &proxyObject);

## Invoking Frontend Page Functions on the Application

Use [runJavaScript](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#runjavascript) to call the frontend page function.

// Construct a struct executed in runJS.
const char\* jsCode = "runJSRetStr()";
ArkWeb\_JavaScriptObject object = {(uint8\_t \*)jsCode, bufferSize, &JSBridgeObject::StaticRunJavaScriptCallback,
                                     static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
// Call runJSRetStr() of the frontend page.
controller->runJavaScript(webTagValue, &object);

## Sample Code

-   Frontend page code:
    
    <!-- entry/src/main/resources/rawfile/runJS.html -->
    <!-- runJS.html -->
    <!DOCTYPE html>
    <html lang="en-gb">
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>run javascript demo</title>
    </head>
    <body>
    <h1>run JavaScript Ext demo</h1>
    <p id="webDemo"></p>
    <br>
    <button type="button" style="height:30px;width:200px" onclick="testNdkProxyObjMethod1()">test ndk method1 ! </button>
    <br>
    <br>
    <button type="button" style="height:30px;width:200px" onclick="testNdkProxyObjMethod2()">test ndk method2 ! </button>
    <br>
    
    </body>
    <script type="text/javascript">
    
    function testNdkProxyObjMethod1() {
          if (window.ndkProxy == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy undefined"
                return "objName undefined"
          }
    
          if (window.ndkProxy.method1 == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy method1 undefined"
                return "objName  test undefined"
          }
    
          window.ndkProxy.method1("hello", "world", \[1.2, -3.4, 123.456\], \["Saab", "Volvo", "BMW", undefined\], 1.23456, 123789, true, false, 0,  undefined);
    }
    
    function testNdkProxyObjMethod2() {
          if (window.ndkProxy == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy undefined"
                return "objName undefined"
          }
    
          if (window.ndkProxy.method2 == undefined) {
                document.getElementById("webDemo").innerHTML = "ndkProxy method2 undefined"
                return "objName  test undefined"
          }
    
        var student = {
                name:"zhang",
                sex:"man",
                age:25
        };
        var cars = \[student, 456, false, 4.567\];
        let params = "\[\\"{\\\\\\"scope\\\\\\"\]";
    
        window.ndkProxy.method2("hello", "world", false, cars, params);
    }
    
    function runJSRetStr(data) {
        const d = new Date();
        let time = d.getTime();
        return JSON.stringify(time)
    }
    </script>
    </html>
    
-   Code in ArkTS:
    
    // entry/src/main/ets/pages/Index.ets
    import testNapi from 'libentry.so';
    import { webview } from '@kit.ArkWeb';
    
    class testObj {
      constructor() {
      }
    
      test(): string {
        console.info('ArkUI Web Component');
        return "ArkUI Web Component";
      }
    
      toString(): void {
        console.info('Web Component toString');
      }
    }
    
    @Entry
    @Component
    struct Index {
      webTag: string = 'ArkWeb1';
      controller: webview.WebviewController = new webview.WebviewController(this.webTag);
      @State testObjtest: testObj = new testObj();
    
      aboutToAppear() {
        console.info("aboutToAppear")
        // Initialize the web NDK.
        testNapi.nativeWebInit(this.webTag);
      }
    
      build() {
        Column() {
          Row() {
            Button('runJS hello')
              .fontSize(12)
              .onClick(() => {
                testNapi.runJavaScript(this.webTag, "runJSRetStr(\\"" + "hello" + "\\")");
              })
          }.height('20%')
    
          Row() {
            Web({ src: $rawfile('runJS.html'), controller: this.controller })
              .javaScriptAccess(true)
              .fileAccess(true)
              .onControllerAttached(() => {
                console.error("ndk onControllerAttached webId: " + this.controller.getWebId());
              })
          }.height('80%')
        }
      }
    }
    
-   ArkTS APIs exposed on the Node-API side:
    
    // entry/src/main/cpp/types/libentry/index.d.ts
    export const nativeWebInit: (webName: string) => void;
    export const runJavaScript: (webName: string, jsCode: string) => void;
    
-   Compilation configuration on the Node-API side in **entry/src/main/cpp/CMakeLists.txt**.
    
    \# the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.4.1)
    project(NDKJSBridge)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_library(entry SHARED hello.cpp jsbridge\_object.cpp)
    
    find\_library(
        # Sets the name of the path variable.
        hilog-lib
        # Specifies the name of the NDK library that
        # you want CMake to locate.
        hilog\_ndk.z
    )
    
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so ${hilog-lib} libohweb.so)
    
-   Node-API layer code:
    
    // entry/src/main/cpp/hello.cpp
    #include "napi/native\_api.h"
    #include <bits/alltypes.h>
    #include <memory>
    #include <string>
    #include <sys/types.h>
    #include <thread>
    
    #include "hilog/log.h"
    #include "web/arkweb\_interface.h"
    #include "jsbridge\_object.h"
    
    constexpr unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
    std::shared\_ptr<JSBridgeObject> jsbridge\_object\_ptr = nullptr;
    static ArkWeb\_ControllerAPI \*controller = nullptr;
    static ArkWeb\_ComponentAPI \*component = nullptr;
    
    // Send the JS script to the HTML5 side for execution. This method is a callback of the execution result.
    static void RunJavaScriptCallback(const char \*webTag, const char \*result, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RunJavaScriptCallback webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RunJavaScriptCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->RunJavaScriptCallback(result);
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "ndk RunJavaScriptCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    // This example registers one object and two methods.
    static void ProxyMethod1(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*dataArray, size\_t arraySize, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod1 webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod1 userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->ProxyMethod1(dataArray, arraySize);
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod1 jsb\_weak\_ptr lock failed");
        }
    }
    
    static void ProxyMethod2(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*dataArray, size\_t arraySize, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod2 webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod2 userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
    
        std::string jsCode = "runJSRetStr()";
        ArkWeb\_JavaScriptObject object = {(uint8\_t \*)jsCode.c\_str(), jsCode.size(),
                                         &JSBridgeObject::StaticRunJavaScriptCallback,
                                         static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        controller->runJavaScript(webTag, &object);
    
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->ProxyMethod2(dataArray, arraySize);
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ProxyMethod2 jsb\_weak\_ptr lock failed");
        }
    }
    
    void ValidCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ValidCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ValidCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("ValidCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk ValidCallback jsb\_weak\_ptr lock failed");
        }
    
        // Register an object.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RegisterJavaScriptProxy begin");
        ArkWeb\_ProxyMethod method1 = {"method1", ProxyMethod1, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        ArkWeb\_ProxyMethod method2 = {"method2", ProxyMethod2, static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        ArkWeb\_ProxyMethod methodList\[2\] = {method1, method2};
        // Call the NDK API to register an object.
        // In this case, you can use proxy.method1 and proxy.method2 to call ProxyMethod1 and ProxyMethod2 in this file on HTML5 pages.
        ArkWeb\_ProxyObject proxyObject = {"ndkProxy", methodList, 2};
        controller->registerJavaScriptProxy(webTag, &proxyObject);
    
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk RegisterJavaScriptProxy end");
    }
    
    void LoadStartCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadStartCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadStartCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("LoadStartCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadStartCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void LoadEndCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadEndCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadEndCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("LoadEndCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk LoadEndCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void DestroyCallback(const char \*webTag, void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk DestroyCallback webTag: %{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk DestroyCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            jsb\_ptr->SaySomething("DestroyCallback");
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk DestroyCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void SetComponentCallback(ArkWeb\_ComponentAPI \* component, const char\* webTagValue) {
        if (!ARKWEB\_MEMBER\_MISSING(component, onControllerAttached)) {
            component->onControllerAttached(webTagValue, ValidCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onControllerAttached func not exist");
        }
    
        if (!ARKWEB\_MEMBER\_MISSING(component, onPageBegin)) {
            component->onPageBegin(webTagValue, LoadStartCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageBegin func not exist");
        }
    
        if (!ARKWEB\_MEMBER\_MISSING(component, onPageEnd)) {
            component->onPageEnd(webTagValue, LoadEndCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onPageEnd func not exist");
        }
    
        if (!ARKWEB\_MEMBER\_MISSING(component, onDestroy)) {
            component->onDestroy(webTagValue, DestroyCallback,
                                            static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr()));
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "component onDestroy func not exist");
        }
    }
    
    // Parse and store the webTag.
    static napi\_value NativeWebInit(napi\_env env, napi\_callback\_info info) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit start");
        size\_t argc = 1;
        napi\_value args\[1\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit webTag:%{public}s", webTagValue);
    
        // Save the webTag in the instance object.
        jsbridge\_object\_ptr = std::make\_shared<JSBridgeObject>(webTagValue);
        if (jsbridge\_object\_ptr)
            jsbridge\_object\_ptr->Init();
    
        controller = reinterpret\_cast<ArkWeb\_ControllerAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_CONTROLLER));
        component = reinterpret\_cast<ArkWeb\_ComponentAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_COMPONENT));
        SetComponentCallback(component, webTagValue);
    
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk NativeWebInit end");
        delete\[\] webTagValue;
        return nullptr;
    }
    
    // Send the JS script to the HTML5 side for execution.
    static napi\_value RunJavaScript(napi\_env env, napi\_callback\_info info) {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "ndk OH\_NativeArkWeb\_RunJavaScript webTag:%{public}s",
                     webTagValue);
    
        // Obtain the second parameter jsCode.
        size\_t bufferSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[1\], nullptr, 0, &bufferSize);
        char \*jsCode = new (std::nothrow) char\[bufferSize + 1\];
        size\_t byteLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[1\], jsCode, bufferSize + 1, &byteLength);
    
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                     "ndk OH\_NativeArkWeb\_RunJavaScript jsCode len:%{public}zu", strlen(jsCode));
    
        // Construct a struct executed in runJS.
        ArkWeb\_JavaScriptObject object = {(uint8\_t \*)jsCode, bufferSize, &JSBridgeObject::StaticRunJavaScriptCallback,
                                         static\_cast<void \*>(jsbridge\_object\_ptr->GetWeakPtr())};
        controller->runJavaScript(webTagValue, &object);
        delete\[\] webTagValue;
        delete\[\] jsCode;
        return nullptr;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports) {
        napi\_property\_descriptor desc\[\] = {
            {"nativeWebInit", nullptr, NativeWebInit, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"runJavaScript", nullptr, RunJavaScript, nullptr, nullptr, nullptr, napi\_default, nullptr},
        };
        napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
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
    
    extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule(void) { napi\_module\_register(&demoModule); }
    
-   Native service code:
    
    // entry/src/main/cpp/jsbridge\_object.h
    #include "web/arkweb\_type.h"
    #include <string>
    
    class JSBridgeObject : public std::enable\_shared\_from\_this<JSBridgeObject> {
    public:
        JSBridgeObject(const char\* webTag);
        ~JSBridgeObject() = default;
        void Init();
        std::weak\_ptr<JSBridgeObject>\* GetWeakPtr();
        static void StaticRunJavaScriptCallback(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*data, void \*userData);
        void RunJavaScriptCallback(const char \*result);
        void ProxyMethod1(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize);
        void ProxyMethod2(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize);
        void SaySomething(const char\* say);
    
    private:
        std::string webTag\_;
        std::weak\_ptr<JSBridgeObject> weak\_ptr\_;
    };
    
    // entry/src/main/cpp/jsbridge\_object.cpp
    #include "jsbridge\_object.h"
    
    #include "hilog/log.h"
    
    constexpr unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
    
    JSBridgeObject::JSBridgeObject(const char \*webTag) : webTag\_(webTag) {}
    
    void JSBridgeObject::Init() { weak\_ptr\_ = shared\_from\_this(); }
    
    std::weak\_ptr<JSBridgeObject> \*JSBridgeObject::GetWeakPtr() { return &weak\_ptr\_; }
    
    void JSBridgeObject::StaticRunJavaScriptCallback(const char \*webTag, const ArkWeb\_JavaScriptBridgeData \*data,
                                                     void \*userData) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                     "JSBridgeObject StaticRunJavaScriptCallback webTag:%{public}s", webTag);
        if (!userData) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject StaticRunJavaScriptCallback userData is nullptr");
            return;
        }
        std::weak\_ptr<JSBridgeObject> jsb\_weak\_ptr = \*static\_cast<std::weak\_ptr<JSBridgeObject> \*>(userData);
        if (auto jsb\_ptr = jsb\_weak\_ptr.lock()) {
            std::string result((char \*)data->buffer, data->size);
            jsb\_ptr->RunJavaScriptCallback(result.c\_str());
        } else {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject StaticRunJavaScriptCallback jsb\_weak\_ptr lock failed");
        }
    }
    
    void JSBridgeObject::RunJavaScriptCallback(const char \*result) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                     "JSBridgeObject OH\_NativeArkWeb\_RunJavaScript result:%{public}s", result);
    }
    
    void JSBridgeObject::ProxyMethod1(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "JSBridgeObject ProxyMethod1 argc:%{public}d",
                     arraySize);
        for (int i = 0; i < arraySize; i++) {
            std::string result((char \*)dataArray\[i\].buffer, dataArray\[i\].size);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject ProxyMethod1 argv\[%{public}d\]:%{public}s, size:%{public}d", i, result.c\_str(),
                         dataArray\[i\].size);
        }
    }
    
    void JSBridgeObject::ProxyMethod2(const ArkWeb\_JavaScriptBridgeData \*dataArray, int32\_t arraySize) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "JSBridgeObject ProxyMethod2 argc:%{public}d",
                     arraySize);
        for (int i = 0; i < arraySize; i++) {
            std::string result((char \*)dataArray\[i\].buffer, dataArray\[i\].size);
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                         "JSBridgeObject ProxyMethod2 argv\[%{public}d\]:%{public}s, size:%{public}d", i, result.c\_str(),
                         dataArray\[i\].size);
        }
    }
    
    void JSBridgeObject::SaySomething(const char \*say) {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "JSBridgeObject SaySomething argc:%{public}s", say);
    }
