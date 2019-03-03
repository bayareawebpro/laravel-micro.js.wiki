### Class Traits (Mixins)
To make code as reusable as possible, a mixin is provided that allows you to create class traits.

_**Define a Class Trait:**_

```
import Mixin from "../Utilities/Mixin"
export default (instance) => Mixin(instance, {
    /**
     * Log if debugging.
     * @return void
     */
    _log(){
        if(this._debug){
            console.log.apply(this, arguments)
        }
    }
})
```

_**Trait Usage:**_

```
import CanDebug from "../Traits/CanDebug"
export default class MyClass{
    construct(){
         this._debug = true
     }
    doSomething(){
        this._debug(arguments)
    }
    
}
/** MyClass Traits **/
CanDebug(MyClass)
```
