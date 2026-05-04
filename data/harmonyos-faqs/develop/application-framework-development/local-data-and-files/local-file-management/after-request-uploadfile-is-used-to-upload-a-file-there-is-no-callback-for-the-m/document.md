# After request.uploadFile() is used to upload a file, there is no callback for the message returned by the server. How do I know whether the file is successfully uploaded?

When **request.uploadFile()** is used to upload a file, **on('complete')** is triggered after the upload is successful. You can also use **on('headerReceive')** to obtain the response information from the server and process the information received.

**Reference**

[on('complete' | 'fail')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-request#oncomplete--fail9)

[on('headerReceive')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-request#onheaderreceive7)
