Dependency Injection works by parsing the arguments of a callable binding.  If the binding is determined to be a **class** it will be constructed using the **_new_** keyword.  Once the arguments are parsed the container will then instantiate each of the dependencies required to resolve the binding.  If a circular dependency or bad binding is found an exception will be thrown.

You can simply hint the aliases of the required services which will be passed into the constructor.

## Caveats
It's an all or nothing scenario.  **makeWith** is not available. There is currently no way to mix dependencies with other required arguments. To get around this, use a callback to return a constructed service. Or, bind the required parameter before the service is called with **make**.  Keep in mind pre-compiled code will most likely have mangled parameter names so be mindful of what your trying to instantiate.

```
app.bind('example', (App, Events)=>{
   const data = {...}
   return new Service(App, Events, data)
})
```


## Full Example
```

/** Specify the aliases of needed dependencies in constructors. */

class ClassA{
    constructor(classB, classC){
        this.classB = classB
        this.classC = classC
    }
}
class ClassB{
    constructor(classC){
        this.classC = classC
    }
}
class ClassC{
    constructor(App){
        this.app = App
    }
}


/** Then, import and bind un-instantiated. */

import {ClassA, ClassB} from './MyServices'

const container = new Container

container.bind('classA',ClassA)
container.bind('classB',ClassB)


/** Functions can also specify Dependencies. */

container.bind('myCallback',(classA, classB, classC) => {
    return 'You Bet!'  //Do something with the injections
})

```
