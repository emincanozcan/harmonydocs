# Authentication Status Query (C/C++)

From API version 22, **huksExternalCrypto** provides the API for querying the PIN authentication status. This API can be used by applications to query whether the PIN passes authentication. For details about the scenarios and specifications, see [Ukey PIN Authentication Management Overview and Specifications](../ukey-pin-authentication-overview-and-specifications/document.md).

#### Linking the Dynamic Library in the CMake Script

target\_link\_libraries(entry PUBLIC libhuks\_ndk.z.so libhuks\_external\_crypto.z.so)

#### How to Develop

1.  Obtain [keyUri](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certreference22) as **resourceId** by calling the [certificate selection API](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-certmanagerdialog#certificatemanagerdialogopenauthorizedialog22) provided by the certificate management system.
    
2.  Call [OH\_Huks\_InitExternalCryptoParamSet](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-api-h#oh_huks_initexternalcryptoparamset) to set specified parameters.
    
3.  Call [OH\_Huks\_GetUkeyPinAuthState](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-huks-external-crypto-api-h#oh_huks_getukeypinauthstate) to obtain the PIN authentication status.
    

#### Development Cases

#include "huks/native\_huks\_external\_crypto\_api.h"
#include "huks/native\_huks\_param.h"
#include "napi/native\_api.h"
#include <string.h>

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

static const char \*resourceId = "{\\"providerName\\":\\"testProviderName\\",\\"abilityName\\":\\"CryptoExtension\\",\\"bundleName\\":\\"com.example.cryptoapplication\\",\\"index\\":{\\"key\\":\\"testKey\\"}}";

static struct OH\_Huks\_ExternalCryptoParam g\_getPinStateParamsTest\[\] = {};

static napi\_value GetUkeyPinAuthState(napi\_env env, napi\_callback\_info info)
{
    struct OH\_Huks\_Blob g\_resourceId = {
        (uint32\_t)strlen(resourceId),
        (uint8\_t \*)resourceId
    };
    struct OH\_Huks\_ExternalCryptoParamSet \*pinStateParamSet = nullptr;
    OH\_Huks\_ExternalPinAuthState authState = OH\_HUKS\_EXT\_CRYPTO\_PIN\_NO\_AUTH;
    OH\_Huks\_Result ohResult;
    do {
        ohResult = InitParamSet(&pinStateParamSet, g\_getPinStateParamsTest,
            sizeof(g\_getPinStateParamsTest) / sizeof(OH\_Huks\_ExternalCryptoParam));
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
        ohResult = OH\_Huks\_GetUkeyPinAuthState(&g\_resourceId, pinStateParamSet, &authState);
        if (ohResult.errorCode != OH\_HUKS\_SUCCESS) {
            break;
        }
    } while (0);
    OH\_Huks\_FreeExternalCryptoParamSet(&pinStateParamSet);
    
    napi\_value ret;
    napi\_create\_int32(env, ohResult.errorCode, &ret);
    return ret;
}
