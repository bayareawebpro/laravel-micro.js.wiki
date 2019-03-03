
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
