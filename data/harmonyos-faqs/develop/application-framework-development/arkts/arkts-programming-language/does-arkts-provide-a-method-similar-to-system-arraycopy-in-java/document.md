# Does ArkTS provide a method similar to System.arraycopy in Java?

You can use **buffer.concat()** to copy the content in an array to a new buffer object and return the result. The code snippet is as follows:

import { buffer } from '@kit.ArkTS';

let buf1 = buffer.from("1234");
let buf2 = buffer.from("abcd");
let buf = buffer.concat(\[buf1, buf2\]);
console.info(buf.toString('hex'));
// Output result:3132333461626364

**Reference**

[buffer.concat](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-buffer#bufferconcat)
