# if/else: Conditional Rendering

ArkTS supports conditional rendering, allowing you to display different content based on the application state using **if**, **else**, and **else if** statements.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Rh9bTgEqRH2uA2fomYkfqg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061931Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D0A25D959A1454B6C7FD9AB58861606B7EB60F419BEC2352426B908728412B3A)

This API can be used in ArkTS widgets since API version 9.

#### Usage Rules

-   Supported conditional statements include **if**, **else**, and **else if**.
    
-   Conditions in **if** and **else if** statements can utilize both state variables and regular variables. (State variables trigger UI re-rendering when their values change, while regular variables do not.)
    
-   Conditional statements can be embedded within container components to dynamically build different child components.
    
-   Conditional rendering maintains the parent-child component relationship hierarchy. The conditional statements do not override the constraints that parent components impose on their children. For example, certain container components enforce restrictions on child component types or quantities. When conditional rendering is used within these containers, the same restrictions apply to components created within conditional branches. A specific example: The [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid) container component only supports [GridItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-griditem) as direct children. When conditional statements are used within the **Grid** component, only **GridItem** components can be used in conditional branches.
    
-   The build function inside each conditional branch must follow the special rules for build functions. Each of such build functions must create one or more components. An empty build function that creates no components will result in a syntax error. For details about the build function specifications, see [Basic Syntax Overview](../../basic-syntax-of-ui-paradigms/basic-syntax-overview/document.md) and [Declarative UI Description](../../basic-syntax-of-ui-paradigms/declarative-ui-description/document.md).
    

#### Update Mechanism

A conditional statement updates whenever a state variable used inside the **if** or **else if** condition changes. Specifically:

1.  The conditional statement re-evaluates the conditions. If the evaluation of the conditions changes, steps 2 and 3 are performed. Otherwise, no follow-up operation is required.
    
2.  All previously constructed child components within the conditional branch are removed from the component tree.
    
3.  The build function of the new active branch is executed, and the generated child components are added to the **if** parent component. If no matching **else** branch exists when conditions change, no new build function executes.
    

Condition expressions can include TypeScript expressions. However, expressions within constructors must not modify application state.

#### Use Cases

## Basic Conditional Rendering with if

@Entry
@Component
struct IfExample {
  @State count: number = 0;

  build() {
    Column() {
      Text(\`count=${this.count}\`)

      if (this.count > 0) {
        Text(\`count is positive\`)
          .fontColor(Color.Green)
      }

      Button('increase count')
        .onClick(() => {
          this.count++;
        })

      Button('decrease count')
        .onClick(() => {
          this.count--;
        })
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/9U7cLEnES1GAoDFNoK67ag/en-us_image_0000002568764213.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061931Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=95993832F6DABD3F58B4749AA43CB31FA8DBD5BA48AA4AB932B82E81A83CCA67)

Each branch of the **if** statement includes a build function. Each of such build functions must create one or more components. On initial render, **if** will execute a build function and add the generated child component to its parent component.

**if** updates whenever a state variable used inside the **if** or **else if** condition changes, and re-evaluates the conditions. If the evaluation of the conditions changes, it means that another branch of **if** needs to be built. In this case, the ArkUI framework will:

1.  Remove all previously rendered components from the previous branch.
    
2.  Execute the build function of the new active branch and add the generated components to the parent container.
    

In this example, when **count** increases from 0 to 1, the condition **if (this.count > 0)** becomes true, executing the branch's build function to create and add a **Text** component to the parent **Column**. If **count** changes back to 0 later, then the **Text** component will be removed from the **Column** component. Since there is no **else** branch, no new build function will be executed.

## if/ else Statements and Child Component States

This example involves an **if/else** statement and a child component with a [@State](../../ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md) decorated variable.

@Component
struct CounterView {
  @State counter: number = 0;
  label: string = 'unknown';

  build() {
    Column({ space: 20 }) {
      Text(\`${this.label}\`)
      Button(\`counter ${this.counter} +1\`)
        .onClick(() => {
          this.counter += 1;
        })
    }
    .margin(10)
    .padding(10)
    .border({ width: 1 })
  }
}

@Entry
@Component
struct MainView {
  @State toggle: boolean = true;

  build() {
    Column() {
      if (this.toggle) {
        CounterView({ label: 'CounterView #positive' });
      } else {
        CounterView({ label: 'CounterView #negative' });
      }
      Button(\`toggle ${this.toggle}\`)
        .onClick(() => {
          this.toggle = !this.toggle;
        })
    }
    .width('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/PV0Q7Jj3SP2s2ra6ZL0OHQ/en-us_image_0000002537764488.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061931Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6D03562E6A608A50E716372A631C18E33D8E55FA8347C09579748A16F95376D6)

Initial rendering: creates **CounterView** child component with label **'CounterView #positive'** and initial **counter** value **0**.

**Modification to the counter variable of CounterView**: re-renders the existing **CounterView** component (with label **'CounterView #positive'**) while preserving the state variable value.

**MainView.toggle change to false**: updates the **if** statement, causing the following:

1.  Removal of the old **CounterView** instance (**label**: **'CounterView #positive'**).
2.  Creation of a new **CounterView** instance (**label**: **'CounterView #negative'**) with **counter** reset to **0**.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/u9MGDdg3SwO6cAn5_XSyAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061931Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=11285CE836A9578721ACED95EADDCDC966C287462FD24E1285C483AC25F5DBAC)

**CounterView(label: 'CounterView #positive')** and **CounterView(label: 'CounterView #negative')** are two distinct instances of the same custom component. When the **if** branch changes, there is no update to an existing child component or no preservation of state.

The following example shows the required modifications if the value of **counter** needs to be preserved when the **if** condition changes:

@Component
struct KeepCounterView {
  @Link counter: number;
  label: string = 'unknown';

  build() {
    Column({ space: 20 }) {
      Text(\`${this.label}\`)
        .fontSize(20)
      Button(\`counter ${this.counter} +1\`)
        .onClick(() => {
          this.counter += 1;
        })
    }
    .margin(10)
    .padding(10)
    .border({ width: 1 })
  }
}

@Entry
@Component
struct KeepMainView {
  @State toggle: boolean = true;
  @State counter: number = 0;

  build() {
    Column() {
      if (this.toggle) {
        KeepCounterView({ counter: $counter, label: 'CounterView #positive' });
      } else {
        KeepCounterView({ counter: $counter, label: 'CounterView #negative' });
      }
      Button(\`toggle ${this.toggle}\`)
        .onClick(() => {
          this.toggle = !this.toggle;
        })
    }
    .width('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/nH8tNjiXRNqh4BYvzFWQqA/en-us_image_0000002537924428.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061931Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CDA08D139653B963B30787CCC0C1CDC6C4181C924F764931D093C58C51B79B07)

Here, the @State decorated variable **counter** is owned by the parent component. Therefore, it is not destroyed when the **KeepCounterView** component instance is destroyed. The **KeepCounterView** component references the state through the [@Link](../../ui-paradigm-state-management/state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md) decorator. The state must be moved from a child to its parent (or parent of parent) to avoid losing it when the conditional content (or repeated content) is destroyed.

## Nested Conditional Statements

Nested conditional statements maintain the same rendering rules without affecting parent component constraints.

@Entry
@Component
struct NestedIf {
  @State toggle: boolean = false;
  @State toggleColor: boolean = false;

  build() {
    Column({ space: 20 }) {
      Text('Before')
        .fontSize(15)
      if (this.toggle) {
        Text('Top True, positive 1 top')
          .backgroundColor('#aaffaa').fontSize(20)
        // Inner if statement
        if (this.toggleColor) {
          Text('Top True, Nested True, positive COLOR  Nested ')
            .backgroundColor('#00aaaa').fontSize(15)
        } else {
          Text('Top True, Nested False, Negative COLOR  Nested ')
            .backgroundColor('#aaaaff').fontSize(15)
        }
      } else {
        Text('Top false, negative top level').fontSize(20)
          .backgroundColor('#ffaaaa')
        if (this.toggleColor) {
          Text('positive COLOR  Nested ')
            .backgroundColor('#00aaaa').fontSize(15)
        } else {
          Text('Negative COLOR  Nested ')
            .backgroundColor('#aaaaff').fontSize(15)
        }
      }
      Text('After')
        .fontSize(15)
      Button('Toggle Outer')
        .onClick(() => {
          this.toggle = !this.toggle;
        })
      Button('Toggle Inner')
        .onClick(() => {
          this.toggleColor = !this.toggleColor;
        })
    }
    .width('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/kGT9W1nwS9WP9UndMRAKtg/en-us_image_0000002568684205.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061931Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C0E9DEDD5C6D161BFB50E09C176762E7B5C0ECF14D66F6EEB604940B9DA10F24)
