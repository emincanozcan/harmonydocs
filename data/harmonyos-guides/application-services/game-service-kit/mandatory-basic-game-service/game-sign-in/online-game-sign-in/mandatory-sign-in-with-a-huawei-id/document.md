# (Mandatory) Sign-in with a HUAWEI ID

After a game integrates HUAWEI ID sign-in, Huawei's platform assigns a player's **playerId**/**openId** in the HarmonyOS 4-and-earlier version of the game to their **gamePlayerId** in the HarmonyOS 5.0-and-later version, enabling interoperability for account assets (such as the character, server, and game progress information) between the two versions. This will not cause any changes to the HUAWEI IDs, your server, or database.

For users signing in with their HUAWEI IDs, the basic game service provides identity verification and anti-addiction for minors, and IAP Kit provides HUAWEI ID payment compliance control (for example, payment limits for minors).

#### Integration Policy

A game must integrate HUAWEI ID sign-in.

#### Preparations

## Creating a Game

To release a game on AppGallery, you need to create a game app in AppGallery Connect. For details, please refer to [Creating a HarmonyOS App](https://developer.huawei.com/consumer/en/doc/app/agc-help-create-app-0000002247955506). Relevant parameters need to be set as follows:

-   **App type**: Select **HarmonyOS app**.
-   **Level-1 app category**: Select **Game**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ceX5qy8ZSE2xV0engEl_cw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=61EBBABE1E4A58D903BD0B9D867FD4D6DF29741943C6909163983EFE915B8CFF)

It is recommended that the name of the game package for official release not contain words such as **test** and **dev**.

## Applying for Identity Verification by the National Press and Publication Administration

According to the _Notice by the National Press and Publication Administration of Further Imposing Strict Administrative Measures to Prevent Minors from Becoming Addicted to Online Games_, all game publishing and operating enterprises were required to complete interconnection with the [online game anti-addiction identity verification system](https://wlc.nppa.gov.cn/fcm_company/index.html#/login?redirect=/) before June 1, 2021, with **bizID** (game record filing identification code) obtained. A game's **bizID** needs to be configured in AppGallery Connect for Huawei to connect to the National Press and Publication Administration's identity verification system and enable mandatory identity verification. No additional development is required from developers.

## Generating a Signing Certificate

The signature information, including the digital certificate and profile, can ensure the integrity of your game.

-   Debugging phase: [Sign your app manually](../../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233), [request a debug certificate](https://developer.huawei.com/consumer/en/doc/app/agc-help-debug-cert-0000002283256797), and [request a debug profile](https://developer.huawei.com/consumer/en/doc/app/agc-help-debug-profile-0000002248181278).
-   Release phase: [Sign your app manually](../../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233), [request a release certificate](https://developer.huawei.com/consumer/en/doc/app/agc-help-release-cert-0000002283336729), and [request a release profile](https://developer.huawei.com/consumer/en/doc/app/agc-help-release-profile-0000002248341090).

## Configuring a Signing Certificate Fingerprint

AppGallery Connect automatically generates a public key for the certificate and calculates the SHA-256 fingerprint. You need to obtain and configure the SHA-256 fingerprint in AppGallery Connect. Each game can have a maximum of four signing certificate fingerprints. For details, please refer to [Configuring a Public Key Fingerprint](https://developer.huawei.com/consumer/en/doc/app/agc-help-cert-fingerprint-0000002278002933).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/4eFzgnUYQ5OPM6940W4-yA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6162595113B94ABF308CF741E9D944BF198384CC1A4698DAA8FC5DEBE20A596E)

Add the fingerprint of the debug certificate in the debugging phase and add the fingerprint of the release certificate in the release phase.

## Configuring the App ID and Client ID

1.  Sign in to [AppGallery Connect](https://developer.huawei.com/consumer/en/service/josp/agc/index.html), choose **Development and services**, select your project and game, and obtain the app ID and client ID under **App information**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/mvJrbNPwQzqGNnUBmC66jA/en-us_image_0000002517704709.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1EB2E59761F896522170E47BEA404ED324C5D66CD01AECCE25A5765350E46CED)
    
2.  In the **module.json5** file of the **entry** module in the project, add **metadata**, configure **client\_id** and **app\_id** in **metadata**, and add **requestPermissions** to configure the network permission. The sample code is as follows:
    
    "module": {
      "name": "entry",
      "type": "xxx",
      "description": "xxxx",
      "mainElement": "xxxx",
      "deviceTypes": \[\],
      "pages": "xxxx",
      "abilities": \[\],
      "metadata": \[ // Configure the following information:
        {
          "name": "client\_id",
          "value": "xxxxxx" // Set it to the client ID obtained in the preceding step.
        },
        {
          "name": "app\_id",
          "value": "xxxxxx" // Set it to the app ID obtained in the preceding step.
        }
      \],
      "requestPermissions": \[ // Configure the network permission.
        {
          "name": "ohos.permission.INTERNET"
        }
      \]
    }
    

## Configuring the App ID Mapping

To implement in-game asset interoperability between the HarmonyOS 5.0-and-later and HarmonyOS 4-and-earlier versions of a game, the HarmonyOS 5.0-and-later version must find the corresponding HarmonyOS 4-and-earlier version and the user's ID in it upon user sign-in. This requires you to configure the app ID mapping between the two versions as well as the user account ID type (**playerId** or **openId**) used in the HarmonyOS 4-and-earlier version when releasing the game.

1.  Sign in to [AppGallery Connect](https://developer.huawei.com/consumer/en/service/josp/agc/index.html), choose **Development and services**, select your project and game, choose **Build** > **Game Service** from the navigation pane on the left, and click **New Configuration**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/haLQESh3QvmEC-AE8E8uwQ/en-us_image_0000002523641337.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=11B2EFB408B0E5A406915391B2CFD8CEE0BA42D78D57355541B56A4C602094FB)
    
2.  In the **Adding configuration information** dialog box, set the parameters and click **Next step**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/AFwY1oSlTBGM8K7j7gU5CQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2886293EC00149F415C9C0E938868FF14BD21D03E875868140E92E96EE52E05)
    
    Ensure that the mapping between the game (in HAP format) and the game (in APK format) is correctly configured. If you select a game of an incorrect type, a dialog box will be displayed, prompting you to reselect a correct game.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/5qdtU_KKTiil-58xDSgGWA/en-us_image_0000002517744781.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=164EB90D16A5292754EB05D3E01DA487E6A5719A7E9FC1F6DBD1749289D82008)
    
    | 
    Parameter
    
     | 
    
    Description
    
     |
    | :-- | :-- |
    | 
    
    HarmonyOS 5.0 and above game
    
     | 
    
    Select the game (in HAP format) to be released.
    
     |
    | 
    
    HarmonyOS 4 and below game
    
     | 
    
    Select the corresponding game (in APK format) that has been released or is to be released.
    
    If none is available, create a draft game (in APK format) first.
    
     |
    
3.  In the displayed dialog box, set the parameters and click **Next step**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/-hkUFetsTF2AiV9Brz-yew/en-us_image_0000002517744809.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=245A69F575D823F29B2977CB4D87AD2F55103174AAA707CE9A5D94A325D16333)
    
    | 
    Parameter
    
     | 
    
    Description
    
     |
    | :-- | :-- |
    | 
    
    Type of the player ID that supports data inheritance
    
     | 
    
    Select the player ID type in the game version for HarmonyOS 4 and earlier.
    
    -   **playerId**: Select **playerId** if the game version for HarmonyOS 4 and earlier uses **playerId** as the player ID. Then, **gamePlayerId** in the game version for HarmonyOS 5.0 and later equals **playerId**.
    -   **openId**: Select **openId** in any of following scenarios:
        -   Scenario 1: The game version for HarmonyOS 4 and earlier uses **openId** as the player ID.
        -   Scenario 2: The game version for HarmonyOS 4 and earlier uses **unionId** as the player ID. In this case, select **UnionId is used** and obtain **unionId** through **gamePlayerId** (**openId**) using the API for [converting an ID](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-convertid). If no player record is found based on the **unionId**, the current player is a new user of the game version for HarmonyOS 5.0 and later.
        -   Scenario 3: The game is in the transition period of replacing **playerId** with **openId**. As a result, **both playerId and openId are used** in the game version for HarmonyOS 4 and earlier. For example, player A uses **openId** while player B uses **playerId**. In this case, if no player record can be found by a **gamePlayerId**, you can use the API for [converting an ID](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-convertid) to convert the **gamePlayerId** (**openId**) to a **playerId**. If a player can be found by the **playerId**, this player is an existing player who uses **playerId** as the player ID. If still no player record can be found, the current player is a new user of the game version for HarmonyOS 5.0 and later.
        -   Scenario 4: The game version for HarmonyOS 4 and earlier has not been released.
    
     |
    | 
    
    To achieve data inheritance for games on HarmonyOS 4 and below that utilize unionId, conversion processing is required.
    
     | 
    
    If the game version for HarmonyOS 4 and earlier uses **unionId** as the player ID, select **UnionId is used**.
    
     |
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/7_8W_lhiR-eWFk23e6D7JA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5D7544BB8F59ABE047D24CE620E4B13A1939C4A2F59AA4EF8E31116A559B9B4E)
    
    Player IDs are case sensitive. For example, "gamePlayerId=xxx" and "gamePlayerId=XXX" indicate two different players.
    
4.  (Optional) Enter the callback address of your server. The callback address must support HTTPS and have a valid commercial certificate. Click **OK** to submit the app ID mapping for approval.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/Z9nIgwgoS2mGY6pLRqgSgQ/en-us_image_0000002485544930.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F2324BE75B3188502AD6C5D29EE1E1C8EB3AA40504A8673BD0B8FF71D890A6C4)
    
    If a user deletes their HUAWEI ID, the Huawei game server will send an event notification to your server, instructing your game to clear the account data.
    
5.  Any exceptions will be indicated in red text in the dialog box shown below. You are advised to click **Cancel** and reconfigure the app ID mapping. If you ignore the exceptions and click **OK** to continue submitting, your app ID mapping configuration may be rejected.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/zd3ZcA9xRoetv3wkk_HNgg/en-us_image_0000002517704891.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=36CBC4ED0A0708476DF39E9458A674536518539D8EE41AE5AAB308714E7FE517)
    
6.  After you submit your request, it will take 1–3 working days for Huawei staff to complete the review. If you want to reconfigure the app ID mapping after it has taken effect, submit a request for deleting the mapping first.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/nQI-xKrJRkyGi34pzqjldg/en-us_image_0000002517704943.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CD3EF0FDB4FF93D7D213A70785281B2C711DF01EBED269BC00F371AF76DF2218)
    
    The review result of the app ID mapping configuration or deletion request will be sent to you through the interaction center or email.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/TkIudoIhSZyHf3LJN9D6Sw/en-us_image_0000002517744951.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=41FD1B9C9DF978066A17ABA2FEEE86CF0385D6FF953503F58D67D3A60D63F41E)
    

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/kwTJyNWCTfen4h-S2CWnPA/en-us_image_0000002517705085.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=79D0FA93B06780B052E6DE63CD2A659E66D2BC4244B7B69D32A8566BAA3CE744)

1.  The player starts the game.
2.  The game calls the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section225333655719) API to initialize Game Service Kit. After the initialization, the Huawei privacy agreement pop-up is displayed. Once the player accepts the terms, the process continues.
3.  The game calls the [on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section1097616266227) API to register an event listener. If a [PlayerChangedEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section57008633419) event is detected, the game clears the local cache and then calls the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API again with **showLoginDialog** set to **true** to restart the multi-provider sign-in panel.
4.  The game calls the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/OpwPH94KSHmhkKliCPp6uw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0A3C8F9A593F01902265F9719E79651391E3E350DA2B2BE1C7A283F46F5E909F)
    
    You are advised to use session caching to store the sign-in status so that the game does not need to call the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API for the player's next sign-in. However, the [verifyLocalPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section15119154416715) API still needs to be called.
    
5.  The game displays the multi-provider sign-in panel to the player.
6.  The player chooses to sign in with their HUAWEI ID.
7.  The game displays a welcome banner on the top of the screen. Game Service Kit returns the information to the game, including **accountName** (or **hw\_account** if HUAWEI ID sign-in is used), **accountIdentifier** (or **hw\_account** if HUAWEI ID sign-in is used), and **gamePlayerId**.
8.  **\[Asynchronous process\]** Verify player information. You are advised to verify player information on the server. If the game does not have a server, skip the step.
    1.  The game calls the [createLoginWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section7843123616411) API to obtain an authorization code for server-side verification.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/q-YN6F9QTi2G-WBDvITyMg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=85242EAAB911D23A381DF1A8DE3C33FC7406862F372A62F18FAE641ACD98248A)
        
        The authorization code is valid only for 5 minutes and can be used only once.
        
    2.  The game uploads information such as the authorization code and **gamePlayerId** to your server.
    3.  Your server uses the authorization code to request the API for [obtaining a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token) to obtain an access token.
    4.  Your server uses the access token to request the API for [obtaining the player ID](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-getplayerinfo) to obtain **gamePlayerId**.
    5.  Your server verifies the consistency between **gamePlayerId** obtained from the Huawei game server and **gamePlayerId** obtained from the client. If the verification fails, the player will be forced to exit the game even if they have passed the compliance verification.
9.  The game calls the [verifyLocalPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section15119154416715) API to verify the identity verification status and minor anti-addiction information of the HUAWEI ID signed in on the current device. After the verification is successful, the player enters the game. If the verification fails, the game processes it based on the returned [error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-error-code).
10.  If the player creates a role in the game, it is recommended that the game call the [savePlayerRole](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section201561659105917) API to report the role information.
     
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/caFSQIXVSpOQKnOcF2_DaQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D15DE90ED78B12476E42C816BF1392BE7EB2A9BAE0F5036AD5B7D17B2EFE0D71)
     
     If the game has no server regions or has only one server region, you are advised to allow players to enter the game directly without tapping the game entering button or selecting a server region.
     

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer).

| 
API Name

 | 

Description

 |
| :-- | :-- |
| 

[init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section225333655719)(context: common.UIAbilityContext, callback: AsyncCallback<void>): void

 | 

Initializes Game Service Kit using the default context. This API returns the result through a callback.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section1097616266227)(type: 'playerChanged', callback: Callback<PlayerChangedResult>): void

 | 

Monitors player change events. This API returns the player changes through a callback.

 |
| 

[unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136)(context: common.UIAbilityContext, loginParam: UnionLoginParam): Promise<UnionLoginResult>

 | 

Enables sign-in with a HUAWEI ID or an official game account. This API returns the result through a promise.

 |
| 

[verifyLocalPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section15119154416715)(context: common.UIAbilityContext, thirdUserInfo: ThirdUserInfo): Promise<void>

 | 

Verifies compliance, including the identity verification status and anti-addiction information of the HUAWEI ID signed in on the current device. This API returns the result through a promise.

 |
| 

[savePlayerRole](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section201561659105917)(context: common.UIAbilityContext, request: GSKPlayerRole): Promise<void>

 | 

Saves the role information to the Huawei game server using the default context. This API returns the result through a promise.

 |

#### Development Procedure

## API Call Process

The API call process for integrating HUAWEI ID sign-in is as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/_i0UTgALTRmIcNuR_KLnzw/en-us_image_0000002517745277.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC680163AB3AFB446ADFB126EFE513A3C62799F6F3C38F05747E0FD791A087BC)

## Importing Modules

Import the Account Kit module, Game Service Kit module, and related common modules.

import { authentication } from '@kit.AccountKit';
import { gamePlayer } from '@kit.GameServiceKit';
import { common } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { Callback, BusinessError } from '@kit.BasicServicesKit';
import { window } from '@kit.ArkUI';
import { util } from '@kit.ArkTS';

## Performing Initialization

Call the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section225333655719) API to initialize Game Service Kit.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/w2sKS-_kSniTj7qbh0lX1g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E3D419B0883C1D330FFA2C9AB53FE0A58B8988F8E60AA84BD734E4109806D3F9)

-   The class calling this API must strictly inherit from **UIAbility**, and the optimal time to obtain the context is after the game UI has been successfully loaded in the **onWindowStageCreate** lifecycle method.
-   Your game can call other APIs only after successfully calling the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section225333655719) API. Otherwise, your game release request will be rejected.

onWindowStageCreate(windowStage: window.WindowStage) {
  windowStage.loadContent("pages/index", (err, data) => {
    try {
      gamePlayer.init(this.context,()=>{
        hilog.info(0x0000, 'testTag', \`Succeeded in initializing.\`);
      });
    } catch (error) {
      let err = error as BusinessError;
      hilog.error(0x0000, 'testTag', \`Failed to init. Code: ${err.code}, message: ${err.message}\`);
    }
  });
}

After the initialization, the Huawei privacy agreement pop-up is displayed. After the player signs the agreement, the process continues.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/MHXkw67MT4SIcCRPHOHhzQ/en-us_image_0000002517745319.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=81DEE09ED4F89E62E72318D99FF3DC742C4746207327AD7B5FABDEBEEFC95C41 "Click to enlarge")

Once the player signs the privacy agreement, the privacy agreement pop-up will not be displayed again for games they sign in with that HUAWEI ID.

## Registering an Event Listener

Call the [on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section1097616266227) API to register the [PlayerChangedEvent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section57008633419) event listener to detect account changes during gameplay in a timely manner.

private onPlayerChangedEventCallback(result: gamePlayer.PlayerChangedResult) {
  if (result.event === gamePlayer.PlayerChangedEvent.SWITCH\_GAME\_ACCOUNT) {
     // ...
    // The game account has been switched. After the local cache is cleared, call the **unionLogin** API again.
  }
}
// ...
// Call the **on** API to register the **playerChanged** event listener.
try {
  gamePlayer.on('playerChanged', this.onPlayerChangedEventCallback);
  hilog.info(0x0000, 'testTag', \`Succeeded in registering.\`);
} catch (error) {
  let err = error as BusinessError;
  hilog.error(0x0000, 'testTag', \`Failed to register. Code: ${err.code}, message: ${err.message}\`);
}

Currently, account changes can be detected in the following scenarios:

| 
Scenario

 | 

Measures to Be Taken

 |
| :-- | :-- |
| 

Scenario 1:

The player taps **Manage** > **Switch users** or **Manage** > **X** on the welcome banner.

For details, please refer to [Managing Game Accounts on Welcome Banner](#en-us_topic_0000002385861065_section03151161013).

 | 

If an account change is detected, the game should clear the local cache (session or other user cache) and then call the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API (with **showLoginDialog** set to **true**) to display the multi-provider sign-in panel.

 |
| 

Scenario 2:

After a user switches to a HUAWEI ID on the device, the game restarts and calls the **verifyLocalPlayer** API without calling the **unionLogin** API. In this case, the **verifyLocalPlayer** API returns error code [1002000015](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-error-code#section1955824812307) and triggers the **on** callback.

 |

## Displaying the Multi-Provider Sign-in Panel

Call the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API to display the multi-provider sign-in panel.

let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
let thirdAccountInfo1: gamePlayer.ThirdAccountInfo = {
  'accountName': 'testName1', // Display name of the official game account on the multi-provider sign-in panel. You are advised to pass a specific name such as "Sign in with xx account" or "Sign in with xx pass" (for example, "Sign in with Let's play account"), rather than using ambiguous names like "Sign in with official account". If the game has multiple language versions, you need to determine the current language and provide the corresponding account name.
  'accountIcon': $r('app.media.icon'), // Icon resource information of the official game account. The total icon size cannot exceed 35 KB.
  'accountIdentifier': 'testIdentifier1', // Unique identifier of the current account. It is used to identify the account and determine the account selected by the player during sign-in result processing.
  'isOnTop': true // Whether the current account is pinned to the top. Only the first account with **isOnTop** set to **true** will be pinned to the top.
};
let request: gamePlayer.UnionLoginParam = {
  showLoginDialog: false, // Indicates whether to display the multi-provider sign-in panel. The value **true** indicates that the panel will be forcibly displayed. The value **false** indicates that the player's last sign-in method will be used and the panel will not be displayed. However, the panel will always be displayed for first-time sign-ins or after a reinstallation.
  thirdAccountInfos: \[ 
    thirdAccountInfo1 // If the game does not have an official package or official account system, pass an empty array.
  \]
};
try {
  gamePlayer.unionLogin(context, request).then((result: gamePlayer.UnionLoginResult) => {
    hilog.info(0x0000, 'testTag', \`Succeeded in logging in: ${result?.accountName}\`);
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'testTag', \`Failed to login. Code: ${error.code}, message: ${error.message}\`);
  });
} catch (error) {
  let err = error as BusinessError;
  hilog.error(0x0000, 'testTag', \`Failed to login. Code: ${err.code}, message: ${err.message}\`);
}

The multi-provider sign-in panel uses a unified official style and does not support customization.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/ibZgGuDKTpyhYJlSRnA1Fg/en-us_image_0000002491561652.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1558A55467CA7AF260292806DBF39BAA35297BD12EFBDC7832386C75A7E03DFF "Click to enlarge")

After the player completes sign-in, a welcome banner is displayed on the top of the screen. Information, including **accountName** (or **hw\_account** if HUAWEI ID sign-in is used), **accountIdentifier** (or **hw\_account** if HUAWEI ID sign-in is used), and **gamePlayerId**, is returned to the game.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/B-1MEcVeT6q-um7yRuyu7A/en-us_image_0000002485705520.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8A1C2B58EBF00D12E1B2D5F4C5CA7891D397180AD39D883DBC68C4588C5ED7A2 "Click to enlarge")

The value of obtained **gamePlayerId** (on HarmonyOS 5.0 and later) is the same as that of **openId**/**playerId** (on HarmonyOS 4 and earlier). You can use **gamePlayerId** to implement account asset interoperability between the HarmonyOS 4-and-earlier version and HarmonyOS 5.0-and-later version of the game.

If a player record is found on your server by **gamePlayerId**, the player is an existing user. If no player record is found, the player is a new user. You can create a game ID for the player in the game version for HarmonyOS 5.0 and later.

## \[Asynchronous Operation\] Verifying Player Information

The **gamePlayerId** returned by the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API is at risk of being tampered with. You are advised to verify player information on your server. To be specific, compare **gamePlayerId** obtained from your server to **gamePlayerId** returned by the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API to ensure player information consistency. If no server is available, you do not need to verify the consistency.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/LAUBR7OHQg2JNYSsIXb1vw/en-us_image_0000002517745439.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0DDE73B3D66C9F4ACBB5D5707317663E9ED423E89C2AA2CC33CF33A2AAAAEC55)

1.  Call the [createLoginWithHuaweiIDRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section7843123616411) API to create an authentication request and set parameters.
    
    // Create an authentication request and set parameters.
    let loginRequest = new authentication.HuaweiIDProvider().createLoginWithHuaweiIDRequest();
    loginRequest.state = util.generateRandomUUID();
    
    Call the [executeRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section164113311433) method of the [AuthenticationController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-authentication#section620452019185) object to execute the authentication request, and then process the authentication result in the callback to obtain an authorization code.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/J05gcspCROyTBmNPQ4XRNg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C070843EE4D62B55D550FA6E5727965A235B42A1CF596732F06E7FC501C91F03)
    
    The authorization code is valid only for 5 minutes and can be used only once.
    
    // Execute the authentication request.
    try {
      let controller = new authentication.AuthenticationController(this.getUIContext()?.getHostContext());
      controller.executeRequest(loginRequest, (err, data) => {
        if (err) {
          hilog.error(0x0000, 'testTag', \`Failed to login. Code: ${err.code}, message: ${err.message}\`);
          return;
        }
        let loginWithHuaweiIDResponse = data as authentication.LoginWithHuaweiIDResponse;
        let state = loginWithHuaweiIDResponse.state;
        if (state != undefined && loginRequest.state != state) {
          hilog.error(0x0000, 'testTag', \`Failed to login. State is different.\`);
          return;
        }
        hilog.info(0x0000, 'testTag', \`Succeeded in logging in.\`);
        let loginWithHuaweiIDCredential = loginWithHuaweiIDResponse.data!;
        let authorizationCode = loginWithHuaweiIDCredential.authorizationCode;
        // Logic for processing **authorizationCode**.
      });
    } catch (error) {
      let err = error as BusinessError;
      hilog.error(0x0000, 'testTag', \`Failed to login. Code: ${err.code}, message: ${err.message}\`);
    }
    
2.  Send **gamePlayerId** returned by the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API to your server.
3.  Use the authorization code to request the API for [obtaining a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token) to obtain an access token.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/NItcd0ixSxeI0potk4z7fw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6206A90682987D1744B077E1F61B7483651755050D698C5540437081F8A1FB7D)
    
    An access token has a short validity period (60 minutes). When an access token has expired or is about to expire (as indicated by the [NSP\_STATUS error codes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-get-token-info#section1737691991515)), request a new access token from the Account Kit server using the refresh token (validity period: 180 days) through the API for [obtaining a user-level credential](https://developer.huawei.com/consumer/en/doc/harmonyos-references/account-api-obtain-user-token).
    
4.  Call the API for [obtaining the player ID](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-getplayerinfo) with the access token to obtain **gamePlayerId** from the Huawei server.
5.  Verify the player information using **gamePlayerId** returned by the Huawei server and that passed in step **2**.
    
    If the two **gamePlayerId** values match, the player is verified and allowed to enter the game. If the verification fails, the player will be forced to exit the game even if they have passed the compliance verification.
    

## Performing Compliance Verification

Call the [verifyLocalPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section15119154416715) API to verify the identity verification status and minor anti-addiction information of the HUAWEI ID signed in on the current device. After successful verification, the player enters the game.

let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
// **ThirdUserInfo** indicates the player compliance information. It is required if the player signs in to the game using an official game account. You do not need to pass this information if the player signs in with their HUAWEI ID.
let request: gamePlayer.ThirdUserInfo = {
  thirdOpenId: '123xxxx', // Official game account ID. Leave this parameter empty when HUAWEI ID sign-in is used.
  isRealName: true // Indicates whether the player has completed identity verification. The value **true** indicates yes and the value **false** indicates no. This parameter is not required when HUAWEI ID sign-in is used.
};
try {
  gamePlayer.verifyLocalPlayer(context, request).then(() => {
    hilog.info(0x0000, 'testTag', \`Succeeded in verifying.\`);
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'testTag', \`Failed to verify. Code: ${error.code}, message: ${error.message}\`);
  });
} catch (error) {
  let err = error as BusinessError;
  hilog.error(0x0000, 'testTag', \`Failed to verify. Code: ${err.code}, message: ${err.message}\`);
}

For users signing in with their HUAWEI IDs, the basic game service provides identity verification and anti-addiction for minors, and IAP Kit provides HUAWEI ID payment compliance control (for example, payment limits for minors).

| 
Compliance Verification

 | 

Verification Item

 | 

National Regulation

 | 

Solution

 |
| :-- | :-- | :-- | :-- |
| 

HUAWEI ID identity verification

 | 

Check whether the HUAWEI ID signed in on the device has completed identity verification.

 | 

In accordance with relevant laws and regulations, all online game players must register and sign in with valid and authentic identity information.

 | 

When a player signs in with a HUAWEI ID that has not completed identity verification, the basic game service will display a pop-up prompting them to complete the process. If the player cancels identity verification, error code [1002000004](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-error-code#section206921217496) is returned.

 |
| 

Anti-addiction for minors

 | 

Check whether a HUAWEI ID that has completed identity verification and is identified as belonging to a minor signs in to the game within the permitted time period.

 | 

In accordance with the latest regulations of the National Press and Publication Administration, all online game enterprises can provide minors with only 1 hour of online gaming services from 20:00 to 21:00 on Fridays, Saturdays, Sundays, and statutory holidays. No online game services can be provided to minors in any form in other time periods.

 | 

-   If a HUAWEI ID that has completed identity verification and is identified as belonging to a minor signs in during the permitted time period, the basic game service displays a pop-up at 21:00, informing the player that their game time has ended. The player will then be forcibly signed out, and error code [1002000006](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-error-code#section4418848101513) will be returned.
-   If a HUAWEI ID that has completed identity verification and is identified as belonging to a minor signs in beyond the permitted time period, the basic game service displays a pop-up, informing the player that they are not allowed to play. The player will then be forcibly signed out, and error code [1002000006](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-error-code#section4418848101513) will be returned.

 |
| 

Payment limits for minors

 | 

Check whether a HUAWEI ID that has completed identity verification and is identified as belonging to a minor is subject to a payment limit.

 | 

In accordance with the latest regulations of the National Press and Publication Administration, online game companies are prohibited from offering paid game services to users under the age of 8. For paid game services provided by the same online game company: users aged 8–15 are limited to a top-up amount of CNY50 per transaction and CNY200 per month in total; users aged 16–17 are limited to a top-up amount of CNY100 per transaction and CNY400 per month in total.

 | 

If a HUAWEI ID that has completed identity verification and is identified as belonging to a minor reaches the in-game payment limit, IAP Kit will display a pop-up, indicating that the spending restriction has been reached.

When a user uses Huawei IAP, Huawei will automatically enforce payment limit controls according to the requirements of the National Press and Publication Administration. No action is required from you in this case.

 |

## Submitting Player Role Information

You are advised to integrate this function.

After a player successfully signs in to the game and selects a role and a server region, the game submits the role information to the Huawei game server. This data can be used to plan future role-based joint operations activities, providing players with a better experience and more features.

Call the [savePlayerRole](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section201561659105917) API to report the role information to the Huawei game server.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/9fDPF_LsSXyRGQF714ip3Q/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=241D7639F40C999EE01B3DE99858CDD0F9D2DB9C293D4F232C25A064187B5624)

If the game does not have a role system, pass **0** for **roleId** and **default** for **roleName**. Do not pass **""** or **null**.

let context = this.getUIContext()?.getHostContext() as common.UIAbilityContext;
let request: gamePlayer.GSKPlayerRole = {
  roleId: '123', // Player role ID. If the game does not have a role system, pass **0**. Do not pass **""** or **null**.
  roleName: 'Jason', // Player role name. If the game does not have a role system, pass **default**. Do not pass **""** or **null**.
  serverId: '456',
  serverName: 'Zhangshan',
  gamePlayerId: '789' // Pass the actually obtained value of **gamePlayerId**.
  thirdOpenId: '123' // This field does not need to be passed for HUAWEI ID sign-in. If an official game account is used to sign in to your game, pass the actually obtained value of **thirdOpenId**.
};
try {
  gamePlayer.savePlayerRole(context, request).then(() => {
    hilog.info(0x0000, 'testTag', \`Succeeded in saving.\`);
  });
} catch (error) {
  let err = error as BusinessError;
  hilog.error(0x0000, 'testTag', \`Failed to save. Code: ${err.code}, message: ${err.message}\`);
}

## Managing Game Accounts on Welcome Banner

This is not required for games that do not involve character trading or do not allow multiple accounts per player.

For games that allow character trading or allow multiple accounts per player, the manage button will be displayed on the top welcome banner after a player successfully signs in.

To enable players to switch or delete a game account by tapping **Manage** > **Manage game accounts** on the top welcome banner, implement the following:

1.  Implement the [on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section1097616266227) API callback to clear the game sign-in cache.
2.  Call the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API again in the [on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section1097616266227) API callback and set **showLoginDialog** to **true** to forcibly display the multi-provider sign-in panel, allowing the player to sign in with a HUAWEI ID or an official game account.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/F92xHDSLTqq1hFCsjKjryg/en-us_image_0000002517705525.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D011548F8C78A7533415D88D1FDD48A1FD7CCC701F1529ED8CE73CEA3C3A767E "Click to enlarge")
