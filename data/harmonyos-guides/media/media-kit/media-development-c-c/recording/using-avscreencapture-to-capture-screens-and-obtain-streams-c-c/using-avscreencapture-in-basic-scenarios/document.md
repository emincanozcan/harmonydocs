# Using AVScreenCapture in Basic Scenarios

Screen capture enables you to collect screen data for scenarios like screen recording, meeting sharing, and live streaming. By calling the C APIs of the [AVScreenCapture](../../../../about-this-kit/document.md#avscreencapture) module, you can collect audio and video data from both internal and external sources. The AVScreenCapture module works with the Window and Graphics modules to complete video capture.

Starting from API version 22, the following capabilities are introduced to screen capture on PCs/2-in-1 devices:

-   Capture while the screen is off but not locked: This requires the ohos.permission.TIMEOUT\_SCREENOFF\_DISABLE\_LOCK permission. For details about the permission configuration, see [Declaring Permissions](../../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/declaring-permissions/document.md).
-   Capture without privacy protection pop-ups: This requires the ohos.permission.CUSTOM\_SCREEN\_RECORDING permission. For details about the permission configuration, see [Requesting Restricted Permissions](../../../../../../system/security/application-access-control/application-permission-management/application-permissions/restricted-permissions/document.md).

#### Workflow Overview

Basic screen capture involves creating an AVScreenCapture instance, configuring audio and video parameters, setting callbacks, starting and stopping capture, processing results, and releasing resources.

On this basis, you can implement advanced configurations for specific scenarios like video recording or live streaming. For details, see [Using AVScreenCapture in Custom Scenarios](../using-avscreencapture-in-custom-scenarios/document.md).

The following figure shows the basic workflow.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/jP2CQn7lS0qJSHZikbQjrw/en-us_image_0000002568764919.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062043Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E5E87FC1F97D883BB79164D8334014CB58476A2532F6879248EB2B3EB00C561C)

The captured screen content can be output in the following forms:

-   As files: The captured content can be saved as a file, which can be played or shared.
    
-   As streams: The stream can be processed based on the scenario. For example, the stream can be transferred to other modules for desktop sharing or live video streaming.
    

#### Constraints

-   When using AVScreenCapture, you must be aware of its state transitions. APIs should only be called in the appropriate states, as calling them in an incorrect state will cause errors. You should check the state before attempting transitions to avoid exceptions.
    
-   When screen capture starts, a privacy protection pop-up is displayed, containing the **Hide private content** option. If this option is selected, private information (such as banner notifications, the control panel, or call screen) will be masked. The specific private information may vary by product. The actual captured result prevails.
    
    Privacy protection pop-up:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/BBnOeB7MQxCzpkn2Zx12UQ/en-us_image_0000002537765194.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062043Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=23DB456B3114A25379E7A5A5F4CBD5C2F4843C4B52047729731BF009D29A398D)
    

#### General Development Steps

## Importing Dependencies

Link the dynamic libraries in the CMake script.

target\_link\_libraries(entry PUBLIC libnative\_avscreen\_capture.so libnative\_buffer.so libnative\_media\_core.so)

Add the header files.

#include "napi/native\_api.h"
#include <multimedia/player\_framework/native\_avscreen\_capture.h>
#include <multimedia/player\_framework/native\_avscreen\_capture\_base.h>
#include <multimedia/player\_framework/native\_avscreen\_capture\_errors.h>
#include <multimedia/player\_framework/native\_avbuffer.h>
#include <native\_buffer/native\_buffer.h>
#include <vector>

## Creating an AVScreenCapture Instance

Instantiate the object by creating an [OH\_AVScreenCapture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-avscreencapture) instance by calling [OH\_AVScreenCapture\_Create](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_create).

OH\_AVScreenCapture\* capture = OH\_AVScreenCapture\_Create();

## Configuring Audio Capture Parameters

After creating the AVScreenCapture instance, configure the required audio parameters [OH\_AudioInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-audioinfo), including internal audio information, microphone audio information [OH\_AudioCaptureInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-audiocaptureinfo), and output specifications [OH\_AudioEncInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-audioencinfo).

If microphone audio capture needs to be configured, do as follows:

-   Configure the ohos.permission.MICROPHONE permission. For details, see [Requesting User Authorization](../../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/requesting-user-authorization/document.md).
-   Apply for a continuous task. For details, see [Continuous Task](../../../../../../application-framework/background-tasks-kit/continuous-task-arkts/document.md).

When you save the captured content to a file, only internal capture is enabled by default. The microphone can be dynamically enabled or disabled during capture. Once enabled, both internal and external (microphone) audio can be recorded simultaneously.

Internal audio information must be configured. Microphone audio information can be set as needed based on the actual scenario.

// Microphone capture information. If both internal and microphone audio are set, their parameters must be consistent.
OH\_AudioCaptureInfo micCapInfo = {
    .audioSampleRate = 48000,
    .audioChannels = 2,
    .audioSource = OH\_MIC
};
// Internal audio capture information, which is mandatory. If both internal and microphone audio are set, their parameters must be consistent.
OH\_AudioCaptureInfo innerCapInfo = {
    .audioSampleRate = 48000,
    .audioChannels = 2,
    .audioSource = OH\_ALL\_PLAYBACK
};
//Configure audio output specifications for screen capture. audioBitrate ensures that the bit rate of the output file matches the expected bit rate and has no strong correlation with audioSampleRate.
OH\_AudioEncInfo audioEncInfo = {
    .audioBitrate = 48000,
    .audioCodecformat = OH\_AAC\_LC
};
OH\_AudioInfo audioInfo = {
    .micCapInfo = micCapInfo,
    .innerCapInfo = innerCapInfo,
    .audioEncInfo = audioEncInfo
};
// You can set the microphone switch separately.
bool isMic = true;
OH\_AVScreenCapture\_SetMicrophoneEnabled(capture, isMic);

## Configuring Video Capture Parameters

The video capture information [OH\_VideoInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-videoinfo) includes the input specifications [OH\_VideoCaptureInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-videocaptureinfo) and output specifications [OH\_VideoEncInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-videoencinfo).

// Input specifications for screen capture.
OH\_VideoCaptureInfo videoCapInfo = {
    .videoFrameWidth = 768,
    .videoFrameHeight = 1280,
    .videoSource = OH\_VIDEO\_SOURCE\_SURFACE\_RGBA
 };
// Output specifications for screen capture.
OH\_VideoEncInfo videoEncInfo = {
    .videoCodec = OH\_H264,
    .videoBitrate = 2000000,
    .videoFrameRate = 30
 };
OH\_VideoInfo videoInfo = {
    .videoCapInfo = videoCapInfo,
    .videoEncInfo = videoEncInfo
};

## Initializing the AVScreenCapture Instance Configuration

The AVScreenCapture instance configuration [OH\_AVScreenCaptureConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-avscreencaptureconfig) includes the capture data format [OH\_VideoInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-videoinfo), audio and video capture parameters [OH\_AudioInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-audioinfo), and screen capture mode [OH\_CaptureMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_capturemode), which can be **OH\_CAPTURE\_HOME\_SCREEN**, **OH\_CAPTURE\_SPECIFIED\_SCREEN**, or **OH\_CAPTURE\_SPECIFIED\_WINDOW**.

After configuration, call [OH\_AVScreenCapture\_Init](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_init) to apply the settings to the [OH\_AVScreenCapture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-avscreencapture-oh-avscreencapture) instance.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/yFVmInk-QKyzf_hmgGk6CA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062043Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B01F169E3CAE2AC9084915C8AC610B9456261D9334544526B42EE6F824E7A192)

On PCs/2-in-1 devices, different screen capture modes trigger different pop-up behaviors. For details, see [PC/2-in-1 Pop-up Mode Configuration](#pc2-in-1-pop-up-mode-configuration).

// Initialize the screen capture parameters and pass an OH\_AVScreenCaptureConfig struct.
OH\_AVScreenCaptureConfig config = {
    .dataType = OH\_ORIGINAL\_STREAM,
    .audioInfo = audioInfo,
    .captureMode = OH\_CAPTURE\_HOME\_SCREEN, // Set the screen capture mode.
    .videoInfo = videoInfo
};
OH\_AVScreenCapture\_Init(capture, config);

## Setting Callbacks for Data Updates, State Changes, and Error Reporting

Callback functions are used to listen for events during screen capture, such as errors, audio/video stream generation, and state changes. For details, [Error Callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_avscreencaptureonerror), [Status Callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_setstatecallback), and [Data Obtaining Callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_setdatacallback).

// Set callbacks.
// OnError(), a callback function invoked when an error occurs.
void OnError(OH\_AVScreenCapture \*capture, int32\_t errorCode, void \*userData) {
    (void)capture;
    // Handle the event based on the error code.
    (void)errorCode;
    (void)userData;
}

// OnStateChange(), a callback function invoked when the state changes.
void OnStateChange(struct OH\_AVScreenCapture \*capture, OH\_AVScreenCaptureStateCode stateCode, void \*userData) {
    (void)capture;
    if (stateCode == OH\_AVScreenCaptureStateCode::OH\_SCREEN\_CAPTURE\_STATE\_CANCELED) { // Modify the state code as required.
        // Process the screen capture state change.
    }
    (void)userData;
}

// Obtain and process the OnBufferAvailable() callback function of the original audio and video stream data.
void OnBufferAvailable(OH\_AVScreenCapture \*capture, OH\_AVBuffer \*buffer, OH\_AVScreenCaptureBufferType bufferType, int64\_t timestamp, void \*userData) {
    // Screen capture is in progress.
}
int \*userData = nullptr;// User-defined data.
OH\_AVScreenCapture\_SetErrorCallback(capture, OnError, userData);
OH\_AVScreenCapture\_SetStateCallback(capture, OnStateChange, userData);
OH\_AVScreenCapture\_SetDataCallback(capture, OnBufferAvailable, userData);

## Starting Screen Capture

After screen capture is started by calling [OH\_AVScreenCapture\_StartScreenCapture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_startscreencapture), the system begins capturing the raw stream. Use the [OH\_AVScreenCapture\_OnBufferAvailable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_avscreencapture_onbufferavailable) callback to listen for stream generation and the [OH\_AVScreenCapture\_OnStateChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_avscreencapture_onstatechange) callback to listen for state changes.

Within the callbacks, you can call [OH\_AVScreenCapture\_AcquireAudioBuffer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_acquireaudiobuffer) to obtain the audio stream and [OH\_AVScreenCapture\_AcquireVideoBuffer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_acquirevideobuffer) to obtain the video stream.

OH\_AVScreenCapture\_StartScreenCapture(capture);

## Processing Captured Data

Depending on the audio and video capture parameters, different data streams are generated, including video streams, internal audio streams, and microphone audio streams. You can process these according to your scenario, such as routing the streams to other modules for desktop sharing or live video streaming.

bool IsCaptureStreamRunning = true;
// Obtain and process the OnBufferAvailable() callback function of the original audio and video stream data.
void OnBufferAvailable(OH\_AVScreenCapture \*capture, OH\_AVBuffer \*buffer, OH\_AVScreenCaptureBufferType bufferType, int64\_t timestamp, void \*userData) {
    // Screen capture is in progress.
    if (IsCaptureStreamRunning) {
        if (bufferType == OH\_SCREEN\_CAPTURE\_BUFFERTYPE\_VIDEO) {
            // Video buffer.
            OH\_NativeBuffer \*nativeBuffer = OH\_AVBuffer\_GetNativeBuffer(buffer);
            if (nativeBuffer != nullptr && capture != nullptr) {
                // Obtain the buffer capacity.
                int bufferLen = OH\_AVBuffer\_GetCapacity(buffer);

                // Obtain the buffer attribute.
                OH\_AVCodecBufferAttr info;
                OH\_AVBuffer\_GetBufferAttr(buffer, &info);

                // Obtain the native buffer configuration.
                OH\_NativeBuffer\_Config config;
                OH\_NativeBuffer\_GetConfig(nativeBuffer, &config);

                // Obtain the buffer address.
                uint8\_t \*buf = OH\_AVBuffer\_GetAddr(buffer);
                if (buf == nullptr) {
                    return;
                }
                // Use the buffer data.

                // The reference count of the native buffer is decremented by 1. When the reference count reaches 0, the buffer is released.
                OH\_NativeBuffer\_Unreference(nativeBuffer);
            }
        } else if (bufferType == OH\_SCREEN\_CAPTURE\_BUFFERTYPE\_AUDIO\_INNER) {
            // Buffer for internal recording.
            // Obtain the buffer attribute.
            OH\_AVCodecBufferAttr info;
            OH\_AVBuffer\_GetBufferAttr(buffer, &info);

            // Obtain the buffer capacity.
            int bufferLen = OH\_AVBuffer\_GetCapacity(buffer);

            // Obtain the buffer address.
            uint8\_t \*buf = OH\_AVBuffer\_GetAddr(buffer);
            if (buf == nullptr) {
                return;
            }
            // Use the buffer data.
        } else if (bufferType == OH\_SCREEN\_CAPTURE\_BUFFERTYPE\_AUDIO\_MIC) {
            // Microphone buffer.
            // Obtain the buffer capacity.
            int bufferLen = OH\_AVBuffer\_GetCapacity(buffer);

            // Obtain the buffer address.
            uint8\_t \*buf = OH\_AVBuffer\_GetAddr(buffer);
            if (buf == nullptr) {
                return;
            }
            // Use the buffer data.
        }
    }
}

## Stopping Screen Capture

Call [OH\_AVScreenCapture\_StopScreenCapture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_stopscreencapture) to stop screen capture or sharing and release the microphone.

// Stop screen capture.
OH\_AVScreenCapture\_StopScreenCapture(capture);

## Releasing Resources

Call [OH\_AVScreenCapture\_Release](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_release) to release the created OH\_AVScreenCapture instance. This must be done after screen capture is stopped.

// Release screen capture resources.
OH\_AVScreenCapture\_Release(capture);

#### PC/2-in-1 Pop-up Mode Configuration

The system provides the following screen capture modes: [Capturing a Specified Screen](#capturing-a-specified-screen), [Capturing the Main Screen](#capturing-the-main-screen), and [Capturing a Specified Window](#capturing-a-specified-window-recommended).

The screen capture mode uses the display ID (**displayId**) and window ID (**missionIds**). For details about how to obtain the display ID and window ID, see [Obtaining displayId](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-oh-display-manager-h#oh_nativedisplaymanager_createalldisplays) and [Obtaining missionIds](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#getwindowproperties9).

## Capturing a Specified Screen

This is the [OH\_CAPTURE\_SPECIFIED\_SCREEN](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_capturemode) mode.

In this mode, after screen capture starts, the PC/2-in-1 device displays a pop-up for selecting the content to share. By default, the screen corresponding to the **videoCapInfo.displayId** parameter is selected. If the window corresponding to the provided **displayId** does not exist, no selection is made.

// Configure the screen capture width and height in config based on the PC's or 2-in-1 device's resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = 2880;
config.videoInfo.videoCapInfo.videoFrameHeight = 1920;

// Set the screen capture mode to OH\_CAPTURE\_SPECIFIED\_SCREEN and pass a display ID.
config.captureMode = OH\_CAPTURE\_SPECIFIED\_SCREEN;
config.videoInfo.videoCapInfo.displayId = 0;

## Capturing the Main Screen

This is the [OH\_CAPTURE\_HOME\_SCREEN](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_capturemode) mode.

In this mode, after screen capture starts, the PC/2-in-1 device does not display a pop-up for selecting the content to share. Instead, it displays a privacy protection pop-up. The configured **videoCapInfo.displayId** parameter does not take effect, and the display ID of the main screen is used by default.

// Configure the screen capture width and height in config based on the PC's or 2-in-1 device's resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = 2880;
config.videoInfo.videoCapInfo.videoFrameHeight = 1920;

// Set the screen capture mode to OH\_CAPTURE\_HOME\_SCREEN and pass a display ID.
config.captureMode = OH\_CAPTURE\_HOME\_SCREEN;

## Capturing a Specified Window (Recommended)

This is the [OH\_CAPTURE\_SPECIFIED\_WINDOW](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-base-h#oh_capturemode) mode.

The application should configure the screen capture height and width values according to the PC/2-in-1 device resolution and pass the display ID.

To capture a specific window, the target window ID must be set. In this scenario, after screen capture starts, the PC/2-in-1 device displays a pop-up for selecting the content to share, and the specified window is selected by default.

// Configure the screen capture width and height in config based on the PC's or 2-in-1 device's resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = 2880;
config.videoInfo.videoCapInfo.videoFrameHeight = 1920;

// Set the screen capture mode to OH\_CAPTURE\_SPECIFIED\_WINDOW and pass a display ID.
config.captureMode = OH\_CAPTURE\_SPECIFIED\_WINDOW;
config.videoInfo.videoCapInfo.displayId = 0;

// (Optional) Pass a window ID if you want to capture a specific window.
std::vector<int32\_t> missionIds = {61}; // Window 61 is selected in the picker by default.
config.videoInfo.videoCapInfo.missionIDs = &missionIds\[0\];
config.videoInfo.videoCapInfo.missionIDsLen = static\_cast<int32\_t>(missionIds.size());

To capture multiple windows simultaneously, pass a list of the desired window IDs. In this scenario, the PC/2-in-1 device does not display a pop-up for selecting the content to share. Instead, it displays the privacy protection pop-up.

// Configure the screen capture width and height in config based on the PC's or 2-in-1 device's resolution.
config.videoInfo.videoCapInfo.videoFrameWidth = 2880;
config.videoInfo.videoCapInfo.videoFrameHeight = 1920;

// Set the screen capture mode to OH\_CAPTURE\_SPECIFIED\_WINDOW and pass a display ID.
config.captureMode = OH\_CAPTURE\_SPECIFIED\_WINDOW;
config.videoInfo.videoCapInfo.displayId = 0;

// Pass multiple window IDs.
vector<int32\_t> missionIds = {60, 61}; // Windows 60 and 61 are to be captured simultaneously.
config.videoInfo.videoCapInfo.missionIDs = &missionIds\[0\];
config.videoInfo.videoCapInfo.missionIDsLen = static\_cast<int32\_t>(missionIds.size());

#### Additional Resources

-   API reference: For details, see [native\_avscreen\_capture.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h).
    
-   Sample project: This sample demonstrates screen capture using the AVScreenCapture component APIs. For details, see [Screen Capture](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample).
