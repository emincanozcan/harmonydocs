# Does a crash of an ExtensionAbility process cause a crash of the main process?

The breakdown of a child process does not directly cause the main process to crash. However, if such a breakdown causes the main process to throw an exception that is not captured by the application when a specific function is used, the main process crashes.
