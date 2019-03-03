The global middleware pipeline can pass an instance of "something" (whatever type of object you want it to be) to each subsequent class until it's final state can be acted upon.  An example of using this functionality with VueRouter is provided in the Laravel Preset Package.

```
import LaravelMicro, {ErrorHandler, AppServiceProvider, ConfigServiceProvider}  from 'laravel-micro.js'
import Authentication from "./middleware/Authentication"

export default class Application extends LaravelMicro{
    constructor() {
        super()
        this.errorHandler(ErrorHandler)
        this._stack = [
            Authentication
        ]
    }

    /**
     * Load Service Providers
     * @return void
     */
    boot() {
        this.register(AppServiceProvider)
        this.register(ConfigServiceProvider)
        this.bootProviders()

        this.make('VueRoot').$mount('#app')
    }

    /**
     * Dispatch Route Request through Middleware Stack.
     * @return void
     */
    dispatch(request){
        this
            .make('Kernel')
            .setMiddleware(this._stack.slice())
            .handle(request, (response)=>{
                console.log('dispatch:response', response)
                if(this.isCallable(response.next)){
                    response.next()
                }
            })
    }

    /**
     * Dispatch Route Request in Reverse Order through Middleware Stack via Terminate.
     * @return void
     */
    terminate(request){
        this
            .make('Kernel')
            .setMiddleware(this._stack.slice().reverse())
            .terminate(request, (response)=>{
                console.log('terminate:response', response)
                if(this.isCallable(response.next)){
                    response.next()
                }
            })
    }
}


```



#### Middleware Pipe Class

```
export default class Authenticate {

		/**
     * @param app {Application}
     * @param next
     * @return void
     */
     
    constructor(App){
        this.app = App
    }
    
    /**
     * Handle Middleware
     * @param request {Request}
     * @param nextPipe
     * @return void
     */
    handle(request, next) {
    

      //Get parameters from the route request.
      const to = request.get('to')
      const from = request.get('from')
      const routerNext = request.get('next')
      
      //Call the next middleware pipe.
      next(request)
    }
}
```

#### Middleware Pipeline (App Kernel)
```
import Pipeline from "laravel-micro.js"
export default class Kernel{
    /**
     * App Kernel Constructor
     * @return void
     */
    constructor(App) {
        this.app = App
        this._middleware = []
        this._pipeline = new Pipeline(App)
    }

    /**
     * Set Middleware Stack
     * @param middleware {Array}
     * @return void
     */
    setMiddleware(middleware){
        this._middleware = middleware
    }

    /**
     * Register Middleware Stack
     * @param request {*}
     * @param then {function}
     * @return {*}
     */
    handle(request, then = (response) => response){
        try{
            return this._pipeline
                .send(request)
                .through(this._middleware)
                .via('handle')
                .then(then)
        }catch (e) {
            this.app.handleError(e)
        }
    }
}
```
