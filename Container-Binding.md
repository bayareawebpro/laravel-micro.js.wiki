### Binding Alias References: From Abstract to Concrete

**Bindings are shared instances by default.**
 * Specify "false" to force a binding to be unsharable.
 * This forces classes and callbacks to be constructed fresh every time they are resolved.

```
app.bind('RandomPick', () => Math.random(), false)
```



**`app.bind(alias {String}, abstract {*}, isSharable {boolean})`**
Add an binding for an abstract alias that returns a concrete instance.

**Bind a Class Constructor with Auto-Dependency Injection:**

```
app.bind('Config', ConfigClass)
```


**Bind Objects:**
```
app.bind('Config', {
    debug: false,
})
```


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

container.bind('location',()=>{
  return window.location
})
```
