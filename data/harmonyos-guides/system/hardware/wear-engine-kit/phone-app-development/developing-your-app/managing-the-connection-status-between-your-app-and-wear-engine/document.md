# Managing the Connection Status Between Your App and Wear Engine

#### Monitoring the Connection Status Between Your App and Wear Engine

If the Huawei Health app stops running in the background (for example, due to high power consumption), your app may disconnect from Wear Engine. This API allows you to check the connection status between your app and Wear Engine, provided you have subscribed to the Wear Engine connection status using this API before the service is disconnected.

1.  Before using Wear Engine, import the **wearEngine** and related modules.
    
    import { wearEngine } from '@kit.WearEngine';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Construct a callback function to be executed when the service is disconnected.
    
    let callback = () => {
      console.info(\`The service destruction event\`);
    }
    
3.  Call the [on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/wearengine_api#section16809145282713) method in [wearEngine](https://developer.huawei.com/consumer/en/doc/harmonyos-references/wearengine_api) to subscribe to the disconnection event between your app and Wear Engine.
    
    try {
      wearEngine.on('serviceDie', callback);
      console.info(\`Succeeded in subscribing the service destruction event.\`);
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      console.error(\`Failed to subscribe the service destruction event. Code is ${err.code}, message is ${err.message}\`);
    }
    

4.  Call the [off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/wearengine_api#section15262013102814) method in [wearEngine](https://developer.huawei.com/consumer/en/doc/harmonyos-references/wearengine_api) to unsubscribe from the disconnection event between your app and Wear Engine. Ensure that the callback function is the same as the one used for subscription.
    
    try {
      wearEngine.off('serviceDie', callback);
      console.info(\`Succeeded in unsubscribing the service destruction event.\`);
    } catch (error) {
      const err: BusinessError = error as BusinessError;
      console.error(\`Failed to unsubscribe the service destruction event. Code is ${err.code}, message is ${err.message}\`);
    }
    

#### Disconnecting Your App from Wear Engine

After the connection is disconnected, Wear Engine resources will be released, and features such as device status monitoring, message receiving, and file receiving will become unavailable. The callback function for subscribing to server disconnection events will not be executed, and the previously registered callback functions will be cleared. To reconnect them, call the corresponding APIs.

1.  Before using Wear Engine, import the **wearEngine** and related modules.
    
    import { wearEngine } from '@kit.WearEngine';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Call the [destroy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/wearengine_api#section890395942912) method in [wearEngine](https://developer.huawei.com/consumer/en/doc/harmonyos-references/wearengine_api) to disconnect your app from Wear Engine.
    
    wearEngine.destroy().then(() => {
      console.info(\`Succeeded in destroying wear engine channel\`);
    }).catch((error: BusinessError) => {
      console.error(\`Failed to destroy wear engine channel. Code is ${error.code}, message is ${error.message}\`);
    })
