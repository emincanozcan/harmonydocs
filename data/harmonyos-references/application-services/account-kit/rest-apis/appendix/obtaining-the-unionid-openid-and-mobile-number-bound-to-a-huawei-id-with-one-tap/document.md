# Obtaining the UnionID/OpenID and Mobile Number Bound to a HUAWEI ID with One-Tap Sign-In (Not Recommended)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/38nikVXgS--jwtXPZp9Reg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062502Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=577D20C83243227F4D9EB4CD8202DE234C4D19E9C227CC5EC592AADE66A2F4D7)

To ensure secure network access, use the TLS 1.2 protocol and the specified cipher suites. If your app server accesses Account Kit using TLS 1.0, TLS 1.1, or unsupported cipher suites, the connection may fail.

For details about TLS 1.2 and the specified cipher suites, see [TLS Protocol and Cipher Suites](../../common-description/document.md#section1329115361128).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/fzA_cIlSTHGYU9tvsTCSxw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062502Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F485DE391B13E502FE0615C7A19559A848B03BF53562E4BEE662DBDF2CEED0FA)

To optimize your development experience, Account Kit recommends you use the new API of [Obtaining the UnionID/OpenID and Mobile Number Bound to a HUAWEI ID with One-Tap Sign-In](../../obtaining-user-information/obtaining-the-unionid-openid-and-mobile-number-bound-to-a-huawei-id-with-one-tap/document.md) to develop your app server. This can reduce the number of calls to the API for [Obtaining a User-Level Credential](../../api-call-credentials/obtaining-a-user-level-credential/document.md), simplify the integration, and shorten the overall latency.

#### Function

This API is called by your app server from the Account Kit server to obtain the UnionID, OpenID, mobile number bound to the HUAWEI ID in the one-tap HUAWEI ID sign-in scenario ([Signing In with HUAWEI ID Through Just One Tap (Obtaining the Mobile Number, UnionID, and OpenID)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login)). This service is available exclusively to users in the Chinese mainland.

#### Scenario

Your app has obtained an access token using the authorization code, and needs to obtain the UnionID, OpenID, mobile number bound to the HUAWEI ID, and other related information.

#### Restrictions

-   Ensure that the network on the caller side is normal.
-   The one-tap HUAWEI ID sign-in function is available exclusively to users in the Chinese mainland. When your app server retrieves the mobile number bound to a HUAWEI ID, the server must be deployed in the Chinese mainland.
-   To use the one-tap HUAWEI ID sign-in function, your app first needs to request the **quickLoginMobilePhone** scope. For details, please refer to [Prerequisites](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login#section95093591227).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/h9eut9rvSou7sB7dBpnvqQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062502Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F172F06D7F251A1837650C02C7B4063D4967166EA36DCFDDB487FCCBC436D7DB)

If the app has not requested the **quickLoginMobilePhone** scope (scope for one-tap HUAWEI ID sign-in) or does not carry the **quickLoginMobilePhone** scope when requesting the authorization code, the response will not contain the mobile number bound to the HUAWEI ID.

#### Prototype

<table><tbody><tr><th class="firstcol" id="mcps1.3.6.2.1.3.1.1" valign="top" width="18.740000000000002%"><p><strong>Protocol</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>HTTPS POST</p></td></tr><tr><th class="firstcol" id="mcps1.3.6.2.1.3.2.1" valign="top" width="18.740000000000002%"><p><strong>Direction</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>Developer server -&gt; Account Kit server</p></td></tr><tr><th class="firstcol" id="mcps1.3.6.2.1.3.3.1" valign="top" width="18.740000000000002%"><p><strong>API URL</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>https://account.cloud.huawei.com/rest.php?nsp_svc=GOpen.User.getInfo</p></td></tr><tr><th class="firstcol" id="mcps1.3.6.2.1.3.4.1" valign="top" width="18.740000000000002%"><p><strong>Data Format</strong></p></th><td class="cellrowborder" valign="top" width="81.26%"><p>Request: Content-Type: application/x-www-form-urlencoded</p><p>Response: Content-Type: application/json;charset=utf-8</p></td></tr></tbody></table>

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

Content type. The value is **application/x-www-form-urlencoded**.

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

access\_token

 | 

Yes

 | 

String

 | 

Access token obtained through the API for [Obtaining a User-Level Credential](../../api-call-credentials/obtaining-a-user-level-credential/document.md). The authorization code used to obtain an access token must contain the **quickLoginMobilePhone** scope.

 |

#### Request Example

Send a POST request. Example:

POST /rest.php?nsp\_svc=GOpen.User.getInfo HTTP/1.1
Host: account.cloud.huawei.com
Content-Type: application/x-www-form-urlencoded

access\_token=_<Access Token>_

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

Content type. The value is **application/json;charset=utf-8**.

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

openID

 | 

Yes

 | 

String

 | 

OpenID of a user. For details about the format requirements, please refer to [Formats of OpenID and UnionID](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-faq-9).

 |
| 

unionID

 | 

Yes

 | 

String

 | 

UnionID of a user. For details about the format requirements, please refer to [Formats of OpenID and UnionID](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-faq-9).

 |
| 

loginMobileNumber

 | 

No

 | 

String

 | 

Mobile number bound to a HUAWEI ID, which is used for one-tap sign-in. For details, please refer to [Signing In with HUAWEI ID Through Just One Tap (Obtaining the Mobile Number, UnionID, and OpenID)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-phone-unionid-login).

**loginMobileNumber** is not returned in the following scenarios:

-   The user has not bound a mobile number.
-   The app does not have the **quickLoginMobilePhone** scope.
-   The **quickLoginMobilePhone** scope is not passed in the request to obtain an authorization code.
-   The app server is deployed outside the Chinese mainland.

 |
| 

loginMobileValid

 | 

No

 | 

int

 | 

Indicates whether the validity of a mobile number, which is bound to a HUAWEI ID, obtained through one-tap sign-in has been verified.

If **loginMobileNumber** is not returned, this parameter is not returned.

If the value of **verifyPhoneNumber** passed in [LoginPanelParams](../../../arkts-components/logincomponentmanager-huawei-id-sign-in-component-management/document.md#section29582063177) during one-tap sign-in is **true**, Huawei verifies the mobile number. You can ignore this parameter.

If the passed value of **verifyPhoneNumber** is **false**, determine the processing based on the following status value:

-   **0**: Indicates that it cannot be proved that the user has ever been reached through the mobile number in the past 90 days and mobile number verification is required.
-   **1**: Indicates that it can be proved that the user has ever been reached through the mobile number in the past 90 days and mobile number verification is not required.

 |
| 

purePhoneNumber

 | 

No

 | 

String

 | 

Mobile number without a country/region code. The value is derived from **loginMobileNumber** by removing the international call prefix and country/region code.

If **loginMobileNumber** is not returned, this parameter is not returned.

 |
| 

phoneCountryCode

 | 

No

 | 

String

 | 

International call prefix (**00**) and country/region code of **purePhoneNumber**.

If **loginMobileNumber** is not returned, this parameter is not returned.

 |
| 

warning

 | 

No

 | 

String

 | 

If the app server is deployed outside the Chinese mainland, this field will be returned instead of the mobile number bound to the HUAWEI ID.

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/-qqZkFIoTGGDXF6pz5n_VA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062502Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=29CAE460256EEE6EBCD2C3339AD65DCCAEFF2DD646809EAEE549D706C43DC637)

Unless otherwise specified, the mobile number returned by the Account Kit server is in the following format:

-   If the HUAWEI ID is registered in the Chinese mainland and bound to a Chinese mainland mobile number, the mobile number is returned without the international call prefix and country/region code, for example, **11136000008**.
-   In other cases, the format shall follow: international call prefix (fixed as **00**) + country/region code + mobile number, for example, **0085261234567** (Hong Kong, China) and **0079871234560** (Russia).

If the API fails to be called, the response body is as follows.

| 
Parameter

 | 

Location

 | 

Type

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

NSP\_STATUS

 | 

header

 | 

String

 | 

Error code. For details, see [HTTP Response Codes](#section15782984912).

 |
| 

error

 | 

body

 | 

String

 | 

Error description.

 |

#### Response Example

## Request Success

HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8

{
    "openID": "MDFAMTAxMDA1MTg1QGFlMzM0OWIyOGY0\*\*\*\*\*MDRiaNTI5ODAxYTA3MDh\*\*\*\*\*A4ZTZmNTA2ZTE4ZT\*\*\*\*\*lmNGVmN2E1ZjY1OTg4NWRiaN2QxMzQy\*\*\*\*\*TU0YWQ3",
    "unionID": "MDF9pBd6xxxxA8iaG4ZNPTw\*\*\*\*\*3fyXzG9WgUcmY8XibBvQ",
    // Mobile number bound to the HUAWEI ID, which is used for one-tap sign-in. (The returned data is in plaintext.)
    "loginMobileNumber": "191\*\*\*\*\*\*08",
    // Real-time validity of the mobile number bound to the HUAWEI ID. The mobile number is obtained through the one-tap sign-in function. Value 0 indicates that the validity needs to be further verified, and value 1 indicates that the mobile number can be directly used.
    "loginMobileValid": 1,
    // Mobile number excluding the international call prefix and country/region code, in plaintext format.
    "purePhoneNumber": "191\*\*\*\*\*\*08",
    "phoneCountryCode": "0086"
}

## Request Failure

HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
NSP\_STATUS: 6

{
    "error": "session timeout"
}

## Requesting from Servers Outside the Chinese Mainland

HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8

{
    "openID": "MDFAMTAxMDA1MTg1QGFlMzM0OWIyOGY0\*\*\*\*\*MDRiaNTI5ODAxYTA3MDh\*\*\*\*\*A4ZTZmNTA2ZTE4ZT\*\*\*\*\*lmNGVmN2E1ZjY1OTg4NWRiaN2QxMzQy\*\*\*\*\*TU0YWQ3",
    "warning": "xxx site doesn't support quick login, see the guide for details"
}

#### Sample Code

The Java sample code is as follows. Before running it, [configure the sample code environment](../../common-description/document.md#section444143185314). (Place this sample code and the **CallUtils** utility class in the same directory. If not, manually add the corresponding **import** statement to the sample code.)

import com.alibaba.fastjson2.JSONObject;
import lombok.extern.slf4j.Slf4j;
import org.apache.http.NameValuePair;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.message.BasicNameValuePair;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

/\*\*
 \* Obtain the UnionID/OpenID and mobile number bound to a HUAWEI ID with one-tap sign-in.
 \*/
@Slf4j
public class GetMobileByQuickLoginDemo {
    public static void main(String\[\] args) throws IOException {
        // URL of the API for obtaining the UnionID/OpenID and mobile number bound to a HUAWEI ID with one-tap sign-in.
        String url = "https://account.cloud.huawei.com/rest.php?nsp\_svc=GOpen.User.getInfo";
        // Replace it with the user-level access token you obtained.
        String accessToken = "_<Access Token>_";
        JSONObject result = getQuickLoginMobile(url, accessToken);
        // Parse the result to obtain openID.
        String openID = result.getString("openID");
        // Parse the result to obtain unionID.
        String unionID = result.getString("unionID");
        // Parse the result to obtain loginMobileNumber.
        String loginMobileNumber = result.getString("loginMobileNumber");
        // Parse the result to obtain loginMobileValid.
        Integer loginMobileValid = result.getInteger("loginMobileValid");
        // Parse the result to obtain purePhoneNumber.
        String purePhoneNumber = result.getString("purePhoneNumber");
        // Parse the result to obtain phoneCountryCode.
        String phoneCountryCode = result.getString("phoneCountryCode");
        // Parse the result to obtain warning.
        String warning = result.getString("warning");
    }

    private static JSONObject getQuickLoginMobile(String url, String accessToken) throws IOException {
        HttpPost httpPost = new HttpPost(url);
        List<NameValuePair> request = new ArrayList<>();
        request.add(new BasicNameValuePair("access\_token", accessToken));
        httpPost.setHeader("Content-Type", "application/x-www-form-urlencoded");
        httpPost.setEntity(new UrlEncodedFormEntity(request));
        // For custom exception handling, use the CallUtils#remoteCall(HttpUriRequest, BiFunction<CloseableHttpResponse,String,E>) API.
        return CallUtils.toJsonObject(CallUtils.remoteCall(httpPost));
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

The current API call is successful. (A successful API call does not mean successful service processing. For example, if the **NSP\_STATUS** field is returned in the response header, it indicates an error occurred during service processing, and you need to identify the root cause of the error.)

 | 

\-

 |
| 

400

 | 

Incorrect parameter.

 | 

Check whether the request parameters comply with the specifications.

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

Verify that the request URI is correct.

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/TQ6rNa5USzSgGSmv1Q4AYQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062502Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7713EBB321B1247D547FCD90A8E68ED568A5A229E285B3BC74B59638E6C24782)

The **NSP\_STATUS** parameter in **Response Header** will not be returned after being successfully processed.

| 
NSP\_STATUS

 | 

Description

 | 

Solution

 |
| :-- | :-- | :-- |
| 

6

 | 

Session invalidation (**session timeout**).

Possible causes:

-   The access token is invalid or has expired.
-   The access token format is incorrect.
-   Other internal causes.

 | 

-   Check whether the passed parameters are correct. If yes, try to obtain a new access token.
-   If the access token has not been URL-encoded, refer to the [sample code](../../obtaining-user-information/obtaining-user-information-avatar-and-nickname/document.md#section1888515151299) for instructions on how to assemble the parameters.
-   Rectify the error based on the returned error description. If the error persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
| 

403

 | 

No access permission.

 | 

Go to AppGallery Connect to request scopes for your app. For details, please refer to [Requesting Scopes](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/account-config-permissions).

 |
| 

500

 | 

Internal API error.

 | 

Rectify the error based on the returned error description. If the error persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
| 

503

 | 

System rate limiting triggered.

 | 

Try again later.

 |
| 

70001402

 | 

System authentication error.

 | 

The authentication system is abnormal. If the problem persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
| 

70020002

 | 

Internal network error.

 | 

The internal network is abnormal. If the problem persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
| 

70001401

 | 

Internal system error.

 | 

Rectify the error based on the returned error description. If the error persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/).

 |
