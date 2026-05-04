# Connecting to a ServiceAbility

If a ServiceAbility wants to interact with a PageAbility or a ServiceAbility in another application, you must first create a connection by calling [connectAbility()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-ability-featureability#featureabilityconnectability7). This method is defined in the [featureAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-ability-featureability) class for the PageAbility and in the [particleAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-ability-particleability) class for the ServiceAbility. For details about the connection rules, see [Component Startup Rules](../../component-startup-rules-fa-model/document.md). When using **connectAbility()** to process the callback, pass in the instances of [Want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) and [IAbilityConnection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-connectoptions) of the target ServiceAbility. [IAbilityConnection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-connectoptions) provides the following callbacks that you should implement.

**Table 1** IAbilityConnection APIs

| API | Description |
| :-- | :-- |
| onConnect() | Callback invoked when the ServiceAbility is connected. |
| onDisconnect() | Callback invoked when the ServiceAbility is disconnected. |
| onFailed() | Callback invoked when the connection to the ServiceAbility fails. |

The following sample code enables the PageAbility to create connection callback instances and connect to the local ServiceAbility:

import featureAbility from '@ohos.ability.featureAbility';
import common from '@ohos.app.ability.common';
import Want from '@ohos.app.ability.Want';
import promptAction from '@ohos.promptAction';
import rpc from '@ohos.rpc';
import hilog from '@ohos.hilog';

const TAG: string = 'PageServiceAbility';
const domain: number = 0xFF00;

@Entry
@Component
struct PageServiceAbility {
  // ...
  build() {
    Column() {
      // ...
      List({ initialIndex: 0 }) {
        ListItem() {
          Row() {
            // ...
          }
          .onClick(() => {
            let option: common.ConnectOptions = {
              onConnect: (element, proxy) => {
                hilog.info(domain, TAG, \`onConnectLocalService onConnectDone element:\` + JSON.stringify(element));
                if (proxy === null) {
                  promptAction.showToast({
                    message: 'connect\_service\_failed\_toast'
                  });
                  return;
                }
                let data = rpc.MessageParcel.create();
                let reply = rpc.MessageParcel.create();
                let option = new rpc.MessageOption();
                data.writeInterfaceToken('connect.test.token');
                proxy.sendRequest(0, data, reply, option);
                promptAction.showToast({
                  message: 'connect\_service\_success\_toast'
                });
              },
              onDisconnect: (element) => {
                hilog.info(domain, TAG, \`onConnectLocalService onDisconnectDone element:${element}\`);
                promptAction.showToast({
                  message: 'disconnect\_service\_success\_toast'
                });
              },
              onFailed: (code) => {
                hilog.info(domain, TAG, \`onConnectLocalService onFailed errCode:${code}\`);
                promptAction.showToast({
                  message: 'connect\_service\_failed\_toast'
                });
              }
            };

            let request: Want = {
              bundleName: 'com.samples.famodelabilitydevelop',
              abilityName: 'com.samples.famodelabilitydevelop.ServiceAbility',
            };
            let connId = featureAbility.connectAbility(request, option);
            hilog.info(domain, TAG, \`onConnectLocalService onFailed errCode:${connId}\`);
          })
        }
        // ...
      }
      // ...
    }
    // ...
  }
}

When the ServiceAbility is connected, the [onConnect()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-ability-connectoptions#onconnect) callback is invoked and returns an [IRemoteObject](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#iremoteobject) defining the proxy used for communicating with the ServiceAbility. The system provides a default implementation of **IRemoteObject**. You can extend [rpc.RemoteObject](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-rpc#remoteobject) to implement your own class of **IRemoteObject**.

The following sample code shows how the ServiceAbility returns itself to the caller:

import type Want from '@ohos.app.ability.Want';
import rpc from '@ohos.rpc';
import hilog from '@ohos.hilog';

const TAG: string = '\[Sample\_FAModelAbilityDevelop\]';
const domain: number = 0xFF00;

class FirstServiceAbilityStub extends rpc.RemoteObject {
  constructor(des: Object) {
    if (typeof des === 'string') {
      super(des);
    } else {
      return;
    }
  }

  onRemoteRequest(code: number, data: rpc.MessageParcel, reply: rpc.MessageParcel, option: rpc.MessageOption): boolean {
    hilog.info(domain, TAG, 'ServiceAbility onRemoteRequest called');
    if (code === 1) {
      let string = data.readString();
      hilog.info(domain, TAG, \`ServiceAbility string=${string}\`);
      let result = Array.from(string).sort().join('');
      hilog.info(domain, TAG, \`ServiceAbility result=${result}\`);
      reply.writeString(result);
    } else {
      hilog.info(domain, TAG, 'ServiceAbility unknown request code');
    }
    return true;
  }
}
// ...
