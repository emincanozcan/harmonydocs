# Signing In with a Custom Button

#### Use Case

You can provide a custom HUAWEI ID sign-in button on the sign-in screen of your app according to the [rules specified](https://developer.huawei.com/consumer/en/doc/design-guides/id-0000001880001344#section2624430102713). Tapping this button will call the HUAWEI ID sign-in API for obtaining the authorization code, and your app interacts with your app server to obtain a user's UnionID and OpenID. Then, the app can use the two IDs to sign the user in, or bind the two IDs to an in-app account for later sign-in or verification.

#### Restrictions

The capability of signing in with a custom button is supported on phones, tablets, and PCs/2-in-1 devices. Starting from version 5.1.0(18), it is also supported on wearables. Starting from version 5.1.1(19), it is also supported on TVs.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/91FOc60qRzaDyxyKY-BNeA/en-us_image_0000002528943281.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8A8F33FE61ECBBB275949C2954DA937413526A2031337C5A0E118BCAFC6A9C0B "Click to enlarge")

The process is as follows:

1.  Display the custom button and call the sign-in API (steps 1 to 4):
    1.  The user opens the app and taps the custom sign-in button. The app calls the HUAWEI ID sign-in API with parameters such as **forceLogin** to request HUAWEI ID information after user consent.
    2.  If no HUAWEI ID has signed in, show the screen for HUAWEI ID sign-in. After the user has signed in using a HUAWEI ID, return information like an authorization code to the app.
    3.  If the HUAWEI ID has signed in, directly return information like the authorization code to the app.
2.  Associate the user with an app account (steps 5 to 16):
    1.  The app server uses the authorization code to obtain an access token, and then calls the API for [parsing credentials](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section2520125725115) with the access token to obtain user information. Using an authorization code to retrieve user information can effectively prevent security risks caused by data traversal, identity spoofing, replay attacks, and other forms of cyberattacks.
    2.  The app server sends the sign-in credential (**SessionId**) and UnionID/OpenID to the app. The app then checks whether the user has signed in with a HUAWEI ID based on the UnionID/OpenID.
    3.  After verifying the user ID (UnionID/OpenID) and the sign-in credential (**SessionId**), the app checks whether the user has been associated with the app's system database based on the UnionID/OpenID. If so, the sign-in process is complete. If not, create a new app account and bind the UnionID/OpenID to the app account.

#### API Description

The table below lists the key APIs involved in the process of obtaining the UnionID for sign-in. For details, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[createLoginWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section7843123616411)(): [LoginWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section42261825935)

 | 

Creates a HUAWEI ID sign-in request. The **forceLogin** parameter in [LoginWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section42261825935) specifies whether to forcibly show the HUAWEI ID sign-in screen when a user does not have their HUAWEI ID signed in on the device.

 |
| 

[constructor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section9716526428)(context?: [common.Context](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-common#context))

 | 

Creates a sign-in request controller.

 |
| 

[executeRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section3975181884311)(request: [AuthenticationRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section3118182610348)): Promise<[AuthenticationResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section2697164193515)\>

 | 

Executes the sign-in request using a promise.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/IjTo2Uo1RUWLAGk-nem6Ug/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4B33433E623C21223B7CD2F9B6D801932ACC60162207282B6D51E807C24A46F0)

The above APIs must be called within the lifecycle of a page or custom component.

#### Prerequisites

Before coding, make sure that you have [configured the signing information and fingerprint](../../../getting-started/configuring-signing-information-and-fingerprint/document.md) and also [set the client ID](../../../getting-started/configuring-the-client-id/document.md). No additional scope or permission needs to be requested for the scenario described in this topic.

#### App-Side Development

1.  Customize the HUAWEI ID sign-in button based on [the rules specified here](https://developer.huawei.com/consumer/en/doc/design-guides/id-0000001880001344#section2624430102713). Do as follows to implement the ability to call the HUAWEI ID sign-in API for a tap event.
2.  Import the [authentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication) module and related common modules.
    
    import { authentication } from '@kit.AccountKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { util } from '@kit.ArkTS';
    import { BusinessError } from '@kit.BasicServicesKit';
    
3.  Create a sign-in request and set parameters.
    
    // Create a sign-in request and set parameters.
    const loginRequest = new authentication.HuaweiIDProvider().createLoginWithHuaweiIDRequest();
    // Specify whether user authorization is required. If the value is true and the user has not signed in or granted authorization, the sign-in or authorization screen will be displayed.
    loginRequest.forceLogin = true;
    // Used to prevent cross-site request forgery.
    loginRequest.state = util.generateRandomUUID();
    
4.  Call the [executeRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section3975181884311) method of the [AuthenticationController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section620452019185) object to execute the sign-in request, and process the sign-in result to obtain the authorization code and ID token. Then, send the authorization code to the app server. For details, please refer to steps **a** and **b** in [Development for App-App Server Interaction](../../signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#section4355919132013). Using an authorization code to retrieve user information can effectively prevent security risks caused by data traversal, identity spoofing, replay attacks, and other forms of cyberattacks. The app can obtain the public key provided by the Account Kit server from the public website and verify the signature and necessary information in the ID token to prove that they are not tampered with. For details about how to parse the ID token, please refer to [Parsing and Verification](../../../faqs/when-and-how-can-i-use-the-id-token/document.md#section6924154019588).
    
    // Execute the sign-in request.
    try {
      // The following provides only code snippets. Use it in the custom component instance to obtain the **UIContext** object as the input parameter of the function.
      const controller = new authentication.AuthenticationController(this.getUIContext().getHostContext());
      controller.executeRequest(loginRequest).then((response: authentication.LoginWithHuaweiIDResponse) => {
        const loginWithHuaweiIDResponse = response as authentication.LoginWithHuaweiIDResponse;
        const state = loginWithHuaweiIDResponse.state;
        if (state && loginRequest.state !== state) {
          hilog.error(0x0000, 'testTag', \`Failed to login. The state is different, response state: ${state}\`);
          return;
        }
        hilog.info(0x0000, 'testTag', 'Succeeded in logging in.');
        const loginWithHuaweiIDCredential = loginWithHuaweiIDResponse?.data;
        const code = loginWithHuaweiIDCredential?.authorizationCode;
        // Process the authorization code.
      }).catch((error: BusinessError) => {
        dealAllError(error);
      })
    } catch (error) {
      dealAllError(error);
    }
    
    // Handle the error.
    function dealAllError(error: BusinessError): void {
      hilog.error(0x0000, 'testTag', \`Failed to login. Code: ${error.code}, message: ${error.message}\`);
      // In sign-in scenarios involving UI interactions, it is advised to guide the user with the following error code prompts:
      if (error.code === ErrorCode.ERROR\_CODE\_LOGIN\_OUT) {
        // HUAWEI ID not signed in. Use a HUAWEI ID to sign in and try again, or sign in to the app in another way.
      } else if (error.code === ErrorCode.ERROR\_CODE\_NETWORK\_ERROR) {
        // A network exception occurs. Check the current network status and try again, or sign in to the app in another way.
      } else if (error.code === ErrorCode.ERROR\_CODE\_INTERNAL\_ERROR) {
        // Failed to sign in. Try another way.
      } else if (error.code === ErrorCode.ERROR\_CODE\_USER\_CANCEL) {
        // Authorization canceled by the user.
      } else if (error.code === ErrorCode.ERROR\_CODE\_SYSTEM\_SERVICE) {
        // System service exception. Try again later or sign in to the app in another way.
      } else if (error.code === ErrorCode.ERROR\_CODE\_REQUEST\_REFUSE) {
        // Repeated request. No further action is needed.
      } else {
        // Failed to sign in. Try another way.
      }
    }
    
    export enum ErrorCode {
      // HUAWEI ID not signed in.
      ERROR\_CODE\_LOGIN\_OUT = 1001502001,
      // Network error.
      ERROR\_CODE\_NETWORK\_ERROR = 1001502005,
      // Internal error.
      ERROR\_CODE\_INTERNAL\_ERROR = 1001502009,
      // Authorization canceled by the user.
      ERROR\_CODE\_USER\_CANCEL = 1001502012,
      // System service exception.
      ERROR\_CODE\_SYSTEM\_SERVICE = 12300001,
      // Repeated request.
      ERROR\_CODE\_REQUEST\_REFUSE = 1001500002
    }
    

#### Server-Side Development

1.  The app server calls the [API for obtaining user-level credentials](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token#section1085901313579) with the client ID, client secret, and authorization code to request an access token and a refresh token from the Account Kit server.
2.  Use the access token to call the API for [Prototype](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section2520125725115) to obtain the UnionID of a user.
    
    **Processing after an access token has expired:**
    
    An access token is valid for only 60 minutes. When an access token has expired or is about to expire (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section1737691991515)), request a new access token from the Account Kit server using a refresh token (valid for 180 days) through the API for [refreshing a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1085901313579).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/K-gGsOOdTieHPwIIJbhaWg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F0EFA3AD94A2E80DAE13EA746ACC49256AFD7682D998F420488240EAE034599E)
    
    1.  When the access token has expired, if your app does not use the refresh token to request a new access token from the Account Kit server, the authorization of the signed-in HUAWEI ID will become invalid. As a result, functions that rely on the expired access token will be unavailable.
    2.  If the access token becomes invalid abnormally (for example, the password is changed, the HUAWEI ID is signed out, or a device is removed from the list of devices already signed in with the HUAWEI ID), the app can call the authorization API again to request user authorization for obtaining an authorization code, and use it to get a new access token from the Account Kit server.
    
    **Processing after a refresh token has expired:**
    
    A refresh token is valid for 180 days. When a refresh token has expired (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1394417423453)), the app server needs to instruct the app to call the authorization API again to request user authorization.
    
3.  The app checks whether the user has been bound to its own account system based on the obtained UnionID. If so, user sign-in is complete; if not, create a new app account, bind the UnionID to the app account, and then complete user sign-in.
