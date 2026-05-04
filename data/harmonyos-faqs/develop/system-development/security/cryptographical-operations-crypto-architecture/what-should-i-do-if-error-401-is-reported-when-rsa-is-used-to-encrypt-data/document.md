# What should I do if error 401 is reported when RSA is used to encrypt data?

The length of the RSA key generated varies, depending on the parameters passed in during key generation. To generate a 2048-bit RSA key, pass in **RSA2048|PRIMES\_2** or **RSA2048|PRIMES\_3**.

**Reference**

[RSA](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/crypto-asym-encrypt-decrypt-spec#rsa)
