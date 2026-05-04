# Unsubscribing from Common Events in Dynamic Mode

#### When to Use

After a service is finished in the dynamic mode, the subscriber should proactively unsubscribe from the event. You can call [unsubscribe()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-commoneventmanager#commoneventmanagerunsubscribe) to unsubscribe from a common event that is no longer required.

#### Available APIs

| API | Description |
| :-- | :-- |
| [unsubscribe](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-commoneventmanager#commoneventmanagerunsubscribe)(subscriber: CommonEventSubscriber, callback?: AsyncCallback<void>) | Unsubscribes from a common event. |

#### How to Develop

1.  Import the related modules.
    
    import { BusinessError, commonEventManager } from '@kit.BasicServicesKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
    const TAG: string = 'ProcessModel';
    const DOMAIN\_NUMBER: number = 0xFF00;
    
2.  Subscribe to an event by following the procedure described in [Subscribing to Common Events in Dynamic Mode](../subscribing-to-common-events-in-dynamic-mode/document.md).
    
3.  Call [unsubscribe()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-commoneventmanager#commoneventmanagerunsubscribe) in **CommonEvent** to unsubscribe from an event.
    
    // The subscriber object is created during event subscription.
    if (subscriberCustom !== null) {
      commonEventManager.unsubscribe(subscriberCustom, (err: BusinessError) => {
        if (err) {
          hilog.error(DOMAIN\_NUMBER, TAG,
            \`Failed to unsubscribe. code is ${err.code}, message is ${err.message}\`);
        } else {
          hilog.info(DOMAIN\_NUMBER, TAG, \`Succeeded in unsubscribing.\`);
          subscriberCustom = null;
        }
      })
    }
