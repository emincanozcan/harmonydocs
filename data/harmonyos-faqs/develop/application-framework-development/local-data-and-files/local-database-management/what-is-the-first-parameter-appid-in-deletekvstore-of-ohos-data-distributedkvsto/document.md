# What is the first parameter appId in deleteKVStore() of @ohos.data.distributedKVStore?

**appId** specifies the bundle name of the application. To obtain the value of **appId**, call [bundleManager.getBundleInfoForSelf()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-bundlemanager#bundlemanagergetbundleinfoforself) to obtain **BundleInfo**. The value of **appId** is contained in the **signatureInfo** attribute of the **BundleInfo** object.
