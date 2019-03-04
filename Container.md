# Application _extends_ LaravelMicro (Container)

### Reactive Caveats:
The container's storage properties are set to non-configurable which prevents reactive watchers from polluting the container.  This means things will not update everywhere unless what you bind is already reactive.

**To understand this let's digest a use case:**
We have "V1" which will be called using the "Service" Binding.  When "Service" is instantiated it asks for V1 and returns a reactive object using the new Vue.observable API.  Once instantiated it's resolved in a reactive state and everywhere it's used will be updated.  V1 may have dependencies, so we first resolve those, then resolve the reactive service instance.

```
//NonReactive Constructor
app.bind('V1', V1)

//Passed as Constructed and returned as Reactive.
app.bind('Service', (V1) => Vue.observable(V1)) 

const service = app.make('Service')
```
```
app.bind('User', User)
app.bind('Vue', () => Vue)
app.bind('currentUser', (User, Vue) => {
  return Vue.observable(User.setInstance({
    email: 'test@test.com',
  }))
})
```

### Integrating with VueX Watchers & Subscribers
https://vuedose.tips/tips/8/


## Container Methods
The container has useful methods for interacting with services and bindings.


```
/**
* Bootstrap the application
*/
import ErrorHandler from "./MyErrorHandler"
import Application from "./Application"
import Providers from "./ServiceProviders"

const app = new Application
app.errorHandler(Handler)

Providers.forEach((ServiceProvider)=>{
    app.register(ServiceProvider)
})

app.bootProviders()
```


**`app.make(abstract)`**

Build or Resolve an instance from the container.

```
const classA = container.make('classA')

const classB = container.make('classB')

const classC = container.make('classC')

const randomPick = container.make('myCallback')
```

---
**`app.destroy(abstract)`**

```
app.destroy('MyService')

Container: UnBinding: "MyService"...
Container: UnSharing "MyService"...
Container: Destroying shared instance of "MyService"...
Container: Cleaning up resolved references of "MyService"...
```
---

**`app.isBound(abstract)`**

Determines if a binding is available.
Useful for binding temporary services or required services.

```
if(!app.isBound('App')) {
    app.bind('App', () => App, true) //allow sharing
}
```

---

**`app.isResolved(alias)`**

Determines if a service abstract has an shared concrete instance that's already resolved.

```
if(app.isResolved('DatabaseService')){
    app.destroy('DatabaseService')
}
```
---

**`app.rebound(alias)`**

Destroy and re-build a service abstract that has a shared concrete instance that's already resolved.

```
app.rebound(alias)
```
---

**`app.setInstance(alias, concrete)`**

Set an concrete instance of a binding.

```
app.setInstance('AuthToken', { token: XXX})
```
---

**`app.getInstance(alias)`**

Get a concrete instance of a binding.

```
const token = app.getInstance('AuthToken')
```
---

**`app.getName(Thing)`** 

Returns a string of the Object "name" property or "constructor name" (class name).

---
### Computed Container Properties

These properties allow you to list the current state of the application.  The demo app uses these properties to visualize the entire container and it's service states.

```
app.providers
app.bindings
app.resolved
app.sharable
app.sharedWith
```
