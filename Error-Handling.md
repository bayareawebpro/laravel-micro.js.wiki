## Error Handling
Setting an error handler on the container allows you to catch all errors that bubble up from conatiner bindings.

### **`app.errorHandler(callback or ClassObject)`**

You can set the container error handler to a class or callback, (disabled by default).

```
const App = new Application
app.errorHandler(MyErrorHandlerClass)
```
or use a callback:

```
app.errorHandler((Error) => {
    console.error(Error)
})
```

### Error Handler

The included error handler class is designed to interact with 'Exceptions" which can have a "handle" method.
When the error is thrown it will get caught by the error handler and if there's a handle method that's callable it will call it can return the provided value.


```
export default class Handler{
    /**
     * Exception Handler Class
     * @param App {Application}
     */
    constructor(App) {
        this.app = App
    }
    /**
     * Handle Method
     * @param Error {Error|Exception}
     */
    handle(Error){
        if(typeof Error.handle === 'function'){
            try{
                return Error.handle(this.app)
            }catch (e) {
                console.error(`Failed to handle "${Error.name}"...`, Error)
            }
        }
        console.info(`"${Error.name}" Encountered...`, Error)
    }
}

```

### Self-Handling Exceptions

If an exception is encountered that has a "handle" method, the method will be called and the exception can react to itself and provide a new instance from the container which will be resolved for the called binding.

In the example below:

1) An exception is thrown as the container attempts to make "badBinding"
2) The exception is handled and it's handle method is called.
3) The handle method dictates the app should return an instance of "backupObject" in it's place.
2) Every subsequnt call to "app.make('badBinding')" will return the shared instance of "backupObject".  

```
app.bind('backupObject', () => { 
	return { yourGood: true } 
})

class Handler {
    handle(Error){
        return Error.handle ? Error.handle(this.app) : null
    }
}
class MyException extends Exception{
    constructor(...args) {
        super(...args)
        this.handle = (App) => {
            console.log('MyException Encountered, Self-Handling by Providing "backupObject"')
            return app.make('backupObject')
        }
    }
}

app.errorHandler(Handler)

app.bind('badBinding', () => {
	throw new MyException('HAHA Immediate Fail.')
})

const result =  app.make('badBinding')

Container: Sharing Instance of "App".
Container Binding: "backupObject"...
Container Binding: "badBinding"...
Container: Making "badBinding"...
Container: Resolving Binding for "badBinding"...
MyException Encountered, Self-Handling by Providing "backupObject"
Container: Making "backupObject"...
Container: Resolving Binding for "backupObject"...
Container: Instantaiated Concrete Instance successfully. {yourGood: true}
Container: "backupObject" is Sharable.
Container: Sharing Instance of "backupObject".
Container: "badBinding" is Sharable.
Container: Sharing Instance of "badBinding".
Result: {yourGood: true}

```    


### Exception extends Error

The framework includes examples for using custom errors referred to as "Exceptions".
Exceptions can extend the browsers built-in Error interface.  In the example included Exceptions can have a "handle" method that is passed the application instance to its "handle" method.  This allows Error to handle themselves by reacting to the application state.


```
export default class Exception extends Error{
    /**
     * Generic Exception Class
     * @param args {*}
     */
    constructor(...args) {
        super(...args)
        /**
         * Arguments passed to the exception.
         * @property args {Array}
         */
        this.args = args

        /**
         * The name of the Custom Exception.
         * @property name {String}
         */
        this.name = 'Exception'

        /**
         * Handle from the exception when it's thrown.
         * @param App {Application}
         * @return {*}
         */
        this.handle = (App) => {
        	//react to the exception when it's thrown.
        }
    }
}

```
