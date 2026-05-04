# Converting Compressed or Uncompressed ECC Point Data (ArkTS)

You can convert compressed or uncompressed point data into a **Point** object for generating a key object, or convert a **Point** object into compressed or uncompressed point data.

For details about the ECC algorithm specifications, see [ECC](../../key-generation-and-conversion-specifications/asymmetric-key-generation-and-conversion-specifications/document.md#ecc).

You can pass in the string parameter **format** to specify the format of the point data to obtain. To obtain compressed point data, set **format** to **COMPRESSED**. To obtain uncompressed point data, set **format** to **UNCOMPRESSED**.

#### Converting Uncompressed Point Data into Compressed Point Data

1.  Call [ECCKeyUtil.convertPoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#convertpoint12) to convert uncompressed ECC point data of the Uint8Array type into a [Point](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#point10) object.
    
2.  Call [ECCKeyUtil.getEncodedPoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#getencodedpoint12) to obtain compressed point data.
    

import { cryptoFramework } from '@kit.CryptoArchitectureKit';

function eccPointUncompressedToCompressed() {
  let pkData = new Uint8Array(\[4, 143, 39, 57, 249, 145, 50, 63, 222, 35, 70, 178, 121, 202, 154, 21, 146, 129, 75, 76, 63, 8, 195, 157, 111, 40, 217, 215, 148, 120, 224, 205, 82, 83, 92, 185, 21, 211, 184, 5, 19, 114, 33, 86, 85, 228, 123, 242, 206, 200, 98, 178, 184, 130, 35, 232, 45, 5, 202, 189, 11, 46, 163, 156, 152\]);
  let returnPoint = cryptoFramework.ECCKeyUtil.convertPoint('NID\_brainpoolP256r1', pkData);
  console.info('convertPoint success');
  let returnData = cryptoFramework.ECCKeyUtil.getEncodedPoint('NID\_brainpoolP256r1', returnPoint, 'COMPRESSED');
  console.info('returnData: ' + returnData); // returnData is 2,143,39,57,249,145,50,63,222,35,70,178,121,202,154,21,146,129,75,76,63,8,195,157,111,40,217,215,148,120,224,205,82 (the prefix of the compressed point data is 02 because y is an even number).
}

#### Converting Compressed Point Data into a Key Object

1.  Call [ECCKeyUtil.convertPoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#convertpoint12) to convert compressed ECC point data of the Uint8Array type into a [Point](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#point10) object.
2.  Call [ECCKeyUtil.genECCCommonParamsSpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#genecccommonparamsspec11) with the curve name set to **NID\_brainpoolP256r1** to generate the asymmetric common key parameters for the ECC key pair.
3.  Construct a [ECCPubKeySpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#eccpubkeyspec10) object to specify the parameters for the ECC public key. **ECCPubKeySpec** is a child class of **AsyKeySpec**. Set **algName** to **ECC**, specify [AsyKeySpecType.PUBLIC\_KEY\_SPEC](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#asykeyspectype10), and set **pk** to the point object obtained.
4.  Call [createAsyKeyGeneratorBySpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#cryptoframeworkcreateasykeygeneratorbyspec10) with the public key parameters to create an asymmetric key generator (**AsyKeyGeneratorBySpec**) object.
5.  Call [AsyKeyGeneratorBySpec.generatePubKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#generatepubkey10) to generate the public key.
6.  Call [ECCKeyUtil.getEncodedPoint](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#getencodedpoint12) to obtain uncompressed point data.
7.  Call [PubKey.getAsyKeySpec](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-cryptoframework#getasykeyspec10) to obtain the x coordinate of the ECC public key **pk**.

import { cryptoFramework } from '@kit.CryptoArchitectureKit';

async function eccPointCompressedToPoint() {
  let pkData = new Uint8Array(\[2, 143, 39, 57, 249, 145, 50, 63, 222, 35, 70, 178, 121, 202, 154, 21, 146, 129, 75, 76, 63, 8, 195, 157, 111, 40, 217, 215, 148, 120, 224, 205, 82\]);
  let returnPoint = cryptoFramework.ECCKeyUtil.convertPoint('NID\_brainpoolP256r1', pkData);
  console.info('convertPoint success');
  let eccCommonParamsSpec = cryptoFramework.ECCKeyUtil.genECCCommonParamsSpec('NID\_brainpoolP256r1');
  let eccPubKeySpec: cryptoFramework.ECCPubKeySpec = {
    algName: "ECC",
    specType: cryptoFramework.AsyKeySpecType.PUBLIC\_KEY\_SPEC,
    params: eccCommonParamsSpec,
    pk: returnPoint
  };
  let generatorBySpec = cryptoFramework.createAsyKeyGeneratorBySpec(eccPubKeySpec);
  let pubKey = await generatorBySpec.generatePubKey();
  let returnData = cryptoFramework.ECCKeyUtil.getEncodedPoint('NID\_brainpoolP256r1', returnPoint, 'UNCOMPRESSED');
  console.info('returnData: ' + returnData); // 4,143,39,57,249,145,50,63,222,35,70,178,121,202,154,21,146,129,75,76,63,8,195,157,111,40,217,215,148,120,224,205,82,83,92,185,21,211,184,5,19,114,33,86,85,228,123,242,206,200,98,178,184,130,35,232,45,5,202,189,11,46,163,156,152
  let eccPkX = pubKey.getAsyKeySpec(cryptoFramework.AsyKeySpecItem.ECC\_PK\_X\_BN);
  console.info('returnPoint x data: ' + returnPoint.x); // 64750044510792891439269945828433327517677381559622384455951527515863444933970
  console.info('ECC\_PK\_X\_BN: ' + eccPkX); // 64750044510792891439269945828433327517677381559622384455951527515863444933970
}
