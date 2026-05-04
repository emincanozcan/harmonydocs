# Adjusting Camera Rotation Angles (ArkTS)

Depending on the screen orientation, the captured image may need to be rotated to ensure it appears in the correct direction on the screen, as illustrated in the figure below.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ia82S7yhS2ihJOX_-BQ4FQ/en-us_image_0000002200121818.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BD5403A96F686A73D500B9DA47019515C35B881CC300893A5DFDA94B3CBE30FB "Click to enlarge")

This topic describes how to adjust the camera's rotation angle in preview, photo capture, and video recording scenarios.

-   During preview, the image rotation angle is related to the screen rotation angle (specified by [Display](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties).rotation). For details about the operation, see [Creating a Session](#section93374563371) and [Preview](#section1819315424275).
-   During photo capture or video recording, the image rotation angle is related to the gravity direction of the device (specified by the [device rotation angle](#section2034473052817)).
    
    For details about the operation in photo capture scenarios, see [Creating a Session](#section93374563371), [Calculating the Device Rotation Angle](#section2034473052817), and [Photo Capture](#section959315464278).
    
    For details about the operation in video recording scenarios, see [Creating a Session](#section93374563371), [Calculating the Device Rotation Angle](#section2034473052817), and [Video Recording](#section12502114915275).
    

For details about the APIs, see [Camera API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-camera).

#### Creating a Session

1.  Import the camera module and other related modules.
    
    import { camera } from '@kit.CameraKit'; 
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create a session.
    
    Before using preview and other functionalities, you must create a camera session by calling [createSession](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-cameramanager#createsession11) in [CameraManager](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-cameramanager). When creating the session, [SceneMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-e#scenemode11) must be set to **NORMAL\_PHOTO** or **NORMAL\_VIDEO**, so that the created session is in photo capture or video recording mode.
    
    function createPhotoSession(cameraManager: camera.CameraManager): camera.Session | undefined {
      let session: camera.Session | undefined = undefined;
      try {
        session = cameraManager.createSession(camera.SceneMode.NORMAL\_PHOTO) as camera.PhotoSession;
      } catch (error) {
        let err = error as BusinessError;
        console.error(\`Failed to create the session instance. error: ${err}\`);
      }
      return session;
    }
    
    function createVideoSession(cameraManager: camera.CameraManager): camera.Session | undefined {
      let session: camera.Session | undefined = undefined;
      try {
        session = cameraManager.createSession(camera.SceneMode.NORMAL\_VIDEO) as camera.VideoSession;
      } catch (error) {
        let err = error as BusinessError;
        console.error(\`Failed to create the session instance. error: ${err}\`);
      }
      return session;
    }
    

#### Preview

After the [session is created](#section93374563371), you can configure output streams as required.

1.  Call [getPreviewRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#getpreviewrotation12) in [PreviewOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput) to obtain the [preview rotation angle](../understanding-camera-rotation-terminology/document.md#section11826104333019).
    
    In the API, the **displayRotation** parameter specifies the [screen rotation angle of the display device](../understanding-camera-rotation-terminology/document.md#section106421042912). You can use [display.getDefaultDisplaySync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#displaygetdefaultdisplaysync9) to obtain a [Display](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) object, read the value of **rotation**, and enter the corresponding angle in **displayRotation**.
    
    For example, if **Display.rotation** is set to **1**, the display device's screen is rotated clockwise by 90°. In this case, set **displayRotation** to **90**.
    
    import { display } from '@kit.ArkUI'; 
    
    let initDisplayRotation = display.getDefaultDisplaySync().rotation;
    let imageRotation = initDisplayRotation \* camera.ImageRotation.ROTATION\_90;
    
    This operation must be performed after the session calls [commitConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#commitconfig11) to complete stream configuration. In cases of asynchronous execution, if the preview output has not been added to the session or if **session.release** has already been invoked, leading to an unbound relationship between them, calling **getPreviewRotation** will result in a failure and will throw the error code [CameraErrorCode.SERVICE\_FATAL\_ERROR](https://developer.huawei.com/consumer/en/doc/harmonyos-references/errorcode-camera#section7400201-camera-service-error).
    
    function getPreviewRotation(previewOutput: camera.PreviewOutput, imageRotation : camera.ImageRotation): camera.ImageRotation {
      let previewRotation: camera.ImageRotation = camera.ImageRotation.ROTATION\_0;
      try {
        previewRotation = previewOutput.getPreviewRotation(imageRotation);
        console.info(\`Preview rotation is: ${previewRotation}\`);
      } catch (error) {
        // If the operation fails, error.code is returned and processed.
        let err = error as BusinessError;
        console.error(\`The previewOutput.getPreviewRotation call failed. error code: ${err.code}\`);
      }
      return previewRotation;
    }
    
2.  Call [setPreviewRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#setpreviewrotation12) in [PreviewOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput) to set the preview rotation angle of the image.
    
    This API must be called after the session calls [commitConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#commitconfig11) to complete stream configuration. If this API is called multiple times, the latest setting takes effect.
    
    -   In the API, the **previewRotation** parameter specifies the preview rotation angle of the image. Enter the return value of [getPreviewRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#getpreviewrotation12) obtained in the previous step.
    -   The **isDisplayLocked** parameter is optional. The default value is **false**. If this parameter is set to **false**, the screen orientation is not locked, and the [preview rotation angle](../understanding-camera-rotation-terminology/document.md#section11826104333019) is calculated based on the sum of the [camera lens installation angle](../understanding-camera-rotation-terminology/document.md#section1283585910517) and [screen rotation angle](../understanding-camera-rotation-terminology/document.md#section106421042912). If this parameter is set to **true**, the surface rotation is locked and does not change with the window movements, and the preview rotation angle is calculated only based on the camera lens installation angle.
    
    function setPreviewRotation(previewOutput: camera.PreviewOutput, previewRotation : camera.ImageRotation, isDisplayLocked: boolean): void {
      try {
        previewOutput.setPreviewRotation(previewRotation, isDisplayLocked);
      } catch (error) {
        // If the operation fails, error.code is returned and processed.
        let err = error as BusinessError;
        console.error(\`The previewOutput.setPreviewRotation call failed. error code: ${err.code}\`);
      }
    }
    

**The following is a complete example of the preview stream rotation API:**

import { display } from '@kit.ArkUI';   

// previewOutput is the created preview output.
let initDisplayRotation = display.getDefaultDisplaySync().rotation;
let initPreviewRotation = previewOutput.getPreviewRotation(initDisplayRotation \* camera.ImageRotation.ROTATION\_90);
previewOutput.setPreviewRotation(initPreviewRotation, false);
display.off('change');
display.on('change', () => {
  initDisplayRotation = display.getDefaultDisplaySync().rotation;
  let imageRotation = initDisplayRotation \* camera.ImageRotation.ROTATION\_90;
  let previewRotation = previewOutput.getPreviewRotation(imageRotation);
  previewOutput.setPreviewRotation(previewRotation, false);
});

#### Photo Capture

After the [session is created](#section93374563371), you can configure output streams as required. The photo rotation angle is related to the gravity direction (rotation angle of the device).

1.  Call [getPhotoRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-photooutput#getphotorotation12) in [PhotoOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-photooutput) to obtain the photo rotation angle.
    
    This operation must be performed after the session calls [commitConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#commitconfig11) to complete stream configuration.
    
    In the API, the **deviceDegree** parameter specifies the device rotation angle. For details about how to obtain the value, see [Calculating the Device Rotation Angle](#section2034473052817).
    
    function getPhotoRotation(photoOutput: camera.PhotoOutput, deviceDegree: number): camera.ImageRotation {
      let photoRotation: camera.ImageRotation = camera.ImageRotation.ROTATION\_0;
      try {
        photoRotation = photoOutput.getPhotoRotation(deviceDegree); 
        console.info(\`Photo rotation is: ${photoRotation}\`); 
      } catch (error) {  
        // If the operation fails, error.code is returned and processed.
        let err = error as BusinessError;   
        console.error(\`The photoOutput.getPhotoRotation call failed. error code: ${err.code}\`); 
      }
      return photoRotation; 
    }
    
2.  Write the photo rotation angle into [PhotoCaptureSetting](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-i#photocapturesetting).rotation.
3.  Follow the instructions provided in [Photo Capture](../../photo-capture-arkts/document.md) to configure other parameters and start photo capture.

#### Video Recording

After the [session is created](#section93374563371), you can configure output streams as required. The video rotation angle is related to the gravity direction (rotation angle of the device).

1.  Call [getVideoRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-videooutput#getvideorotation12) in [VideoOutput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-videooutput) to obtain the video rotation angle.
    
    This operation must be performed after the session calls [commitConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-session#commitconfig11) to complete stream configuration.
    
    In the API, the **deviceDegree** parameter specifies the device rotation angle. For details about how to obtain the value, see [Calculating the Device Rotation Angle](#section2034473052817).
    
    function getVideoRotation(videoOutput: camera.VideoOutput, deviceDegree: number): camera.ImageRotation {
      let videoRotation: camera.ImageRotation = camera.ImageRotation.ROTATION\_0;
      try {
        videoRotation = videoOutput.getVideoRotation(deviceDegree);
        console.info(\`Video rotation is: ${videoRotation}\`);
      } catch (error) {
        // If the operation fails, error.code is returned and processed.
        let err = error as BusinessError;
        console.error(\`The videoOutput.getVideoRotation call failed. error code: ${err.code}\`);
      }
      return videoRotation;
    }
    
2.  Write the video rotation angle into [AVMetadata](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-media-i#avmetadata11).videoOrientation.
3.  Follow the instructions provided in [Video Recording](../../video-recording-arkts/document.md) to configure other parameters and start video recording.

#### Calculating the Device Rotation Angle

You can call [once(type: SensorId.GRAVITY, callback: Callback<GravityResponse>)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-sensor#gravity9-1) to obtain the data of the gravity sensor in the x, y, and z directions and calculate the device rotation angle (specified by **deviceDegree**). The following is an example:

If accelerometer data cannot be obtained, request the permission ohos.permission.ACCELEROMETER. For details about how to request permissions, see [Declaring Permissions](../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/declaring-permissions/document.md). For details about how to obtain sensor data, see [Sensor Development](../../../../../system/hardware/sensor-service-kit/sensor/sensor-development-arkts/document.md).

import { Decimal } from '@kit.ArkTS';
import { sensor } from '@kit.SensorServiceKit';
import { BusinessError } from '@kit.BasicServicesKit';

let isSupported: boolean = false;
let getDeviceDegree: number = -1;
function getRealData(data: sensor.GravityResponse): number {
  let getDeviceDegree: number = 0;
  let x = data.x;
  let y = data.y;
  let z = data.z;
  if ((x \* x + y \* y) \* 3 < z \* z) {
    return getDeviceDegree;
  } else {
    try {
      let sd: Decimal = Decimal.atan2(y, -x);
      let sc: Decimal = Decimal.round(Number(sd) / 3.141592653589 \* 180);
      getDeviceDegree = 90 - Number(sc);
      getDeviceDegree = getDeviceDegree >= 0 ? getDeviceDegree % 360 : getDeviceDegree % 360 + 360;
    } catch (error) {
      let err = error as BusinessError;
      console.error(\`decimal failed, error: ${err.code}\`);
    }
  }
  return getDeviceDegree;
}

async function getGravity() : Promise<number> {
  let data: sensor.Sensor\[\];
  try {
    data = await sensor.getSensorList();
  } catch (error) {
    let err = error as BusinessError;
    console.error(\`getSensorList failed, error: ${err.code}\`);
    return -1; // Return the default value in the case of an exception.
  }

  for (let i = 0; i < data.length; i++) {
    if (data\[i\].sensorId === sensor.SensorId.GRAVITY) {
      isSupported = true;
      break;
    }
  }
  try {
    if (isSupported === true) {
      const promise: Promise<number> = new Promise((resolve) => {
        sensor.once(sensor.SensorId.GRAVITY, (data: sensor.GravityResponse) => {
          resolve(getRealData(data));
        });
      })
      return promise;
    } else {
      const promise: Promise<number> = new Promise((resolve) => {
        sensor.once(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
          resolve(getRealData(data as sensor.GravityResponse));
        });
      })
      return promise;
    }
  } catch (error) {
    let err = error as BusinessError;
    console.error(\`gePromise failed, error: ${err.code}\`);
    return -1; // Return the default value in the case of an exception.
  }
}

// Obtain the device rotation degree.
async function getCurrentDeviceDegree() : Promise<number> {
  getDeviceDegree = await getGravity(); // Use await.
  return getDeviceDegree;
}

#### Correcting the Video Orientation in Video Calls

During video calls between two devices, there might be discrepancies in how each device is held. To address this, it is recommended that you **correct the video orientation on the local device** before transmitting it to the remote device over the network. For details about how to correct the video orientation, see [Normalization of Preview Angles in Self-Drawing Scenarios](#section339313511321).

#### Troubleshooting

## Specifying the Size of XComponent to Prevent Image Distortion After Rotation

Image distortion can occur if the image resolution does not match the aspect ratio of the XComponent. For example, when the application layer specifies a 1920\*1080 (16:9) resolution for both portrait and landscape orientations, a raw image in a 4:3 aspect ratio is initially output, and then, the image will be cropped to fit the 16:9 aspect ratio before being passed to the application layer. As a result, no matter how the phone is oriented, the data received by the application layer will consistently be in a 16:9 aspect ratio. The specific illustration is as follows:

| 
Device and Lens Direction

 | 

Processing Diagram

 | 

XComponent Layout

 |
| :-- | :-- | :-- |
| 

**Device conditions:**

The mobile phone is in portrait mode, with the charging port facing downwards.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Screen rotation angle = 0°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 0
-   **Image preview rotation angle = 0° + 90° = 90°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/EezP72pQTQiqW5oXTw4Hog/en-us_image_0000002240380997.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2E8D09FA54D60D451E9C363B8E1D336ABDD24EB701DBB47B3268DD04D89CD2EE "Click to enlarge")

 | 

The output image is rotated 90 degrees relative to the final imaging, with the layout's width and height interchanged with the image's width and height.

 |
| 

**Device conditions:**

The mobile phone is in landscape mode, with the charging port facing rightward.

A rear camera is used to take photos.

**Angles determined:**

-   Lens installation angle of the rear camera = 90°
-   Screen rotation angle = 270°, [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties) = 3
-   **Image preview rotation angle = 270° + 90° = 360° = 0°**

 | 

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/Zv_8EbT2Sj-DKjGUssLupg/en-us_image_0000002205300142.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E18F0E21B900A298E167B5F625F8C4C10BA3D679415C6B6EBF645B5127456417 "Click to enlarge")

 | 

The output image aligns perfectly with the final imaging, maintaining a consistent aspect ratio between the layout and the image.

 |

As shown in the preceding figure, when the mobile phone switches from portrait to landscape orientation, the image output ratio is always 16:9, but the angle between the lens and the screen display orientation changes from 90 degrees to 0 degrees. Keeping the layout at a 9:16 ratio would distort the image when displaying 16:9 image data within a 9:16 space. To ensure the image displays correctly, the layout's aspect ratio should be adjusted to 16:9 in landscape mode.

To achieve this, listen for the width and height of the XComponent as state variables. Use [Window.on('windowSizeChange')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#onwindowsizechange7) to detect window changes and adjust the layout's aspect ratio based on the angle difference between the screen rotation (specified by [Display.rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-display#properties)) and the camera lens orientation (specified by **CameraDevice.cameraOrientation**). This ensures the layout dynamically adapts to window changes.

For implementation, in pages that involve switching between portrait and landscape modes, listen for window changes within the **aboutToAppear** lifecycle function.

import { bundleManager } from '@kit.AbilityKit';
import { display } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';
import { BusinessError, deviceInfo  } from '@kit.BasicServicesKit';

// ....
let previewOutput : camera.PreviewOutput; // Create a scenario-specific preview output stream.
let cameraDevice : camera.CameraDevice; // Select a camera device based on the use case.
@Entry
@Component
struct Index {
  @State mXComponentWidth: number = 1280;
  @State mXComponentHeight: number = 720;
  @State mRotate: number = 0;
  @State mConfigRatio: number = 16 / 9;
  private targetVersion: number = 0;
  private mWindowHeight = 0;
  private mWindowWidth = 0;

  private windowClass = (this.getUIContext().getHostContext() as common.UIAbilityContext).windowStage.getMainWindowSync();
  getBundleInfoForSelf() { // Obtain the build version of the application.
    let bundleFlags = bundleManager.BundleFlag.GET\_BUNDLE\_INFO\_WITH\_APPLICATION | bundleManager.BundleFlag.GET\_BUNDLE\_INFO\_WITH\_METADATA;
    try {
      bundleManager.getBundleInfoForSelf(bundleFlags).then((data) => {
        console.info(\`getBundleInfoForSelf successfully. Data: ${data.targetVersion}\`);
        this.targetVersion = data.targetVersion;
      }).catch((err: BusinessError) => {
        console.error(\`getBundleInfoForSelf failed ${err}\`);
      });
    } catch (err) {
      let message = (err as BusinessError).message;
      console.error(\`getBundleInfoForSelf failed ${message}\`);
    }
  }

isIsolateForSpecialType(): boolean { // Compatible with tablets of API versions earlier than 14.
    return deviceInfo.deviceType == "tablet" && this.targetVersion <= 50000013;
  }

  aboutToAppear(): void {
    this.updateXComponentSize();
    this.getBundleInfoForSelf();
    this.windowClass.on('windowSizeChange', (size) => {
      this.mWindowWidth = size.width;
      this.mWindowHeight = size.height;
      this.updateXComponentSize();
    });
    let rotation : number = 0;
    try {
      rotation = display.getDefaultDisplaySync().rotation;
      this.mRotate = rotation \* camera.ImageRotation.ROTATION\_90;
    } catch (error) {
      const err = error as BusinessError;
      console.error(\`Failed to get display rotation: ${err.code}, ${err.message}\`);
      this.mRotate = 0;
    }
    display.on('change', () => {
      if (this.mRotate!= rotation \* camera.ImageRotation.ROTATION\_90) {
        this.mRotate= rotation \* camera.ImageRotation.ROTATION\_90; // Obtain the screen rotation angle.
        this.updateXComponentSize();
        let imageRotation = this.getImageRotation();
        if (!imageRotation) {
          console.error(\`current get image rotation is undefined\`);
          return;
        }
        let previewRotation = previewOutput.getPreviewRotation(imageRotation); // previewOutput is the created preview stream.
        previewOutput.setPreviewRotation(previewRotation, false);
      }
    });
  }
  getImageRotation() : camera.ImageRotation | undefined {
    let displayRotation : number= 0;
    try {
      displayRotation = display.getDefaultDisplaySync().rotation
    } catch (error) {
      const err = error as BusinessError;
      console.error(\`Failed to get display rotation: ${err.code}, ${err.message}\`);
      return undefined;
    }
    let imageRotation = displayRotation \* camera.ImageRotation.ROTATION\_90;
    return imageRotation;
  }
  updateXComponentSize(): void {
    let angleDiff = (this.mRotate+ cameraDevice?.cameraOrientation) % 360;
    if (this.isIsolateForSpecialType()) { // If the device is a tablet and its API version is earlier than 14, this logic will be applied.
    if (angleDiff === 90 || angleDiff=== 270) {
    this.mXComponentWidth = this.mConfigRatio \* this.mWindowHeight;
    this.mXComponentHeight = this.mWindowHeight;
  } else {
    this.mXComponentWidth = this.mWindowWidth;
    this.mXComponentHeight = this.mConfigRatio \* this.mWindowWidth; //1920 \*1080
  }
 } else { // If the device is not a tablet or its API version is not earlier than 14, this logic will be applied.
    if (angleDiff === 90 || angleDiff=== 270) {
      this.mXComponentWidth = this.mWindowWidth;
      this.mXComponentHeight = this.mConfigRatio \* this.mWindowWidth; //1920 \*1080
    } else {
      this.mXComponentWidth = this.mConfigRatio \* this.mWindowHeight;
      this.mXComponentHeight = this.mWindowHeight;
    }
  }
  }

  async aboutToDisAppear(): Promise<void> {
    display.off('change');
    this.windowClass.off('windowSizeChange');
  // Stop the listening.
  }
  build() {
    // Add the UI processing logic based on the use case.
  }
}

In addition to specifying the width and height of the XComponent, you can achieve adaptive size display and centered cropping display of images by setting **renderFit** of the XComponent. For details, see [Render Fit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-renderfit#renderfit).

## Normalization of Preview Angles in Self-Drawing Scenarios

In self-drawing scenarios, for the rear camera, you can obtain the rotation angle by calling [getPreviewRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-previewoutput#getpreviewrotation12) and orient the image correctly. For the front camera, due to differences in horizontal and vertical mirroring, you need to first normalize the image angle of the front camera, orient the image correctly, and decide whether to perform mirroring based on service requirements.

Below is the PixelMap processing method:

import { camera } from '@kit.CameraKit'; 
import { BusinessError } from '@kit.BasicServicesKit';
import { image } from '@kit.ImageKit';
import { display } from '@kit.ArkUI';

let previewOutputReceiver: camera.PreviewOutput | undefined = undefined; // Define the callback stream.
let curCameraPosition = camera.CameraPosition.CAMERA\_POSITION\_FRONT; // Define the camera position (front camera used as an example).
//.....
function  onImageArrival(receiver: image.ImageReceiver): void {
  receiver.on('imageArrival', () => { // imageRecevier callback.
  // Obtain the image.
    receiver.readNextImage((err: BusinessError, nextImage: image.Image) => {
      if (err || nextImage === undefined) {
        console.error('readNextImage failed');
        return;
      }
    // Parse the image.
      nextImage.getComponent(image.ComponentType.JPEG, async (err: BusinessError, imgComponent: image.Component) => {
        if (err || imgComponent === undefined) {
          console.error('getComponent failed');
        }

        if (imgComponent.byteBuffer) {
        let width = nextImage.size.width; // Obtain the image width.
        let height = nextImage.size.height; // Obtain the image height.
        let stride = imgComponent.rowStride; // Obtain the image stride.
        // The value of stride is the same as that of width.
          if (stride == width) {
            let pixelMap = await image.createPixelMap(imgComponent.byteBuffer, {
              size: { height: height, width: width },
              srcPixelFormat: image.PixelMapFormat.NV21, // Here NV21 is used as an example.
            })
            updatePixelMap(pixelMap);
          } else {
          // The value of stride is different from that of width.
          const dstBufferSize = width \* height \* 1.5 // For example, for NV21 (images in YUV\_420\_SP format), the formula for calculating the YUV\_420\_SP memory is as follows: YUV\_420\_SP memory = Width \* Height + (Width \* Height)/2
            const dstArr = new Uint8Array(dstBufferSize)
            for (let j = 0; j < height \* 1.5; j++) {
              const srcBuf = new Uint8Array(imgComponent.byteBuffer, j \* stride, width)
              dstArr.set(srcBuf, j \* width)
            }
            let pixelMap = await image.createPixelMap(dstArr.buffer, {
              size: { height: height, width: width },
             srcPixelFormat: image.PixelMapFormat.NV21, // Here NV21 is used as an example.
            });
            updatePixelMap(pixelMap);
          }
        } else {
          console.error('byteBuffer is null');
        }
        // Release the resource when the buffer is not in use.
        // If an asynchronous operation is performed on the buffer, call nextImage.release() to release the resource after the asynchronous operation is complete.
        nextImage.release();
        console.info('image process done');
      })
    })
  })
}

async function  updatePixelMap(pixelMap: image.PixelMap): Promise<void> {
  let rotation : number = 0;
  try {
    rotation = display.getDefaultDisplaySync().rotation \* camera.ImageRotation.ROTATION\_90;
  } catch (error) {
    const err = error as BusinessError;
    console.error(\`Failed to get display rotation: ${err.code}, ${err.message}\`);
    return;
  }
  let angle = previewOutputReceiver?.getPreviewRotation(rotation);
  if (angle === undefined) {
    return;
  }
  // If setPreviewRotation has been called on previewOutput in display.on, you do not need to call it again here.
  previewOutputReceiver?.setPreviewRotation(angle);
  if (curCameraPosition === camera.CameraPosition.CAMERA\_POSITION\_FRONT) {
    if (rotation ===90 || rotation === 270) {
      angle = (angle + 180 ) % 360;
    }
    await pixelMap.rotate(angle);
    await pixelMap.flip(true, false);
  } else {
    await pixelMap.rotate(angle);
  }
}

## Cross-Device Adaptation

To ensure compatibility across multiple devices, perform the following steps:

1.  Select an appropriate preview resolution based on the screen ratio.
2.  Obtain a new ratio from the chosen preview resolution using the width and height.
3.  Calculate the width and height of the XComponent based on the new ratio. For details, see [Specifying the Size of XComponent to Prevent Image Distortion After Rotation](#section732372019415). Apply **mConfigRatio** to calculate the layout width and height.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/mrF3KRxKR0eItMQXs2moLw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062039Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CEB65123088D4211B61336264B079892EC4DF422811C2758234F825B63D85E13)
    
    For a foldable device, the screen ratio must be recalculated each time the foldable screen lens changes.
    
    let mConfigRatio: number = 16 / 9; // Set the initial resolution ratio. Here the 16:9 aspect ratio is used as an example.
    let reConfigType : number = 720;
    let previewProfileObj: camera.Profile = {
      format: 1003,
      size: {
        width: 1280,
        height: 720
      }
    };
    // Calculate the ratio based on the screen dimensions, longer side divided by the shorter side.
    function getConfigRation(cameraDevice: camera.CameraDevice, cameraManager: camera.CameraManager) : number {
      let previewProfile = getSurfaceSize(cameraDevice, mConfigRatio, cameraManager); // Obtain the resolution that is closest to the desired ratio.
      if (previewProfile === undefined || previewProfile.size === undefined) {
        return 0;
      }
      mConfigRatio = previewProfile.size.width / previewProfile.size.height; // Recalculate the display width and height using the new ratio.
      return mConfigRatio;
    }
    
    // Obtain the resolution that is closest to the screen dimensions.
    function getSurfaceSize(cameraDevice: camera.CameraDevice, configRatio: number, cameraManager: camera.CameraManager): camera.Profile | undefined {
      console.info(\`previewProfiles is ${configRatio}\`);
      let cameraOutputCapability =
        cameraManager.getSupportedOutputCapability(cameraDevice, camera.SceneMode.NORMAL\_PHOTO); // Here NORMAL\_PHOTO is used as an example.
      return getPreviewProfile(cameraOutputCapability, configRatio);
    }
    function getPreviewProfile(cameraOutputCapability: camera.CameraOutputCapability, configRatio: number): camera.Profile | undefined {
      let previewProfiles = cameraOutputCapability.previewProfiles;
      if (previewProfiles.length < 1) {
        return undefined;
      }
      console.info(\`previewProfiles this.foramt: ${previewProfileObj.format} configRatio = ${configRatio}\`);
      let optimalSize: camera.Profile|undefined;
      let minDiff = Number.MAX\_VALUE;
      // Calculate the screen's aspect ratio.
      for (let i = 0; i < previewProfiles.length; i++) {
        if (previewProfiles\[i\].format !== previewProfileObj.format) {
          continue;
        }
        let ratio = previewProfiles\[i\].size.width / previewProfiles\[i\].size.height; // 1088\*1080
        // Check whether the aspect ratio is within an acceptable range.
        if (Math.abs(ratio - configRatio) > 0.2) continue; // You can adjust the error margin of 0.2 as needed.
        // Select the resolution that is closest to the desired ratio.
        if (Math.abs(previewProfiles\[i\].size.height - reConfigType) < minDiff) {
          optimalSize = previewProfiles\[i\];
          minDiff = Math.abs(previewProfiles\[i\].size.height - reConfigType);
        }
      }
    
      // If no suitable resolution is found, select the first available one.
      if (optimalSize === undefined) {
        minDiff = Number.MAX\_VALUE;
        for (let i = 0; i < previewProfiles.length; i++) {
          if (previewProfiles\[i\].format !== previewProfileObj.format) {
            continue;
          }
          if (Math.abs(previewProfiles\[i\].size.height - reConfigType) < minDiff) { // 720
            optimalSize = previewProfiles\[i\];
            minDiff = Math.abs(previewProfiles\[i\].size.height - reConfigType);
          }
        }
      }
      return optimalSize;
    }
    

## No Mirroring During Photo Capture

Change the **mirror** setting in [PhotoCaptureSetting](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-camera-i#photocapturesetting).

// this.photoOutput represents the photo output, and this.getDeviceDegree represents the gravity angle.
let photoSettings: camera.PhotoCaptureSetting = {
  quality: camera.QualityLevel.QUALITY\_LEVEL\_HIGH,
      mirror: this.photoOutput?.isMirrorSupported() // Check whether mirroring for photos is supported. The value true means that mirroring is supported, and false means the opposite.
};
 // ... Omitted code for obtaining the settings.
this.photoRotation = getPhotoRotation(this.photoOutput!!,this.getDeviceDegree)
    photoSettings.rotation = this.photoRotation // Specify the rotation angle for the photo.
