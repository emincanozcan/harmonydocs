# What should I do if "code: 401 err: Error: Parameter error. The type of 'value' must be ValueType." is returned?

Check the length of the value. If the value is of the string type, it must be in UTF-8 format. It can be empty or a string not longer than 8192 bytes.

Possible causes of a parameter error include the following:

-   Mandatory parameters are not specified: A mandatory parameter is not specified or the specified parameter is not passed.
-   The parameter types are incorrect: The parameter types do not match. Verify that the parameter types are correct.
-   Parameter verification failed: The parameter is invalid or out of the specified range.
