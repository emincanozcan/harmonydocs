# How do I declare the custom type object passed to the native side in the index.d.ts file?

The following uses **testCb** as an example.

class testCb {
  testNum: number = 0;
  testString: string = "";
}

Method 1:

Use the object type to declare it in the **index.d.ts** file.

export const modifyObject: (a: object) => object;

Method 2:

Create an **xx.ts** file, export the class from the **xx.ts** file, and import the class to the **index.d.ts** file for use.

Export the class **testCa** from the **test.ts** file.

export class testCa {
  testNum: number = 0;
  testString: string = "";
}

Import the class **testCa** to index.d.ts and use it.

import { testCa } from "../../../ets/pages/interface/CustomObject"
export const test1: (a: testCa) => void;
