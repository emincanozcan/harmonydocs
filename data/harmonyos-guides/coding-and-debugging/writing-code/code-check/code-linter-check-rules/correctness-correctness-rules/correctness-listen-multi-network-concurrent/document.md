# @correctness/listen-multi-network-concurrent

Consider subscribing to network handover notifications so that the app can be notified before and after the network switches between Wi-Fi and cellular data.

This rule takes effect only during a comprehensive check of networked apps across the entire project.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/listen-multi-network-concurrent": "suggestion"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

// With the ohos.permission.GET\_NETWORK\_INFO permission configured
import { netHandover } from '@kit.NetworkBoostKit';
import { BusinessError } from '@kit.BasicServicesKit';
try {
  netHandover.on('handoverChange', (info: netHandover.HandoverInfo) => {
    if (info.handoverStart) {
      console.info('handover start');
    } else if (info.handoverComplete) {
      console.info('handover complete');
    }
  });
} catch (err) {
  console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
try {
  netHandover.off('handoverChange');
} catch (err) {
  console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}

#### Example of Incorrect Code

// With the ohos.permission.GET\_NETWORK\_INFO permission configured
// The \`on(type: 'handoverChange', callback: Callback<HandoverInfo>)\` function is not called.

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).
