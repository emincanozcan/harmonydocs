# @correctness/audio-interrupt-check

(Suggestion) During playback or recording, applications listen for audio focus events and take measures after receiving audio interruption events.

To improve [audio and video playback](../../../../../../media/audio-kit/audio-focus-and-audio-session-management/introduction-to-audio-focus/document.md#handling-audio-focus-changes) experience, you are advised to change the value first.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/audio-interrupt-check": "error"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import { audio } from '@kit.AudioKit';
import { media } from '@kit.MediaKit';
import { BusinessError } from '@kit.BasicServicesKit';
// An identifier specifying whether the audio stream is being played. In actual development, this parameter corresponds to the module related to the audio playback state.
let isPlay: boolean;
// An identifier specifying whether to duck the volume down. In actual development, this parameter corresponds to the module related to the audio volume.
let isDucked: boolean;
// An identifier specifying whether the start operation is successful.
let started: boolean;
media.createAVPlayer((error: BusinessError, player) => {
  if (player) {
    console.info('Succeeded in creating AVPlayer');
        player.on('audioInterrupt', (interruptEvent: audio.InterruptEvent)=>{
      // When audio focus changes, the AudioRenderer receives the interruptEvent callback and performs processing based on the content in the callback.
      // 1. (Optional) The AudioRenderer reads the value of interruptEvent.forceType to see whether the system has forcibly performed the operation.
      // Note: In the default focus strategy, INTERRUPT\_HINT\_RESUME maps to the force type INTERRUPT\_SHARE, and others map to INTERRUPT\_FORCE. Therefore, the value of forceType does not need to be checked.
      // 2. (Mandatory) The AudioRenderer then reads the value of interruptEvent.hintType and performs corresponding processing.
      if (interruptEvent.forceType === audio.InterruptForceType.INTERRUPT\_FORCE) {
        // If the value of interruptEvent.forceType is INTERRUPT\_FORCE, the system has performed audio-related processing, and the application needs to update its state and make adjustments accordingly.
        switch (interruptEvent.hintType) {
          case audio.InterruptHint.INTERRUPT\_HINT\_PAUSE:
            // The system has paused the audio stream (focus is temporarily lost). To ensure state consistency, the application needs to switch to the audio paused state.
            // Temporarily losing focus: After other audio streams release focus, the current audio stream will receive the audio focus event corresponding to resume and automatically resume the playback.
            // A simplified processing indicating several operations for switching the application to the audio paused state.
            isPlay = false;
            break;
          case audio.InterruptHint.INTERRUPT\_HINT\_STOP:
            // The system has stopped the audio stream (focus is permanently lost). To ensure state consistency, the application needs to switch to the audio paused state.
            // Permanently losing focus: No audio focus event will be received. The user must manually trigger the operation to resume playback.
            // A simplified processing indicating several operations for switching the application to the audio paused state.
            isPlay = false;
            break;
          case audio.InterruptHint.INTERRUPT\_HINT\_DUCK:
            // The system has ducked the volume down (to 20% of the normal volume by default).
            // A simplified processing indicating several operations for switching the application to the volume decreased state.
            isDucked = true;
            break;
          case audio.InterruptHint.INTERRUPT\_HINT\_UNDUCK:
            // The system has restored the audio volume to normal.
            // A simplified processing indicating several operations for switching the application to the normal volume state.
            isDucked = false;
            break;
          default:
            break;
        }
      } else if (interruptEvent.forceType === audio.InterruptForceType.INTERRUPT\_SHARE) {
        // If the value of interruptEvent.forceType is INTERRUPT\_SHARE, the application can take action or ignore as required.
        switch (interruptEvent.hintType) {
          case audio.InterruptHint.INTERRUPT\_HINT\_RESUME:
            // The paused audio stream can be played. It is recommended that the application continue to play the audio stream and switch to the audio playing state.
            // If the application does not want to continue the playback, it can ignore the event.
            // To continue the playback, the application needs to call start(), and use the identifier variable started to record the execution result of start().
            isPlay = true;
            started = true;
            break;
          default:
            break;
        }
      }
    });
    player.on('audioOutputDeviceChangeWithInfo', ()=>{
        console.error(\`createAVPlayer audioOutputDeviceChangeWithInfo\`);
    });
  } else {
    console.error(\`Failed to create AVPlayer, error message:${error.message}\`);
  }
});

#### Example of Incorrect Code

import { media } from '@kit.MediaKit';
import { BusinessError } from '@kit.BasicServicesKit';
export class AudioInterruptReport {
  demoCallBack() {
    media.createAVPlayer((error: BusinessError, player) => {
      if (player) {
        player.on('audioOutputDeviceChangeWithInfo', ()=>{
            console.error(\`createAudioRenderer outputDeviceChangeWithInfo\`);
        })
        console.info('Succeeded in creating AVPlayer');
      } else {
        console.error(\`Failed to create AVPlayer, error message:${error.message}\`);
      }
    });
  }
}

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
