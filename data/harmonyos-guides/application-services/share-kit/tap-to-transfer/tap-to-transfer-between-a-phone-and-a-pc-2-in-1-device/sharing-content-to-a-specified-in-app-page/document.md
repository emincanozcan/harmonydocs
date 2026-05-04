# Sharing Content to a Specified In-app Page

Starting from version 6.0.0(20), PCs/2-in-1 devices support receiving data in sandbox mode.

Innovative interaction solution for PCs/2-in-1 devices: Files can be quickly transferred to the app sandbox on a PC/2-in-1 device by simply tapping a phone to the PC/2-in-1 device screen. After the transfer is complete, the target app is notified of the file list, enabling seamless preview and editing.

Only files can be received in sandbox mode. The target app must specify the supported file types and maximum number of files that can be received at a time.

-   If a file type is not supported, the registered sandbox API capability is skipped and the Huawei Share default logic is used to receive the file. For details, please refer to [One-Step Access to Received Data on the Target Device](../../../share-kit-experience-specifications/one-step-access-to-received-data-on-the-target-device/document.md).
-   If the number of files does not comply with the rule, the system displays a message to notify the user of the exception.

#### Development Procedure

1\. Import required modules.

import { uniformTypeDescriptor as utd } from '@kit.ArkData';
import { systemShare, harmonyShare } from '@kit.ShareKit';
import { common } from '@kit.AbilityKit';

2\. Access the window that can receive data and register an event listener for receiving data in sandbox mode.

aboutToAppear(): void {
  let capabilityRegistry: harmonyShare.RecvCapabilityRegistry = {
    windowId: 999, // This is only an example. Replace it with the correct window ID.
    capabilities: \[{ // Set the data types and quantity supported by the receiver.
      utd: utd.UniformDataType.IMAGE,
      maxSupportedCount: 1,
    }\]
  }
  // Register a dataReceive event listener.
  harmonyShare.on('dataReceive', capabilityRegistry, (receivableTarget: harmonyShare.ReceivableTarget) => {
    let uiContext: UIContext = this.getUIContext();
    let context = uiContext.getHostContext() as common.UIAbilityContext;
    receivableTarget.receive(context.filesDir, { // This is only an example. Replace it with the actual path.
      onDataReceived: (sharedData: systemShare.SharedData) => {
        let sharedRecords = sharedData.getRecords();
        sharedRecords.forEach((record: systemShare.SharedRecord) => {
          // Process the shared data.
        });
      },
      onResult(resultCode: harmonyShare.ShareResultCode) {
        if (resultCode === harmonyShare.ShareResultCode.SHARE\_SUCCESS) {
          // To do things.
        }
      }
    });
  });
}

3\. Close the window that can receive data and unregister the event listener for receiving data in sandbox mode.

aboutToDisappear(): void {
  let capabilityRegistry: harmonyShare.RecvCapabilityRegistry = {
    windowId: 999, // This is only an example. Replace it with the correct window ID.
    capabilities: \[{
      utd: utd.UniformDataType.IMAGE,
      maxSupportedCount: 1,
    }\]
  }
  // Unregister the dataReceive event listener.
  harmonyShare.off('dataReceive', capabilityRegistry);
}

#### Rejecting Data Reception in Sandbox Mode

When a callback for receiving data in sandbox mode is triggered but the app needs to reject the data reception due to service implementation, you can call the [ReceivableTarget.reject()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-harmony-share#section193871531171019) method to reject the data reception.

import { uniformTypeDescriptor as utd } from '@kit.ArkData';
import { harmonyShare } from '@kit.ShareKit';

@Component
export default struct Index {
  aboutToAppear(): void {
    let capabilityRegistry: harmonyShare.RecvCapabilityRegistry = {
      windowId: 999, // This is only an example. Replace it with the correct window ID.
      capabilities: \[{
        utd: utd.UniformDataType.IMAGE,
        maxSupportedCount: 1,
      }\]
    }
    // Register a dataReceive event listener.
    harmonyShare.on('dataReceive', capabilityRegistry, (receivableTarget: harmonyShare.ReceivableTarget) => {
      receivableTarget.reject(harmonyShare.ReceivableErrorCode.NO\_RECEIVABLE\_ERROR);
    });
  }

  aboutToDisappear(): void {
    let capabilityRegistry: harmonyShare.RecvCapabilityRegistry = {
      windowId: 999, // This is only an example. Replace it with the correct window ID.
      capabilities: \[{
        utd: utd.UniformDataType.IMAGE,
        maxSupportedCount: 1,
      }\]
    }
    // Unregister the dataReceive event listener.
    harmonyShare.off('dataReceive', capabilityRegistry);
  }

  build() {
  }
}
