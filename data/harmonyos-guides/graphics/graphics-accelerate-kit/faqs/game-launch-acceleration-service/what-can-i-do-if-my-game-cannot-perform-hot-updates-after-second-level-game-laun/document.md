# What Can I Do If My Game Cannot Perform Hot Updates After Second-Level Game Launch Is Enabled?

**Cause**: The second-level game launch function enables a game to launch directly from a memory snapshot created for a specific scene during the game's previous exit. This mechanism often bypasses certain steps in the game engine startup process, such as game resource loading and game resource update.

**Solution**: This issue is similar to the scenario where a game runs in the background for a long period and is then switched to the foreground.

1.  If your game has hot update detection logic, you can check whether there are remote resource hot updates periodically or in a specific game event. If a resource hot update is detected, display a modal window to notify the player of the update and force the player to exit the game.
2.  During a second-level game launch, a new UIAbility is created and its lifecycle starts from **onCreate**. You can run the hot update detection logic in **onCreate** or other lifecycle methods to check whether there are resource hot updates. If an update is detected, you can proactively cancel the second-level game launch mechanism, preventing the system from creating a memory snapshot when the player exits the game. The next time the player launches the game, it will perform a cold start and execute the resource update logic.
