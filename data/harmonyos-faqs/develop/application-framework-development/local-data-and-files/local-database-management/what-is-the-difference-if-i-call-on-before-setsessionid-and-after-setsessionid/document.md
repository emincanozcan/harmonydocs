# What is the difference if I call on() before setSessionId() and after setSessionId()?

You should call **on()** and then **setSessionId()**. If you call **setSessionId()** and then **on()**, the data changes in this period cannot be obtained. The specific impact depends on the service logic and code.
