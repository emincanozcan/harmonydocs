# How do I set the caret position to the start point for when the TextInput component obtains focus?

1.  Bind the **TextInput** component to the [onEditChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#oneditchange8) event, which is triggered when the component enters or exits the input state.
2.  Call the **TextInputController.**[caretPosition](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput#caretposition10) API in the event callback to set the caret position. You also need to call the **setTimeout** API to set the timeout.
    
    @Entry
    @Component
    struct TextInputDemo {
      controller: TextInputController = new TextInputController();
    
      build() {
        Column() {
          TextInput({ controller: this.controller })
            .onEditChange((isEditing: boolean) => {
              if (isEditing) {
                setTimeout(() => {
                  // The cursor will reset to the beginning of the text after 100ms
                  this.controller.caretPosition(0);
                }, 100)
              }
            })
        }
      }
    }
    

**Reference**

[TextInput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-textinput)
