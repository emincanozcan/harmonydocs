# How do I convert a public key to hexadecimal or Base64 format?

Refer to the sample code below:

import { buffer, util } from '@kit.ArkTS';

@Entry
@Component
struct PubKeysConvert {
  build() {
    Column(){
      Button('Convert pubKey to hex').onClick(() => {
        let pubKeyData = 'Public key'
        let res = buffer.from(pubKeyData).toString('hex')
        console.info('Convert pubKey to hex',res)
      })
      Button('Convert pubKey to Base64').onClick(() => {
        let pubKeyUint8Array = new Uint8Array(buffer.from('Public key','utf-8').buffer)
        let res = new util.Base64Helper().encodeToStringSync(pubKeyUint8Array)
        console.info('Convert pubKey to Base64',res)
      })
    }
  }
}
