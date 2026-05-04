# Dynamically Adjusting the Preview Frame Rate (ArkTS)

Dynamic frame rate adjustment is an important capability for managing the preview effect in live streaming and video applications. This capability allows applications to explicitly control the output frame rate to meet various service requirements at different frame rates.

In certain scenarios, reducing the frame rate can also help in conserving power when the camera is in use.

#### Constraints

The supported frame rate range and the frame rate setting are subject to the hardware's capabilities. Different hardware platforms may offer different default frame rates.

#### Development Process

Before using the preview functionality, create a camera session. After the session configuration is complete, the application must commit the configuration and start the session before using the camera functionalities.

The procedure is shown below.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/3bs-X3fXQRGzvhFTMm1HWA/en-us_image_0000002220860385.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=297A6419E84D7484B35899EADECD827387F5E4A7CFD278CEA5520D880A596023)

Pay attention to the differences (labeled with numbers in the figure above) between the dynamic adjustment of the preview frame rate and the standard [preview](../preview-arkts/document.md) process.

1.  When calling [createSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-cameramanager#createsession11) to create a session, set the mode to **NORMAL\_PHOTO** or **NORMAL\_VIDEO**.
    
    The frame rate of the preview stream can be adjusted only when the session is in **NORMAL\_PHOTO** or **NORMAL\_VIDEO** mode. For details about the operation, see [Creating a Session and Specifying a Mode](#section20428202912114).
    
2.  The operation of [dynamically adjusting the frame rate](#section95234419219) can be performed before or after preview is enabled.
3.  [Dynamic frame rate adjustment](#section95234419219) is optional during preview. It involves the following operations:
    -   Query the supported frame rate range.
    -   Set a frame rate.
    -   Obtain the active frame rate.

For details about how to configure sessions and release resources, see [Session Management](../../mandatory-capabilities-for-camera-application-development-arkts/camera-session-management-arkts/document.md) and [Preview](../preview-arkts/document.md), or the sample code provided in [Complete Process](#完整流程).

#### Creating a Session and Specifying a Mode

Before using preview and other functionalities, call [createSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-cameramanager#createsession11) of [CameraManager](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-cameramanager) to create a camera session.

When creating the session, [SceneMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-e#scenemode11) must be set to **NORMAL\_PHOTO** or **NORMAL\_VIDEO**. The created session is in photo capture or video recording mode.

The following creates a session in **NORMAL\_PHOTO** mode.

function createPhotoSession(cameraManager: camera.CameraManager): camera.Session | undefined {
  let session: camera.Session | undefined = undefined;
  try {
    // Create a session and set the session mode to NORMAL\_PHOTO.
    session = cameraManager.createSession(camera.SceneMode.NORMAL\_PHOTO) as camera.PhotoSession;
  } catch (error) {
    let err = error as BusinessError;
    console.error(\`Failed to create the session instance. error: ${JSON.stringify(err)}\`);
  }
  return session;
}

#### Adjusting the Frame Rate

1.  Call [getSupportedFrameRates](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#getsupportedframerates12) of [PreviewOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput) to query the supported frame rate range.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/aM5wQ5apTM-alcDMYaf8Sw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9550B46EDABF848D13A8F7ECD05224AFC0554415B586A505780A90BE858B5BB0)
    
    This operation must be performed after the session calls [commitConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#commitconfig11) to complete stream configuration.
    
    function getSupportedFrameRange(previewOutput: camera.PreviewOutput): Array<camera.FrameRateRange> {
    // Obtain the supported frame rate range, which varies according to different hardware platforms.
      return previewOutput.getSupportedFrameRates();
    }
    
2.  Call [setFrameRate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#setframerate12) in the [PreviewOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput) class to dynamically adjust the frame rate.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/stP3okV6RYG3zQUwDcCI3g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5BF589B527AC34B30707E57B926AB1A6A9C4C5D4C10F34A850F36D3C8ACEC9CB)
    
    -   This operation must be performed after the session calls [commitConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#commitconfig11) to complete stream configuration.
    -   It can be called at any time before or after the session calls [start](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#start11) to start preview.
    
    function setFrameRate(previewOutput: camera.PreviewOutput, minFps: number, maxFps: number): void {
      try {
        previewOutput.setFrameRate(minFps, maxFps);
      } catch (error) {
        let err = error as BusinessError;
        console.error(\`Failed to setFrameRate for previewOutput. error: ${JSON.stringify(err)}\`);
      }
    }
    
3.  (Optional) Call [getActiveFrameRate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#getactiveframerate12) in the [PreviewOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput) class to query the frame rate that has been set and taken effect.
    
    The active frame rate can be obtained only when it is explicitly set by calling [setFrameRate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#setframerate12).
    
    function getActiveFrameRange(previewOutput: camera.PreviewOutput): camera.FrameRateRange {
      return previewOutput.getActiveFrameRate();
    }
    

#### Complete Process

Based on the preceding development process, the sample code for configuring the session and adjusting the frame rate of the preview output before and after session.start is as follows:

import { camera } from '@kit.CameraKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function sessionConfig(cameraManager: camera.CameraManager, cameraInput: camera.CameraInput,
  previewOutput: camera.PreviewOutput): Promise<void> {
  try {
    let session: camera.Session | undefined = undefined;
    // Create a CaptureSession instance.
    session = createPhotoSession(cameraManager);
    if (session === undefined) {
      return;
    }
    // Start configuration for the session.
    session.beginConfig();
    // Add the CameraInput object to the session.
    session.addInput(cameraInput);
    // Add the previewOutput object to the session.
    session.addOutput(previewOutput);
    // Commit the configuration.
    await session.commitConfig();
    // Obtain the supported frame rate range.
    let supportFrameRateArray: Array<camera.FrameRateRange> = getSupportedFrameRange(previewOutput);

    console.info(\`frame rate supported by previewOutput: ${JSON.stringify(supportFrameRateArray)}\`);
    // Set the frame rate before calling session.start.
    if (supportFrameRateArray.length !== 0) {
      // Set the frame rate to the maximum value in the first group of frame rates.
      setFrameRate(previewOutput, supportFrameRateArray\[0\].max, supportFrameRateArray\[0\].max);
    }
    // Obtain the active frame rate.
    let activeFrameRateArray: camera.FrameRateRange = getActiveFrameRange(previewOutput);
    console.info(\`current effective frame rate for this previewOutput: ${JSON.stringify(activeFrameRateArray)}\`);
    // Start the session and preview.
    await session.start();
    // Set the frame rate after calling session.start.
    if (supportFrameRateArray.length !== 0) {
      // Set the frame rate to half of the maximum value. (The setting result depends on whether the platform supports this value.)
      setFrameRate(previewOutput, supportFrameRateArray\[0\].max / 2, supportFrameRateArray\[0\].max / 2);
    }
    // Obtain the active frame rate.
    activeFrameRateArray = getActiveFrameRange(previewOutput);
    console.info(\`current effective frame rate for this previewOutput: ${JSON.stringify(activeFrameRateArray)}\`);
  } catch (error) {
    let err = error as BusinessError;
    console.info(\`sessionConfig fail : ${JSON.stringify(err)}\`);
  }
}
