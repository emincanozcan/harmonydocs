# How do I implement a button that only responds to the bound onClick event, but not the onTouch event bound to the button's parent component?

Bind the **onTouch** event to the **Button** component and use **stopPropagation()** in the event to prevent the event from bubbling up to the parent component. The code snippet is as follows:

@Entry
@Component
struct Index {

  build() {
    Row() {
      Button('Click on me')
        .width(100)
        .backgroundColor('#f00')
        .onClick(() => {
          console.log('Button onClick');
        })
        .onTouch((event) => {
          console.log('Button onTouch');
          event.stopPropagation();
        })
    }
    .onTouch(() => {
      console.log('Row onTouch');
    })
  }
}
