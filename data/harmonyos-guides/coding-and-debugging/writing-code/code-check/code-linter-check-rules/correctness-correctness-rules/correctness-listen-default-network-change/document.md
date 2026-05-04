# @correctness/listen-default-network-change

Consider configuring the app to listen for changes in the default network and disable data transmission on the existing network and switch to the new network for data transmission whenever changes are detected.

This rule takes effect only during a comprehensive check of networked apps across the entire project.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/listen-default-network-change": "suggestion"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

// With the ohos.permission.GET\_NETWORK\_INFO permission configured
import connection from '@ohos.net.connection';
export function test() {
  const defaultNet = connection.getDefaultNetSync();
  const netCapabilities = connection.getNetCapabilitiesSync(defaultNet);
  let bearerTypes = netCapabilities.bearerTypes;
  const netConnection = connection.createNetConnection();
  netConnection.on('netCapabilitiesChange', (netCap: connection.NetCapabilityInfo) => {
    const newBearTypes = netCap.netCap.bearerTypes;
    if (newBearTypes !== bearerTypes) {
      bearerTypes = newBearTypes;
    }
  });
}

#### Example of Incorrect Code

// With the ohos.permission.GET\_NETWORK\_INFO permission configured
// import connection from '@ohos.net.connection';
// The \`on(type: 'netCapabilitiesChange', callback: Callback<connection.NetCapabilityInfo>)\`, \`getDefaultNet\`/\`getDefaultNetSync\` and \`getNetCapabilities\`/\`getNetCapabilitiesSync\` functions are not called.

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
