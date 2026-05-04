# @correctness/avsession-metadata-check

(Suggestion) After an AVSession is created, applications provide basic AVSession metadata and playback status information. This information includes the cover, title, author or subtitle, duration, playback status (paused or playing), and playback position.

To improve [audio and video playback](../../../../../../media/avsession-kit/local-avsession/accessing-avsession/document.md#setting-metadata) experience, you are advised to change the value first.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/avsession-metadata-check": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import { BusinessError } from '@kit.BasicServicesKit';
import { avSession } from '@kit.AVSessionKit';
let tag = "createNewSession";
let context: Context = getContext(this);
let metadata: avSession.AVMetadata = {
  assetId: "121278",
  // Title
  title: "lose yourself",
  artist: "Eminem",
  // Lyrics generator
  author: "ST",
  album: "Slim shady",
  writer: "",
  composer: "ST",
  // Subtitle
  subtitle: "8 Mile",
  // Duration
  duration: 2222,
  // Cover art
  mediaImage: "https://www.example.com/example.jpg",
  description: "Rap",
  // The LRC format contains two types of elements: time tag + lyrics, and ID tag.
  // Example: \[00:25.44\]xxx\\r\\n\[00:26.44\]xxx\\r\\n
  lyric: "Lyrics in LRC format",
  previousAssetId: "121277",
  nextAssetId: "121279"
};
let playbackState: avSession.AVPlaybackState = {
  // Playing state.
  state:avSession.PlaybackState.PLAYBACK\_STATE\_PLAY,
  speed: 1.0,
  // Playback position.
  position:{elapsedTime:10, updateTime:(new Date()).getTime()},
  bufferedTime:1000,
  loopMode:avSession.LoopMode.LOOP\_MODE\_SINGLE,
  isFavorite:true
};
avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
  if (err) {
    console.error(\`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}\`);
  } else {
    data.setAVMetadata(metadata, (err: BusinessError) => {
      if (err) {
        console.error(\`SetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}\`);
      } else {
        console.info('SetAVMetadata successfully');
      }
    });
    data.setAVPlaybackState(playbackState).then(() => {
      console.info('SetAVPlaybackState successfully');
    }).catch((err: BusinessError) => {
      console.error(\`SetAVPlaybackState BusinessError: code: ${err.code}, message: ${err.message}\`);
    });
    // Process the play command.
    data.on('play', () => {
    });
    // Process the pause command.
    data.on('pause', () => {
    });
    // Process the stop command.
    data.on('stop', () => {
    });
    // Process the play-next command.
    data.on('playNext', () => {
    });
    // Process the play-previous command.
    data.on('playPrevious', () => {
    });
  }
});

#### Example of Incorrect Code

import { BusinessError } from '@kit.BasicServicesKit';
import { avSession } from '@kit.AVSessionKit';
let tag = "createNewSession";
let context: Context = getContext(this);
let metadata: avSession.AVMetadata = {
  assetId: "121278",
  // Title
  title: "lose yourself",
  artist: "Eminem",
  // Lyrics generator
  author: "ST",
  album: "Slim shady",
  writer: "",
  composer: "ST",
  // Subtitle
  subtitle: "8 Mile",
  description: "Rap",
  // The LRC format contains two types of elements: time tag + lyrics, and ID tag.
  // Example: \[00:25.44\]xxx\\r\\n\[00:26.44\]xxx\\r\\n
  lyric: "Lyrics in LRC format",
  previousAssetId: "121277",
  nextAssetId: "121279"
};
let playbackState: avSession.AVPlaybackState = {
  // Playing state.
  state:avSession.PlaybackState.PLAYBACK\_STATE\_PLAY,
  speed: 1.0,
  // Playback position.
  position:{elapsedTime:10, updateTime:(new Date()).getTime()},
  bufferedTime:1000,
  loopMode:avSession.LoopMode.LOOP\_MODE\_SINGLE,
  isFavorite:true
};
// warning
avSession.createAVSession(context, tag, "audio", (err: BusinessError, data: avSession.AVSession) => {
  if (err) {
    console.error(\`CreateAVSession BusinessError: code: ${err.code}, message: ${err.message}\`);
  } else {
    data.setAVMetadata(metadata, (err: BusinessError) => {
      if (err) {
        console.error(\`SetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}\`);
      } else {
        console.info('SetAVMetadata successfully');
      }
    });
    data.setAVPlaybackState(playbackState).then(() => {
      console.info('SetAVPlaybackState successfully');
    }).catch((err: BusinessError) => {
      console.error(\`SetAVPlaybackState BusinessError: code: ${err.code}, message: ${err.message}\`);
    });
    // Process the play command.
    data.on('play', () => {
    });
    // Process the pause command.
    data.on('pause', () => {
    });
    // Process the stop command.
    data.on('stop', () => {
    });
    // Process the play-next command.
    data.on('playNext', () => {
    });
    // Process the play-previous command.
    data.on('playPrevious', () => {
    });
  }
});

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
