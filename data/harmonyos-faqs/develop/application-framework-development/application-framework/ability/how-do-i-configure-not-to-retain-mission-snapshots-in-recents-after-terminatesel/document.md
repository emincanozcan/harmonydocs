# How do I configure not to retain mission snapshots in Recents after terminateSelf() is called for a UIAbility?

In HarmonyOS application development, [terminateSelf()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#terminateself-1) of the **UIAbilityContext** class is used to terminate the current UIAbility instance.

If you do not want to retain mission snapshots in Recents after **terminateSelf()** is called, set **removeMissionAfterTerminate** to **true** in the [module.json5 file](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/module-configuration-file).

{
  "module": {
    // ...
    "abilities": \[
      {
        // ...
        "removeMissionAfterTerminate": true,
      }
    \],
    // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/a3ukM89QSCOXyJ-gASnwAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062538Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7867FC189CC1E9422D4A95C544404468ED83DA7382BA4CE0940B66086D8B6969)

-   The default value of **removeMissionAfterTerminate** is false, indicating that mission snapshots are retained in Recents by default.

-   When **removeMissionAfterTerminate** is set to **true**, the mission snapshots are retained in Recents after **terminateSelf()** is called.
