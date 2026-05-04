# Establishing a Data Channel Between the Application and the Frontend Page (C/C++)

The native **PostWebMessage** is provided to implement communication between the frontend page and the application, which reduces unnecessary switching to the ArkTS environment and allows messages and callbacks to be reported in non-UI threads to avoid UI blocking. Currently, only the string and buffer can be sent.

#### Applicable Application Architecture

If an application is developed using ArkTS and C++ language, or if its architecture is close to that of an applet and has a built-in C++ environment, you are advised to use the [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi), [ArkWeb\_WebMessageAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-webmessageapi) and [ArkWeb\_WebMessagePortAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-webmessageportapi) provided by ArkWeb on the native side to implement the PostWebMessage feature.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/7kAO9nVaSoS3gxUystlIXg/en-us_image_0000002537765002.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061947Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5FC2053FD7AC627647ACC8F57D2C64F17A96C3D9FDF57CA1A8EA0F18131EFA0D)

The preceding figure shows a general architecture of applets with universal applicability. In this architecture, the logical layer depends on a JavaScript runtime built in an application, and the runtime runs in an existing C++ environment. The logic layer can communicate with the view layer (in which ArkWeb as the renderer) in the C++ environment through the native API, instead of using the ArkTS **PostWebMessage** API in the ArkTS environment.

The figure on the left shows that the application needs to invoke the ArkTS environment and then the C++ environment to build an applet using the ArkTS **PostWebMessage** API. Using the native **PostWebMessage** API is more efficient because the switch between the ArkTS and C++ environments is not required, as shown in the figure on the right.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/wPPAzh1FS6O0gNuM6pF88g/en-us_image_0000002568684719.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061947Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BBFFF8FFC8F105E97930B3AC3FDF0D610CB1D47BD9E51E67C20E239C2C9EA084)

#### Using the Native API to Implement PostWebMessage

## Binding the Native API to ArkWeb

-   The ArkWeb component is declared on the ArkTS side. You need to define a **webTag** and pass it to the C++ side of the application through the Node-API. When the ArkWeb native API is called, **webTag** uniquely identifies the corresponding component.
    
-   ArkTS side:
    
    import { webview } from '@kit.ArkWeb';
    // Define a webTag and pass it to WebviewController when it is created to establish the mapping between controller and webTag.
    webTag: string = 'ArkWeb1';
    controller: webview.WebviewController = new webview.WebviewController(this.webTag);
    // ...
    // Use aboutToAppear() to pass webTag to C++ through the Node-API. The webTag uniquely identifies the C++ ArkWeb component.
    aboutToAppear() {
      console.info("aboutToAppear")
      // Initialize the NDK API of the Web component.
      testNapi.nativeWebInit(this.webTag);
    }
    // ...
    

## Obtaining API Structs Using the Native API

To invoke the native APIs, obtain the API structs on the ArkWeb native side first. You can pass different types of parameters in the [OH\_ArkWeb\_GetNativeAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-interface-h#oh_arkweb_getnativeapi) function to obtain the corresponding function pointer structs. This topic involves the obtaining of [ArkWeb\_ControllerAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi), [ArkWeb\_WebMessageAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-webmessageapi) and [ArkWeb\_WebMessagePortAPI](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-webmessageportapi).

static ArkWeb\_ControllerAPI \*controller = nullptr;
static ArkWeb\_WebMessagePortAPI \*webMessagePort = nullptr;
static ArkWeb\_WebMessageAPI \*webMessage = nullptr;
// ...
controller = reinterpret\_cast<ArkWeb\_ControllerAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_CONTROLLER));
webMessagePort =
    reinterpret\_cast<ArkWeb\_WebMessagePortAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_WEB\_MESSAGE\_PORT));
webMessage = reinterpret\_cast<ArkWeb\_WebMessageAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_WEB\_MESSAGE));

## Sample Code

Use [ARKWEB\_MEMBER\_MISSING](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-type-h#enums) to check whether the function struct has the corresponding pointer before calling an API to avoid crash caused by mismatch between the SDK and the device ROM. [createWebMessagePorts](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#createwebmessageports), [postWebMessage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-controllerapi#postwebmessage) and [close](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-web-arkweb-webmessageportapi#close) must run in the UI thread.

-   Frontend page code:
    
    <!-- entry/src/main/resources/rawfile/index.html -->
    <!-- index.html -->
    <!DOCTYPE html>
    <html lang="en-gb">
    <body>
    <h1>etsRunJavaScriptExt test demo</h1>;
    <h1 id="h1"></h1>
    <h3 id="msg">Receive string:</h3>
    <h3 id="msg2">Receive arraybuffer:</h3>
    
    </body>
    <script type="text/javascript">
    var h5Port;
    
    window.addEventListener('message', function (event) {
        if (event.data == 'init\_web\_messageport') {
            const port = event.ports\[0\]; // 1. Save the port sent from the application.
            if (port) {
                console.info("hwd In html got message");
                h5Port = port;
                port.onmessage = function (event) {
                    console.info("hwd In html got message");
                    // 2. Receive the message sent from the application.
                    var result = event.data;
                    var type\_s = typeof (result)
                    switch (type\_s) {
                        case "object":
                            if (result instanceof ArrayBuffer) {
                                type\_s = "ArrayBuffer";
                                var view = new Uint8Array(result);
                                const decoder = new TextDecoder('utf-8');
                                result = decoder.decode(result);
                            } else if (result instanceof Error) {
                                type\_s = "Error";
                            } else if (result instanceof Array) {
                                type\_s = "Array";
                            }
                            break;
                        default:
                            break;
                    }
                    console.info("H5 recv type: " + type\_s + "\\nH5 recv result: " + result)
                    document.getElementById("msg").innerHTML = "recv type: " + type\_s;
                    document.getElementById("msg2").innerHTML = "recv value: " + result;
                }
                h5Port.onmessageerror = (event) => {
                    console.error(\`hwd In html Error receiving message: ${event}\`);
                };
            }
        }
    })
    window.onerror = function(message, url, line, column, error) {
      console.info("JavaScript Error: " + message + " on line " + line + " in " + url);
      document.getElementById("h1").innerHTML = "Failed to execute the function."
    };
    
    // 3. Use h5Port to send messages to the application.
    function postStringToApp() {
        if (h5Port) {
            h5Port.postMessage("send string from H5");
        } else {
            console.error("In html h5port is null, please init first");
        }
    }
    function postBufferToApp() {
        if (h5Port) {
            const str = "Hello, World!";
            const encoder = new TextEncoder();
            const uint8Array = encoder.encode(str);
            h5Port.postMessage(uint8Array.buffer);
        } else {
            console.error("In html h5port is null, please init first");
        }
    }
    
    function postJsonToApp() {
        if (h5Port) {
            var e = {"json": "json"};
            h5Port.postMessage(e);
        } else {
            console.error("In html h5port is null, please init first");
        }
    }
    
    function postArrayStringToApp() {
        if (h5Port) {
            h5Port.postMessage(\["1", "2", "3"\]);
        } else {
            console.error("In html h5port is null, please init first");
        }
    }
    
    function postNumberToApp() {
        if (h5Port) {
            h5Port.postMessage(123);
        } else {
            console.error("In html h5port is null, please init first");
        }
    }
    class MyClass {
      constructor() {
        // Constructor.
        this.myProperty = 'Hello, World!';
      }
    
      myMethod() {
        // Instance method.
        console.info(this.myProperty);
      }
    
      static myStaticMethod() {
        // Static method.
        console.info('This is a static method.');
      }
    }
    function postObjectToApp() {
        if (h5Port) {
            h5Port.postMessage(new MyClass());
        } else {
            console.error("In html h5port is null, please init first");
        }
    }
    
    </script>
    </html>
    
-   ArkTS code:
    
    import testNapi from 'libentry.so';
    import { webview } from '@kit.ArkWeb';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    @Entry
    @Component
    struct Index {
      @State webTag: string = 'postMessage';
      controller: webview.WebviewController = new webview.WebviewController(this.webTag);
      @State h5Log: string = 'Display received message send from HTML';
    
      aboutToAppear() {
        webview.WebviewController.setWebDebuggingAccess(true);
        // Initialize the web Native Development Kit.
        testNapi.nativeWebInit(this.webTag);
      }
    
      aboutToDisAppear() {
        console.error('aboutToDisAppear');
      }
    
      build() {
        Scroll() {
          Column({ space: 10 }) {
            // Display the content received by the HTML5 page.
            Text('H5\_Side\_Message\_Display\_From\_App')
            TextArea({text: this.h5Log})
              .id('log\_area')
              .width('100%')
              .height(100)
              .border({ width: 1 })
            Text('App\_Side\_Button')
            Row() {
              Button('createNoControllerTagPort')
                .id('create\_no\_tag\_btn')
                .onClick(() => {
                  try {
                    testNapi.createWebMessagePorts('noTag');
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
              Button('createPort')
                .id('create\_port\_btn')
                .onClick(() => {
                  try {
                    testNapi.createWebMessagePorts(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
            }
    
            Row({ space: 10 }) {
    
              Button('setHandler')
                .id('set\_handler\_btn')
                .onClick(() => {
                  try {
                    testNapi.setMessageEventHandler(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
    
              Button('setHandlerThread')
                .id('set\_handler\_thread\_btn')
                .onClick(() => {
                  try {
                    testNapi.setMessageEventHandlerThread(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
            }
    
            Row({ space: 10 }) {
              Button('SendString')
                .id('send\_string\_btn')
                .onClick(() => {
                  try {
                    this.h5Log = ''
                    testNapi.postMessage(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
              Button('SendStringThread')
                .id('send\_string\_thread\_btn')
                .onClick(() => {
                  try {
                    this.h5Log = ''
                    testNapi.postMessageThread(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
            }
    
            Row({ space: 10 }) {
              Button('SendBuffer')
                .id('send\_buffer\_btn')
                .onClick(() => {
                  try {
                    this.h5Log = ''
                    testNapi.postBufferMessage(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
              Button('SendNone')
                .id('send\_none\_btn')
                .onClick(() => {
                  try {
                    this.h5Log = ''
                    testNapi.postNoneMessage(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
            }
    
            Row({ space: 10 }) {
    
              Button('closePort')
                .id('close\_port\_btn')
                .onClick(() => {
                  try {
                    testNapi.closeMessagePort(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
              Button('destroyNullPort')
                .id('destroy\_null\_btn')
                .onClick(() => {
                  try {
                    testNapi.destroyNullMessagePort(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
              Button('destroyPort')
                .id('destroy\_port\_btn')
                .onClick(() => {
                  try {
                    testNapi.destroyMessagePort(this.webTag);
                  } catch (error) {
                    console.error(
                      \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                  }
                })
            }
            .width('100%')
            .padding(10)
            .border({ width: 1 })
    
            Column({ space: 10 }) {
              Text('H5\_Side\_Send\_Button')
              Row({ space: 10 }) {
                Button('H5String')
                  .id('h5\_send\_string\_btn')
                  .onClick(() => {
                    try {
                      this.controller.runJavaScript('for(var i = 0; i < 2000; i++) postStringToApp()');
                    } catch (error) {
                      console.error(
                        \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                    }
                  })
                Button('H5Buffer')
                  .id('h5\_send\_buffer\_btn')
                  .onClick(() => {
                    try {
                      this.controller.runJavaScript('postBufferToApp()');
                    } catch (error) {
                      console.error(
                        \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                    }
                  })
                Button('H5Number')
                  .id('h5\_send\_number\_btn')
                  .onClick(() => {
                    try {
                      this.controller.runJavaScript('postNumberToApp()');
                    } catch (error) {
                      console.error(
                        \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                    }
                  })
              }
    
              Row({ space: 10 }) {
                Button('H5Json')
                  .id('h5\_send\_json\_btn')
                  .onClick(() => {
                    try {
                      this.controller.runJavaScript('postJsonToApp()');
                    } catch (error) {
                      console.error(
                        \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                    }
                  })
                Button('H5Array')
                  .id('h5\_send\_array\_btn')
                  .onClick(() => {
                    try {
                      this.controller.runJavaScript('postArrayStringToApp()');
                    } catch (error) {
                      console.error(
                        \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                    }
                  })
                Button('H5Object')
                  .id('h5\_send\_object\_btn')
                  .onClick(() => {
                    try {
                      this.controller.runJavaScript('postObjectToApp()');
                    } catch (error) {
                      console.error(
                        \`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
                    }
                  })
              }
            }
            .width('100%')
            .margin(10)
            .padding(10)
            .border({ width: 1 })
    
            Web({ src: $rawfile('index.html'), controller: this.controller })
              .onConsole((event) => {
                if (event) {
                  let msg = event.message.getMessage();
                  if (msg.startsWith('H5')) {
                    this.h5Log = event.message.getMessage() + '\\n' + this.h5Log;
                  }
                }
                return false;
              })
          }
        }.height('100%')
        .scrollable(ScrollDirection.Vertical)
        .scrollBar(BarState.Off)
        .edgeEffect(EdgeEffect.Spring)
      }
    }
    
-   ArkTS APIs exposed on the Node-API side
    
    // entry5/src/main/cpp/types/libentry5/index.d.ts
    export const nativeWebInit: (webName: string) => void;
    export const createWebMessagePorts: (webName: string) => void;
    export const postMessage: (webName: string) => void;
    export const postNoneMessage: (webName: string) => void;
    export const setMessageEventHandler: (webName: string) => void;
    export const closeMessagePort: (webName: string) => void;
    export const destroyMessagePort: (webName: string) => void;
    export const postBufferMessage: (webName: string) => void;
    export const destroyNullMessagePort: (webName: string) => void;
    export const setMessageEventHandlerThread: (webName: string) => void;
    export const postMessageThread: (webName: string) => void;
    
-   Compilation configuration on Node-API
    
    \# entry/src/main/cpp/CMakeLists.txt
    # the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.4.1)
    project(NDKPostMessage)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_library(entry SHARED hello.cpp)
    
    find\_library(
        # Sets the name of the path variable.
        hilog-lib
        # Specifies the name of the NDK library that
        # you want CMake to locate.
        hilog\_ndk.z
    )
    
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so ${hilog-lib} libohweb.so)
    
-   Node-API layer code
    
    #include "napi/native\_api.h"
    #include <string>
    #include "hilog/log.h"
    #include "web/arkweb\_interface.h"
    #include <thread>
    
    constexpr unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
    ArkWeb\_ControllerAPI \*controller = nullptr;
    
    ArkWeb\_WebMessagePortAPI \*webMessagePort = nullptr;
    ArkWeb\_WebMessageAPI \*webMessage = nullptr;
    size\_t g\_webMessagePortSize = 0;
    ArkWeb\_WebMessagePortPtr \*g\_web\_message\_port\_arr = nullptr;
    
    static void WebMessagePortCallback(
        const char \*webTag, const ArkWeb\_WebMessagePortPtr port, const ArkWeb\_WebMessagePtr message, void \*userData)
    {
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit WebMessagePortCallback webTag:%{public}s,messageType:%{public}d",
            webTag, webMessage->getType(message));
        size\_t len = 0;
        void \*back = webMessage->getData(message, &len);
        if (webMessage->getType(message) == ArkWeb\_WebMessageType::ARKWEB\_STRING) {
            OH\_LOG\_Print(
                LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                "Native Development Kit WebMessagePortCallback message:%{public}s,messageSize:%{public}d", back, len);
        } else if (webMessage->getType(message) == ArkWeb\_WebMessageType::ARKWEB\_BUFFER) {
            OH\_LOG\_Print(
                LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
                "Native Development Kit WebMessagePortCallback messageSize:%{public}d", len);
        }
    }
    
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
    
        controller = reinterpret\_cast<ArkWeb\_ControllerAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_CONTROLLER));
        if (controller)
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_ControllerAPI success");
    
        webMessagePort =
            reinterpret\_cast<ArkWeb\_WebMessagePortAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_WEB\_MESSAGE\_PORT));
        if (webMessagePort)
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_WebMessagePortAPI success");
    
        webMessage = reinterpret\_cast<ArkWeb\_WebMessageAPI \*>(OH\_ArkWeb\_GetNativeAPI(ARKWEB\_NATIVE\_WEB\_MESSAGE));
        if (webMessage)
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "get ArkWeb\_WebMessageAPI success");
    
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit NativeWebInit end");
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value createWebMessagePorts(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Initialize the ports.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit createWebMessagePorts begin");
        g\_web\_message\_port\_arr = controller->createWebMessagePorts(webTagValue, &g\_webMessagePortSize);
        // Send one of the ports to the HTML page.
        ArkWeb\_ErrorCode code =
            controller->postWebMessage(webTagValue, "init\_web\_messageport", g\_web\_message\_port\_arr, 1, "\*");
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit postWebMessage ArkWeb\_ErrorCode:%{public}d", code);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit createWebMessagePorts end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value postMessage(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Send a message.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit postMessage begin");
    
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        ArkWeb\_WebMessagePtr message = webMessage->createWebMessage();
        webMessage->setType(message, ArkWeb\_WebMessageType::ARKWEB\_STRING);
        std::string str = "send string from native";
        webMessage->setData(message, (void \*)str.c\_str(), str.length() + 1);
        ArkWeb\_ErrorCode code = webMessagePort->postMessage(g\_web\_message\_port\_arr\[1\], webTagValue, message);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit postMessage ArkWeb\_ErrorCode:%{public}d", code);
        webMessage->destroyWebMessage(&message);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit postMessage end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    
    // Send a message in the thread.
    void sendMessage(const char \*webTag, const ArkWeb\_WebMessagePtr message)
    {
        // Send the message for 1000 times.
        for (int i = 0; i < 1000; i++) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "sendMessage in thread %{public}d", i);
            if (g\_web\_message\_port\_arr && webTag && message) {
                    webMessagePort->postMessage(g\_web\_message\_port\_arr\[1\], webTag, message);
            }
        }
    }
    static napi\_value postMessageThread(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Construct a message.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit postMessage begin");
    
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        ArkWeb\_WebMessagePtr message = webMessage->createWebMessage();
        webMessage->setType(message, ArkWeb\_WebMessageType::ARKWEB\_STRING);
        std::string str = "thread message";
        webMessage->setData(message, (void \*)str.c\_str(), str.length() + 1);
        const int numThreads = 5;
        std::thread threads\[numThreads\];
    
        // Create the threads.
        for (int i = 0; i < numThreads; ++i) {
            threads\[i\] = std::thread(sendMessage, webTagValue, message);
        }
    
        // Wait until all threads are detached.
        for (int i = 0; i < numThreads; ++i) {
            threads\[i\].detach();
        }
        delete\[\] webTagValue;
        return nullptr;
    }
    
    // Register a callback in the thread.
    void SetHandler(const char \*webTag)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "setMessageEventHandler in thread");
        webMessagePort->setMessageEventHandler(g\_web\_message\_port\_arr\[1\], webTag, WebMessagePortCallback, NULL);
    }
    
    static napi\_value setMessageEventHandlerThread(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Register a callback.
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit SetMessageEventHandler begin");
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        std::thread thread(SetHandler, webTagValue);
        thread.detach();
        webMessagePort->setMessageEventHandler(g\_web\_message\_port\_arr\[1\], webTagValue, WebMessagePortCallback, NULL);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit SetMessageEventHandler end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    static napi\_value postNoneMessage(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN,
            "ArkWeb", "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Send a message.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit starts sending messages");
    
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        ArkWeb\_WebMessagePtr message = webMessage->createWebMessage();
        webMessage->setType(message, ArkWeb\_WebMessageType::ARKWEB\_NONE);
        std::string str = "send string from native";
        webMessage->setData(message, (void \*)str.c\_str(), str.length() + 1);
        webMessagePort->postMessage(g\_web\_message\_port\_arr\[1\], webTagValue, message);
        webMessage->destroyWebMessage(&message);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit postMessage end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value postBufferMessage(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Send a message.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit postMessage begin");
    
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        ArkWeb\_WebMessagePtr message1 = webMessage->createWebMessage();
        webMessage->setType(message1, ArkWeb\_WebMessageType::ARKWEB\_BUFFER);
        std::string str1 = "send buffer from native";
        webMessage->setData(message1, (void \*)str1.c\_str(), str1.length()+1);
        webMessagePort->postMessage(g\_web\_message\_port\_arr\[1\], webTagValue, message1);
        webMessage->destroyWebMessage(&message1);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit postMessage end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value setMessageEventHandler(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Register a callback.
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit SetMessageEventHandler begin");
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        webMessagePort->setMessageEventHandler(g\_web\_message\_port\_arr\[1\], webTagValue, WebMessagePortCallback, NULL);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit SetMessageEventHandler end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value closeMessagePort(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Disable the port by calling close() and then destroyWebMessagePorts().
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit SetMessageEventHandler begin");
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        webMessagePort->close(g\_web\_message\_port\_arr\[0\], webTagValue);
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit SetMessageEventHandler end, web message port size:%{public}d", g\_webMessagePortSize);
        controller->refresh(webTagValue);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value destroyMessagePort(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Release the memory by calling close() and then destroyWebMessagePorts().
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit SetMessageEventHandler begin");
        if (g\_web\_message\_port\_arr == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "ArkWeb", "webMessagePort is nullptr");
            return nullptr;
        }
        controller->destroyWebMessagePorts(&g\_web\_message\_port\_arr, g\_webMessagePortSize);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit SetMessageEventHandler end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    static napi\_value destroyNullMessagePort(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
        // Obtain the first parameter webTag.
        size\_t webTagSize = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], nullptr, 0, &webTagSize);
        char \*webTagValue = new (std::nothrow) char\[webTagSize + 1\];
        size\_t webTagLength = 0;
        napi\_get\_value\_string\_utf8(env, args\[0\], webTagValue, webTagSize + 1, &webTagLength);
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit Refresh webTag:%{public}s", webTagValue);
    
        // Release the memory by calling close() and then destroyWebMessagePorts().
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb", "Native Development Kit SetMessageEventHandler begin");
    
        controller->destroyWebMessagePorts(&g\_web\_message\_port\_arr, g\_webMessagePortSize);
    
        OH\_LOG\_Print(
            LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "ArkWeb",
            "Native Development Kit SetMessageEventHandler end, web message port size:%{public}d", g\_webMessagePortSize);
        delete\[\] webTagValue;
        return nullptr;
    }
    
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        napi\_property\_descriptor desc\[\] = {
            {"nativeWebInit", nullptr, NativeWebInit, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"createWebMessagePorts", nullptr, createWebMessagePorts, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"postMessage", nullptr, postMessage, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"postNoneMessage", nullptr, postNoneMessage, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"postBufferMessage", nullptr, postBufferMessage, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"setMessageEventHandler", nullptr, setMessageEventHandler, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"closeMessagePort", nullptr, closeMessagePort, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"destroyMessagePort", nullptr, destroyMessagePort, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"postMessageThread", nullptr, postMessageThread, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"setMessageEventHandlerThread", nullptr, setMessageEventHandlerThread, nullptr, nullptr, nullptr,
                napi\_default, nullptr},
            {"destroyNullMessagePort", nullptr, destroyNullMessagePort, nullptr, nullptr, nullptr, napi\_default, nullptr},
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
