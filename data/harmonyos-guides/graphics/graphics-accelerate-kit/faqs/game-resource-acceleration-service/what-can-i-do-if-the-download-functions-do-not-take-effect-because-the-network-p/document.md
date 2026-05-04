# What Can I Do If the Download Functions Do Not Take Effect Because the Network Permission Is Not Configured for the Integrated Game Resource Acceleration ExtensionAbility?

The following error is recorded in logs if the network permission is not configured:

ohos.permission.INTERNET check failed

You can add the network permission under **requestPermissions** in the **src/main/module.json5** file.

{
  "module": {
    // ...
    "requestPermissions": \[
      {
        "name": "ohos.permission.INTERNET"
      }
    \]
  }
}
