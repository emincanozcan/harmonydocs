# Page Routing (@ohos.router) (Not Recommended)

Page routing refers to the redirection and data transfer between different pages in an application. It can be implemented through APIs of the **Router** module. Through different URLs, you can easily navigate users through pages. This document outlines the key features of the **Router** module, including: [Page Redirection](#page-redirection), [Page Return](#page-return), [Adding a Confirmation Dialog Box Before Page Return](#adding-a-confirmation-dialog-box-before-page-return), and [Named Route](#named-route).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/K4Gh9ugBTNunlSuTN3RjlQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=30C40526937A0CB41F96D6A8402A9540D1C06B13A293588AFC8619A92B88F331)

You are advised to use [component navigation](../component-navigation-recommended/document.md), which offers enhanced functionality and customization capabilities, as the routing framework in your application. For details about the differences between **Navigation** and **Router**, see [Transition from Router to Navigation](../transition-from-router-to-navigation/document.md).

#### Page Redirection

Page redirection is an important part of the development process. When using an application, you usually need to jump between different pages, and sometimes you need to pass data from one page to another.

**Figure 1** Page redirection

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TQonvfZ5R1aAcIaFkFxMEg/en-us_image_0000002537764528.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2E57E655D2CD7BCD69753D68B6A3BA80D466C94C71E2BA8D3AE6EF244DAE275)

The **Router** module provides two redirection modes: [pushUrl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#pushurl) and [replaceUrl](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#replaceurl). Whether the target page will replace the current page depends on the mode used.

-   **pushUrl**: The target page does not replace the current page. Instead, it is pushed onto the page stack. In this mode, the state of the current page is retained, and users can return to the current page by pressing the back button or calling the [back](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#back) API.
    
-   **replaceUrl**: The target page replaces the current page, and the current page is destroyed. In this mode, the resources of the current page can be released, and users cannot return to the current page.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/0QjPtzAqTIaxt8wG7ipZ5g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=51B5EC51BC6FD2BCFFE9A6EE6AF83EF6852C36A6C745DCF6FF4A27E24A69232A)

-   When creating a page, configure the route to this page by following instructions in [Building the Second Page](../../../../../getting-started/quick-start/building-your-first-harmonyos-application-arkts/document.md#section47459107221).
    
-   The maximum capacity of a page stack is 32 pages. If this limit is exceeded, the [clear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#clear) API can be called to clear the historical page stack and free the memory.
    

The **Router** module also provides two instance modes: **Standard** and **Single**. Depending on the mode, the target URL is mapped to one or more instances.

-   **Standard**: multi-instance mode. It is the default instance mode. In this mode, the target page is added to the top of the page stack, regardless of whether a page with the same URL exists in the stack.
    
-   **Single**: singleton mode. In this mode, if the URL of the target page already exists in the page stack, the page closest to the top of the stack with the same URL is moved to the top of the stack and becomes the new page. If the URL of the target page does not exist in the page stack, the page is redirected in standard mode.
    
-   Scenario 1: There is a home page (**Home**) and a details page (**Detail**). You want to click an offering on the home page to go to the details page. In addition, the home page needs to be retained in the page stack so that the status can be restored when the page is returned. In this scenario, you can use the **pushUrl** API and use the **Standard** instance mode (which can also be omitted).
    
    import { router } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    const DOMAIN = 0xF811;
    const TAG = '\[Sample\_ArkTSRouter\]';
    
    @Entry
    @Component
    struct Index {
      // On the Home page
      onJumpClick(): void {
        this.getUIContext().getRouter().pushUrl({
          url: 'pages/pageRouter/jumpPage/Detail' // Target URL.
        }, router.RouterMode.Standard, (err) => {
          if (err) {
            hilog.error(DOMAIN, TAG,\`Invoke pushUrl failed, code is ${err.code}, message is ${err.message}\`);
            return;
          }
          hilog.info(DOMAIN, TAG,'Invoke pushUrl succeeded.');
        });
      }
    
      build() {
        // ···
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/MMSQMnH1THyBpDFjs5jcCg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0A88F2BA11C31B48EE5449FE0BD4820E44AA23E073158EF3F1FC0C3E65E81B4B)
    
    In standard (multi-instance) mode, the **router.RouterMode.Standard** parameter can be omitted.
    
-   Scenario 2: There is a login page (**Login**) and a personal center page (**Profile**). After a user successfully logs in from the **Login** page, the **Profile** page is displayed. At the same time, the **Login** page is destroyed, and the application exits when the back button is pressed. In this scenario, you can use the **replaceUrl** API and use the Standard instance mode (which can also be omitted).
    
    import { router } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    const DOMAIN = 0xF811;
    const TAG = '\[Sample\_ArkTSRouter\]';
    
    @Entry
    @Component
    struct Login {
      // On the Login page
      onJumpClick(): void {
        this.getUIContext().getRouter().replaceUrl({
          url: 'pages/pageRouter/jumpPage/Profile' // Target URL.
        }, router.RouterMode.Standard, (err) => {
          if (err) {
            hilog.error(DOMAIN, TAG,\`Invoke replaceUrl failed, code is ${err.code}, message is ${err.message}\`);
            return;
          }
          hilog.error(DOMAIN, TAG,'Invoke replaceUrl succeeded.');
        })
      }
    
      build() {
        // ···
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/yWmD1FtyTveWUA3TUazPJw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3F1491A0FB7A3C25F9A206A14059F3ABB9CC3A589DE695B1B42B4A3ACAE12F1A)
    
    In standard (multi-instance) mode, the **router.RouterMode.Standard** parameter can be omitted.
    
-   Scenario 3: There is a **Setting** page and a **Theme** page. After a theme option on the **Setting** page is clicked, the **Theme** page is displayed. Only one **Theme** page exists in the page stack at the same time. When the back button is clicked on the **Theme** page, the **Setting** page is displayed. In this scenario, you can use the **pushUrl** API and use the **Single** instance mode.
    
    import { router } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    const DOMAIN = 0xF811;
    const TAG = '\[Sample\_ArkTSRouter\]';
    
    @Entry
    @Component
    struct Login {
      // On the Setting page
      onJumpClick(): void {
        this.getUIContext().getRouter().pushUrl({
          url: 'pages/pageRouter/jumpPage/SetTheme' // Target URL.
        }, router.RouterMode.Single, (err) => {
          if (err) {
            hilog.error(DOMAIN, TAG, \`Invoke pushUrl failed, code is ${err.code}, message is ${err.message}\`);
            return;
          }
          hilog.error(DOMAIN, TAG, 'Invoke replaceUrl succeeded.');
        });
      }
    
      build() {
        // ···
    }
    
-   Scenario 4: There is a search result list page (**SearchResult**) and a search result details page (**SearchDetail**). You want to click a result on the **SearchResult** page to go to the **SearchDetail** page. In addition, if the result has been viewed before, clicking the result displays the existing details page, instead of creating a new one. In this scenario, you can use the **replaceUrl** API and use the **Single** instance mode.
    
    import { router } from '@kit.ArkUI';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    const DOMAIN = 0xF811;
    const TAG = '\[Sample\_ArkTSRouter\]';
    
    @Entry
    @Component
    struct SearchResult {
      // On the SearchResult page
      onJumpClick(): void {
        this.getUIContext().getRouter().replaceUrl({
          url: 'pages/pageRouter/jumpPage/SearchDetail' // Target URL.
        }, router.RouterMode.Single, (err) => {
          if (err) {
            hilog.error(DOMAIN, TAG, \`Invoke replaceUrl failed, code is ${err.code}, message is ${err.message}\`);
            return;
          }
          hilog.error(DOMAIN, TAG, 'Invoke replaceUrl succeeded.');
        })
      }
    
      build() {
        // ···
    }
    

The preceding scenarios do not involve parameter transfer.

If you need to transfer data to the target page during redirection, you can add a **params** attribute and specify an object as a parameter when invoking an API of the **Router** module. Example:

class DataModelInfo {
  public age: number = 0;
}

class DataModel {
  public id: number = 0;
  public info: DataModelInfo | null = null;
}

onJumpClick(): void {
  // On the Home page
  let paramsInfo: DataModel = {
    id: 123,
    info: {
      age: 20
    }
  };

  this.getUIContext().getRouter().pushUrl({
    url: 'pages/pageRouter/jumpPage/DetailPara', // Target URL.
    params: paramsInfo // Add the params attribute to transfer custom parameters.
  }, (err) => {
    if (err) {
      hilog.error(DOMAIN, TAG,\`Invoke pushUrl failed, code is ${err.code}, message is ${err.message}\`);
      return;
    }
    hilog.error(DOMAIN, TAG,'Invoke pushUrl succeeded.');
  });
}

On the target page, you can call the [getParams](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#getparams) API of the **Router** module to obtain the passed parameters. Example:

class InfoTmp {
  public age: number = 0;
}

class RouTmp {
  // id: object = () => {
  // };
  public id: number = 0;
  public info: InfoTmp = new InfoTmp();
}

private params: RouTmp = (this.getUIContext().getRouter().getParams()) as RouTmp; // Obtain the passed parameter object.
// private id: number = this.params.id; // Obtain the value of the id attribute.
private age: number = this.params.info.age; // Obtain the value of the age attribute.

#### Page Return

Implement the page return feature so that users can return to the previous page or a specified page. You can pass parameters to the target page during the return process.

**Figure 2** Page return

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/CU4RK_eSRs-EVSuyavTjZg/en-us_image_0000002537924468.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=37897E5E61C947280F85A230016777517E0B86E675E90EF270F023BC68B5709C)

Directly using **router** can lead to the issue of [ambiguous UI context](../../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md#ambiguous-ui-context). To avoid this, obtain a [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) instance using the **getUIContext()** API, and then obtain the **router** object bound to that instance through the [getRouter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getrouter) API.

You can use any of the following methods to return to a page:

-   Method 1: Return to the previous page.

this.getUIContext().getRouter().back();

This method allows you to return to the position of the previous page in the page stack. For this method to work, the previous page must exist in the page stack.

-   Method 2: Return to a specific page.
    
    Return to the page through a common route.
    
    this.getUIContext().getRouter().back({
      url: 'pages/pageRouter/jumpPage/BackHome'
    });
    
    Return to the page through a named route.
    
    this.getUIContext().getRouter().back({
      url: 'myPage' // myPage is the alias of the page to return to.
    });
    
    This method allows users to return to a page with the specified path. For this method to work, the target page must exist in the page stack.
    
-   Method 3: Return to a specific page and pass custom parameters.
    
    Return to the page through a common route.
    
    this.getUIContext().getRouter().back({
      url: 'pages/pageRouter/jumpPage/BackHome',
      params: {
        // Replace $r('app.string.pageRouter\_jump\_text7\_fromHome') with the actual resource file. In this example, the value in the resource file is "From the home page."
        info: $r('app.string.pageRouter\_jump\_text7\_fromHome')
      }
    });
    
    Return to the page through a named route.
    
    this.getUIContext().getRouter().back({
      url: 'myPage', // myPage is the alias of the page to return to.
      params: {
        // Replace $r('app.string.pageRouter\_jump\_text7\_fromHome') with the actual resource file. In this example, the value in the resource file is "From the home page."
        info: $r('app.string.pageRouter\_jump\_text7\_fromHome')
      }
    });
    
    This method not only allows you to return to the specified page, but also pass in custom parameter information during the return process. On the target page, you can call the [getParams](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#getparams) method to obtain and parse these parameters.
    

On the target page, call [getParams](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#getparams) where the parameters are needed, for example, in the [onPageShow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onpageshow) lifecycle callback.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/cwgR1NPSQzeILwPflw8M9Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=12A4EF6B1D47BB062E1036E8E5EA33CDCD250FE93E12AEB39B125830966DD390)

Directly using **router** can lead to the issue of [ambiguous UI context](../../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md#ambiguous-ui-context). To avoid this, obtain a [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) instance using the **getUIContext()** API, and then obtain the **router** object bound to that instance through the [getRouter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getrouter) API.

@Entry
@Component
struct Home {
  @State message: string = 'Hello World';

  onPageShow() {
    const params = this.getUIContext().getRouter().getParams() as Record<string, string>; // Obtain the passed parameter object.
    if (params) {
      const info: string = params.info as string; // Obtain the value of the info attribute.
    }
  }

// ···
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/vJsADk0FQ6KCoy42yzJQ4g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB2A5D54DB105DB4C34747284CB8DE97D7A94EAF5E6E04F9C1934E08738CE8DD)

When the **back** API is used to return to a specified page, all pages between the top page (included) and the specified page (excluded) are pushed from the page stack and destroyed.

If the **back** API is used to return to the original page, the original page will not be created repeatedly. Therefore, the variable declared using @State will not be declared repeatedly, and the **aboutToAppear** lifecycle callback of the page will not be triggered. If you want to use the custom parameters transferred from the returned page on the original page, you can parse the parameters in the required position. For example, parameter parsing can be performed in the **onPageShow** lifecycle callback.

#### Lifecycle

The [router](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-router) refers to a lifecycle function of components decorated with [@Entry](../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#entry) and provides the following lifecycle callbacks. For details about the lifecycle sequence diagram of **onPageShow** and **onPageHide**, see [Lifecycle](../transition-from-router-to-navigation/document.md#lifecycle).

-   [onPageShow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onpageshow): Invoked each time the page is displayed, for example, during page redirection or when the application is switched to the foreground.
    
-   [onPageHide](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onpagehide): Invoked each time the page is hidden, for example, during page redirection or when the application is switched to the background.
    
-   [onBackPress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onbackpress): Invoked when the user clicks the back button.
    

import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '\[Sample\_ArkTSRouter\]';
// Index.ets
@Entry
@Component
struct MyComponent {
  // Only components decorated with @Entry can call the lifecycle callbacks of a page.
  onPageShow() {
    hilog.info(DOMAIN, TAG, 'Index onPageShow');
  }

  // Only components decorated with @Entry can call the lifecycle callbacks of a page.
  onPageHide() {
    hilog.info(DOMAIN, TAG, 'Index onPageHide');
  }

  // Only components decorated with @Entry can call the lifecycle callbacks of a page.
  onBackPress() {
    hilog.info(DOMAIN, TAG, 'Index onBackPress');
    // The value true means that the page executes its own return logic, and false (default) means that the default return logic is used.
    return true;
  }

  build() {
    Column() {
      // Push to Page and execute onPageHide.
      Button('push to next page')
        .onClick(() => {
          this.getUIContext().getRouter().pushUrl({ url: 'pages/pageRouter/lifeCycle/Page' });
        })
    }
  }
}

// Page.ets
@Entry
@Component
struct Page {
  @State textColor: Color = Color.Black;
  @State num: number = 0;

  // Only components decorated with @Entry can call the lifecycle callbacks of a page.
  onPageShow() {
    console.info('Page onPageShow');
    this.num = 5;
  }

  // Only components decorated with @Entry can call the lifecycle callbacks of a page.
  onPageHide() {
    console.info('Page onPageHide');
  }

  // Only components decorated with @Entry can call the lifecycle callbacks of a page.
  onBackPress() { // If the value is not set, false is used.
    console.info('Page onBackPress');
    this.textColor = Color.Grey;
    this.num = 0;
  }

  build() {
    Column() {
      Text(\`num: ${this.num}\`)
        .fontSize(30)
        .fontWeight(FontWeight.Bold)
        .fontColor(this.textColor)
        .margin(20)
        .onClick(() => {
          this.num += 5;
        })
      Button('pop to previous page')
        .onClick(() => {
          this.getUIContext().getRouter().back();
        })
    }
    .width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/x0CQ1QFkSyeoLE8Gh7zypw/en-us_image_0000002568684245.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7FCCEA6FE443F3C2C000A4FD52F0C2563FC66E528760FAD1CA6A25C3F61EF742)

#### Defining a Custom Transition

[pageTransition](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#pagetransition9) can be used to customize router page transitions. For details, see [Page Transition (pageTransition)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-page-transition-animation).

#### Adding a Confirmation Dialog Box Before Page Return

During application development, to prevent misoperations or data loss, a dialog box needs to be displayed before a user returns from one page to another, asking the user whether to perform the operation.

Such a dialog box can be in the [default style](#default-confirmation-dialog-box) or [custom style](#custom-confirmation-dialog-box).

**Figure 3** Adding a confirmation dialog box before page return

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/MYe253f8QgW9DPIAOMSCwQ/en-us_image_0000002568764255.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CE869C9E4014FD0DD78F99D65EF9D29B6D50C9F7129AE1DB719AF815B71D958C)

## Default Confirmation Dialog Box

To implement this feature, you can use the [showAlertBeforeBackPage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#showalertbeforebackpage) and [back](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#back) APIs provided by the **Router** module.

Directly using **router** can lead to the issue of [ambiguous UI context](../../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md#ambiguous-ui-context). To avoid this, obtain a [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) instance using the **getUIContext()** API, and then obtain the **router** object bound to that instance through the [getRouter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getrouter) API.

To enable the confirmation dialog box for page return, call the [showAlertBeforeBackPage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#showalertbeforebackpage) API (for setting the information about the dialog box), then the [back](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#back) API. For example, define a click event processing function for the back button on the payment page:

import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '\[Sample\_ArkTSRouter\]';

// Define a click event processing function for the back button.
onBackClick(): void {
  // Call this.getUIContext().getRouter().showAlertBeforeBackPage to set the information about the confirmation dialog box.
  try {
    this.getUIContext().getRouter().showAlertBeforeBackPage({
      // Configure the resource whose name is 'pageRouter\_dialog\_context' and value is a non-empty string in the resources\\base\\element\\string.json file.
      message: this.getUIContext().getHostContext()?.resourceManager.getStringByNameSync('pageRouter\_dialog\_context') as string, // Set the content of the confirmation dialog box.
    });
  } catch (err) {
    let message = (err as BusinessError).message;
    let code = (err as BusinessError).code;
    hilog.error(DOMAIN, TAG,\`Invoke showAlertBeforeBackPage failed, code is ${code}, message is ${message}\`);
  }

  // Call this.getUIContext().getRouter().back() to return to the previous page.
  this.getUIContext().getRouter().back();
}

The **this.getUIContext().getRouter().showAlertBeforeBackPage** API receives an object as a parameter. The object contains the following attributes:

**message**: content of the dialog box. The value is of the string type.

If the API is called successfully, the confirmation dialog box is displayed on the target page. Otherwise, an exception is thrown and the error code and error information is obtained through **err.code** and **err.message**.

When the user clicks the back button, a confirmation dialog box is displayed, prompting the user to confirm their operation. If the user selects **Cancel**, the application stays on the current page. If the user selects **OK**, the [back](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#back) API is called and the redirection is performed based on the parameters.

## Custom Confirmation Dialog Box

To implement a custom confirmation dialog box, use [showDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showdialog-1) or create a custom dialog box . This topic uses the APIs in the **PromptAction** module an example to describe how to implement a custom confirmation dialog box.

Directly using **router** can lead to the issue of [ambiguous UI context](../../ui-scene-based-capabilities/using-the-ui-context-api-for-ui-operations-uicontext/document.md#ambiguous-ui-context). To avoid this, obtain a [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) instance using the **getUIContext()** API, and then obtain the **router** object bound to that instance through the [getRouter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#getrouter) API.

In the event callback, call the [showDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#showdialog-1) API.

import { promptAction} from '@kit.ArkUI';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '\[Sample\_ArkTSRouter\]';

onBackClick() {
  // Display a custom confirmation dialog box.
  this.getUIContext().getPromptAction().showDialog({
    // "You have not completed payment yet. Are you sure you want to go back?"
    // Replace $r('app.string.pageRouter\_dialog\_context') with the actual resource file. In this example, the value in the resource file is "You have not completed payment yet. Are you sure you want to go back?"
    message: $r('app.string.pageRouter\_dialog\_context'),
    buttons: \[
      {
        // Replace $r('app.string.pageRouter\_dialog\_canceled') with the actual resource file. In this example, the value in the resource file is "Cancel."
        text: $r('app.string.pageRouter\_dialog\_canceled'),
        color: '#FF0000'
      },
      {
        // Replace $r('app.string.pageRouter\_dialog\_confirmed') with the actual resource file. In this example, the value in the resource file is "OK."
        text: $r('app.string.pageRouter\_dialog\_confirmed'),
        color: '#0099FF'
      }
    \]
  }).then((result: promptAction.ShowDialogSuccessResponse) => {
    if (result.index === 0) {
      // The user selects Cancel.
      hilog.info(DOMAIN, TAG, 'User canceled the operation.');
    } else if (result.index === 1) {
      // The user selects OK.
      hilog.info(DOMAIN, TAG, 'User confirmed the operation.');
      // Call this.getUIContext().getRouter().back() to return to the previous page.
      this.getUIContext().getRouter().back();
    }
  }).catch((err: Error) => {
    let message = (err as BusinessError).message;
    let code = (err as BusinessError).code;
    hilog.error(DOMAIN, TAG, \`Invoke showDialog failed, code is ${code}, message is ${message}\`);
  });
}

When the user clicks the back button, the custom confirmation dialog box is displayed, prompting the user to confirm their operation. If the user selects **Cancel**, the application stays on the current page. If the user selects **OK**, the [back](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#back) API is called and the redirection is performed based on the parameters.

#### Named Route

To redirect to a page in a [HAR](../../../../../getting-started/development-fundamentals/application-package-fundamentals/application-package-development-and-usage/har/document.md) or [HSP](../../../../../getting-started/development-fundamentals/application-package-fundamentals/application-package-development-and-usage/hsp/document.md), you can use [pushNamedRoute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-router#pushnamedroute).

**Figure 4** Named route redirection

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/pBu8Uz5mRnW621trxubfkw/en-us_image_0000002537764530.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6B05E88B88E8853FD1AC7E0E8D8A035819579F81B5B39F5D2DE191517F0FFFB5)

In the target[HAR](../../../../../getting-started/development-fundamentals/application-package-fundamentals/application-package-development-and-usage/har/document.md) or [HSP](../../../../../getting-started/development-fundamentals/application-package-fundamentals/application-package-development-and-usage/hsp/document.md), name the [@Entry](../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#entry) decorated custom component in **EntryOptions**.

// library/src/main/ets/pages/Index.ets
// library is the custom name of the new shared package.
@Entry({ routeName: 'myPage' })
@Component
export struct MyComponent {
  build() {
    Row() {
      Column() {
        Text('Library Page')
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
      }
      .width('100%')
    }
    .height('100%')
  }
}

When the configuration is successful, import the named route page to the page from which you want to redirect.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/HSoUXWaxQoSFEpodLd11jg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DE49F6D6BF82CD430791BBF6F13D6E9B08F202D7C023A5444A6AD08C95E0737D)

To use the named route for redirection, you must configure dependencies in the **oh-package.json5** file of the application package. Example:

"dependencies": {
   "library": "file:../library",
   // ...
}

import { BusinessError } from '@kit.BasicServicesKit';
import 'library/src/main/ets/pages/Index'; // Import the named route page from the library of the shared package.
import { hilog } from '@kit.PerformanceAnalysisKit';
const DOMAIN = 0xF811;
const TAG = '\[Sample\_ArkTSRouter\]';

@Entry
@Component
struct Index {
  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Text('Hello World')
        .fontSize(50)
        .fontWeight(FontWeight.Bold)
        .margin({ top: 20 })
        .backgroundColor('#ccc')
        .onClick(() => { // Click to go to a page in another shared package.
          try {
            this.getUIContext().getRouter().pushNamedRoute({
              name: 'myPage',
              params: {
                data1: 'message',
                data2: {
                  data3: \[123, 456, 789\]
                }
              }
            });
          } catch (err) {
            let message = (err as BusinessError).message;
            let code = (err as BusinessError).code;
            hilog.error(DOMAIN, TAG,\`pushNamedRoute failed, code is ${code}, message is ${message}\`);
          }
        })
    }
    .width('100%')
    .height('100%')
  }
}
