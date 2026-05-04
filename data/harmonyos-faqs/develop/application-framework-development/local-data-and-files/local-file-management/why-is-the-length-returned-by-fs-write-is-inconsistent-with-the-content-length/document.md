# Why is the length returned by fs.write is inconsistent with the content length?

The length returned by **fs.write()** is the length of the data actually written, in bytes. **String.length** returns the length of a string. The two values are in different units. **String.length** returns the number of UTF-16 encoding units. When a string contains non-ASCII characters, its byte length may exceed this value (for example, a Chinese character typically occupies 3 bytes).

Reference: [fs.write](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-file-fs#fswrite)
