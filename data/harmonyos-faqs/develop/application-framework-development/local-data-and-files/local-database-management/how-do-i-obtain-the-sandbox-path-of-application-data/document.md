# How do I obtain the sandbox path of application data?

-   RDB store
    
    .db file in **/data/app/el2/100/database/(_bundleName_)/entry/rdb/**
    

-   KV store
    
    .db file in **/data/app/el2/100/database/(_bundleName_)/entry/kvdb/<_Default file name_\>/single\_ver/main/**
    

-   Preferences
    
    **data/app/el2/100/base/(_bundleName_)/haps/entry/preferences**
    

Application persistent storage path:

"/data/app/el2/100/base/(bundleName)/haps/<module name>/files/persistent\_storage"

Obtain **databaseDir** for the KV store or RDB store or **preferencesDir** for preferences (see [Obtaining Application File Paths](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/application-context-stage#obtaining-application-file-paths)), and combine the path prefix and the file path.
