# Why Do the Dynamic Modules Fail to Be Loaded in the On-Demand Loading Scenario?

**Problem**

Failed to load modules by calling the loading API.

**Solution**

Release the app that supports on-demand loading on AppGallery so that users can download its app package from AppGallery. After the app package is installed, the dynamic download API can be called. The demo package compiled using the local DevEco Studio cannot directly call the download API.
