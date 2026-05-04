# What should I do if it crashes when using the input parameters to refresh the UI in aboutToReuse?

**Question**

When a reusable custom component is re-added to the node tree from the reuse cache, the **aboutToReuse** lifecycle callback is triggered and the component construction parameters are transferred to **aboutToReuse**.

// ...
@ObjectLink person: Person
// ... 
aboutToReuse(params: Record<string, Object>): void {
  const originItem = this.person
  const originIndex = this.index
  this.index = params.index as number;

  // this.person = params.person as Person crashes.
  console.info(\`aboutToReuse index:${this.index} person.name:${this.person.name} Original data index : ${originIndex} name: ${originItem.name}\`);
}

It crashes when **this.person = params.person as Person** is used in **aboutToReuse**.

**Solution**

If variables decorated with **@Link**, **@StorageLink**, **@ObjectLink**, **@Consume**, and **@Prop** are refreshed in **aboutToReuse**, undefined behavior may occur. In addition, the performance may deteriorate. These variables are automatically refreshed by the ArkUI framework. You can refer to: [Avoiding Repeated Assignment of Automatically Updated State Variables in aboutToReuse()](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-component-reuse#section7441712174414)
