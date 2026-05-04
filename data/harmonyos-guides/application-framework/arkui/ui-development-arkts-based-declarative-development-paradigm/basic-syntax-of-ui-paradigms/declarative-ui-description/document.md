# Declarative UI Description

ArkTS describes an application's UI by combining and extending components in a declarative manner. It also provides basic methods for configuring attributes, events, and child components to help you implement application interaction logic.

#### Creating a Component

You can create a component with or without parameters, depending on the component's constructor.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/l1OE36koT1itbrCcsyDuvw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=02A8595CFD7AD9047D51D4E2C31C3BBC9B682CB5A35E4816689A736953C324FC)

The **new** keyword is not required for component instantiation.

## Without Parameters

If a component's API definition does not include mandatory constructor parameters, leave the parentheses empty. For example, the **Divider** component requires no parameters.

Column() {
  // ...
  Divider()
  // ...
}

## With Parameters

If a component's API definition includes constructor parameters, configure the required parameters in the parentheses.

-   **Image** component with a mandatory **src** parameter:
    
    Image('https://xyz/test.jpg')
    
-   **Text** component with an optional **content** parameter:
    
    // Parameter of the string type
    Text('test')
    // Reference application resources using $r, applicable to multi-language scenarios.
    Text($r('app.string.title\_value'))
    // Parameter-free form
    Text()
    
-   Variables or expressions can be used for parameter assignment, with types matching the parameter requirements.
    
    For example, set variables or expressions to construct parameters for **Image** and **Text** components:
    
    Image(this.imagePath)
    // Replace the URL with the correct one you need.
    Image('https://' + this.imageUrl)
    Text(\`count: ${this.count}\`)
    

#### Configuring Attributes

Configure styles and other attributes using chained method calls, one per line recommended.

-   Set the font size for the **Text** component:
    
    Text('test')
      .fontSize(12)
    
-   Set multiple attributes for the **Image** component:
    
    Image('test.jpg')
      .alt('error.jpg')
      .width(100)
      .height(100)
    
-   Attribute methods accept expressions and variables as well constant parameters.
    
    Use expressions and variables:
    
    Text('hello')
      .fontSize(this.fontSize)
    Image('test.jpg')
      .width(this.count % 2 === 0 ? 100 : 200)
      .height(this.offsetNum + 100)
    
-   For built-in components, ArkUI also predefines some enumeration types for their attributes. Enumeration types can be passed as parameters but must meet the parameter type requirements.
    
    Set the font color and style for the **Text** component:
    
    Text('hello')
      .fontSize(20)
      .fontColor(Color.Red)
      .fontWeight(FontWeight.Bold)
    

#### Configuring Events

Configure built-in component events using chained method calls, one per line recommended.

-   Use the arrow function syntax for event configuration:
    
    Button('Click me')
      .onClick(() => {
        this.myText = 'ArkUI';
      })
    
-   Use the arrow function expression syntax for event configuration, requiring the use of "() => {...}" to ensure that the function is bound to the component and complies with ArkTS syntax specifications:
    
    Button('add counter')
      .onClick(() => {
        this.counter += 2;
      })
    
-   Example of using a component's member function to configure the event of the component, where **this** binding is needed: (This usage is not recommended in ArkTS.)
    
      myClickHandler(): void {
        this.counter += 2;
      }
    
    // ···
       Button('add counter')
         .onClick(this.myClickHandler.bind(this))
    
-   Use a pre-declared arrow function for event configuration, where binding **this** is not needed:
    
      fn = () => {
        hilog.info(0x0000, 'Declarative UI Description', \`counter: ${this.counter}\`);
        this.counter++;
      };
    
    // ···
       Button('add counter')
         .onClick(this.fn)
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/woRRq4TARkekg4u8S9FeWA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F7A0043130009945AAD641DD8711C3AF84399BE05C5E01E2F5AEB06F3E27FC9A)

In arrow functions, **this** inherits its value from the surrounding (lexical) scope in which they are defined. This means that, in anonymous functions, **this** may present an unclear reference and is therefore not allowed in ArkTS.

#### Configuring Child Components

For a component with child components, for example, a container component, add the UI descriptions of the child components within trailing closures {...}. The **Column**, **Row**, **Stack**, **Grid**, and **List** components are all container components.

-   Configure child components for the **Column** component:
    
    Column() {
      Text('Hello')
        .fontSize(100)
      Divider()
      Text(this.myText)
        .fontSize(100)
        .fontColor(Color.Red)
    }
    
-   Configure nested child components in the **Column** component:.
    
    Column() {
      Row() {
        Image('test1.jpg')
          .width(100)
          .height(100)
        Button('click +1')
          .onClick(() => {
            hilog.info(0x0000, 'Declarative UI Description', '+1 clicked!');
          })
      }
    }
