# @Provide and @Consume Decorators: Two-Way Synchronization with Descendant Components

@Provide and @Consume are used for bidirectional data synchronization with subsequent components and status data transfer between multiple layers. They do not involve passing a variable from component to component multiple times.

An @Provide decorated state variable exists in the ancestor component and is said to be "provided" to descendent components. An @Consume decorated state variable is used in a descendent component. It is linked to ("consumes") the provided state variable in its ancestor component.

@Provide/@Consume is bidirectional synchronization across component levels. Before reading the @Provide and @Consume documents, it would be helpful if you have a basic understanding of the basic syntax of the UI paradigm and custom components. You are advised to read [Basic Syntax Overview](../../../../basic-syntax-of-ui-paradigms/basic-syntax-overview/document.md), [Declarative UI Description](../../../../basic-syntax-of-ui-paradigms/declarative-ui-description/document.md), and [Creating a Custom Component](../../../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md) in advance. For best practices, see [State Management](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-status-management). For FAQs, see [State Management Development](../../../state-management-development/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/qpOeXwCvRgqRWl203sqgBg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7F8104AAB3AFDBD98D4E7CE5F6A4A61E2558F55160128F72B9C436A2535DE861)

These two decorators can be used in ArkTS widgets since API version 9.

These two decorators can be used in atomic services since API version 11.

In API version 19 and earlier versions, @Provide and @Consume bidirectional synchronization supports only declarative nodes.

Since API version 20, @Consume decorated variables support default value assignment. If no matching @Provide is found, the @Consume decorated variable initializes with its default value. When a matching @Provide is found, the @Consume decorated variable uses the @Provide value, and the default value is ignored.

Since API version 20, you can set the [BuildOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode#buildoptions12) parameter **enableProvideConsumeCrossing** to **true** in [BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode) to enable cross-[BuilderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode) two-way synchronization for @Provide and @Consume. Note that BuilderNode constructs nodes before adding them to the component tree. Therefore, @Consume decorated variables defined within BuilderNode must have default values. After BuilderNode is mounted to the tree, it retrieves the latest @Provide data to establish two-way synchronization. For details, see [Using @Consume to Establish Two-Way Synchronization with @Provide Across BuilderNode Scenarios](#using-consume-to-establish-two-way-synchronization-with-provide-across-buildernode-scenarios).

#### **Overview**

@Provide/@Consume decorated state variables have the following features:

-   State variables decorated with @Provide are automatically available to all their descendant components, eliminating the need for manual variable passing through component hierarchies.
    
-   The descendants use @Consume to obtain the variables provided by @Provide and establish bidirectional data synchronization between @Provide and @Consume. [@State](../state-decorator-state-owned-by-component/document.md)/[@Link](../link-decorator-two-way-synchronization-between-parent-and-child-components/document.md) The difference is that the former can be transferred between multi-level parent and child components more conveniently.
    
-   @Provide and @Consume are bound using variable names or aliases. They must be of the same type. Otherwise, implicit type conversion occurs, causing application exceptions.
    

// Binding through the same variable name
@Provide age: number = 0;
@Consume age: number;
   
// Binding through the same variable alias
@Provide('a') id: number = 0;
@Consume('a') age: number;
   
// Binding by matching the alias of the @Provide decorated variable with the name of the @Consume decorated variable
@Provide('a') id: number = 0;
@Consume a: number;
   
// Binding by matching the name of the @Provide decorated variable with the alias of the @Consume decorated variable
@Provide id: number = 0;
@Consume('id') a: number;
   

When @Provide specifies a variable alias, both the original variable name and alias are stored. @Consume uses its specified alias (or variable name if no alias exists) as the search key. A binding is successfully established when @Consume's search key matches either the variable name or alias stored by @Provide.

#### Decorator Description

| @Provide Decorator | Description |
| :-- | :-- |
| Parameters | 
Alias: constant string, optional.

If an alias is specified, the variable is bound using the alias. If no alias is specified, the variable is bound using the variable name.

allowOverride: (optional) overriding allowed. The value is of the string type.

If allowOverride is used to specify an alias, the alias can be overridden, that is, the @Provide variable with the same name can exist.

If allowOverride is not used, the name must be unique. For details, see [Support for the allowOverride Parameter](#support-for-the-allowoverride-parameter).

 |
| Allowed variable types | 

Object, class, string, number, Boolean, enum, and array of these types.

API version 10 and later: [Date type](#decorating-variables-of-the-date-type).

API version 11 and later: [Map](#decorating-variables-of-the-map-type), [Set](#decorating-variables-of-the-set-type), undefined, null, union types defined by the ArkUI framework, for example, [Length](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#length), [ResourceStr](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#resourcestr), and [ResourceColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#resourcecolor). For details, see [Using @Provide and @Consume with Union Type Instances](#using-provide-and-consume-with-union-type-instances).

 |
| Disallowed variable types | Function. |
| Initialization Rules | 

Local default values must be defined.

A non-undefined variable can be transferred from the parent component. In this case, the variable is used for initialization.

If the parent component does not transfer a variable or transfers an undefined variable, the local default value is used for initialization.

 |
| Synchronization Rule | 

**When a child component is used**:

Does not synchronize with any type of variable in the parent component.

When the external variable transferred by the parent component is initialized for @Provide, it is used only as the initial value. The subsequent variable changes will not be synchronized to @Provide.

**When the parent component is used**:

You can initialize the regular variables, @State, @Link, [@Prop](../prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), and @Provide of the child component.

The changes of the @Provide variable are synchronized to the @Link and @Prop variables of the child component.

The @Consume variable that matches the alias in the descendant child component is double-synchronized.

 |

**Figure 1** @Provide initialization rule

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/VOqtg98IRWeXq-i0Ui1yPg/en-us_image_0000002568764175.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E8F214A841A0B167B99934A90D3DA902B7271BE25C029BB21372841E62DBBED7)

| @Consume Decorator | Description |
| :-- | :-- |
| Parameters | 
Alias: constant string, optional.

If the alias is specified, the variable is provided under the alias name only. If the alias is not specified, the variable is provided under the variable name.

 |
| Allowed variable types | 

Object, class, string, number, Boolean, enum, and array of these types.

API version 10 and later: [Date type](#decorating-variables-of-the-date-type).

API version 11 and later: [Map](#decorating-variables-of-the-map-type), [Set](#decorating-variables-of-the-set-type), undefined, null, union types defined by the ArkUI framework, for example, [Length](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#length), [ResourceStr](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#resourcestr), and [ResourceColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#resourcecolor). For details, see [Using @Provide and @Consume with Union Type Instances](#using-provide-and-consume-with-union-type-instances).

**NOTE**

Before API version 20: An @Consume decorated variable must have a matching @Provide decorated variable with the corresponding attribute name or alias in its parent or ancestor component chain.

 |
| Disallowed variable types | Function. |
| Initialization Rules | 

In versions earlier than API version 20, the default value of the variable decorated by @Consume cannot be set locally. The variable decorated by @Provide must match the variable decorated by @Consume.

Since API version 20, @Consume supports default values. If a matching @Provide is found, the @Provide decorated variable value takes precedence as the initial value. If the @Provide variable is not matched, the local default value is used. For details, see [Setting Default Values for @Consume Decorated Variables](#setting-default-values-for-consume-decorated-variables).

 |
| Synchronization Rule | 

**When a child component is used**:

The @Provide variable that matches the ancestor component is synchronized bidirectionally.

**When the parent component is used**:

You can initialize the regular variables, @State, @Link, @Prop, and @Provide of child components.

The change of the @Consume variable is synchronized to the @Link and @Prop variables of the child component.

 |

**Figure 2** @Consume initialization rule

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/QgyTNxFMTs2R9HUmFoQbFA/en-us_image_0000002537764450.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FDCD6BCEFBA8E303A930C907B1F56B1114C70150A66E862E0C3240BC3CDC3CD0)

#### Observed Changes and Behavior

## Observed Changes

-   When the decorated variable is of the Boolean, string, or number type, its value change can be observed.
    
-   When the decorated variable is of the class or Object type, its value change and value changes of all its attributes, that is, the attributes that **Object.keys(observedObject)** returns, can be observed.
    
-   When the decorated variable is an array, you can observe changes to the array values, array elements, and API operations performed on the array. For details, see [Decorating Variables of the Array Type](#decorating-variables-of-the-array-type).
    
-   When the decorated object is Date, you can view the overall value assignment of Date. In addition, you can call the setFullYear, setMonth, setDate, setHours, setMinutes, setSeconds, setMilliseconds, setTime, setUTCFullYear, setUTCMonth, setUTCDate, setUTCHours, setUTCMinutes, setUTCSeconds, setUTCMilliseconds interface of Date to update the attributes of Date. For details, see [Decorating Variables of the Date Type](#decorating-variables-of-the-date-type).
    
-   When the decorated object is of the **Map** type, the following changes can be observed: (1) complete **Map** object reassignment; (2) changes caused by calling **set**, **clear**, or **delete**. For details, see [Decorating Variables of the Map Type](#decorating-variables-of-the-map-type).
    
-   When the decorated object is of the **Set** type, the following changes can be observed: (1) complete **Set** object reassignment; (2) changes caused by calling **add**, **clear**, or **delete**. For details, see [Decorating Variables of the Set Type](#decorating-variables-of-the-set-type).
    

## Framework Behavior

1.  Initial rendering:
    
    1.  The @Provide decorated variable is passed to all child components of the owning component as a map.
    2.  If @Consume decorated variables are used in child components, the framework searches the map for @Provide decorated variables matching the variable name or alias. If no match is found: Before API version 20: A JS error is thrown. Since API version 20: The framework checks whether @Consume has a default value; if not, a JS error is thrown.
    3.  During initialization of @Consume variables, if a matching @Provide is found in the map, the process resembles @State/@Link initialization: @Consume saves the @Provide reference and registers itself with the @Provide decorated variable.
    4.  Since API version 20, if no matching @Provide is found and @Consume has a default value, @Consume creates a temporary data source using the default value to maintain notification chain continuity.
2.  When the @Provide decorated variable is updated:
    
    1.  The system traverses and updates all system components (**elementId**) and state variable (@Consume) that depend on the @Provide decorated variable, with which the @Consume decorated variable has registered itself on initial render. After the @Provide decorated variable of the parent component is changed, all system components (**elementId**) and state variables (@Consume) that depend on the parent component are traversed and updated.
    2.  After the @Consume decorated variable is updated in all owning child components, all system components (**elementId**) that depend on the @Consume decorated variable are updated. In this way, changes to the @Provide decorated variable are synchronized to the @Consume decorated variable.
3.  When the @Consume decorated variable is updated:
    
    As can be learned from the initial render procedure, the @Consume decorated variable holds an instance of @Provide. After the @Consume decorated variable is updated, the update method of @Provide is called to synchronize the changes to @Provide.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/5GgXtN6ZRqWWi_sbSDb3vA/en-us_image_0000002537924390.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A9DBB332E0D33A3B1356EA4696B5E993B25B61407751D358A389081CEFE5EB98)

#### Constraints

1.  The **key** parameter of @Provide and @Consume must be of the string type. Otherwise, a compilation error is thrown.
    
    // Incorrect usage. An error is reported during compilation.
    let change: number = 10;
    @Provide(change) message: string = 'Hello';
    
    // Correct usage.
    let change: string = 'change';
    @Provide(change) message: string = 'Hello';
    
2.  @Consume decorated variables cannot be initialized via constructor parameters. Otherwise, a compilation error is thrown. @Consume can only be initialized by matching corresponding @Provide decorated variables via **key** or, since API version 20, by using default values.
    
    **Incorrect Usage**
    
    @Component
    struct Child {
      @Consume msg: string;
    
      build() {
        Text(this.msg)
      }
    }
    
    @Entry
    @Component
    struct Parent {
      @Provide message: string = 'Hello';
    
      build() {
        Column() {
          // Incorrect format. External initialization is not allowed.
          Child({msg: 'Hello'})
        }
      }
    }
    
    **Correct Usage**
    
    @Component
    struct Child {
      @Consume num: number;
      // Since API version 20, @Consume decorated variables support default values.
      @Consume num1: number = 17;
    
      build() {
        Column() {
          Text(\`Value of num: ${this.num}\`)
          Text(\`Value of num1: ${this.num1}\`)
        }
      }
    }
    
    @Entry
    @Component
    struct Parent {
      @Provide num: number = 10;
    
      build() {
        Column() {
          Text(\`Value of num: ${this.num}\`)
          Child()
        }
      }
    }
    
3.  @When the **key** of @Provide is defined repeatedly, the framework throws a runtime error to remind you. If you need to define the **key** repeatedly, use [allowoverride](#support-for-the-allowoverride-parameter).
    
    // Incorrect format. "a" is defined repeatedly.
    @Provide('a') count: number = 10;
    @Provide('a') num: number = 10;
    
    // Correct usage.
    @Provide('a') count: number = 10;
    @Provide('b') num: number = 10;
    
4.  Before API version 20: A runtime error is thrown if no matching @Provide decorated variable is found during @Consume initialization. Since API version 20: A runtime error is thrown if no matching @Provide is found and no default value is set for @Consume.
    
    **Incorrect Usage**
    
    @Component
    struct Child {
      @Consume num: number;
    
      build() {
        Column() {
          Text(\`Value of num: ${this.num}\`)
        }
      }
    }
    
    @Entry
    @Component
    struct Parent {
      // Incorrect format. @Provide is missing.
      num: number = 10;
    
      build() {
        Column() {
          Text(\`Value of num: ${this.num}\`)
          Child()
        }
      }
    }
    
    **Correct Usage**
    
    @Component
    struct Child {
      @Consume num: number;
      // Correct usage. Since API version 20, @Consume decorated variables support default values.
      @Consume numWithDefaultValue: number = 6;
    
      build() {
        Column() {
          Text(\`Value of num: ${this.num}\`)
          Text(\`Value of numWithDefaultValue: ${this.numWithDefaultValue}\`)
        }
      }
    }
    
    @Entry
    @Component
    struct Parent {
      // Correct usage.
      @Provide num: number = 10;
    
      build() {
        Column() {
          Text(\`Value of num: ${this.num}\`)
          Child()
        }
      }
    }
    
5.  @Provide and @Consume cannot decorate variables of the function type. Otherwise, the framework throws a runtime error.
    
6.  Since API version 20, @Provide and @Consume support cross-BuilderNode pairing. When BuilderNode is constructed, @Consume locates the nearest @Provide by key matching. Both must have identical types; type mismatches result in runtime errors.
    
    You must verify type compatibility, including class instances. For example:
    
    class A {}
    class B {}
    // Both variables are objects but have different constructors, making them incompatible types.
    @Provide message: A = new A();
    @Consume message: B = new B();
    
    In non-BuilderNode scenarios, it is recommended that you maintain identical types for @Provide/@Consume pairs. Although runtime validation is not strict, the @Consume variable undergoes implicit type conversion to match the @Provide variable type during initialization.
    
    import { NodeController, BuilderNode, FrameNode, UIContext } from '@kit.ArkUI';
    
    @Builder
    function buildText() {
      Column() {
        Child()
      }
    }
    
    class TextNodeController extends NodeController {
      private builderNode: BuilderNode<\[\]> | null = null;
    
      constructor() {
        super();
      }
    
      makeNode(context: UIContext): FrameNode | null {
        this.builderNode = new BuilderNode(context);
        // Configure cross-BuilderNode support for @Provide/@Consume.
        this.builderNode.build(wrapBuilder(buildText), undefined,
          { enableProvideConsumeCrossing: true });
        // Mount the root node of the BuilderNode to the NodeContainer.
        return this.builderNode.getFrameNode();
      }
    }
    
    @Entry
    @Component
    struct Index {
      @Provide message: string = 'hello';
      controller: TextNodeController = new TextNodeController();
    
      build() {
        Column() {
          NodeContainer(this.controller)
            .width('100%')
            .height(100)
        }
        .width('100%')
        .height('100%')
      }
    }
    
    
    @Component
    struct Child {
      // After the child component is mounted via BuilderNode, @Consume and @Provide in Index have incompatible types, causing a runtime error.
      @Consume message: number = 0;
    
      build() {
        Column() {
          Text(\`@Consume ${this.message}\`)
        }
      }
    }
    
7.  If the parent component passes **undefined**, the variable decorated by @Provide is still initialized using the local default value.
    
    @Entry
    @Component
    struct Parent {
      @State count: number | undefined = undefined;
    
      build() {
        Column() {
          Text(\`Parent count value: ${this.count}\`)
            .fontSize(20)
            .margin(10)
          Child({ count: this.count })
        }
      }
    }
    
    @Component
    struct Child {
      @Provide count: number | undefined = 0;
    
      build() {
        Column() {
          Text(\`Child count value: ${this.count}\`)
            .fontSize(20)
            .margin(10)
        }
      }
    }
    

#### When to Use

## @Provide and @Consume Variables are Two-way Bound

The following example demonstrates two-way synchronization between @Provide and @Consume variables in child components. When buttons in **ToDo** and **ToDoItem** components are clicked, **count** changes are synchronized bidirectionally across both components.

@Component
struct ToDoItem {
  // The @Consume decorated variable is bound to the @Provide decorated variable in its ancestor component ToDo under the same attribute name.
  @Consume count: number;

  build() {
    Column() {
      Text(\`count(${this.count})\`)
      Button(\`count(${this.count}), count + 1\`)
        .onClick(() => this.count += 1)
    }
    .width('50%')
  }
}

@Component
struct ToDoList {
  build() {
    Row({ space: 5 }) {
      ToDoItem()
      ToDoItem()
    }
  }
}

@Component
struct ToDoDemo {
  build() {
    ToDoList()
  }
}

@Entry
@Component
struct ToDo {
  // @Provide decorated variable count is provided by the entry component ToDo to its descendants.
  @Provide count: number = 0;

  build() {
    Column() {
      Button(\`count(${this.count}), count + 1\`)
        .onClick(() => this.count += 1)
      ToDoDemo()
    }
  }
}

## Decorating Variables of the Array Type

In this example, the **message** variable is of the **number\[\]** type. When the button is clicked, the value of **message** changes, and the UI is re-rendered.

@Entry
@Component
struct Index {
  @Provide message: number\[\] = \[0, 1, 2, 3\];

  build() {
    Column() {
      ForEach(this.message, (item: number) => {
        Text(\`Provide ${item}\`)
          .fontSize(20)
          .margin(10)
      })
      // Add an element to the array, triggering UI update.
      Button('Push element')
        .onClick(() => {
          this.message.push(4);
        })
        .width(300)
        .margin(10)
      // Delete an array element, triggering UI update.
      Button('Pop element')
        .onClick(() => {
          this.message.pop();
        })
        .width(300)
        .margin(10)
      Child()
    }
  }
}

@Component
struct Child {
  @Consume message: number\[\] = \[0, 1, 2, 3\];

  build() {
    Row() {
      Column() {
        ForEach(this.message, (item: number) => {
          Text(\`Consume ${item}\`)
            .fontSize(20)
            .margin(10)
        })
        // Reassign the value of the array, triggering UI update.
        Button('Reset array')
          .onClick(() => {
            this.message = \[9, 8, 7, 6\];
          })
          .width(300)
          .margin(10)
        // Update the array element, triggering UI update.
        Button('Modify element\[0\]')
          .onClick(() => {
            this.message\[0\] = 10;
          })
          .width(300)
          .margin(10)
      }
      .width('100%')
    }
  }
}

## Decorating Variables of the Map Type

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/4thL2xreSQmceIKkIKZN-g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=47E125A4049B0040A8A59B787029756C4A251F977581634126B5CF074F1FECF7)

@Provide and @Consume support the Map type since API version 11.

In this example, the **message** variable is of the Map<number, string> type. When the button is clicked, the value of **message** changes, and the UI is re-rendered.

@Component
struct Child {
  @Consume message: Map<number, string>

  build() {
    Column() {
      ForEach(Array.from(this.message.entries()), (item: \[number, string\]) => {
        Text(\`${item\[0\]}\`)
          .fontSize(30)
        Text(\`${item\[1\]}\`)
          .fontSize(30)
        Divider()
      })
      Button('Consume init Map')
        .onClick(() => {
          this.message = new Map(\[\[0, 'a'\], \[1, 'b'\], \[3, 'c'\]\]);
        })
      Button('Consume set new one')
        .onClick(() => {
          this.message.set(4, 'd');
        })
      Button('Consume clear')
        .onClick(() => {
          this.message.clear();
        })
      Button('Consume replace the first item')
        .onClick(() => {
          this.message.set(0, 'aa');
        })
      Button('Consume delete the first item')
        .onClick(() => {
          this.message.delete(0);
        })
    }
  }
}

@Entry
@Component
struct MapSample {
  @Provide message: Map<number, string> = new Map(\[\[0, 'a'\], \[1, 'b'\], \[3, 'c'\]\])

  build() {
    Row() {
      Column() {
        Button('Provide init Map')
          .onClick(() => {
            this.message = new Map(\[\[0, 'a'\], \[1, 'b'\], \[3, 'c'\], \[4, 'd'\]\]);
          })
        Child()
      }
      .width('100%')
    }
    .height('100%')
  }
}

## Decorating Variables of the Set Type

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/zP0FHgzISgu2ZS6J4YvEPw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DB461EF2422BB2FA7B421DDF9FBC068ED45FCC33065AD569F1605D651AEB68F9)

@Provide and @Consume support the Set type since API version 11.

In this example, the **message** variable is of the Set<number> type. When the button is clicked, the value of **message** changes, and the UI is re-rendered.

@Component
struct Child {
  @Consume message: Set<number>

  build() {
    Column() {
      ForEach(Array.from(this.message.entries()), (item: \[number, number\]) => {
        Text(\`${item\[0\]}\`)
          .fontSize(30)
        Divider()
      })
      Button('Consume init set')
        .onClick(() => {
          this.message = new Set(\[0, 1, 2, 3, 4\]);
        })
      Button('Consume set new one')
        .onClick(() => {
          this.message.add(5);
        })
      Button('Consume clear')
        .onClick(() => {
          this.message.clear();
        })
      Button('Consume delete the first one')
        .onClick(() => {
          this.message.delete(0);
        })
    }
    .width('100%')
  }
}

@Entry
@Component
struct SetSample {
  @Provide message: Set<number> = new Set(\[0, 1, 2, 3, 4\])

  build() {
    Row() {
      Column() {
        Button('Provide init set')
          .onClick(() => {
            this.message = new Set(\[0, 1, 2, 3, 4, 5\]);
          })
        Child()
      }
      .width('100%')
    }
    .height('100%')
  }
}

## Decorating Variables of the Date Type

In this example, the **selectedDate** variable is of the Date type. After the button is clicked, the value of **selectedDate** changes, and the UI is re-rendered.

@Component
struct Child {
  @Consume selectedDate: Date;

  build() {
    Column() {
      Button(\`child increase the day by 1\`)
        .onClick(() => {
          this.selectedDate.setDate(this.selectedDate.getDate() + 1);
        })
      Button('child update the new date')
        .margin(10)
        .onClick(() => {
          this.selectedDate = new Date('2023-09-09');
        })
      DatePicker({
        start: new Date('1970-1-1'),
        end: new Date('2100-1-1'),
        selected: this.selectedDate
      })
    }
  }
}

@Entry
@Component
struct Parent {
  @Provide selectedDate: Date = new Date('2021-08-08')

  build() {
    Column() {
      Button('parent increase the day by 1')
        .margin(10)
        .onClick(() => {
          this.selectedDate.setDate(this.selectedDate.getDate() + 1);
        })
      Button('parent update the new date')
        .margin(10)
        .onClick(() => {
          this.selectedDate = new Date('2023-07-07');
        })
      DatePicker({
        start: new Date('1970-1-1'),
        end: new Date('2100-1-1'),
        selected: this.selectedDate
      })
      Child()
    }
  }
}

## Using @Provide and @Consume with Union Type Instances

@Provide and @Consume support union types, **undefined**, and **null** values. In the following example, **count** is of type string | undefined. When the **Button** in parent component Parent is clicked to modify the value or type of **count**, the **Child** component updates accordingly.

@Component
struct Child {
  // The @Consume decorated variable is bound to the @Provide decorated variable in its ancestor component Ancestors under the same attribute name.
  @Consume count: string | undefined;

  build() {
    Column() {
      Text(\`count(${this.count})\`)
      Button(\`count(${this.count}), Child\`)
        .onClick(() => this.count = 'Ancestors')
    }
    .width('50%')
  }
}

@Component
struct Parent {
  build() {
    Row({ space: 5 }) {
      Child()
    }
  }
}

@Entry
@Component
struct Ancestors {
  // The @Provide decorated variable count of the union type is provided by the entry component Ancestors for its descendant components.
  @Provide count: string | undefined = 'Child';

  build() {
    Column() {
      Button(\`count(${this.count}), Child\`)
        .onClick(() => this.count = undefined)
      Parent()
    }
  }
}

## Support for the allowOverride Parameter

**allowOverride** allows you to override an existing @Provide decorated variable.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/0exvqAj2TUO2ZVcJxrvCkg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3218431782E2D60D83B7ECE77028E76062FA7621DA7FBFBC9AFEAEE455B55CEC)

This API is available since API version 11.

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| allowOverride | string | No | Enables overriding for @Provide. When you define an @Provide decorated variable, use this parameter to override the existing variable with the same name (if any) in the same component tree. If this parameter is not used, defining a variable whose name is already in use will return an error. |

@Component
struct MyComponent {
  @Provide({ allowOverride: 'reviewVotes' }) reviewVotes: number = 10;

  build() {
  }

}

The complete sample code is as follows:

@Component
struct GrandSon {
  // The @Consume decorated variable is bound to the @Provide decorated variable in its ancestor component under the same attribute name.
  @Consume('reviewVotes') reviewVotes: number;

  build() {
    Column() {
      Text(\`reviewVotes(${this.reviewVotes})\`) // The Text component displays 10.
      Button(\`reviewVotes(${this.reviewVotes}), give +1\`)
        .onClick(() => this.reviewVotes += 1)
    }
    .width('50%')
  }
}

@Component
struct Child {
  @Provide({ allowOverride: 'reviewVotes' }) reviewVotes: number = 10;

  build() {
    Row({ space: 5 }) {
      GrandSon()
    }
  }
}

@Component
struct Parent {
  @Provide({ allowOverride: 'reviewVotes' }) reviewVotes: number = 20;

  build() {
    Child()
  }
}

@Entry
@Component
struct GrandParent {
  @Provide('reviewVotes') reviewVotes: number = 40;

  build() {
    Column() {
      Button(\`reviewVotes(${this.reviewVotes}), give +1\`)
        .onClick(() => this.reviewVotes += 1)
      Parent()
    }
  }
}

In the preceding example:

-   GrandParent declares @Provide('reviewVotes') reviewVotes: number = 40.
-   Parent is a child component of GrandParent. Declare @Provide as allowOverride and override @Provide('reviewVotes') reviewVotes: number = 40 of GrandParent. If **allowOverride** is not declared, a runtime error is thrown to indicate that the @Provide decorated variable is already in use. The same case applies to **Child**.
-   The @Consume decorated variable of **GrandSon** is initialized from the @Provide decorated variable of its nearest ancestor under the same attribute name.
-   GrandSon finds that @Provide with the same attribute name is in the ancestor Child. Therefore, the initial value of Consume('reviewVotes') reviewVotes: number is 10. If a @Provide decorated variable with the same attribute name as @Consume decorated variable is not defined in **Child**, **GrandSon** continues its search in **Parent** until it finds the one decorated by @Provide with the same attribute name, whose value is **20**.
-   If no such a variable is found when **GrandSon** has reached the root node, an error is thrown to indicate that @Provide could not be found for @Consume initialization.

## Setting Default Values for @Consume Decorated Variables

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/iqSPv8ikTeaagzcU9TJj2g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=44EBD9B5539AC38E99BFC8DBE161A6B1551B56B81A245352F27C44A2AD349024)

Since API version 20, @Consume decorated variables support default value assignment.

@Component
struct MyComponent {
  @Consume('withDefault') defaultValue: number = 10;

  build() {
  }

}

The complete sample code is as follows:

@Entry
@Component
struct Parent {
  @Provide('firstKey') provideOne: string | undefined = undefined;
  @Provide('secondKey') provideTwo: string = 'the second provider';

  build() {
    Column() {
      Row() {
        Column() {
          Text(\`${this.provideOne}\`)
          Text(\`${this.provideTwo}\`)
        }

        Column() {
          // Click the change provideOne button. The textOne attribute in the provideOne and child components changes at the same time.
          Button('change provideOne')
            .onClick(() => {
              this.provideOne = undefined;
            })
          // When the change provideTwo button is clicked, the provideTwo attribute and the textTwo attribute in the child component change at the same time.
          Button('change provideTwo')
            .onClick(() => {
              this.provideTwo = 'the next provider';
            })
        }
      }

      Row() {
        Column() {
          Child()
        }
      }
    }
  }
}

@Component
struct Child {
  // The @Consume decorated variable is bound to the @Provide decorated variable in its ancestor using the same alias, and the default value is set.
  @Consume('firstKey') textOne: string | undefined = 'child';
  // @Consume decorated variables are bound to @Provide decorated variables in their ancestors using the same alias. No default value is set.
  @Consume('secondKey') textTwo: string;
  // The @Consume decorated variable does not match the @Provide decorated variable in the ancestor, but the default value is set.
  @Consume('thirdKey') textThree: string = 'defaultValue';

  build() {
    Column() {
      Text(\`${this.textOne}\`)
      Text(\`${this.textTwo}\`)
      Text(\`${this.textThree}\`)
      // Click the change textOne button. The textOne and provideOne of the parent component change at the same time.
      Button('change textOne')
        .onClick(() => {
          this.textOne = 'not undefined';
        })
      // Click the change textTwo button. The textTwo and provideTwo of the parent component change at the same time.
      Button('change textTwo')
        .onClick(() => {
          this.textTwo = 'change textTwo';
        })
    }
  }
}

In the preceding example:

-   Parent declares **@Provide('firstKey') provideOne: string | undefined = undefined** and **@Provide('secondKey') provideTwo: string = 'the second provider'**.
-   Child declares **@Consume('firstKey') textOne: string | undefined = 'child'**, **@Consume('secondKey') textTwo: string**, and **@Consume('thirdKey') textThree: string = 'defaultValue'**.
-   **Child** is a child component of **Parent**. When the three @Consume decorated variables are initialized: **textOne** binds to **provideOne** in **Parent** via alias **firstKey**. **provideOne**'s value overrides **textOne**'s default value, so **textOne** initializes to **undefined**. **textTwo** binds to **providedTwo** in **Parent** via alias **secondKey**. **textTwo** initializes to **'the second provider'**. **textThree** finds no matching @Provide in ancestor components. If it has no default value, a runtime error is thrown. With default value **'defaultValue'**, **textThree** initializes to **'defaultValue'**.
-   The default value set for @Consume decorated variables takes effect only when no matching @Provide (via alias or name) is found in ancestor components.

## Using @Consume to Establish Two-Way Synchronization with @Provide Across BuilderNode Scenarios

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/go8F7jvMTmi_yzU4U8KG_g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F9E0D2584FB171762985499431040ED4DD782847F3120AA3E45CDCA7EBC1942F)

Since API version 20, @Provide and @Consume support cross-BuilderNode pairing.

@Provide and @Consume are supported within BuilderNode. Key considerations:

1.  @Consume variables defined in BuilderNode subtrees must have default values, or @Provide must exist within the subtree. Otherwise, runtime errors occur.
2.  After the BuilderNode is mounted to the tree, @Consume with default values searches upward for @Provide. Upon finding the nearest matching @Provide by key, @Consume establishes two-way synchronization. If no match is found, @Consume retains its default value.
3.  After the bidirectional synchronization relationship is established, if the value of the @Provide decorative variable is different from the default value of @Consume, the [@Watch](../watch-decorator-getting-notified-of-state-variable-changes/document.md) method of @Consume is called back, and @Watch methods of variables that have synchronization relationships with @Consume. For example, @Consume notifies the @Link triggering @Watch method that is bidirectionally synchronized with @Consume.
4.  When BuilderNode is unmounted from the tree, @Consume searches for the corresponding @Provide again. If the previously paired @Provide is unavailable, the synchronization relationship breaks and @Consume reverts to its default value.
5.  When @Consume disconnects from @Provide and reverts to the default value, if the value changes from @Provide's value to @Consume's default, @Watch methods on @Consume and synchronized variables are triggered.

In the following example:

1.  Click **add Child**.
    -   Construct the child node Child under BuilderNode. If @Consume in Child does not find @Provide, use the local default value for initialization.
    -   When the BuilderNode is added to the tree, @Consume in Child finds @Provide in the nearest Index, updates @Consume from the default value to the value of @Provide, and calls back the @Watch method of @Consume.
2.  After @Provide and @Consume are paired, a bidirectional synchronization relationship is established. Click either **Text(@Provide: ${this.message})** or **Text(@Consume ${this.message})**. Both **Text** components bound to @Provide and @Consume will refresh. In addition, the @Watch methods on both @Provide and @Consume are triggered.
3.  Click remove Child. In the tree under BuilderNode, @Consume in Child is disconnected from @Provide in Index. @Consume in Child is restored to the default value, and the @Watch method of @Consume is called back.
4.  Click dispose Child to release the child nodes of BuilderNode, destroy the child nodes of BuilderNode, and execute [aboutToDisappear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttodisappear).

import { NodeController, BuilderNode, FrameNode, UIContext } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

@Builder
function buildText() {
  Column() {
    Child()
  }
}

class TextNodeController extends NodeController {
  private rootNode: FrameNode | null = null;
  private uiContext: UIContext | null = null;
  private builderNode: BuilderNode<\[\]> | null = null;

  constructor() {
    super();
  }

  makeNode(context: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(context);
    this.uiContext = context;
    // Mount the rootNode to the NodeContainer.
    return this.rootNode;
  }

  addBuilderNode(): void {
    if (this.builderNode === null && this.uiContext && this.rootNode) {
      this.builderNode = new BuilderNode(this.uiContext);
      // Configure cross-BuilderNode support for @Provide/@Consume.
      this.builderNode.build(wrapBuilder(buildText), undefined,
        { enableProvideConsumeCrossing: true });
      // Mount the root node of BuilderNode to the rootNode node.
      this.rootNode.appendChild(this.builderNode.getFrameNode());
    }
  }

  removeBuilderNode(): void {
    if (this.rootNode && this.builderNode) {
      // Remove from the BuildNode node under the rootNode node.
      this.rootNode.removeChild(this.builderNode.getFrameNode());
    }
  }

  disposeNode(): void {
    if (this.rootNode && this.builderNode) {
      // Release the current BuilderNode immediately.
      this.builderNode.dispose();
    }
  }
}

@Entry
@Component
struct Index {
  @Provide @Watch('onChange') message: string = 'hello';
  controller: TextNodeController = new TextNodeController();

  onChange() {
    hilog.info(DOMAIN, 'testTag', '%{public}s', \`Index Provide change ${this.message}\`);
  }

  build() {
    Column() {
      Text(\`@Provide: ${this.message}\`)
        .fontSize(20)
        .onClick(() => {
          this.message += ' Provide';
        })

      // Execute the build method of BuilderNode to construct the customized Child component.
      // Mount BuilderNode to NodeContainer.
      // @Consume in Child can be paired with @Provide in the current index.
      // The decorated variable message of @Consume changes from default value to hello, and the @Watch method of @Consume is called back.
      Button('add Child')
        .onClick(() => {
          this.controller.addBuilderNode();
        })
      // Remove the nodes under BuilderNode from NodeContainer.
      // The value of the variable message modified by @Consume is changed from the value matching @Provide to the default value, and the @Watch method of @Consume is called back.
      Button('remove Child')
        .onClick(() => {
          this.controller.removeBuilderNode();
        })

      // Release the current BuilderNode immediately, destroy the nodes under the BuilderNode, and execute aboutToDisappear for the Child component.
      Button('dispose Child')
        .onClick(() => {
          this.controller.disposeNode();
        })
      NodeContainer(this.controller)
        .width('100%')
        .height(100)
        .backgroundColor(Color.Pink)
    }
    .width('100%')
    .height('100%')
  }
}

@Component
struct Child {
  @Consume @Watch('onChange') message: string = 'default value';

  onChange() {
    hilog.info(DOMAIN, 'testTag', '%{public}s', \`Child Consume change ${this.message}\`);
  }

  aboutToDisappear(): void {
    hilog.info(DOMAIN, 'testTag', '%{public}s', \`Child aboutToDisappear\`);
  }

  build() {
    Column() {
      Text(\`@Consume ${this.message}\`)
        .fontSize(20)
        .onClick(() => {
          this.message += ' Consume';
        })
    }
  }
}

#### FAQs

## @Provide Not Defined Error in the Case of a @BuilderParam Trailing Closure

In the [trailing closure](../../../../basic-syntax-of-ui-paradigms/component-extension/builderparam-decorator-referencing-the-builder-function/document.md#component-initialization-through-trailing-closure) scenario, when **CustomWidget** executes **this.builder()** to create its child component **CustomWidgetChild**, the **this** keyword points to the parent component **HomePage** (not **CustomWidget** itself). As such, the @Provide decorated variable declared in **CustomWidget** cannot be found, and an error is thrown. For this reason, exercise caution when using the **this** keyword with @BuilderParam.

Incorrect example:

class Tmp {
  a: string = '';
}

@Entry
@Component
struct HomePage {
  // Error 1: @Provide is not declared for HomePage.
  @Builder
  builder2($$: Tmp) {
    Text(\`${$$.a}test\`)
  }

  build() {
    Column() {
      // Error 2: A trailing closure is used to transfer the function for creating CustomWidgetChild to CustomWidget. In this case, this in the trailing closure points to HomePage.
      CustomWidget() {
        CustomWidgetChild({ builder: this.builder2 })
      }
    }
  }
}

@Component
struct CustomWidget {
  // Error 3: The @Provide variable is declared in CustomWidget. Only CustomWidget itself and its child components can consume the variable.
  @Provide('a') a: string = 'abc';
  @BuilderParam
  builder: () => void;

  build() {
    Column() {
      Button('Hello').onClick(() => {
        if (this.a == 'ddd') {
          this.a = 'abc';
        }
        else {
          this.a = 'ddd';
        }

      })
      this.builder()
    }
  }
}

@Component
struct CustomWidgetChild {
  // Error point 4: Attempting to consume @Provide('a') from CustomWidget. However, CustomWidgetChild's parent component is HomePage, and the corresponding @Provide cannot be found.
  @Consume('a') a: string;
  @BuilderParam
  builder: ($$: Tmp) => void;

  build() {
    Column() {
      this.builder({ a: this.a })
    }
  }
}

Correct:

class Tmp {
  public name: string = '';
}

@Entry
@Component
struct HomePage {
  // Correction point 1: Declare @Provide in the Entry component (root scope) to ensure that child components can correctly consume.
  @Provide('name') name: string = 'abc';

  @Builder
  builder2($$: Tmp) {
    Text(\`${$$.name} test\`)
  }

  build() {
    Column() {
      Button('Hello').onClick(() => {
        if (this.name == 'ddd') {
          this.name = 'abc';
        } else {
          this.name = 'ddd';
        }
      })
      // Correction point 2: CustomWidget acts as a container without declaring @Provide, only forwarding the builder.
      CustomWidget() {
        CustomWidgetChild({ builder: this.builder2 })
      }
    }
  }
}

@Component
struct CustomWidget {
  @BuilderParam
  builder: () => void;

  build() {
    this.builder()
  }
}

@Component
struct CustomWidgetChild {
  // Correction point 3: @Consume correctly obtains @Provide('name') from the root scope (HomePage).
  @Consume('name') name: string;
  @BuilderParam
  builder: ($$: Tmp) => void;

  build() {
    Column() {
      this.builder({ name: this.name })
    }
  }
}
