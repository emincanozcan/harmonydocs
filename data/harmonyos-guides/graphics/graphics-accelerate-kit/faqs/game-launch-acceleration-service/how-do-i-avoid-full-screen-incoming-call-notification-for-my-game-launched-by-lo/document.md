# How Do I Avoid Full-Screen Incoming Call Notification for My Game Launched by Loading a Memory Snapshot?

For games not launched from a memory snapshot, incoming calls during gameplay appear as a floating notification at the top of the screen.

However, for games launched from a memory snapshot, an incoming call during gameplay switches the game to the background and the call notification is displayed in full screen, which negatively impacts the user's gaming experience.

To solve this problem, you should call [setWindowSystemBarEnable](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#setwindowsystembarenable9) in the **onWindowStageCreate** lifecycle to hide the status bar and navigation bar. This ensures that a game launched from a memory snapshot will display incoming call notifications as a floating window at the top of the screen.
