# What do I do if the precision of the number type is lost during object deserialization?

1.  In [JSON.parse()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-json#jsonparse), set **options** to **bigIntMode: JSON.BigIntMode.PARSE\_AS\_BIGINT** to process the BigInt mode.
    
    The code snippet is as follows:
    
    import { JSON } from '@kit.ArkTS';
    
    let options: JSON.ParseOptions = {
      bigIntMode: JSON.BigIntMode.PARSE\_AS\_BIGINT,
    }
    let numberText = '{"largeNumber":1122333444455556666677777888889}';
    let numberObj = JSON.parse(numberText, (key: string, value: Object | undefined | null): Object | undefined | null => {
      if (key === "largeNumber") {
        return value;
      }
      return value;
    }, options) as Object;
    
    @Entry
    @Component
    struct BigIntDemo {
      @State str: string = 'bigint num';
    
      build() {
        Row() {
          Column() {
            Button(this.str)
              .onClick(() => {
                console.info((numberObj as object)?.\["largeNumber"\]); // 1122333444455556666677777888889
              })
          }
          .width('100%')
        }
        .height('100%')
      }
    }
    
2.  Use the third-party library [json-bigint](https://ohpm.openharmony.cn/#/en/detail/@ohmos%2Fjson-bigint) for processing.
