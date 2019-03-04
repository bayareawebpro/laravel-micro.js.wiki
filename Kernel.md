The Kernel is an implementation of the included Pipeline class which is designed to work in similar manner as Laravel's does.

### Abstract
The application is a house with two windows.  Both windows have multiple sets of curtains.  In order for light to pass through the house it must be allowed through both sets of curtains as it enters and exits.  

As light enters the house, it passes through the curtains in the order of A-Z and as it exits it passes through from Z-A.  Both windows have the same set of curtains but the back-porch is in opposite order.

```
request 
=> middlewareA 
=> middlewareB 
=> Dispatch 
=> Terminate 
=> middlewareB 
=> middlewareA 
=> result
```

## Implementation

The implementation for Laravel prescribes that the object passed through the stack is the Request.  Because frontend applications do not have a request in the browser's context we can pass through any type of object we like.

For the example implementation featured in the demo and preset package I've integrated Vue Router's matched route object as the data that should be passed as the request through the stack.  In a sense, it's the user's request to visit a routed page.