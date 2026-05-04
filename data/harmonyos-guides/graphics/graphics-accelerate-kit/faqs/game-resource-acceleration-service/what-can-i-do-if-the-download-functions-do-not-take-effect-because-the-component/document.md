# What Can I Do If the Download Functions Do Not Take Effect Because the Component Type Is Not Configured for the Integrated Game Resource Acceleration ExtensionAbility?

The following error is recorded in logs if the component type is not configured for the game resource acceleration ExtensionAbility:

bundle\[xxx\] do not have Asset Acceleration Extension Ability.

You can add information about the resource acceleration ExtensionAbility under **extensionAbilities** in the **src/main/module.json5** file.

"extensionAbilities": \[
  {
    "name": "AssetAccelExtAbility", // Name of the resource acceleration ExtensionAbility component.
    "srcEntry": "./ets/extensionability/AssetAccelExtAbility.ets", // Code path of the resource acceleration ExtensionAbility component.
    "type": "assetAcceleration"
  }
\]
