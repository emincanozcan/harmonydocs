# Can the NavDestination page in the Navigation component be cached so that it can be reused when pushed onto the stack next time?

**Symptom**

Does **NavDestination** support page caching? The page needs to be refreshed after pushStack.

**Solution**

**NavDestination** does not support page caching. The page is destroyed after being popped from the stack.
