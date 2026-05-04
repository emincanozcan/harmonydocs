# Signing In with the HUAWEI ID Sign-In Button

#### Use Case

An app can use the HUAWEI ID sign-in button provided by Account Kit and interact with the app server to obtain the identifiers (UnionID and OpenID) of a HUAWEI ID user. Then, the app can use the two IDs to sign the user in, or bind the two IDs to an in-app account for later sign-in or verification.

The HUAWEI ID sign-in button has three styles, which are text only, logo & text, and logo only, to meet the app's requirements for UI style consistency and flexibility.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/UlAg6_uuRKCPaAjmh7NSkw/en-us_image_0000002528823301.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D30594090936F00DADDDF1D36A2AEF36900E3E8EA814BFFE09117FCF216B3B26 "Click to enlarge")

#### Restrictions

The capability of signing in with the HUAWEI ID sign-in button is supported on phones, tablets, and PCs/2-in-1 devices. Starting from version 5.1.1(19), it is also supported on TVs.

#### Sign-In Process Design

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/tTLc61j4RtKKLlSC_GiLjw/en-us_image_0000002497063324.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4863D3DDF125BB75B522F1D2A06C6F0E66DC5BEC5E905295052D77DC651765D8 "Click to enlarge")

Relevant designs of the HUAWEI ID sign-in button must comply with [the rules specified here](https://developer.huawei.com/consumer/en/doc/design-guides/id-0000001880001344#section2624430102713). The designs that disobey the rules may result in app release failures or user experience issues.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/dci4fXHaSS2aRsP38hmVmg/en-us_image_0000002528823303.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F4EEB50B43BC2609B9AF8048023E8828AF25F1CC3432B00B46863225306BBA6B "Click to enlarge")

The process is as follows:

1.  Call the sign-in button and show the sign-in screen (steps 1 to 3).
    1.  After the user launches your app to sign in, set [LoginType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section79023235528) to **LoginType.ID** and show the sign-in screen that contains the HUAWEI ID sign-in button. The user taps the button to request authorizing information relevant to their HUAWEI ID.
2.  The user taps the sign-in button (steps 4 to 6).
    1.  If no HUAWEI ID has signed in, show the screen for HUAWEI ID sign-in. After the user has signed in using a HUAWEI ID, return information like an authorization code to the app.
    2.  If the HUAWEI ID has signed in, directly return information like the authorization code to the app.
3.  Associate the user with an app account (steps 7 to 16):
    1.  The app server uses the authorization code to obtain an access token, and then calls the API for [parsing credentials](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section2520125725115) with the access token to obtain user information. Using an authorization code to retrieve user information can effectively prevent security risks caused by data traversal, identity spoofing, replay attacks, and other forms of cyberattacks.
    2.  The app server sends the sign-in credential (**SessionId**) and UnionID/OpenID to the app. The app then checks whether the user has signed in with a HUAWEI ID based on the UnionID/OpenID.
    3.  After verifying the user ID (UnionID/OpenID) and the sign-in credential (**SessionId**), the app checks whether the user has been associated with the app's system database based on the UnionID/OpenID. If so, the sign-in process is complete. If not, create a new app account and bind the UnionID/OpenID to the app account.

#### API Description

The key APIs for the HUAWEI ID sign-in button are listed in the table below.

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button#section1624716107193)

 | 

HUAWEI ID sign-in button component.

Currently, it provides three styles: text only, icon & text, and icon only. If these still fall short of your need, use [Style](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section19823216112610) of the **BUTTON\_CUSTOM** type to customize the text color and background color of the button.

 |
| 

[onClickLoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section1171153745914)(callback: AsyncCallback<[HuaweiIDCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section1862534912215)\>): [LoginWithHuaweiIDButtonController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section6921622144614)

 | 

Registers a callback triggered for the sign-in result related to the HUAWEI ID sign-in button. This API returns the result asynchronously through a callback.

 |
| 

[setAgreementStatus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section20291953195314)(agreementStatus: [AgreementStatus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section183397331373)): [LoginWithHuaweiIDButtonController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section6921622144614)

 | 

Sets the agreement signing status. If HUAWEI ID sign-in is allowed only after the user accepts the agreements, set the agreement status to **NOT\_ACCEPTED** first, and change the status to **ACCEPTED** after the agreements are accepted.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/wmkuGsY7SLibTBCza494BQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E69D56E22793AB65462EE14E0811C7D473A8DD4F6D11604A60C811ACF0E1CCFD)

The above APIs must be called within the lifecycle of a page or custom component.

#### Prerequisites

Before coding, make sure that you have [configured the signing information and fingerprint](../../../getting-started/configuring-signing-information-and-fingerprint/document.md) and also [set the client ID](../../../getting-started/configuring-the-client-id/document.md). No additional scope or permission needs to be requested for the scenario described in this topic.

#### App-Side Development

1.  Import the [LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button) module and related common modules.
    
    import { LoginWithHuaweiIDButton, loginComponentManager } from '@kit.AccountKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Call [LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button#section1624716107193) to display the HUAWEI ID sign-in button. After the user taps the button, your app obtains an authorization code and ID token and sends them to your app server. For details, please refer to steps **a** and **b** in [Development for App-App Server Interaction](../../signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#section4355919132013). Using an authorization code to retrieve user information can effectively prevent security risks caused by data traversal, identity spoofing, replay attacks, and other forms of cyberattacks. The app can obtain the public key provided by the Account Kit server from the public website and verify the signature and necessary information in the ID token to prove that they are not tampered with. For details about how to parse the ID token, please refer to [Parsing and Verification](../../../faqs/when-and-how-can-i-use-the-id-token/document.md#section6924154019588).
    
    @Entry
    @Component
    struct PreviewLoginButtonPage {
      // Construct the controller of LoginWithHuaweiIDButton.
      controller: loginComponentManager.LoginWithHuaweiIDButtonController =
        new loginComponentManager.LoginWithHuaweiIDButtonController()
          .onClickLoginWithHuaweiIDButton((error: BusinessError, response: loginComponentManager.HuaweiIDCredential) => {
            if (error) {
              this.dealAllError(error);
              return;
            }
    
            if (response) {
              hilog.info(0x0000, 'testTag', 'Succeeded in getting response.');
              const authCode = response.authorizationCode;
              // Process the authorization code.
            }
          });
    
      // Handle the error.
      dealAllError(error: BusinessError): void {
        hilog.error(0x0000, 'testTag',
          \`Failed to login, errorCode is ${error.code}, errorMessage is ${error.message}\`);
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
        } else if (error.code === ErrorCode.ERROR\_CODE\_AGREEMENT\_STATUS\_NOT\_ACCEPTED) {
          // The user does not accept the agreements.
        } else {
          // Failed to sign in. Try another way.
        }
      }
    
      build() {
        Column() {
          Column() {
            Column() {
              LoginWithHuaweiIDButton({
                params: {
                  // Style supported by LoginWithHuaweiIDButton.
                  style: loginComponentManager.Style.BUTTON\_RED,
                  // Set the HUAWEI ID sign-in button to the loading state while the user is signing in.
                  extraStyle: {
                    buttonStyle: new loginComponentManager.ButtonStyle().loadingStyle({
                      show: true
                    })
                  },
                  // Rounded corner radius of LoginWithHuaweiIDButton.
                  borderRadius: 24,
                  // Sign-in type supported by LoginWithHuaweiIDButton.
                  loginType: loginComponentManager.LoginType.ID,
                  // The button style of LoginWithHuaweiIDButton follows system settings.
                  supportDarkMode: true
                },
                controller: this.controller
              })
            }
            .height(40)
          }.width('100%')
        }
        .justifyContent(FlexAlign.Center)
        .constraintSize({ minHeight: '100%' })
        .margin({
          left: 16,
          right: 16
        })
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
      ERROR\_CODE\_REQUEST\_REFUSE = 1001500002,
      // The user does not accept the agreements.
      ERROR\_CODE\_AGREEMENT\_STATUS\_NOT\_ACCEPTED = 1005300001
    }
    

#### Server-Side Development

1.  The app server calls the API for [obtaining user-level credentials](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token#section1085901313579) with the client ID, client secret, and authorization code to request an access token and a refresh token from the Account Kit server.
2.  Use the access token to call the API for [Prototype](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section2520125725115) to obtain the UnionID of a user.
    
    **Processing after an access token has expired:**
    
    An access token is valid for only 60 minutes. When an access token has expired or is about to expire (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section1737691991515)), request a new access token from the Account Kit server using a refresh token (valid for 180 days) through the API for [refreshing a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1085901313579).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/qvFV0jMhS8if9xZNddkJ2A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062054Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5943141E5F09517000AB859D927082CAADC99F261A3418729B704281C27531F2)
    
    1.  When the access token has expired, if your app does not use the refresh token to request a new access token from the Account Kit server, the authorization of the signed-in HUAWEI ID will become invalid. As a result, functions that rely on the expired access token will be unavailable.
    2.  If the access token becomes invalid abnormally (for example, the password is changed, the HUAWEI ID is signed out, or a device is removed from the list of devices already signed in with the HUAWEI ID), the app can call the authorization API again to request user authorization for obtaining an authorization code, and use it to get a new access token from the Account Kit server.
    
    **Processing after a refresh token has expired:**
    
    A refresh token is valid for 180 days. When a refresh token has expired (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1394417423453)), the app server needs to instruct the app to call the authorization API again to request user authorization.
    
3.  The app checks whether the user has been bound to its own account system based on the obtained UnionID. If so, user sign-in is complete; if not, create a new app account, bind the UnionID to the app account, and then complete user sign-in.
