# Sign-in with an Official Game Account

To enable cross-platform progress transfer from other systems (for example, HarmonyOS 4 or earlier) to HarmonyOS 5.0 or later, the basic game service allows players to sign in to the HarmonyOS 5.0-and-later version of the game with an official game account.

#### Integration Policy

If your game has an official package and its own official account system, it must support official game account sign-in.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/loCG1N0aSDeTbJK-8Kw5xw/en-us_image_0000002517705555.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4DB6C6D80E390F4A5929D26353CD7248645DD38CD32F5BEE6553437D93A0EA09)

1.  The player starts the game.
2.  The game calls the [init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section131971556806) API to initialize Game Service Kit. After the initialization, the Huawei privacy agreement pop-up is displayed. Once the player accepts the terms, the process continues.
3.  The game calls the [on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section1097616266227) API to register an event listener. If the **playerChanged** event is detected, the game clears the local cache and then executes the **unionLogin** sign-in logic.
4.  The game calls the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/bQi_Yx1AR663E4BlJxnhIQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7AD883BE3DD0791EA40067CC98BDFBD53F0B6E75338D86D11C9C15052319AA65)
    
    You are advised to use session caching to store the sign-in status so that the game does not need to call the **unionLogin** API for the player's next sign-in. However, the [verifyLocalPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section15119154416715) API still needs to be called.
    
5.  The game displays the multi-provider sign-in panel to the player.
6.  The player chooses to sign in with their official game account.
7.  The game obtains information such as **accountName**.
8.  You need to implement identity verification, anti-addiction for minors, and payment compliance control for the official game account.
9.  The game calls the [verifyLocalPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section15119154416715) API to implement identity verification and anti-addiction for minors for the HUAWEI ID. The player enters the game after both their official game account and HUAWEI ID pass the compliance verification. If either of the accounts fails the verification, the player is not allowed to enter the game. If the verification fails, the game processes it based on the returned [error code](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-error-code).
10.  If the player creates a role in the game, it is recommended that the game call the [savePlayerRole](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section201561659105917) API to report the role information.
     
     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/WHZ2ppOuSuiMLjRnH9a9jw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=54B699F04928587730B51D0D30F92EE0A1B64CADD30BEEAEDE673C0430C8D002)
     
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

Before integrating official game account sign-in, integrate HUAWEI ID sign-in by referring to [Preparations](../mandatory-sign-in-with-a-huawei-id/document.md#en-us_topic_0000002385861065_section818512085410) and [Development Procedure](../mandatory-sign-in-with-a-huawei-id/document.md#en-us_topic_0000002385861065_section11559185483318).

## API Call Process

The API call process for integrating official game account sign-in is as follows:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/RAfT53BBR_iX4KXF4zoBag/en-us_image_0000002517745651.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=63D0ACAD5B90E34CECCB4A74BCBF3DB0095340CD7D6487BE6DD5FEAA82AE5D25)

## Compliance Verification

When your game provides official game account sign-in, you must implement identity verification, anti-addiction for minors, and payment compliance control for official game accounts by yourself.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/NGyqcFjrQ4K2q4OgaMWfKg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062104Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=117BC869923AA0B8A1523335F2683DCAD122EB716A63652A18A534E79BFEF34C)

-   On devices running HarmonyOS 5.0 or later, there is a new requirement: the basic game service on the device implements identity verification and anti-addiction for minors for the HUAWEI ID signed in on the device. **Even so, you still need to implement identity verification, anti-addiction for minors, and payment compliance control for official game accounts used to sign in (for example, determining the minor payment limit based on the age associated with the official game account).**
-   A player can enter the game only if both the HUAWEI ID and the official game account pass the compliance verification. If either of the accounts fails the verification, the player is not allowed to enter the game or complete a payment.

## In-Game Account Switch

Since **showLoginDialog** is set to **false** and the last used sign-in account is used by default for players for their non-first sign-ins, you need to add a button for switching accounts in the game. When a player taps the button, the multi-provider sign-in panel is forcibly displayed, allowing the player to reselect their sign-in account (HUAWEI ID or official game account).

1.  It is recommended that a button for switching accounts be provided for players in the game.
2.  When a player taps the account switching button, the game calls the [unionLogin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/gameservice-gameplayer#section157848375136) API and sets **showLoginDialog** to **true** to forcibly display the multi-provider sign-in panel, allowing the player to sign in with a HUAWEI ID or an official game account.
