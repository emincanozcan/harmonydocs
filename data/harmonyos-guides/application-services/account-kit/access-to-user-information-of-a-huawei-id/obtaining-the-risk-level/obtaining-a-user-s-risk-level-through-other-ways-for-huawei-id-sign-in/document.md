# Obtaining a User's Risk Level Through Other Ways for HUAWEI ID Sign-in

#### Use Case

In scenarios where HUAWEI ID sign-in is used, the HUAWEI ID's risk level can be obtained during commercial marketing activities such as merchant subsidies and coupon distribution. This helps effectively identify bonus abuse risks, safeguard the proper use of marketing resources, reduce security-related losses for marketers, and ensure the smooth execution of promotional campaigns. The following describes how to use Account Kit to develop the capability of obtaining a user's risk level. If you need to obtain both the risk level and the mobile number, refer to [Mobile Number and Risk Level Retrieval Button](../../../../scenario-fusion-kit/scenario-specific-buttons/mobile-number-and-risk-level-retrieval-button/document.md) for implementation.

#### Restrictions

1.  The scope for obtaining a user's risk level can only be used together with **openid**, **phone**, or **profile**. For details about all scopes supported by the API for obtaining a user's risk level, please refer to the [scope list](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section12940173017165).
2.  The capability of obtaining a user's risk level is supported on phones, tablets, and PCs/2-in-1 devices. Starting from version 5.1.0(18), it is also supported on wearables. Starting from version 5.1.1(19), it is also supported on TVs.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/446ISerKQeSjbX1p9O7ywg/en-us_image_0000002497223306.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F31FCF4B895F9CBCE706595BB95E17CD2EA319F39BDB25E2A0739B2B9AC87AF2 "Click to enlarge")

The process is as follows:

1.  The app calls the authorization API by passing the necessary scope and permission. If the authorization is granted, the authorization code (temporary credential) will be returned. If the authorization is not granted, the process will proceed as follows:
    1.  If **riskLevel** is specified in **scopes**, the authorization API will directly return an authorization code.
    2.  If **riskLevel** and **profile**/**phone** are specified in **scopes**, the authorization screen will be shown. After the user grants the authorization, the authorization API will return an authorization code.
2.  The app sends the authorization code to its server. Then, the app server uses the client ID, client secret, and authorization code to obtain an access token from the Account Kit server, and uses the access token to request the user's risk level.

#### API Description

The table below lists the key APIs for obtaining the risk level of a user. For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[createAuthorizationWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section610319714214)(): [AuthorizationWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section12940173017165)

 | 

Obtains user authorization. Pass the **riskLevel** scope for obtaining the risk level and the **serviceauthcode** permission for obtaining an authorization code to [AuthorizationWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section12940173017165). Then, the authorization code can be obtained from the authorization result.

 |
| 

[constructor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section9716526428)(context?: [common.Context](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-common#context))

 | 

Creates an authorization request controller.

 |
| 

[executeRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section3975181884311)(request: [AuthenticationRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section3118182610348)): Promise<[AuthenticationResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section2697164193515)\>

 | 

Executes the authorization request using a promise. You can parse [AuthorizationWithHuaweiIDCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section1846111631718) from the subclass [AuthorizationWithHuaweiIDResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section10418450161620) of [AuthenticationResponse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section2697164193515). The [AuthorizationWithHuaweiIDCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section1846111631718) contains **authorizedScopes**, which can be used to check whether the risk level scope is successfully granted. For details about the parsing method, please refer to the sample code in [App-Side Development](#section1218651845013).

 |

#### Prerequisites

1.  Before coding, make sure that you have [configured the signing information and fingerprint](../../../getting-started/configuring-signing-information-and-fingerprint/document.md) and also [set the client ID](../../../getting-started/configuring-the-client-id/document.md).
2.  Request the required scope before using the capability for obtaining a user's risk level.
    
    If the scope request is incomplete or rejected, error [1001502014](../../../faqs/1001502014-necessary-scopes-not-requested/document.md) will be reported. To apply for scopes/permissions, send your request to [accountkit@huawei.com](mailto:accountkit@huawei.com).
    
    We will respond within 1–2 working days, so please check your email for updates. Provide necessary information based on the email template.
    
    _**Subject**: Request the Scope for Obtaining the Risk Level_
    
    _**Body**: Describe the scope you want to request._
    
    _**Company name**: xxx_
    
    _**App name**: xxx_
    
    _**App package name**: com.xxx.xxx_
    
    _**App ID**: 1xxxx12_
    
    _**Client ID**: 1xxxx14_
    
    _**Background**: Provide a brief introduction to your app._
    
    _**Application scenario**: Describe the scenario by text, flowchart, or video. If needed, you can use the scenarios of similar apps for clearer description._
    
    _**Necessity of the scope**: Please provide the necessity of the scope and information required by the app._
    

#### App-Side Development

1.  Import the [authentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication) module and related common modules.
    
    import { authentication } from '@kit.AccountKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { util } from '@kit.ArkTS';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create an authorization request and set parameters.
    
    // Create an authorization request and set parameters.
    const authRequest = new authentication.HuaweiIDProvider().createAuthorizationWithHuaweiIDRequest();
    // The following scope needs to be specified to obtain the risk level:
    authRequest.scopes = \['riskLevel'\];
    // To obtain an authorization code, set the permission as follows.
    authRequest.permissions = \['serviceauthcode'\];
    // Specify whether user authorization is required. If the value is true and the user has not signed in or granted authorization, the sign-in or authorization screen will be displayed.
    authRequest.forceAuthorization = true;
    // Used to prevent cross-site request forgery.
    authRequest.state = util.generateRandomUUID();
    
3.  Call the [executeRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section3975181884311) method of the [AuthenticationController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section620452019185) object to execute the authorization request and process the authorization result. From the authorization result, extract **authorizedScopes** and the **authorization code**.
    
    // Execute the authorization request.
    try {
      // The following provides only code snippets. Use it in the custom component instance to obtain the UIContext object as the input parameter of the function.
      const controller = new authentication.AuthenticationController(this.getUIContext().getHostContext());
      controller.executeRequest(authRequest).then((data) => {
        const authorizationWithHuaweiIDResponse = data as authentication.AuthorizationWithHuaweiIDResponse;
        const state = authorizationWithHuaweiIDResponse.state;
        if (state && authRequest.state !== state) {
          hilog.error(0x0000, 'testTag', \`Failed to authorize. The state is different, response state: ${state}\`);
          return;
        }
        hilog.info(0x0000, 'testTag', 'Succeeded in authentication.');
        let riskLevelAuthorized: boolean = false;
        const authorizationWithHuaweiIDCredential = authorizationWithHuaweiIDResponse?.data;
        const authorizedScopes = authorizationWithHuaweiIDCredential?.authorizedScopes;
        // Check whether the authorized scopes contain riskLevel.
        if (authorizedScopes?.includes("riskLevel")) {
            riskLevelAuthorized = true;
        }
        const authorizationCode = authorizationWithHuaweiIDCredential?.authorizationCode;
        // Process riskLevelAuthorized and authorizationCode.
      }).catch((err: BusinessError) => {
        dealAllError(err);
      });
    } catch (error) {
      dealAllError(error);
    }
    
    // Handle the error.
    function dealAllError(error: BusinessError): void {
      hilog.error(0x0000, 'testTag', \`Failed to obtain userInfo. Code: ${error.code}, message: ${error.message}\`);
      // When the app attempts to obtain the risk level and UI interaction is required, you are advised to guide users using the corresponding error code prompts.
      if (error.code === ErrorCode.ERROR\_CODE\_LOGIN\_OUT) {
        // Not signed in with a HUAWEI ID. Sign in with a HUAWEI ID and try again.
      } else if (error.code === ErrorCode.ERROR\_CODE\_NETWORK\_ERROR) {
        // Network error. Check your network connection and try again.
      } else if (error.code === ErrorCode.ERROR\_CODE\_USER\_CANCEL) {
        // Authorization canceled by the user.
      } else if (error.code === ErrorCode.ERROR\_CODE\_SYSTEM\_SERVICE) {
        // System error. Try again later.
      } else if (error.code === ErrorCode.ERROR\_CODE\_REQUEST\_REFUSE) {
        // Repeated request. No further action is needed.
      } else {
        // Failed to obtain your information. Please try again later.
      }
    }
    
    export enum ErrorCode {
      // HUAWEI ID not signed in.
      ERROR\_CODE\_LOGIN\_OUT = 1001502001,
      // Network error.
      ERROR\_CODE\_NETWORK\_ERROR = 1001502005,
      // Authorization canceled by the user.
      ERROR\_CODE\_USER\_CANCEL = 1001502012,
      // System service exception.
      ERROR\_CODE\_SYSTEM\_SERVICE = 12300001,
      // Repeated request.
      ERROR\_CODE\_REQUEST\_REFUSE = 1001500002
    }
    

#### Server-Side Development

1.  The app server calls the [API for obtaining user-level credentials](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token#section1085901313579) with the client ID, client secret, and authorization code to request an access token and a refresh token from the Account Kit server.
2.  The app server uses the access token to call the API for [obtaining a user's risk level](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-getuserrisklevel#section2520125725115).
    
    **Processing after an access token has expired:**
    
    An access token is valid for only 60 minutes. When an access token has expired or is about to expire (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-getuserrisklevel#section15782984912)), request a new access token from the Account Kit server using a refresh token (valid for 180 days) through the API for [refreshing a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1085901313579).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/hFpaPweRS-GeVWt9yT01vQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=20D1B87F489A19F8D9E4958C5879458F3B9E5E34DFA1818E274712049A19ADED)
    
    1.  When the access token has expired, if your app does not use the refresh token to request a new access token from the Account Kit server, the authorization of the signed-in HUAWEI ID will become invalid. As a result, functions that rely on the expired access token will be unavailable.
    2.  If the access token becomes invalid abnormally (for example, the password is changed, the HUAWEI ID is signed out, or a device is removed from the list of devices already signed in with the HUAWEI ID), the app can call the authorization API again to request user authorization for obtaining an authorization code, and use it to get a new access token from the Account Kit server.
    
    **Processing after a refresh token has expired:**
    
    A refresh token is valid for 180 days. When a refresh token has expired (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1394417423453)), the app server needs to instruct the app to call the authorization API again to request user authorization.
    
3.  Based on the obtained user's risk level, the app server determines whether to perform additional verification on the user or block the user behavior.
