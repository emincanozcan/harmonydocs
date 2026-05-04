# If the App Restarts After Loading a Module, Does the Module Remain Loaded? Is It Necessary to Re-initiate an On-Demand Loading Request?

You do not need to re-initiate an on-demand loading request. On-demand loading is divided into two parts: (1) on-demand loading and installation; (2) dynamic import. As long as a module is downloaded and installed, the on-demand loading process is complete. Then the app will search for that module when it is running.
