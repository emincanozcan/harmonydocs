# Registering and Unregistering a Provider (C/C++)

From API version 22, **huksExternalCrypto** provides the APIs for registering and unregistering a Provider.

#### Registering a Provider

## Linking the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libhuks\_ndk.z.so libhuks\_external\_crypto.z.so)

## How to Develop

1.  Construct registration parameters. You need to pass [OH\_HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-type-h#oh_huks_externalcryptotag).
    
2.  Call [OH\_Huks\_RegisterProvider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-api-h#oh_huks_registerprovider).
    

#include "napi/native\_api.h"
#include "huks/native\_huks\_api.h"
#include "huks/native\_huks\_type.h"
#include "huks/native\_huks\_param.h"
#include "huks/native\_huks\_external\_crypto\_api.h"
#include <cstring>

OH\_Huks\_Result InitParamSet(
    struct OH\_Huks\_ExternalCryptoParamSet \*\*paramSet,
    const struct OH\_Huks\_ExternalCryptoParam \*params,
    uint32\_t paramCount)
{
    OH\_Huks\_Result ret = OH\_Huks\_InitExternalCryptoParamSet(paramSet);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        return ret;
    }
    ret = OH\_Huks\_AddExternalCryptoParams(\*paramSet, params, paramCount);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        OH\_Huks\_FreeExternalCryptoParamSet(paramSet);
        return ret;
    }
    ret = OH\_Huks\_BuildExternalCryptoParamSet(paramSet);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        OH\_Huks\_FreeExternalCryptoParamSet(paramSet);
        return ret;
    }
    return ret;
}

static struct OH\_Huks\_Blob g\_abilityName = {
    (uint32\_t)strlen("testAbility"),
    (uint8\_t \*)"testAbility"
};

struct OH\_Huks\_Blob g\_providerName = {
    (uint32\_t)strlen("testProviderName"),
    (uint8\_t \*)"testProviderName"
};

static struct OH\_Huks\_ExternalCryptoParam g\_abilityParams\[\] = {
    {
        .tag = OH\_HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME,
        .blob = g\_abilityName
    },
};

static napi\_value registerProvider(napi\_env env, napi\_callback\_info info)
{
    struct OH\_Huks\_ExternalCryptoParamSet \*providerParamSet = nullptr;
    OH\_Huks\_Result ohResult;
    do {
        ohResult = InitParamSet(&providerParamSet, g\_abilityParams,
            sizeof(g\_abilityParams) / sizeof(OH\_Huks\_ExternalCryptoParam));
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
        ohResult = OH\_Huks\_RegisterProvider(&g\_providerName, providerParamSet);
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
    } while (0);
    OH\_Huks\_FreeExternalCryptoParamSet(&providerParamSet);

    napi\_value ret;
    napi\_create\_int32(env, ohResult.errorCode, &ret);
    return ret;
}

#### Unregistering a Provider

## Linking the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libhuks\_ndk.z.so libhuks\_external\_crypto.z.so)

## How to Develop

1.  Construct unregistration parameters. To unregister a single ability, you need to pass [OH\_HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-type-h#oh_huks_externalcryptotag). This parameter does not need to be passed for batch unregistration.
    
2.  Call [OH\_Huks\_UnregisterProvider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-api-h#oh_huks_unregisterprovider).
    

**Single unregistration**

#include "napi/native\_api.h"
#include "huks/native\_huks\_api.h"
#include "huks/native\_huks\_type.h"
#include "huks/native\_huks\_param.h"
#include "huks/native\_huks\_external\_crypto\_api.h"
#include <cstring>

OH\_Huks\_Result InitParamSet(
    struct OH\_Huks\_ExternalCryptoParamSet \*\*paramSet,
    const struct OH\_Huks\_ExternalCryptoParam \*params,
    uint32\_t paramCount)
{
    OH\_Huks\_Result ret = OH\_Huks\_InitExternalCryptoParamSet(paramSet);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        return ret;
    }
    ret = OH\_Huks\_AddExternalCryptoParams(\*paramSet, params, paramCount);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        OH\_Huks\_FreeExternalCryptoParamSet(paramSet);
        return ret;
    }
    ret = OH\_Huks\_BuildExternalCryptoParamSet(paramSet);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        OH\_Huks\_FreeExternalCryptoParamSet(paramSet);
        return ret;
    }
    return ret;
}

static struct OH\_Huks\_Blob g\_abilityName = {
    (uint32\_t)strlen("testAbility"),
    (uint8\_t \*)"testAbility"
};

struct OH\_Huks\_Blob g\_providerName = {
    (uint32\_t)strlen("testProviderName"),
    (uint8\_t \*)"testProviderName"
};

static struct OH\_Huks\_ExternalCryptoParam g\_abilityParams\[\] = {
    {
        .tag = OH\_HUKS\_EXT\_CRYPTO\_TAG\_ABILITY\_NAME,
        .blob = g\_abilityName
    },
};

static napi\_value unregisterProvider(napi\_env env, napi\_callback\_info info)
{
    struct OH\_Huks\_ExternalCryptoParamSet \*providerParamSet = nullptr;
    OH\_Huks\_Result ohResult;
    do {
        ohResult = InitParamSet(&providerParamSet, g\_abilityParams,
            sizeof(g\_abilityParams) / sizeof(OH\_Huks\_ExternalCryptoParam));
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
        ohResult = OH\_Huks\_UnregisterProvider(&g\_providerName, providerParamSet);
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
    } while (0);
    OH\_Huks\_FreeExternalCryptoParamSet(&providerParamSet);

    napi\_value ret;
    napi\_create\_int32(env, ohResult.errorCode, &ret);
    return ret;
}

**Batch unregistration**

#include "napi/native\_api.h"
#include "huks/native\_huks\_api.h"
#include "huks/native\_huks\_type.h"
#include "huks/native\_huks\_param.h"
#include "huks/native\_huks\_external\_crypto\_api.h"
#include <cstring>

OH\_Huks\_Result InitParamSet(
    struct OH\_Huks\_ExternalCryptoParamSet \*\*paramSet,
    const struct OH\_Huks\_ExternalCryptoParam \*params,
    uint32\_t paramCount)
{
    OH\_Huks\_Result ret = OH\_Huks\_InitExternalCryptoParamSet(paramSet);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        return ret;
    }
    ret = OH\_Huks\_AddExternalCryptoParams(\*paramSet, params, paramCount);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        OH\_Huks\_FreeExternalCryptoParamSet(paramSet);
        return ret;
    }
    ret = OH\_Huks\_BuildExternalCryptoParamSet(paramSet);
    if (ret.errorCode != OH\_HUKS\_SUCCESS) {
        OH\_Huks\_FreeExternalCryptoParamSet(paramSet);
        return ret;
    }
    return ret;
}

static struct OH\_Huks\_Blob g\_abilityName = {
    (uint32\_t)strlen("testAbility"),
    (uint8\_t \*)"testAbility"
};

struct OH\_Huks\_Blob g\_providerName = {
    (uint32\_t)strlen("testProviderName"),
    (uint8\_t \*)"testProviderName"
};

static struct OH\_Huks\_ExternalCryptoParam g\_abilityParams\[\] = {};

static napi\_value unregisterProvider(napi\_env env, napi\_callback\_info info)
{
    struct OH\_Huks\_ExternalCryptoParamSet \*providerParamSet = nullptr;
    OH\_Huks\_Result ohResult;
    do {
        ohResult = InitParamSet(&providerParamSet, g\_abilityParams,
            sizeof(g\_abilityParams) / sizeof(OH\_Huks\_ExternalCryptoParam));
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
        ohResult = OH\_Huks\_UnregisterProvider(&g\_providerName, providerParamSet);
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
    } while (0);
    OH\_Huks\_FreeExternalCryptoParamSet(&providerParamSet);

    napi\_value ret;
    napi\_create\_int32(env, ohResult.errorCode, &ret);
    return ret;
}
