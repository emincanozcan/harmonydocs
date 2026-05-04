# How do I set a keyboard that supports only text input, that is, disable the AI feature of the keyboard?

A simple keyboard does not have any intelligent features. You can call [inputMethod.setSimpleKeyboardEnabled](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inputmethod#inputmethodsetsimplekeyboardenabled20) (**enable** is set to **true**) in the **onWindowStageCreate** method of the **EntryAbility.ets** file to enable the simple keyboard mode. The sample code is as follows:

onWindowStageCreate(windowStage: window.WindowStage): void {
  // Main window is created, set main page for this ability
  hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onWindowStageCreate');
  AppStorage.setOrCreate('windowStage',windowStage);

  windowStage.loadContent('pages/Index', (err) => {
    if (err.code) {
      hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
      return;
    }
    hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
    // Settings Simple Keyboard
    let enable: boolean = true;
    inputMethod.setSimpleKeyboardEnabled(enable);
  });
}
