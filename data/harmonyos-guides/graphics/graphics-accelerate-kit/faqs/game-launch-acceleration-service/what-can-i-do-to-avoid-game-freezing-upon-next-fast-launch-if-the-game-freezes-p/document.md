# What Can I Do to Avoid Game Freezing upon Next Fast Launch if the Game Freezes Previously?

If the scene switching fails or times out (timeout interval: 5 seconds) when a user swipes up to exit a game, you can disable the function of caching for fast game launch.

The following uses a Tuanjie project as an example.

import { launchAcceleration } from '@kit.GraphicsAccelerateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { preferences } from '@kit.ArkData';
import Tuanjie from 'libtuanjie.so';
import sleepNapi from 'libentry.so'; // std::this\_thread::sleep\_for wrapped via NAPI.
let dataPreferences: preferences.Preferences | null = null;

onWindowStageWillDestroy(): void {
  let enable = launchAcceleration.isLaunchMirrorEnabled();
  if (enable) {
    this.onResume(); // Method for resuming the engine in the Tuanjie project.
    Tuanjie.TuanjieSendMessage("GlobalObjectForArkTSCall", "OnMessageCall", "SwitchToLoginPage");
    let waitTime = 0;
    while(true) {
      let sceneChangeResult = dataPreferences?.getSync('sceneChangeResult', undefined);
      if (sceneChangeResult != undefined) {
        if (sceneChangeResult) {
          break; // If the scene switching is successful, break the while loop.
        }
        this.setSupportedProcessCache(false); // If the scene switching fails, disable caching for fast game launch.
        break;
      }
      if (waitTime >= 5000) {
        this.setSupportedProcessCache(false); // If the scene switching times out, disable caching for fast game launch.
        break;
      }
      sleepNapi.sleep(500);
      waitTime += 500;
    }
    sleepNapi.sleep(500);
    this.onPause(); // Method for pausing the engine in the Tuanjie project.
  }
}

setSupportedProcessCache(isSupported : boolean): void {
  try {
    this.context.getApplicationContext().setSupportedProcessCache(isSupported);
  } catch (error) {
    let code = (error as BusinessError).code;
    let message = (error as BusinessError).message;
    console.error(\`setSupportedProcessCache fail, code: ${code}, msg: ${message}\`);
  }
}
