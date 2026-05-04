# @correctness/audio-pause-or-mute-check

(Suggestion) Applications listen for audio device changes while audio is playing.

To improve [audio and video playback](../../../../../../media/audio-kit/audio-device-routing-management/handling-output-device-changes-gracefully/document.md#device-change-reason) experience, you are advised to change the value first.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/audio-pause-or-mute-check": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import { media } from '@kit.MediaKit';
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
export class AudioPauseNoReport {
  demoCallBack() {
    let audioStreamInfo1: audio.AudioStreamInfo = {
      samplingRate: audio.AudioSamplingRate.SAMPLE\_RATE\_44100,
      channels: audio.AudioChannel.CHANNEL\_1,
      sampleFormat: audio.AudioSampleFormat.SAMPLE\_FORMAT\_S16LE,
      encodingType: audio.AudioEncodingType.ENCODING\_TYPE\_RAW
    };
    let audioRendererInfo: audio.AudioRendererInfo = {
      usage: audio.StreamUsage.STREAM\_USAGE\_VOICE\_COMMUNICATION,
      rendererFlags: 0
    };
    let audioRendererOptions: audio.AudioRendererOptions = {
      streamInfo: audioStreamInfo1,
      rendererInfo: audioRendererInfo
    };
    media.createAVPlayer((error: BusinessError, player) => {
      if (player) {
        player.on('audioInterrupt', (interruptEvent: audio.InterruptEvent)=>{
          console.info('Succeeded');
        });
        player.on('audioOutputDeviceChangeWithInfo', ()=>{
          console.error(\`createAVPlayer audioOutputDeviceChangeWithInfo\`);
        });
        console.info('Succeeded in creating AVPlayer.');
      } else {
        console.error(\`Failed to create AVPlayer, error message:${error.message}\`);
      }
    });
    audio.createAudioRenderer(audioRendererOptions,(err, audioRenderer: audio.AudioRenderer) => {
      if (err) {
        console.error(\`AudioRenderer Created: Error: ${err}\`);
      } else {
        audioRenderer.on('audioInterrupt', (interruptEvent: audio.InterruptEvent)=>{
          console.info('Succeeded');
        });
        audioRenderer.on('outputDeviceChangeWithInfo', ()=>{
          console.error(\`createAudioRenderer outputDeviceChangeWithInfo\`);
        })
        console.info('AudioRenderer Created: Success: SUCCESS');
      }
    });
  }
}

#### Example of Incorrect Code

import { media } from '@kit.MediaKit';
import { audio } from '@kit.AudioKit';
import { BusinessError } from '@kit.BasicServicesKit';
let audioStreamInfo1: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE\_RATE\_44100,
  channels: audio.AudioChannel.CHANNEL\_1,
  sampleFormat: audio.AudioSampleFormat.SAMPLE\_FORMAT\_S16LE,
  encodingType: audio.AudioEncodingType.ENCODING\_TYPE\_RAW
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM\_USAGE\_VOICE\_COMMUNICATION,
  rendererFlags: 0
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo1,
  rendererInfo: audioRendererInfo
};
function demoCallBack() {
  // warning line
  media.createAVPlayer((error: BusinessError, player: media.AVPlayer) => {
    if (player != null) {
      player.on('audioInterrupt', (interruptEvent: audio.InterruptEvent)=>{
        console.info('Succeeded');
      });
      console.info('Succeeded in creating AVPlayer.');
    } else {
      console.error(\`Failed to create AVPlayer, error message:${error.message}\`);
    }
  });
  // warning line
  audio.createAudioRenderer(audioRendererOptions,(err, audioRenderer: audio.AudioRenderer) => {
    if (err) {
      console.error(\`AudioRenderer Created: Error: ${err}\`);
    } else {
      audioRenderer.on('audioInterrupt', (interruptEvent: audio.InterruptEvent)=>{
        console.info('Succeeded');
      });
      console.info('AudioRenderer Created.');
    }
  });
}

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
