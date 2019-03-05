The Kernel is an implementation of the included Pipeline class which is designed to work in similar manner as Laravel's does.

### Abstract
The application is a house with two windows.  Both windows have multiple curtains.  In order for light to pass through the house it must be allowed through both sets of curtains as it enters and exits.  

As light enters the house, it passes through the curtains in the order of A-Z and as it exits it passes through from Z-A.  Both windows have the same set of curtains but the back-porch is in reverse order.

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

**Example Use Case**
```
request (Matched Route Object)
=> Authenticate -> Post Existing Token & Bind User Object or Redirect (override next or call immediately)
=> LogStats     -> Record Visited Page
=> Dispatch     -> Matched Page with next()
=> Terminate    -> with User Object (router is idle)
=> LogStats     -> Send Stats to Server
=> Authenticate -> Store User Object in Browser Storage
=> result       -> Analyze 
```

See [Middleware](https://github.com/bayareawebpro/laravel-micro.js/wiki/Middleware) and [Pipelines](https://github.com/bayareawebpro/laravel-micro.js/wiki/Pipelines)