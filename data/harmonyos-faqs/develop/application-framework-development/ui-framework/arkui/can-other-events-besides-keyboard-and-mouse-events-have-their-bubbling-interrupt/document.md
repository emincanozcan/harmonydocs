# Can other events besides keyboard and mouse events have their bubbling interrupted?

It depends. If the event object has a **stopPropagation** method, you can call **event.stopPropagation()** to prevent the event from bubbling.
