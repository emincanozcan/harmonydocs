# Intercepting Network Requests Initiated by the Web Component

The application can use [onInterceptRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-basic-components-web-events#oninterceptrequest9) or the ArkTS and NDK APIs provided by **SchemeHandler** to intercept network requests initiated by **Web** components.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/Ucu_nuPiQ36eyeOe59lMvQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061948Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=18083A51DA323D57B631FCFA4146246D8628A2860DDC734A1D6C761686552AD8)

-   You cannot obtain post data using the **onInterceptRequest** API. To obtain post data, use the SchemeHandler mechanism to intercept network requests.

#### Intercepting Network Requests (by onInterceptRequest)

For details about how to intercept network requests initiated by **Web** components through the **onInterceptRequest** API, see [Customizing Page Request Responses](../customizing-page-request-responses/document.md).

#### Intercepting Network Requests (by SchemeHandler)

Intercept network requests initiated by **Web** components using the SchemeHandler mechanism.

## Setting SchemeHandler for Web Components

ArkWeb allows you to use SchemeHandler to intercept HTTP(s) and custom protocol requests sent by **Web** components or ServiceWorker.

When the web kernel sends a scheme request, the callback of SchemeHandler set for the scheme is triggered. SchemeHandler contains two callbacks: one for the request start and the other for the request end. The application needs to notify the web kernel whether to intercept the request in the callback for the request start, and clear related resources after the request ends to avoid memory leaks.

Callbacks for the request start:

NDK: [ArkWeb\_OnRequestStart](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-scheme-handler-h#arkweb_onrequeststart)

ArkTS: [onRequestStart](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webschemehandler#onrequeststart12)

Callbacks for the request end:

NDK: [ArkWeb\_OnRequestStop](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-scheme-handler-h#arkweb_onrequeststop)

ArkTS: [onRequestStop](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webschemehandler#onrequeststop12)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/dINxzpNgReuKVPxjuAYrfg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061948Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9C0DC6E6FDE3EC0A8160D17C284F07D5A25E6962E18CEC39DCF43A76EE55642F)

-   You need to set SchemeHandler after the **Web** component is initialized. Otherwise, the setting will fail.
-   To intercept the first request sent by a **Web** component, you can use the [initializeWebEngine](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webviewcontroller#initializewebengine) method to initialize the **Web** component in advance, and then set the SchemeHandler to intercept the request. For details, see [Sample Code](#sample-code).

In C++, use the NDK APIs to set SchemeHandler for **Web** components.

  // Create an ArkWeb\_SchemeHandler object.
  ArkWeb\_SchemeHandler \*schemeHandler;
  OH\_ArkWeb\_CreateSchemeHandler(&schemeHandler);

  // Set the ArkWeb\_OnRequestStart and ArkWeb\_OnRequestStop callbacks for ArkWeb\_SchemeHandler.
  OH\_ArkWebSchemeHandler\_SetOnRequestStart(schemeHandler, OnURLRequestStart);
  OH\_ArkWebSchemeHandler\_SetOnRequestStop(schemeHandler, OnURLRequestStop);

  // Intercept the request whose scheme is https sent by the Web component whose webTag is scheme-handler.
  OH\_ArkWeb\_SetSchemeHandler("https", "scheme-handler", schemeHandler);
  OH\_ArkWebServiceWorker\_SetSchemeHandler("https", schemeHandler);

  // Intercept the request whose scheme is custom sent by the Web component whose webTag is scheme-handler.
  OH\_ArkWeb\_SetSchemeHandler("custom", "scheme-handler", schemeHandler);
  OH\_ArkWebServiceWorker\_SetSchemeHandler("custom", schemeHandler);

In ArkTS, set SchemeHandler for **Web** components.

  // Initialize the WebviewController and SchemeHandler.
  controller: webview.WebviewController = new webview.WebviewController();
  schemeHandler: webview.WebSchemeHandler = new webview.WebSchemeHandler();
  // Set SchemeHandler for the current Web component.
  this.controller.setWebSchemeHandler('https', this.schemeHandler);

## Rules for Setting a Custom Scheme

To intercept requests from a custom scheme, you need to register the scheme with the web kernel before the **Web** component is initialized. Otherwise, the registration will fail.

The creation of a **Web** component triggers the initialization of the web kernel. ArkWeb also provides the **initializeWebEngine** API to initialize the web kernel independently.

In the NDK, you can call **testNapi.registerCustomSchemes** on the ETS side to register a custom scheme, and then call [initializeWebEngine](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webviewcontroller#initializewebengine) to initialize the web kernel. The sample code is as follows:

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    // Register the configuration of the third-party protocol.
    testNapi.registerCustomSchemes();
    // Initialize the Web Engine, which will initialize the Browser process and create a BrowserContext.
    webview.WebviewController.initializeWebEngine();
    // Set SchemeHandler.
    testNapi.setSchemeHandler();
  }

C++ implementation of **testNapi.registerCustomSchemes**:

// Register the custom scheme with the Web component and specify that this scheme should follow the standard scheme rules, allowing cross-origin requests from this scheme.
OH\_ArkWeb\_RegisterCustomSchemes("custom", ARKWEB\_SCHEME\_OPTION\_STANDARD | ARKWEB\_SCHEME\_OPTION\_CORS\_ENABLED);
// Register the custom-local scheme with the Web component and specify that this scheme should follow the same rules as the file scheme.
OH\_ArkWeb\_RegisterCustomSchemes("custom-local", ARKWEB\_SCHEME\_OPTION\_LOCAL);
// Register custom-csp-bypassing with the Web component and specify that this scheme should follow the standard scheme rules, allowing it to bypass CSP checks.
OH\_ArkWeb\_RegisterCustomSchemes("custom-csp-bypassing", ARKWEB\_SCHEME\_OPTION\_CSP\_BYPASSING | ARKWEB\_SCHEME\_OPTION\_STANDARD);
// Register custom-isolated with the Web component and specify that requests for this scheme must be initiated from web pages loaded with the same scheme.
OH\_ArkWeb\_RegisterCustomSchemes("custom-isolated", ARKWEB\_SCHEME\_OPTION\_DISPLAY\_ISOLATED);

In ArkTS, you can register a custom scheme using **customizeSchemes**. The sample code is as follows:

  // xxx.ets
  import { webview } from '@kit.ArkWeb';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct WebComponent {
  controller: webview.WebviewController = new webview.WebviewController();
  responseWeb: WebResourceResponse = new WebResourceResponse();
  scheme1: webview.WebCustomScheme = { schemeName: "name1", isSupportCORS: true, isSupportFetch: true };
  scheme2: webview.WebCustomScheme = { schemeName: "name2", isSupportCORS: true, isSupportFetch: true };
  scheme3: webview.WebCustomScheme = { schemeName: "name3", isSupportCORS: true, isSupportFetch: true };

  aboutToAppear(): void {
      try {
      webview.WebviewController.customizeSchemes(\[this.scheme1, this.scheme2, this.scheme3\]);
      } catch (error) {
      console.error(\`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
      }
  }

  build() {
      Column() {
      Web({ src: 'www.example.com', controller: this.controller })
          .onInterceptRequest((event) => {
          if (event) {
              console.info('url:' + event.request.getRequestUrl());
          }
          return this.responseWeb;
          })
      }
    }
  }

## Obtaining Information About Intercepted Requests

In the callback of the request start, the application can obtain the basic request information, including the URL, method, referrer, request headers, resource type, and post data. In addition, the data uploaded by PUT/POST requests can be obtained and the data type can be **BYTES**, **FILE**, **BLOB**, or **CHUNKED**.

In the NDK, obtain information about intercepted requests:

  char\* url;
  OH\_ArkWebResourceRequest\_GetUrl(resourceRequest\_, &url);
  OH\_ArkWeb\_ReleaseString(url);

  char\* method;
  OH\_ArkWebResourceRequest\_GetMethod(resourceRequest\_, &method);
  OH\_ArkWeb\_ReleaseString(method);

  int32\_t resourceType = OH\_ArkWebResourceRequest\_GetResourceType(resourceRequest\_);

  char\* frameUrl;
  OH\_ArkWebResourceRequest\_GetFrameUrl(resourceRequest\_, &frameUrl);
  OH\_ArkWeb\_ReleaseString(frameUrl);

  // Obtain the uploaded data of the intercepted request.
  OH\_ArkWebResourceRequest\_GetHttpBodyStream(resourceRequest(), &stream\_);
  // Set the read callback used to read the uploaded data.
  OH\_ArkWebHttpBodyStream\_SetReadCallback(stream\_, ReadCallback);
  // Initialize ArkWeb\_HttpBodyStream. Other OH\_ArkWebHttpBodyStream\* functions need to be called during initialization.
  OH\_ArkWebHttpBodyStream\_Init(stream\_, InitCallback);

In ArkTS, obtain information about intercepted requests:

this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  try {
    console.info("\[schemeHandler\] onRequestStart url:" + request.getRequestUrl());
    console.info("\[schemeHandler\] onRequestStart method:" + request.getRequestMethod());
    console.info("\[schemeHandler\] onRequestStart referrer:" + request.getReferrer());
    console.info("\[schemeHandler\] onRequestStart isMainFrame:" + request.isMainFrame());
    console.info("\[schemeHandler\] onRequestStart hasGesture:" + request.hasGesture());
    console.info("\[schemeHandler\] onRequestStart header size:" + request.getHeader().length);
    console.info("\[schemeHandler\] onRequestStart resource type:" + request.getRequestResourceType());
    console.info("\[schemeHandler\] onRequestStart frame url:" + request.getFrameUrl());
    let header = request.getHeader();
    for (let i = 0; i < header.length; i++) {
      console.info("\[schemeHandler\] onRequestStart header:" + header\[i\].headerKey + " " + header\[i\].headerValue);
    }
    let stream = request.getHttpBodyStream();
    if (stream) {
      console.info("\[schemeHandler\] onRequestStart has http body stream");
    } else {
      console.info("\[schemeHandler\] onRequestStart has no http body stream");
    }
  } catch (error) {
    console.error(\`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
  }
  return true;
})

## Intercepting Web Kernel Requests and Providing Custom Responses

The network interception provides custom response information for intercepted requests in stream mode in the worker thread. You can also use a specific network error code to end the current intercepted request.

Error codes:

NDK: [arkweb\_net\_error\_list.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-net-error-list-h)

ArkTS: [@ohos.web.netErrorList(The List of ArkWeb Network Protocol Stack Errors)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-neterrorlist)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/hwRLtoFSRZuihmoAjwatjg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061948Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E539BDE5BDD9193A4771A0568225F7D5F46F3FE21599A6D67C0642E0E8783159)

-   ArkWeb does not support custom error codes. Use the error codes provided by ArkWeb to end requests.

In the NDK, provide custom responses for intercepted requests.

  // Create a response header for the intercepted request.
  ArkWeb\_Response \*response;
  OH\_ArkWeb\_CreateResponse(&response);

  // Set the HTTP status code to 200.
  OH\_ArkWebResponse\_SetStatus(response, 200);
  // Set the character set in the response header, specifying that the content uses UTF-8 encoding.
  OH\_ArkWebResponse\_SetCharset(response, "UTF-8");
  // Set the response body size in content-length of the response header.
  OH\_ArkWebResponse\_SetHeaderByName(response, "content-length", "1024", false);
  // Pass the response header created for the intercepted request to the Web component.
  OH\_ArkWebResourceHandler\_DidReceiveResponse(resourceHandler, response);

  // This function can be called for multiple times, and data can be transferred to the Web component in multiple copies.
  OH\_ArkWebResourceHandler\_DidReceiveData(resourceHandler, buffer, bufLen);

  // The response body for reading ends. If you want the request to fail, you can also call OH\_ArkWebResourceHandler\_DidFailWithError(resourceHandler\_, errorCode).
  // Pass an error code to the Web component and end the request.
  OH\_ArkWebResourceHandler\_DidFinish(resourceHandler);

In ArkTS, provide custom response information for intercepted requests.

this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
 let response = new webview.WebSchemeHandlerResponse();
 try {
   // Set the network error code to OK, indicating that the request is successful.
   response.setNetErrorCode(WebNetErrorList.NET\_OK);

   // Set the HTTP status code to 200, indicating that the request is successfully processed.
   response.setStatus(200);

   // Set the status text to OK to describe the status code.
   response.setStatusText("OK");

   // Set the MIME type to text/html, indicating that the returned data is an HTML document.
   response.setMimeType("text/html");

   // Set the encoding mode to UTF-8, indicating that the content is encoded using UTF-8.
   response.setEncoding("utf-8");

   // Set the value of the custom header1 to value1. false indicates that the existing header with the same name is not overwritten.
   response.setHeaderByName("header1", "value1", false);

   // Call didReceiveResponse to pass the constructed response header to the intercepted request.
   resourceHandler.didReceiveResponse(response);

   // Call didReceiveResponseBody to pass the constructed response body to the intercepted request.
   resourceHandler.didReceiveResponseBody(buf.buffer);

   // Call didFinish to notify the Web component that the intercepted request is complete.
   resourceHandler.didFinish();
 } catch (error) {
   console.error(\`\[schemeHandler\] ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}\`);
 }
 return true;
})

Before calling [OH\_ArkWebResourceHandler\_DidFailWithError](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-scheme-handler-h#oh_arkwebresourcehandler_didfailwitherror) or [didFail(code: WebNetErrorList)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webresourcehandler#didfail12) to end the current request, you must return a response header to the web kernel through [OH\_ArkWebResourceHandler\_DidReceiveResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-scheme-handler-h#oh_arkwebresourcehandler_didreceiveresponse) or [didReceiveResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webresourcehandler#didreceiveresponse12). Otherwise, the request cannot be ended.

Since API version 20, you can directly use [OH\_ArkWebResourceHandler\_DidFailWithErrorV2](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-scheme-handler-h#oh_arkwebresourcehandler_didfailwitherrorv2) or [didFail(code: WebNetErrorList, completeIfNoResponse: boolean)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webresourcehandler#didfail20) to end a network request. You do not need to use [OH\_ArkWebResourceHandler\_DidReceiveResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkweb-scheme-handler-h#oh_arkwebresourcehandler_didreceiveresponse) or [didReceiveResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-webview-webresourcehandler#didreceiveresponse12) to return a response header to the web kernel.

NDK sample code:

void OnRequestStart(){
  // Return the network error code ARKWEB\_ERR\_CONNECTION\_FAILED to end the request.
  OH\_ArkWebResourceHandler\_DidFailWithErrorV2(resourceHandler\_, ARKWEB\_ERR\_CONNECTION\_FAILED, true);
}

ArkTS sample code:

this.schemeHandler.onRequestStart((request: webview.WebSchemeHandlerRequest, resourceHandler: webview.WebResourceHandler) => {
  // Call didFail(WebNetErrorList.ERR\_CONNECTION\_FAILED, true) to automatically construct a network request error ERR\_CONNECTION\_FAILED.
  resourceHandler.didFail(WebNetErrorList.ERR\_CONNECTION\_FAILED, true);
  return true;
})

#### Sample Code

[Intercepting Network Requests Initiated by the Web Component](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkWeb/ArkWebSchemeHandler)
