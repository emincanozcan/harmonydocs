# Subscribing to and Unsubscribing from KIA File Copy, Rename, and Compress Events

#### Use Case

Enterprise Data Guard Kit allows apps to subscribe to and unsubscribe from KIA file copy, rename, and compress events. When a KIA file variant occurs, the callback function returns the KIA variant information.

#### API Description

For details about these APIs, please refer to the [API document](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section1970915372527)(type: 'kiaCopy', callback: Callback<string>): void

 | 

Subscribes to events. This needs to be done during service initialization. The callback is triggered when a user copies a KIA file.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section17735575217)(type: 'kiaCopy', callback?: Callback<string>): void

 | 

Unsubscribes from KIA file copy events.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section35573470434)(type: 'kiaRename', callback: Callback<string>): void

 | 

Subscribes to events. This needs to be done during service initialization. The callback is triggered when a user renames a KIA file.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section35611847134314)(type: 'kiaRename', callback?: Callback<string>): void

 | 

Unsubscribes from KIA file rename events.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section10111185510433)(type: 'kiaCompress', callback: Callback<string>): void

 | 

Subscribes to events. This needs to be done during service initialization. The callback is triggered when a user compresses a KIA file.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section5115755104315)(type: 'kiaCompress', callback?: Callback<string>): void

 | 

Unsubscribes from KIA file compress events.

 |

#### Development Procedure

1.  Import the required module.
    
    import { fileGuard } from '@kit.EnterpriseDataGuardKit';
    
2.  Initialize the **guard** object of [FileGuard](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-fileguard#section18457214114215) and call the **on** or **off** API to respectively subscribe to or unsubscribe from KIA file copy, rename, and compress events.
    
    function onKiaCopyCallback(eventData: string) {
      console.info(\`Succeeded in receiving kia copy eventData: ${eventData}.\`);
    }
    function onKiaRenameCallback(eventData: string) {
      console.info(\`Succeeded in receiving kia rename eventData: ${eventData}.\`);
    }
    function onKiaCompressCallback(eventData: string) {
      console.info(\`Succeeded in receiving kia compress eventData: ${eventData}.\`);
    }
    
    function listenKIAEvent() {
      let guard: fileGuard.FileGuard = new fileGuard.FileGuard();
      try {
        guard.on('kiaCopy', onKiaCopyCallback);
        guard.on('kiaRename', onKiaRenameCallback);
        guard.on('kiaCompress', onKiaCompressCallback);
      } catch (e) {
        console.error(\`Failed to monitor the kia event. Code: ${e.code}, message: ${e.message}.\`);
      }
      try {
        guard.off('kiaCopy');
        guard.off('kiaRename');
        guard.off('kiaCompress');
      } catch (e) {
        console.error(\`Failed to cancel monitoring the kia event. Code: ${e.code}, message: ${e.message}.\`);
      }
    }
