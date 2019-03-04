### Binding Alias References: From Abstract to Concrete

**Bindings are shared instances by default.**
 * Specify "false" to force a binding to be unsharable.
 * This forces classes and callbacks to be constructed fresh every time they are resolved.

```
app.bind('RandomPick', () => Math.random(), false)
```

**`app.bind(alias {String}, abstract {*}, isSharable {boolean})`**
Add a binding for an abstract alias that returns a concrete instance.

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
