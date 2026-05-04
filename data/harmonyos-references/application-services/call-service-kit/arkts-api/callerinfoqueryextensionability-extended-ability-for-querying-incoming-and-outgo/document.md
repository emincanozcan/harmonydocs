# CallerInfoQueryExtensionAbility (Extended Ability for Querying Incoming and Outgoing Call Information)

**CallerInfoQueryExtensionAbility** is an extended ability for querying incoming and outgoing call information. It provides the capability of displaying enterprise contact information on the incoming and outgoing call screen. The restrictions are as follows:

-   This capability is designed for enterprises and is available only for enterprise app developers.
-   **CallerInfoQueryExtensionAbility** is a lightweight independent subprocess that is not allowed to wake up the main process. The subprocess has a maximum lifespan of 2 seconds and will be automatically terminated upon expiration.

**Start version**: 5.0.2(14)

#### Module Import

import { CallerInfoQueryExtensionAbility, CallerInfo } from '@kit.CallServiceKit';

#### CallerInfoQueryExtensionAbility

**Model restriction**: The attributes can be used only in the stage model.

**System capability**: SystemCapability.Telephony.NumberIdentifyService

**Start version**: 5.0.2(14)

**Note**: When the **onQueryCallerInfo** method is called, the system first creates an **AbilityStage** instance for the app. Therefore, avoid adding overly complex or time-consuming logic within **AbilityStage** to prevent call timeouts.

| 
Name

 | 

Type

 | 

Read-Only

 | 

Optional

 | 

Description

 |
| :-- | :-- | :-- | :-- | :-- |
| 

context

 | 

[CallerInfoQueryExtensionContext](../callerinfoqueryextensioncontext-extended-context-for-querying-incoming-and-outgo/document.md)

 | 

No

 | 

No

 | 

Context of [CallerInfoQueryExtensionContext](../callerinfoqueryextensioncontext-extended-context-for-querying-incoming-and-outgo/document.md#section414112373819), which inherits from [ExtensionContext](../../../../application-framework/ability-kit/arkts-apis/dependent-elements-and-definitions/application/extensioncontext/document.md).

 |

#### \[h2\]onQueryCallerInfo

onQueryCallerInfo(phoneNumber: string):Promise<[CallerInfo](#section1220554318191)\>

Queries enterprise contact persons. This API returns results through a promise and the results will be displayed on the incoming or outgoing call screen. Enterprise apps need to inherit from **CallerInfoQueryExtensionAbility** to implement this API. It is recommended that the API query time be less than 1s. Since the calling app caches contacts that have already been queried, use **resolve({ contactName: '' })** to clear the cached contact information.

**Model restriction**: The attributes can be used only in the stage model.

**System capability**: SystemCapability.Telephony.NumberIdentifyService

**Start version**: 5.0.2(14)

**Parameters**:

| 
Name

 | 

Type

 | 

Mandatory

 | 

Description

 |
| :-- | :-- | :-- | :-- |
| 

phoneNumber

 | 

string

 | 

Yes

 | 

Mobile number to be queried.

 |

**Returns**:

| 
Type

 | 

Description

 |
| :-- | :-- |
| 

Promise<[CallerInfo](#section1220554318191)\>

 | 

Promise that returns the contact number.

 |

**Example**:

import { CallerInfoQueryExtensionAbility, CallerInfo } from '@kit.CallServiceKit';

export default class EntryCallerInfoQueryExtAbility extends CallerInfoQueryExtensionAbility {
  onQueryCallerInfo(phoneNumber: string): Promise<CallerInfo> {
    return new Promise<CallerInfo>((resolve, reject) => {
      let isSuccess = true;
      // Implement the service logic for querying enterprise contact persons by mobile number.
      if (isSuccess) {
        // If the query is successful, return the result.
        resolve({
          contactName:"xxxx",
          employeeId:"xxxx",
          department:"xxxx",
          position:"xxxx"
        });
      } else {
        // If the query fails, return the error.
        reject("error reason");
      }
    });
  }
}

**Relational database (RDB) scenario example:**

import { common } from '@kit.AbilityKit';
import { relationalStore } from '@kit.ArkData';
import { CallerInfo, CallerInfoQueryExtensionAbility } from '@kit.CallServiceKit';
export default class EntryCallerInfoQueryExtAbility extends CallerInfoQueryExtensionAbility {
  async onQueryCallerInfo(phoneNumber: string): Promise<CallerInfo> {
    // Change the context type when an RDB is used.
    const context = (this.context as common.ExtensionContext).getApplicationContext();
    let store = await relationalStore.getRdbStore(context, null);
    // Return the result of data query from the RDB.
    return new Promise<CallerInfo>((resolve, reject) => {
      let isSuccess = true;
      // Implement the service logic for querying enterprise contact persons by mobile number.
      if (isSuccess) {
        // If the query is successful, return the result.
        resolve({
          contactName: "xxxx",
          employeeId: "xxxx",
          department: "xxxx",
          position: "xxxx"
        });
      } else {
        // If the query fails, return the error.
        reject("error reason");
      }
    });
  }
}

#### CallerInfo

Contact person information.

**Model restriction**: The attributes can be used only in the stage model.

**System capability**: SystemCapability.Telephony.NumberIdentifyService

**Start version**: 5.0.2(14)

| 
Name

 | 

Type

 | 

Read-Only

 | 

Optional

 | 

Description

 |
| :-- | :-- | :-- | :-- | :-- |
| 

contactName

 | 

string

 | 

No

 | 

No

 | 

Contact name. For best display results, keep the setting within 20 characters.

 |
| 

employeeId

 | 

string

 | 

No

 | 

Yes

 | 

Employee ID. For best display results, keep the setting within 20 characters.

 |
| 

department

 | 

string

 | 

No

 | 

Yes

 | 

Department. For best display results, keep the setting within 20 characters.

 |
| 

position

 | 

string

 | 

No

 | 

Yes

 | 

Position. For best display results, keep the setting within 20 characters.

 |
