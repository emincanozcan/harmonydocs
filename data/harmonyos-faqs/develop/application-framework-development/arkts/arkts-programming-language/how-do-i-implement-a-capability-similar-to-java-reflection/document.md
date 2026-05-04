# How do I Implement a capability similar to Java reflection?

You can use [dynamic import](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-dynamic-import#implementation-of-dynamic-import) to implement such a capability. For details, see the code snippet below.

import('./module').then(
  module => {
    const t = module.DataTable.tagName();
  });

export class DataTable {
  constructor() {
  }
  static tagName(){
    return 'data-table'
  }
}
