# Using AVScreenCapture in Custom Scenarios

AVScreenCapture enables applications to implement scenario-based custom configurations. Refer to the guidelines below for specific setup instructions.

#### Setting Screen Capture Strategies

## Cellular Call Handling

Starting from API version 20, cellular call handling is supported.

Call [OH\_AVScreenCapture\_StrategyForKeepCaptureDuringCall](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_strategyforkeepcaptureduringcall) to set whether screen capture continues during cellular calls.

OH\_AVScreenCapture\_CaptureStrategy\* strategy = OH\_AVScreenCapture\_CreateCaptureStrategy();
OH\_AVScreenCapture\_StrategyForKeepCaptureDuringCall(strategy, true);
OH\_AVScreenCapture\_SetCaptureStrategy(capture, strategy);

## B-Frame Encoding Control

Starting from API version 20, you can set whether to use B-frame encoding.

Call [OH\_AVScreenCapture\_StrategyForBFramesEncoding](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_strategyforbframesencoding) to enable B-frame encoding, which helps reduce the size of captured files.

OH\_AVScreenCapture\_CaptureStrategy\* strategy = OH\_AVScreenCapture\_CreateCaptureStrategy();
OH\_AVScreenCapture\_StrategyForBFramesEncoding(strategy, true);
OH\_AVScreenCapture\_SetCaptureStrategy(capture, strategy);

## Screen Capture Picker Control

Starting from API version 20, you can set whether the screen capture picker should display.

Call [OH\_AVScreenCapture\_StrategyForPickerPopUp](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_strategyforpickerpopup) to set whether to display the screen capture picker.

OH\_AVScreenCapture\_CaptureStrategy\* strategy = OH\_AVScreenCapture\_CreateCaptureStrategy();
OH\_AVScreenCapture\_StrategyForPickerPopUp(strategy, true);
OH\_AVScreenCapture\_SetCaptureStrategy(capture, strategy);

#### Setting Rotation Adaptation

Starting from API version 20, you can set rotation adaptation.

Call [OH\_AVScreenCapture\_StrategyForCanvasFollowRotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_strategyforcanvasfollowrotation) to set whether screen capture automatically follows screen rotation.

After this API is called, you do not need to call [OH\_AVScreenCapture\_ResizeCanvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_resizecanvas) to manually change the resolution.

OH\_AVScreenCapture\_CaptureStrategy\* strategy = OH\_AVScreenCapture\_CreateCaptureStrategy();
// Set StrategyForCanvasFollowRotation to true to enable automatic rotation following. This will automatically adjust the virtual screen size after a rotation, ensuring the output follows the rotation promptly.
OH\_AVScreenCapture\_StrategyForCanvasFollowRotation(strategy, true);
OH\_AVScreenCapture\_SetCaptureStrategy(capture, strategy);

#### Setting Microphone Control

Call [OH\_AVScreenCapture\_SetMicrophoneEnabled](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_setmicrophoneenabled) to enable or disable the microphone during screen capture. The microphone is enabled by default.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/7XvHbAsqQDWNKjzg4YZw3g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062043Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BF2497A5B1D95354B4B65B2DE2BF8DAF5A88F6C94312CE8F9FFB9C6910BA6429)

To use the microphone during screen capture, you must:

-   Configure the ohos.permission.MICROPHONE permission. For details, see [Requesting User Authorization](../../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/requesting-user-authorization/document.md).
-   Apply for a continuous task. For details, see [Continuous Task](../../../../../../application-framework/background-tasks-kit/continuous-task-arkts/document.md).

bool isMic = true;
OH\_AVScreenCapture\_SetMicrophoneEnabled(capture, isMic);

#### Setting Privacy Mode

Starting from API version 20, you can call [OH\_AVScreenCapture\_StrategyForPrivacyMaskMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_strategyforprivacymaskmode) to set the privacy window masking mode for screen capture.

// The value 0 means that the full-screen masking mode is used, and 1 means that the window masking mode is used. The default value is full-screen masking mode.
int value = 0;
OH\_AVScreenCapture\_CaptureStrategy\* strategy = OH\_AVScreenCapture\_CreateCaptureStrategy();
OH\_AVScreenCapture\_StrategyForPrivacyMaskMode(strategy, value);
OH\_AVScreenCapture\_SetCaptureStrategy(capture, strategy);

Starting from API version 12, you can call [OH\_AVScreenCapture\_SkipPrivacyMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_skipprivacymode) to set windows exempt from privacy masking during screen capture. Currently, you must pass all privacy child window and main window IDs. Pass an empty array to cancel privacy mode exemptions.

std::vector<int> windowIdsSkipPrivacy = {};
OH\_AVScreenCapture\_SkipPrivacyMode(capture, &windowIdsSkipPrivacy\[0\],
    static\_cast<int32\_t>(windowIdsSkipPrivacy.size()));

#### Setting the Capture Area

Starting from API version 20, you can configure the capture area.

Call [OH\_AVScreenCapture\_SetCaptureArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_setcapturearea) to set the coordinates and size of the area to capture. The example below creates a 100 px \* 100 px rectangle area starting at (0, 0). This API can be called both before and after capture starts.

OH\_Rect\* region = new OH\_Rect;
    region->x = 0;
    region->y = 0;
    region->width = 100;
    region->height = 100;
uint64\_t regionDisplayId = 0; // ID of the display where the rectangle area is located.
OH\_AVScreenCapture\_SetCaptureArea(capture, regionDisplayId, region);

#### Setting Cursor Visibility

Starting from API version 15, you can set cursor visibility during capture.

Call [OH\_AVScreenCapture\_ShowCursor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_showcursor) to set cursor visibility during capture. This API can be called both before and after capture starts.

OH\_AVScreenCapture\_ShowCursor(capture, false);

#### Setting the Maximum Frame Rate

Starting from API version 14, you can set the maximum frame rate.

Call [OH\_AVScreenCapture\_SetMaxVideoFrameRate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_setmaxvideoframerate) to set the maximum frame rate for screen capture. This API must be called after capture starts.

OH\_AVScreenCapture\_SetMaxVideoFrameRate(capture, 20);

#### Setting Screen Resolution

Call [OH\_AVScreenCapture\_ResizeCanvas](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_resizecanvas) to adjust the screen capture resolution. This API must be called after capture starts, and resolution values are constrained to specific ranges.

OH\_AVScreenCapture\_ResizeCanvas(capture, 768, 1280);

#### Setting Content Filtering

Filter specific audio and windows during screen capture.

Call [OH\_AVScreenCapture\_ContentFilter\_AddAudioContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_contentfilter_addaudiocontent) to exclude specific audio types, including system sounds and the application's own audio.

Call [OH\_AVScreenCapture\_ContentFilter\_AddWindowContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h#oh_avscreencapture_contentfilter_addwindowcontent) to exclude specific windows by their window IDs.

OH\_AVScreenCapture\_ContentFilter \*contentFilter= OH\_AVScreenCapture\_CreateContentFilter();
// Filter notification sounds.
OH\_AVScreenCapture\_ContentFilter\_AddAudioContent(contentFilter, OH\_SCREEN\_CAPTURE\_NOTIFICATION\_AUDIO);
// Exclude specific window IDs.
std::vector<int> windowIdsExclude = {};
OH\_AVScreenCapture\_ContentFilter\_AddWindowContent(contentFilter, &windowIdsExclude\[0\],
    static\_cast<int32\_t>(windowIdsExclude.size()));

OH\_AVScreenCapture\_ExcludeContent(capture, contentFilter);

#### Additional Resources

-   API reference: For details, see [native\_avscreen\_capture.h](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-avscreen-capture-h).
    
-   Sample project: This sample demonstrates screen capture using the AVScreenCapture component APIs. For details, see [Screen Capture](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample).
