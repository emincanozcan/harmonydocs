# How do I obtain the public key of a HarmonyOS signing certificate?

The public key is used to encrypt data. Data encrypted using the public key can only be decrypted using the private key. You can use the following command to obtain the public key information ([OpenSSL](https://www.openssl.org/) must have been installed):

openssl x509 -in xxx.cer -pubkey -noout

**Reference**

[Signing Your App/Service Manually](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-signing#section297715173233)
