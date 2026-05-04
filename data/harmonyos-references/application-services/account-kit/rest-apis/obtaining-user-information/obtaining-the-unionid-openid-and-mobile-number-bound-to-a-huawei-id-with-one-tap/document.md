# Obtaining the UnionID/OpenID and Mobile Number Bound to a HUAWEI ID with One-Tap Sign-In

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/e57v2NZxTJSyxdSJNhhoTA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062502Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D76CD544AD8064D7CA5127122C70A47ACB085FC5F75809180F30467F8356739E)

To ensure secure network access, use the TLS 1.2 protocol and the specified cipher suites. If your app server accesses Account Kit using TLS 1.0, TLS 1.1, or unsupported cipher suites, the connection may fail.

For details about TLS 1.2 and the specified cipher suites, see [TLS Protocol and Cipher Suites](../../common-description/document.md#section1329115361128).

#### Function

This API obtains the UnionID, OpenID, mobile number bound to the HUAWEI ID, and other related information using the authorization code in the one-tap sign-in scenario.

#### Scenario

This API is called by your app server from the Account Kit server to obtain the UnionID, OpenID, mobile number bound to the HUAWEI ID, and other related information. For details, please refer to [Signing In with HUAWEI ID Through Just One Tap (Obtaining the Mobile Number, UnionID, and OpenID)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login). This service is available exclusively to users in the Chinese mainland.

#### Restrictions

-   Ensure that the network on the caller side is normal.
-   The one-tap HUAWEI ID sign-in function is available exclusively to users in the Chinese mainland. When your app server retrieves the mobile number bound to a HUAWEI ID, the server must be deployed in the Chinese mainland.
-   To use the one-tap HUAWEI ID sign-in function, your app first needs to apply for the corresponding scope. For details, please refer to [Requesting Scopes](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-config-permissions).

#### Prototype

<table><tbody><tr><th class="firstcol" id="mcps1.3.5.2.1.3.1.1" valign="top" width="18.740000000000002%"><p><strong>Protocol</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>HTTPS POST</p></td></tr><tr><th class="firstcol" id="mcps1.3.5.2.1.3.2.1" valign="top" width="18.740000000000002%"><p><strong>Direction</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>Developer server -&gt; Account Kit server</p></td></tr><tr><th class="firstcol" id="mcps1.3.5.2.1.3.3.1" valign="top" width="18.740000000000002%"><p><strong>API URL</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>https://account-api.cloud.huawei.com/oauth2/v6/quickLogin/getPhoneNumber</p></td></tr><tr><th class="firstcol" id="mcps1.3.5.2.1.3.4.1" valign="top" width="18.740000000000002%"><p><strong>Data Format</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>Request: Content-Type: application/json</p><p>Response: Content-Type: application/json</p></td></tr></tbody></table>

#### Request Parameters

## Request Header

| 
Parameter

 | 

Mandatory

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

Content-Type

 | 

Yes

 | 

String

 | 

Content type. The value is **application/json**.

NOTE:

The request body parameters must comply with the request header format. Otherwise, the request may fail. For details about the parameters to pass, please refer to [Sample Code](#section1888515151299).

 |

## Request Body

| 
Parameter

 | 

Mandatory

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

code

 | 

Yes

 | 

String

 | 

Authorization code obtained from the [Signing In with HUAWEI ID Through Just One Tap (Obtaining the Mobile Number, UnionID, and OpenID)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login) scenario. For details, please refer to [App-Side Development](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login#section834212543125).

 |
| 

clientId

 | 

Yes

 | 

String

 | 

Unique ID allocated by AppGallery Connect to a newly-created app. For details about the value, please refer to the **OAuth 2.0 client ID > Client ID** field in [Viewing App Basic Information](https://developer.huawei.com/consumer/en/doc/app/agc-help-appinfo-0000001100014694).

NOTE:

The client ID used for obtaining an authorization code must be the same as the value of **client\_id**. Otherwise, an error (**resultCode=60180003**) will be triggered. If such an error occurs, find the appropriate client ID by referring to [Configuring the Client ID](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-client-id).

 |
| 

clientSecret

 | 

Yes

 | 

String

 | 

Client secret allocated by AppGallery Connect to a newly-created app. For details about the value, please refer to the **OAuth 2.0 client ID > Client Secret** field in [Viewing App Basic Information](https://developer.huawei.com/consumer/en/doc/app/agc-help-appinfo-0000001100014694).

 |

#### Request Example

Send a POST request. Example:

POST /oauth2/v6/quickLogin/getPhoneNumber HTTP/1.1
Host: account-api.cloud.huawei.com
Content-Type: application/json

{"code":"_<code>_","clientId": "_<clientId>_","clientSecret": "_<clientSecret>_"}

#### Response Parameters

## Response Header

| 
Parameter

 | 

Mandatory

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

Content-Type

 | 

Yes

 | 

String

 | 

Content type. The value is **application/json**.

 |

## Response Body

If the API is successfully called, the response body is as follows.

| 
**Parameter**

 | 

Mandatory

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

openId

 | 

Yes

 | 

String

 | 

OpenID of a user. For details about the format requirements, please refer to [Formats of OpenID and UnionID](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-faq-9).

 |
| 

unionId

 | 

Yes

 | 

String

 | 

UnionID of a user. For details about the format requirements, please refer to [Formats of OpenID and UnionID](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-faq-9).

 |
| 

phoneNumber

 | 

Yes

 | 

String

 | 

Mobile number (including the country/region code) bound to a HUAWEI ID. The mobile number is used for one-tap sign-in. For details, see [Signing In with HUAWEI ID Through Just One Tap (Obtaining the Mobile Number, UnionID, and OpenID)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login).

 |
| 

phoneNumberValid

 | 

Yes

 | 

Integer

 | 

Indicates whether the validity of a mobile number, which is bound to a HUAWEI ID, obtained through one-tap sign-in has been verified.

If the value of **verifyPhoneNumber** passed in [LoginPanelParams](../../../arkts-components/logincomponentmanager-huawei-id-sign-in-component-management/document.md#section29582063177) during one-tap sign-in is **true**, Huawei verifies the mobile number. You can ignore this parameter.

If the passed value of **verifyPhoneNumber** is **false**, determine the processing based on the following status value:

-   **0**: Indicates that it cannot be proved that the user has ever been reached through the mobile number in the past 90 days and mobile number verification is required.
-   **1**: Indicates that it can be proved that the user has ever been reached through the mobile number in the past 90 days and mobile number verification is not required.

 |
| 

purePhoneNumber

 | 

Yes

 | 

String

 | 

Mobile number without a country/region code. The value is derived from **phoneNumber** by removing the international call prefix and country/region code.

 |
| 

phoneCountryCode

 | 

Yes

 | 

String

 | 

International call prefix (**00**) and country/region code of **purePhoneNumber**.

 |

If the API fails to be called, the response body is as follows.

| 
Parameter

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- |
| 

resultCode

 | 

int

 | 

Error code. For details, see [HTTP Response Codes](#section15782984912).

 |
| 

resultDesc

 | 

String

 | 

Error description.

 |

#### Response Example

## Request Success

HTTP/1.1 200 OK
Content-Type: application/json

{
    "openId": "AQAxrBzThFv\*\*\*\*\*lv9tV\_4rMCc",
    "unionId": "AQAxrB1HNA\*\*\*\*\*n-IfWRSUVq2M7xU",
    // Mobile number bound to the HUAWEI ID, which is used for one-tap sign-in. (The returned data is in plaintext.)
    "phoneNumber": "0086191\*\*\*\*\*\*08",
    // Real-time validity of the mobile number bound to the HUAWEI ID. The mobile number is obtained through the one-tap sign-in function. Value **0** indicates that the validity needs to be further verified, and value **1** indicates that the mobile number can be directly used.
    "phoneNumberValid": 1,
    // Value excluding the international call prefix and country/region code, in plaintext format.
    "purePhoneNumber": "191\*\*\*\*\*\*08",
    "phoneCountryCode": "0086"
}

## Request Failure

HTTP/1.1 200 OK
Content-Type: application/json

{
    "resultCode": 60180008,
    "resultDesc": "user or phone number not exist"
}

#### Sample Code

The Java sample code is as follows. Before running it, [configure the sample code environment](../../common-description/document.md#section444143185314). (Place this sample code and the **CallUtils** utility class in the same directory. If not, manually add the corresponding **import** statement to the sample code.)

import com.alibaba.fastjson2.JSONObject;
import lombok.extern.slf4j.Slf4j;
import org.apache.http.client.methods.HttpPost;
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;

/\*\*
 \* Obtain the mobile number and OpenID/UnionID bound to a HUAWEI ID with one-tap sign-in.
 \*/
@Slf4j
public class GetQuickLoginMobilePhoneByCodeDemo {
    public static void main(String\[\] args) throws IOException {
        // URL of the API for obtaining the mobile number and OpenID/UnionID bound to a HUAWEI ID with one-tap sign-in.
        String url = "https://account-api.cloud.huawei.com/oauth2/v6/quickLogin/getPhoneNumber";
        // Replace it with the authorization code obtained in the one-tap sign-in scenario.
        String authorizationCode = "<Authorization Code>";
        // Replace it with the client ID used for obtaining the authorization code in the one-tap sign-in scenario.
        String clientId = "<Client ID>";
        // Replace it with the client secret corresponding to the client ID of your app.
        String clientSecret = "<Client Secret>";
        JSONObject result = getQuickLoginMobile(url, authorizationCode, clientId, clientSecret);
        // Parse the result to obtain openId.
        String openId = result.getString("openId");
        // Parse the result to obtain unionId.
        String unionId = result.getString("unionId");
        // Parse the result to obtain phoneNumber.
        String phoneNumber = result.getString("phoneNumber");
        // Parse the result to obtain phoneNumberValid.
        Integer phoneNumberValid = result.getInteger("phoneNumberValid");
        // Parse the result to obtain purePhoneNumber.
        String purePhoneNumber = result.getString("purePhoneNumber");
        // Parse the result to obtain phoneCountryCode.
        String phoneCountryCode = result.getString("phoneCountryCode");
    }

    private static JSONObject getQuickLoginMobile(
            String url, String authorizationCode, String clientId, String clientSecret) throws IOException {
        HttpPost httpPost = new HttpPost(url);
        Map<String, Object> reqBody = new HashMap<>();
        reqBody.put("code", authorizationCode);
        reqBody.put("clientId", clientId);
        reqBody.put("clientSecret", clientSecret);
        httpPost.setHeader("Content-Type", "application/json");
        httpPost.setEntity(CallUtils.wrapJsonEntity(reqBody));
        // For custom exception handling, use the CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>) API.
        return CallUtils.toJsonObject(CallUtils.remoteCallAccountApi(httpPost));
    }
}

#### HTTP Response Codes

| 
HTTP Response Code

 | 

Description

 | 

Solution

 |
| :-- | :-- | :-- |
| 

200

 | 

The API call is successful. The actual service processing result is indicated by **resultCode** in **Response Body**.

 | 

\-

 |
| 

403

 | 

No access permission.

 | 

Check the network environment configuration to see if the access is blocked by the caller's network security policy. If the error persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/) for assistance.

 |
| 

404

 | 

Service not found.

 | 

**Verify that the request URI is correct.**

 |
| 

405

 | 

Unsupported HTTP request method.

 | 

Ensure that the method for the HTTP request complies with the API specifications.

 |
| 

500

 | 

Internal service error.

 | 

[Submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/) for assistance.

 |
| 

502

 | 

Connection error. This typically occurs when network connectivity is unstable.

 | 

Try again later. If the problem persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
| 

503

 | 

System rate limiting triggered.

 | 

Rate limiting has been triggered by the system. Please retry later.

 |
| 

504

 | 

Connection timed out. This typically occurs when network connectivity is unstable.

 | 

Try again later. If the problem persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
| 

590

 | 

Internal service error.

 | 

[Submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/) for assistance.

 |

| 
Error Code

 | 

Description

 | 

Solution

 |
| :-- | :-- | :-- |
| 

60010002

 | 

Invalid parameter.

 | 

Check the input parameters according to the error description and the parameter description in [Request Body](#section118656231362).

 |
| 

60010012

 | 

The value of the **code** parameter is incorrect.

 | 

The value of the **code** parameter is incorrect. The possible cause is that the value of **code** is invalid or is tampered with.

 |
| 

60010013

 | 

The value of the **clientSecret** parameter is incorrect.

 | 

The value of the **clientSecret** parameter is incorrect. For details about the value, please refer to the **OAuth 2.0 client ID > Client Secret** field in [Viewing App Basic Information](https://developer.huawei.com/consumer/en/doc/app/agc-help-appinfo-0000001100014694).

 |
| 

60180003

 | 

The value of **client\_id** in **code** is different from that of the input parameter **client\_id**.

 | 

The value of **clientId** in **code** is different from that of the input parameter **clientId**. Ensure that the value of **client\_id** is the same as that specified in [Configuring the Client ID](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-client-id).

 |
| 

60180004

 | 

The authorization code has expired. Its validity period is 5 minutes.

 | 

Obtain a new authorization code.

 |
| 

60180005

 | 

The authorization code has been used.

 | 

The authorization code can be used only once. Obtain a new authorization code and try again.

 |
| 

60180006

 | 

**code** authorization canceled.

 | 

The user has canceled authorization. As a result, the authorization code becomes invalid. Obtain a new authorization code and try again.

 |
| 

60180007

 | 

The authorization code does not have the permission for HUAWEI ID one-tap sign-in.

 | 

Check the following causes:

-   Your app has not requested the one-tap HUAWEI ID sign-in scope before calling the corresponding capability. For details, please refer to [Requesting Scopes](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-config-permissions).
-   The authorization code parameter is not obtained via **QuickLoginButtonComponent**. To address this, refer to the instructions on [showing the screen for one-tap sign-in with a HUAWEI ID and obtaining an authorization code](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login#li8130114016451).

 |
| 

60180008

 | 

No mobile number bound.

 | 

Check whether a mobile number is bound to the user's HUAWEI ID. If not, show the sign-in screen that contains other sign-in options.

 |
| 

60180009

 | 

The mobile number cannot be obtained.

 | 

-   The one-tap HUAWEI ID sign-in function is available only to users in the Chinese mainland.
-   When your app server requests the mobile number bound to a HUAWEI ID, make sure it is deployed in the Chinese mainland.

 |
| 

60010001

 | 

Internal system error.

 | 

Try again later. If the problem persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
