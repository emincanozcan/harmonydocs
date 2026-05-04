# What should I do if AES encryption fails in concurrency scenarios?

**Possible Causes**

The AES encryption failure is due to repeated import of the same key using HUKS. When a key is imported using [huks.importKeyItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-huks#huksimportkeyitem9), the system checks whether the key exists. If the key already exists, the system deletes the key and generates a new one. After the key is deleted, the **init()** performed by another thread with the key fails.

**Solution**

If HUKS is used to store the key, the same key can be imported only once. The system securely stores the key and uses the key alias for cryptography operations. If the key does not need to be stored in the system, use the crypto framework for cryptography operations.
