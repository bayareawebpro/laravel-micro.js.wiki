You can create middleware pipelines that can pass an instance of "something" (whatever type of object you want it to be) to each subsequent class until it's final state can be acted upon.  An example of using this functionality with VueRouter is provided in the Laravel Preset Package.

There are two implementations available: 
1) The Kernel class provided by the "AppServiceProvider".
2) The Pipeline class which is used by the Kernel but can be used seperately.

**Differences:**  The Kernel is designed to be able to run in reverse order using the terminate method as Laravel does shown below.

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
### Middleware Example

```
export default class Authentication{
    constructor(App){
        this.app = App
    }

    /**
     * Handle Next.
     * @param to
     * @param from
     * @param next
     * @param nextMiddleware
     * @return {*}
     */
    handle({to, from, next}, nextMiddleware){

        console.log('middleware:auth:handle', {to, from, next})

        const response = {to, from, next}


        //Hook Into Next.
        if(to.path.includes('super-root') && this.app.make('currentUser').state.isAdmin === false){
            response.next = ()=>{
                console.log('middleware:auth:handle:next:unauthorized')
                next('/unauthorized') //redirect route
            }
        }else{
            response.next = ()=>{
                console.log('middleware:auth:handle:next')
                next() //next route
            }
        }

        return nextMiddleware(response)
    }

    /**
     * Terminate Next.
     * @param to
     * @param from
     * @param nextMiddleware
     * @return {*}
     */
    terminate({to, from}, nextMiddleware){

        console.log('middleware:auth:terminate', {to, from})

        const response = {to, from}

        //Add Optional Next.
        response.next = ()=>{
            console.log('middleware:auth:terminate:next')
        }

        return nextMiddleware(response)
    }
}

```
