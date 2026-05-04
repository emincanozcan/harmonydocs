# Can I dynamically add fields for ValuesBucket?

**Solution**

**ValuesBucket** is implemented as follows:

export type ValuesBucket = Record<string, ValueType | Uint8Array | null>;

To dynamically add fields, refer to the code snippet below:

function set(): void {

  let value : ValuesBucket={};
  let name : string ='NAME';
  value\[name\]= 'cxx';
  value\['AGE'\]=18;
  value\['SALARY'\]=20000;
}
