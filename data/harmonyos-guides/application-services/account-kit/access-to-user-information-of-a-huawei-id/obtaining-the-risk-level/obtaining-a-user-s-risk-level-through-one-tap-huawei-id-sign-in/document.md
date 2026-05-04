# Obtaining a User's Risk Level Through One-Tap HUAWEI ID Sign-in

#### Use Case

In sign-in risk control scenarios, the app can use [one-tap HUAWEI ID sign-in](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md) to obtain a user's risk level, enabling risk management for malicious accounts and enhancing the app's overall security.

#### Restrictions

The capability of obtaining a user's risk level through one-tap HUAWEI ID sign-in is supported on phones, tablets, and PCs/2-in-1 devices. Starting from version 5.1.1(19), it is also supported on TVs.

#### Service Process

**Figure 1** Process of obtaining the risk level of a HUAWEI ID through one-tap HUAWEI ID sign-in (first-time sign-in)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/uDIEEEX2TNytS5lFffNphg/en-us_image_0000002497063328.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2F00549D7D2BBE4D020FDD8BAC2CF2C3811BF35A6B7500EF779FFC30DF30095E "Click to enlarge")

1.  Ensure that the device account (HUAWEI ID) has already signed in, the anonymous mobile number has been obtained, and the user signs in to the app using a HUAWEI ID for the first time. For details, please refer to [Service Process](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#section15857192215104). (If it is not the first time for the user to sign in using a HUAWEI ID, the risk level of the HUAWEI ID can be obtained through the method described in [Obtaining a User's Risk Level Through Other Ways for HUAWEI ID Sign-in](../obtaining-a-user-s-risk-level-through-other-ways-for-huawei-id-sign-in/document.md).)
2.  Call the [LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button) component and set the **riskLevel** field in [LoginWithHuaweiIDButtonParams](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section4717249182518) to display the app sign-in screen.
3.  After the user accepts the agreement and taps the one-tap HUAWEI ID sign-in button, the app will obtain data such as the authorization code from [HuaweiIDCredential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section1862534912215).
4.  Pass the obtained authorization code to the app server. The app server calls the API for [Obtaining the Risk Level](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-getuserrisklevel) to query the risk level of the signing-in HUAWEI ID.
5.  The app determines whether to continue with the sign-in process or return the corresponding risk control measure based on the risk level.

#### API Description

For details about the one-tap HUAWEI ID sign-in API, please refer to [API Description](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#section1453013601016). When your app needs to obtain the user risk level, you need to pass the **riskLevel** field to [LoginWithHuaweiIDButtonParams](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section4717249182518) of the [LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button) component, and query the user risk level based on the authorization code returned by the API.

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[LoginWithHuaweiIDButtonParams](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-component-manager#section4717249182518)

 | 

[LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button) component parameters. You can pass the **riskLevel** field and set **LoginType** to **QUICK\_LOGIN** to query users' risk levels.

 |

#### Prerequisites

1.  [Make required preparations](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#section95093591227) for the development of one-tap HUAWEI ID sign-in.
2.  Request the required scope before using the capability for obtaining a user's risk level.
    
    If the scope request is incomplete or rejected, error [1001502014](../../../faqs/1001502014-necessary-scopes-not-requested/document.md) will be reported. To apply for scopes/permissions, send your request to [accountkit@huawei.com](mailto:accountkit@huawei.com).
    
    We will respond within 1–2 working days, so please check your email for updates. Provide necessary information based on the email template.
    
    _**Subject**: Request the Scope for Obtaining the Risk Level_
    
    _**Body**: Describe the scope you want to request._
    
    _**Company name**: xxx_
    
    _**App name:** xxx_
    
    _**App package name:** com.xxx.xxx_
    
    _**App ID**: 1xxxx12_
    
    _**Client ID**: 1xxxx14_
    
    _**Background**: Provide a brief introduction to your app._
    
    _**Application scenario**: Describe the scenario by text, flowchart, or video. If needed, you can use the scenarios of similar apps for clearer description._
    
    _**Necessity of the scope**: Please provide the necessity of the scope and information required by the app._
    

#### App-Side Development

1.  Implement the capabilities of obtaining the device's HUAWEI ID status and obtaining the HUAWEI ID-associated anonymous mobile number by referring to [Step 1](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#li14938717193220) and [Step 2](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#li146111330184515) in the development process of one-tap sign-in via HUAWEI ID. Before moving on to the next step, make sure that a HUAWEI ID has signed in on the device, the HUAWEI ID-associated anonymous mobile number has been obtained, and this is the first time the HUAWEI ID is used to sign in to the app.
2.  Refer to the sample code in [Step 3](../../../sign-in/signing-in-with-huawei-id-through-just-one-tap-obtaining-the-mobile-number-union/document.md#li8130114016451) in the development process of one-tap sign-in via HUAWEI ID. In the sample code, set **riskLevel** to **true** in **params** of the [LoginWithHuaweiIDButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-huawei-id-button) component, and keep the rest parts unchanged to show the app's sign-in screen.
    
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
    	loginType: loginComponentManager.LoginType.QUICK\_LOGIN,
    	// The button style of LoginWithHuaweiIDButton follows system settings.
    	supportDarkMode: true,
    	// verifyPhoneNumber: indicates whether to display the SMS verification screen provided by Account Kit if a HUAWEI ID user did not perform SMS verification in the past 90 days.
    	verifyPhoneNumber: true,
    	// riskLevel: indicates whether the app obtains the risk level of a HUAWEI ID after the HUAWEI ID is signed in.
    	riskLevel: true,
      },
      controller: this.controller
    })
    
3.  After the user accepts the agreements and taps the one-tap sign-in button, the authorization code can be obtained. By passing the authorization code to the app server, the app can obtain the user's risk level.

#### Server-Side Development

1.  The app server calls the [API for obtaining user-level credentials](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token#section1085901313579) with the client ID, client secret, and authorization code to request an access token and a refresh token from the Account Kit server.
2.  The app server uses the access token to call the API for [obtaining a user's risk level](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-getuserrisklevel#section2520125725115).
    
    **Processing after an access token has expired:**
    
    An access token is valid for only 60 minutes. When an access token has expired or is about to expire (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-getuserrisklevel#section15782984912)), request a new access token from the Account Kit server using a refresh token (valid for 180 days) through the API for [refreshing a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1085901313579).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/le-S2Bu4TZe47xE57viZcA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062055Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C2B39C1FC5F7836537F59F8F448AFE7B696AE8D15D9DE36D24AFCDC669CB0353)
    
    1.  When the access token has expired, if your app does not use the refresh token to request a new access token from the Account Kit server, the authorization of the signed-in HUAWEI ID will become invalid. As a result, functions that rely on the expired access token will be unavailable.
    2.  If the access token becomes invalid abnormally (for example, the password is changed, the HUAWEI ID is signed out, or a device is removed from the list of devices already signed in with the HUAWEI ID), the app can call the authorization API again to request user authorization for obtaining an authorization code, and use it to get a new access token from the Account Kit server.
    
    **Processing after a refresh token has expired:**
    
    A refresh token is valid for 180 days. When a refresh token has expired (as indicated by the returned [REST API error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-refresh-token#section1394417423453)), the app server needs to instruct the app to call the authorization API again to request user authorization.
    
3.  Based on the obtained user's risk level, the app server determines whether to perform additional verification on the user or block the user behavior.
