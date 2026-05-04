# How do I read the specified content and convert it to an object?

You can use [getRawFileContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-resource-manager#getrawfilecontent9). The sample code is as follows:

import { Context } from '@kit.AbilityKit';
import { buffer } from '@kit.ArkTS';

@Entry
@Component
struct Index {
  private context: Context | undefined = this.getUIContext().getHostContext();
  private str: string = '';

  getRawFile(): ESObject {
    //Call the getRawFileContent interface to retrieve the content of a JSON file and read it as a string
    this.getUIContext().getHostContext()!.resourceManager.getRawFileContent('test.json', (err, data) => {
      try {
        this.str = buffer.from(data.buffer).toString();
        console.info(JSON.stringify(this.str));
      } catch (e) {
        console.info(JSON.stringify(e));
      }
    })
    //You can also call the getRawFileContentSync interface to retrieve the content of the JSON file and read it as a string
    try {
      let data: Uint8Array = this.context!.resourceManager.getRawFileContentSync('test.json');
      this.str = buffer.from(data.buffer).toString();
    } catch (e) {
      console.info(JSON.stringify(e));
    }
    // Convert string to ESObject
    let obj: ESObject = JSON.parse(this.str);
    console.info('ESObject', JSON.stringify(obj));
    return obj;
  }

  build() {
    Column() {
      Button('get')
        .onClick(() => {
          this.getRawFile();
        })
    }.width('100%')
  }
}
