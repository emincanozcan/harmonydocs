# What Can I Do If Vibration Occurs During Scene Switching After a User Swipes Up to Exit the Game?

The development procedure is as follows:

1.  Define the global variable **isCacheStatus** using **globalThis**. In the **onCreate** function, set **isCacheStatus** to **false**. If the [isLaunchMirrorEnabled](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-launchacceleration#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section81101219425) API returns **true**, update the value to **true**.
2.  Add a check for the value of **isCacheStatus** before calling the [startVibration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-vibrator#vibratorstartvibration9) function. If the value is **true**, do not trigger vibration.

The following uses a Tuanjie project as an example.

**// TuanjiePlayerAbilityBase.ets**
import { launchAcceleration } from '@kit.GraphicsAccelerateKit';
onCreate(): void {
  globalThis.isCacheStatus = false;
  // ......
}
onWindowStageWillDestroy(): void {
  if (launchAcceleration.isLaunchMirrorEnabled()) {
    globalThis.isCacheStatus = true;
    // ......
  }
}

**// TuanjieVibrate.ets**
static vibrate(vibrateMs: number) {
  if (globalThis.isCacheStatus) {
    console.info('globalThis.isCacheStatus true, vibration returned.');
    return;
  }
  // ......
}
