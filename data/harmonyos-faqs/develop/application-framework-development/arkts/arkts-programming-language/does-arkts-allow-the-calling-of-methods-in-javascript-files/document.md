# Does ArkTS allow the calling of methods in JavaScript files?

**Question**

Does ArkTS allow the calling of methods in JavaScript files? If yes, can you provide sample code of ArkTS interacting with JavaScript?

**Answer**

To use a JavaScript file in an .ets file, simply import and invoke it exactly as you would import and invoke any ts or ets module.

import {jsFunc} from './JsLib';
@Entry
@Component
struct Index {

  build() {
    Column({ space: 20 }) {
      Text("Import Js Demo")
      Button("Call Js")
        .onClick(() => {
          jsFunc(); // Call jsFunc from js file
        })
    }
    .width("100%")
    .height("100%")
    .padding(10)
  }
}

The demo in the **JsLib.js** file is as follows:

export function jsFunc(){
    console.info("this is a js function");
}
