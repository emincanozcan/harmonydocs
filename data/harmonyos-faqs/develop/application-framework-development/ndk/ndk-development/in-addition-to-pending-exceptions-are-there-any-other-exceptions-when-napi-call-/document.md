# In addition to pending exceptions, are there any other exceptions when napi\_call\_function is called?

An exception may occur when a Node-API is called. For critical service processes, you need to add the processing logic to check the return value and determine whether an exception occurs. Sample code:

napi\_status status = napi\_create\_object(env, &object); 
if (status != napi\_ok) { 
    napi\_throw\_error(env, nullptr, "Error"); 
return; 
}
