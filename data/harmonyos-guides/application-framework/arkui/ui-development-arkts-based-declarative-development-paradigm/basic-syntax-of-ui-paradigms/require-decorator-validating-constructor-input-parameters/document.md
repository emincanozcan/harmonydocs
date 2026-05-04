# @Require Decorator: Validating Constructor Input Parameters

The @Require decorator is used to declare that specific parameters – either regular variables (not decorated by any other decorator) or variables decorated with @Prop, @State, @Provide, @BuilderParam, or @Param – must be passed in to the constructor.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/TJl6U3qpQxCYBClST60lWA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72279ACAEB84EBE359DD37D9BE709314CADC29E7F0EEED2CA3A583A218B67232)

Validation for @Prop and @BuilderParam decorated variables is supported since API version 11.

This decorator is supported in ArkTS widgets since API version 11.

This decorator can be used in atomic services since API version 11.

Validation for regular variables and @State, @Provide, or @Param decorated variables is supported since API version 12.

#### Overview

When @Require is applied to a regular variable or a variable decorated with [@Prop](../../ui-paradigm-state-management/state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), [@State](../../ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md), [@Provide](../../ui-paradigm-state-management/state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), [@Param](../../ui-paradigm-state-management/state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md), or [@BuilderParam](../component-extension/builderparam-decorator-referencing-the-builder-function/document.md) within a custom component, that variable must be provided during the construction of the custom component.

#### Constraints

The @Require decorator can only decorate a regular variable or a variable decorated with @Prop, @State, @Provide, @BuilderParam, or @Param in a struct.

For details about the usage in DevEco Studio Previewer, see [PreviewChecker Inspection Rules](https://developer.huawei.com/consumer/en/doc/harmonyos-guides-V5/ide-previewer-previewchecker-V5).

#### Use Cases

When the @Require decorator is used together with a regular variable or a variable decorated with @Prop, @State, @Provide, @BuilderParam, or @Param in a child component, the parent component (for example, **SceneRequire**) must pass in the variable for constructing the child component. Failure to do so will result in a compilation error.

@Entry
@Component
struct SceneRequire {
  @State message: string = 'Hello World';

  @Builder
  buildTest() {
    Row() {
      Text('Hello, world')
        .fontSize(30)
    }
  }

  build() {
    Row() {
      // All @Require decorated parameters in Child must be passed here.
      Child({
        regularValue: this.message,
        stateValue: this.message,
        provideValue: this.message,
        initMessage: this.message,
        message: this.message,
        buildTest: this.buildTest,
        initBuildTest: this.buildTest
      })
    }
  }
}

@Component
struct Child {
  @Require regularValue: string;
  @Require @State stateValue: string;
  @Require @Provide provideValue: string;
  @Require @BuilderParam buildTest: () => void;
  @Require @BuilderParam initBuildTest: () => void;
  @Require @Prop initMessage: string;
  @Require @Prop message: string;

  build() {
    Column() {
      Text(this.initMessage)
        .fontSize(30)
      Text(this.message)
        .fontSize(30)
      this.initBuildTest();
      this.buildTest();
    }
    .width('100%')
    .height('100%')
  }
}

The **ChildPage** component customized using [@ComponentV2](../custom-components/creating-a-custom-component/document.md#componentv2) is initialized using the **ParentPage** component. Because @Require is used to decorate @Param, the parent component must be constructed and assigned a value.

@ObservedV2
class Info {
  @Trace public name: string = '';
  @Trace public age: number = 0;
}

@ComponentV2
struct ChildPage {
  @Require @Param childInfo: Info;
  @Require @Param stateValue: string;

  build() {
    Column() {
      Text(\`ChildPage childInfo name :${this.childInfo.name}\`)
        .fontSize(15)
        .height(30)
      Text(\`ChildPage childInfo age :${this.childInfo.age}\`)
        .fontSize(15)
        .height(30)
      Text(\`ChildPage stateValue age :${this.stateValue}\`)
        .fontSize(15)
        .height(30)
    }
  }
}

@Entry
@ComponentV2
struct ParentPage {
  info1: Info = { name: 'Tom', age: 25 };
  label1: string = 'Hello World';
  @Local info2: Info = { name: 'Tom', age: 25 };
  @Local label2: string = 'Hello World';

  build() {
    Column() {
      Text(\`info1: ${this.info1.name}  ${this.info1.age}\`) // Text1.
        .fontSize(25)
        .height(30)
      // The parent component ParentPage performs construction assignment when initializing the child component ChildPage.
      // Values are passed to the childInfo and stateValue properties in ChildPage, which are decorated with @Require and @Param.
      ChildPage({ childInfo: this.info1, stateValue: this.label1 }) // Create a custom component.
      Text(\`info2: ${this.info2.name}  ${this.info2.age}\`) // Text2.
        .fontSize(25)
        .height(30)
      // Similarly, construction assignment is performed when the parent component creates the child component.
      ChildPage({ childInfo: this.info2, stateValue: this.label2 }) // Create a custom component.
      Button('change info1&info2')
        .onClick(() => {
          this.info1 = { name: 'Cat', age: 18 }; // Text1 is not re-rendered because info1 is not decorated with a decorator and cannot listen for value changes.
          this.info2 = { name: 'Cat', age: 18 }; // Text2 will be re-rendered because info2 is decorated with a decorator and can listen for value changes.
          this.label1 = 'Luck'; // No re-rendering occurs because label1 is not decorated with a decorator and cannot listen for value changes.
          this.label2 = 'Luck'; // Re-rendering occurs because label2 is decorated with a decorator and can listen for value changes.
        })
    }
    .width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/jApIGuuKTFC8wKQeGC0Blw/en-us_image_0000002537764434.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0B7A289E65243C5B8A4574FE33ABC5AF5280492164A1B704AF18DBBF29E250C)

Since API version 18, @Require can decorate state variables decorated with @State, @Prop, or @Provide) without requiring a local initial value. These variables can be used directly in the component without compilation errors.

@Entry
@Component
struct PageOne {
  message: string = 'Hello World';

  build() {
    Column() {
      ChildIndex({ message: this.message })
    }
  }
}

@Component
struct ChildIndex {
  @Require @State message: string;

  build() {
    Column() {
      Text(this.message) // No local initial value needed (since API version 18).
    }
  }
}

#### FAQs

When the @Require decorator is used with @Prop, @State, @Provide, @BuilderParam, and common variables (variables not decorated with state decorators) in a state management V1 component, if the parent component **Index** does not pass the corresponding parameters when constructing **Child**, the compilation fails. When the @Require decorator is used with @Param in a state management V2 component, if the parent component **Index** does not pass the corresponding parameters when constructing **ChildV2**, the compilation fails.

**Incorrect Usage**

@Entry
@Component
struct Index {
  @State message: string = 'Hello World!';

  @Builder
  buildTest() {
    Row() {
      Text('Hello, world!!')
        .fontSize(30)
    }
  }

  build() {
    Row() {
      // Error: The @Require decorated parameters are not passed during Child and ChildV2 construction.
      Child()
      ChildV2()
    }
  }
}

@Component
struct Child {
  // @Require decorated parameters that are not passed by the parent component
  @Require regularValue: string;
  @Require @State stateValue: string;
  @Require @Provide provideValue: string;
  @Require @BuilderParam initBuildTest: () => void;
  @Require @Prop initMessage: string;

  build() {
    Column() {
      Text(this.initMessage)
        .fontSize(30)
      this.initBuildTest();
    }
  }
}

@ComponentV2
struct ChildV2 {
  // @Require decorated parameters that are not passed by the parent component
  @Require @Param message: string;

  build() {
    Column() {
      Text(this.message)
    }
  }
}

If the parent component **Example** passes corresponding parameters when constructing **ChildV1** and **ChildV2**, the compilation is successful.

**Correct Usage**

@Entry
@Component
struct Example {
  @State message: string = 'Hello World!';

  @Builder
  buildTest() {
    Row() {
      Text('Hello, world!!')
        .fontSize(30)
    }
  }

  build() {
    Row() {
      // Pass parameters during ChildV1 and ChildV2 construction. The compilation is successful.
      ChildV1({
        regularValue: 'Hello',
        stateValue: 'Hello',
        provideValue: 'Hello',
        initBuildTest: this.buildTest,
        initMessage: 'Hello'
      })
      ChildV2({ message: this.message })
    }
  }
}

@Component
struct ChildV1 {
  // @Require decorated parameters that are not passed by the parent component
  @Require regularValue: string;
  @Require @State stateValue: string;
  @Require @Provide provideValue: string;
  @Require @BuilderParam initBuildTest: () => void;
  @Require @Prop initMessage: string;

  build() {
    Column() {
      Text(this.initMessage)
        .fontSize(30)
      this.initBuildTest();
    }
  }
}

@ComponentV2
struct ChildV2 {
  // @Require decorated parameters that are not passed by the parent component
  @Require @Param message: string;

  build() {
    Column() {
      Text(this.message)
    }
  }
}
