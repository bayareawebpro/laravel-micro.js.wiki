## Application _extends_ Container

The container is the heart of your application and has many useful methods for interacting with services and bindings.

---
### Binding Alias References: From Abstract to Concrete
Add an binding for an abstract alias that returns a concrete instance.

**`app.bind(alias {String}, abstract {*}, isSharable {boolean})`**


**Bind a Class Constructor with Auto-Dependency Injection:**

```
app.bind('Config', ConfigClass)
```


**Bind a Object:**
```
app.bind('Config', {
    debug: false,
})
```

Bind a Class that provides a service and a callback that Injects the Dependency and provides a value:

```
/**
 * The container supports binding common types of objects.
 * Here's a few examples of what you can do:
 */
 
const container = new Container

container.bind('object', {prop: true})

container.bind('array', ['test'])

container.bind('boolean', true)

container.bind('number', 100)

container.bind('MyClass', MyClass)

container.bind('randomPick',()=>{
	return 'yes!'
})

/**
 * Bindings are shared instances by default.
 * Specify "false" to force a binding to be unsharable.
 * This forces classes and callbacks to be constructed fresh every time they are resolved.
 */
container.bind('MyCallback',()=>{
	return Math.random()
}, false)
```
